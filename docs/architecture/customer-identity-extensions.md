# Storefront customer identity and extension model

**Status:** Concept decision for later detailed design. SDK, plugins and hosted customer authentication are not implemented.

## Purpose

Atlas Hub storefront templates need optional customer accounts, analytics and other capabilities without forcing each creator to invent security, provider integration or vendor-specific code. The platform will expose typed SDK capabilities and a controlled extension system. Templates compose approved capabilities and UI; the host owns configuration, secrets, permissions and runtime enforcement.

## Identity separation

Atlas Hub has two identity populations:

1. **Business identity:** Atlas Hub Users, organization memberships, staff roles and merchant/creator portal sessions.
2. **Storefront customer identity:** shoppers who may own a cart, addresses, order history, wishlist or subscription for a particular storefront.

A shopper is not an Atlas Hub business User and receives no organization membership or merchant permission. The commerce customer record remains authoritative in Java. A customer identity link records at minimum:

```text
storefrontId, organizationId, customerId,
identityProvider, externalSubject, status, linkedAt
```

Guest checkout remains a supported first-class mode.

## Authentication capability

The public SDK exposes an auth-neutral customer session contract:

```ts
interface StorefrontAuthAdapter {
  signIn(input: SignInInput): Promise<CustomerSession>;
  signUp(input: SignUpInput): Promise<CustomerSession>;
  signOut(): Promise<void>;
  getSession(): Promise<CustomerSession | null>;
  getAccessToken(): Promise<string | null>;
}
```

Planned implementations are:

- guest session;
- Atlas-hosted storefront customer authentication;
- approved external identity provider adapter;
- a reviewed custom merchant adapter that satisfies the same token-verification contract.

Atlas-hosted customer authentication, if selected, is a dedicated customer-identity bounded context. It does not reuse business login sessions, IAM roles or organization membership. Templates use SDK components/hooks or a hosted account route and never implement password storage themselves.

The browser receives a store-scoped publishable identifier. Private Atlas service credentials, identity provider secrets and payment provider credentials remain in trusted server adapters.

## Analytics capability

Templates emit a versioned, provider-neutral event vocabulary through the SDK:

```ts
analytics.track("page_viewed", data);
analytics.track("product_viewed", data);
analytics.track("add_to_cart", data);
analytics.track("checkout_started", data);
analytics.track("purchase_completed", data);
```

Browser events cover visits and interactions subject to consent. Server-confirmed events are authoritative for purchases, refunds and payment outcomes. Analytics adapters translate approved events to Atlas storefront analytics, Google Analytics or another configured destination. A template must not scatter vendor scripts throughout its components.

## Extension types

The initial extension contract supports a controlled set of categories:

- customer authentication;
- analytics and consent;
- search;
- reviews;
- recommendations;
- customer support;
- marketing integrations;
- shipping estimates;
- trusted payment UI launchers.

An extension declares its identity, version compatibility, capabilities, required configuration, permissions, browser assets, server adapter requirements, event subscriptions and outbound destinations. The Storefront Portal lets the merchant select and configure compatible extensions. The template manifest declares supported extension points and UI slots; it does not choose merchant credentials or silently install a provider.

## Runtime contract

```ts
interface AtlasStorefrontExtension {
  name: string;
  version: string;
  setup(context: ExtensionContext): void | Promise<void>;
}
```

`ExtensionContext` exposes only approved SDK functions, store-scoped configuration, consent state and a restricted event bus. It does not expose arbitrary Java APIs, filesystem access, business sessions, provider secrets or admin tokens.

Extensions are installed from reviewed immutable releases. Browser code is constrained by CSP, allowed origins and declared permissions. Server adapters execute in trusted infrastructure behind narrow ports. Revocation, version compatibility, audit history and failure isolation are mandatory.

## Manifest concept

```json
{
  "capabilities": ["public-catalog", "cart", "checkout-redirect", "customer-account"],
  "extensionPoints": ["auth", "analytics", "consent", "support"],
  "extensionSlots": {
    "header.account": ["auth"],
    "product.after-details": ["reviews"],
    "body.end": ["analytics", "consent", "support"]
  }
}
```

Merchant installation state stores the selected extension release and configuration separately from the immutable theme release. Changing an analytics or authentication provider therefore does not require rewriting or republishing the theme.

## Initial delivery

1. Define the versioned customer session, analytics event and extension manifest contracts.
2. Implement guest checkout and SDK customer-session hooks.
3. Implement Atlas storefront analytics with consent handling.
4. Implement one hosted customer-auth flow and one external adapter as contract proof.
5. Implement a Google Analytics adapter through the normalized event API.
6. Add Portal configuration, compatibility validation, audit and uninstall/revoke flows.
7. Open a reviewed extension publishing process only after first-party contracts and isolation tests are stable.

## Required tests

- shopper identity cannot access merchant IAM or another storefront;
- guest, hosted and external sessions map to the correct commerce customer;
- revoked/expired tokens and adapter outages fail safely;
- analytics consent prevents disallowed browser emission;
- purchase analytics comes from server-confirmed commerce/payment state;
- extensions cannot read secrets or undeclared customer data;
- incompatible extension/theme/SDK versions fail installation;
- one failing extension does not prevent catalog, cart or trusted checkout.

