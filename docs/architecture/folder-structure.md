# Storefront Management/Hosting — source folder blueprint

**Standalone TypeScript backend repo.** No `apps/portal`, no `atlashub_auth_web`, no SDK scaffold source here. **No Turborepo/Nx**. One deployment unit for API may have separate build/publish/dispatch workers inside same repo, independently deployed as required.

```text
atlashub_storefront/
├── docs/
│   ├── architecture/
│   ├── contracts/
│   ├── decisions/
│   ├── developer/                   # cross-repo SDK contract only
│   ├── guidelines/
│   ├── modules/
│   └── security/
├── src/
│   ├── modules/
│   │   └── <bounded-context>/
│   │       ├── domain/              # aggregates, value objects, events, invariants
│   │       ├── application/
│   │       │   ├── commands/
│   │       │   ├── queries/
│   │       │   └── ports/           # private persistence/external-system ports
│   │       ├── infrastructure/      # PostgreSQL, R2, Cloudflare, Java and queue adapters
│   │       └── presentation/        # HTTP, webhook, event and job adapters
│   ├── shared/
│   │   ├── ports/                   # cross-module read-only ports
│   │   ├── contracts/               # neutral IDs, paging and event envelope
│   │   ├── events/                  # outbox/inbox/event bus abstractions
│   │   └── testing/
│   └── bootstrap/                   # DI, app config, startup + health
├── workers/
│   ├── build/                      # isolated untrusted source build executable
│   ├── publish/                    # deployment and cache invalidation executor
│   ├── dispatch/                   # trusted hostname->Worker edge dispatcher
│   └── theme-runtime/              # edge SSR contracts only; theme code untrusted
├── contracts/
│   ├── management-api/
│   ├── theme-manifest/
│   └── public-commerce/
├── migrations/
├── tests/
│   ├── unit/
│   ├── contract/
│   ├── integration/
│   ├── e2e/
│   └── security/
├── package.json
└── tsconfig.json
```

Directory names are proposals, **not currently present**. Every bounded context owns a complete `domain/application/infrastructure/presentation` slice. No circular imports are allowed. Cross-context reads use shared read-only ports; cross-context writes use events with outbox/inbox delivery.

## External repository integrations
- Separate Auth UI: [atlashub_auth_web](https://github.com/OlamidotunIY/atlashub_auth_web).
- Separate Merchant/Creator Portal: [atlashub_storefront_portal](https://github.com/OlamidotunIY/atlashub_storefront_portal).
- SDK/CLI/scaffold: [atlashub_theme_sdk](https://github.com/OlamidotunIY/atlashub_theme_sdk).
- Java identity/business authority: [atlashub_backend](https://github.com/OlamidotunIY/atlashub_backend).
- Existing merchant operations: [atlashub_web](https://github.com/OlamidotunIY/atlashub_web).

Do not cross-import `src` across Git repositories; consume versioned OpenAPI/contracts and published packages. A browser portal never receives R2 root credentials, Cloudflare API credentials or arbitrary merchant secrets.
