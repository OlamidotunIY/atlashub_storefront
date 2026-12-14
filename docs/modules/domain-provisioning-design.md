# Domain Provisioning Design (`domain-provisioning`)

**Status:** Proposed; no runtime implementation exists yet.

## Role and purpose

This bounded context owns hostname claims, DNS challenges, certificate state, verified routing readiness, redirects, renewal, takeover prevention, and release.

It owns its aggregates, tables, commands, projections, and event handlers. It never imports another module's entities, handlers, repositories, infrastructure, or presentation code.

## Package structure

```text
src/modules/domain-provisioning/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── events/
│   ├── exceptions/
│   └── repositories/
├── application/
│   ├── commands/
│   ├── queries/
│   ├── services/
│   └── ports/              # module-private repository/external-system ports
├── infrastructure/
│   ├── persistence/
│   ├── messaging/
│   └── adapters/
└── presentation/
    ├── http/
    ├── events/
    └── jobs/
```

## Domain model

### `DomainBinding`

```text
DomainBinding
├── id, storefrontId, hostname
├── status: REQUESTED | PENDING_DNS | VERIFIED | CERTIFICATE_PENDING | ACTIVE | ERROR | RELEASED
├── challengeId, certificateStatus, redirectPolicy
├── providerReference?
└── verifiedAt?, activatedAt?, releasedAt?, version
```

**Business methods**

- `recordDnsVerified()`
- `recordCertificate(status)`
- `activate()`
- `recordError(code)`
- `release()`

**Rules**

- Hostname is normalized and unique.
- Activation requires ownership, certificate and publication.

### `OwnershipChallenge`

```text
OwnershipChallenge
├── id, hostname
├── type: TXT | HTTP
├── tokenHash, expiresAt, attempts
└── status: PENDING | VERIFIED | EXPIRED
```

**Business methods**

- `recordAttempt()`
- `verify()`
- `expire()`

**Rules**

- Raw token is not persisted.
- Attempts are rate limited.

## Commands and handlers

| Command | Input | Event | Ordered handler behavior |
|---|---|---|---|
| RequestDomainBinding | storefront, hostname, redirectPolicy | DomainBindingRequested | Normalize IDNA; reject reserved/claimed host; create challenge. |
| VerifyDomainOwnership | bindingId | DomainOwnershipVerified | Resolve DNS/HTTP; constant-time compare token; limit attempts. |
| RequestCertificate | bindingId | DomainCertificateRequested | Require verified ownership; create provider hostname. |
| RecordCertificateState | bindingId, signed state | DomainCertificateStateChanged | Map provider state; retain diagnostics. |
| ActivateDomain | bindingId | DomainActivated | Require healthy publication/certificate; create route projection. |
| ReleaseDomain | bindingId, reason | DomainReleased | Remove route first; revoke provider host; retain audit. |

Every HTTP mutation accepts an idempotency key. A handler authorizes the actor, loads its own aggregate, reads other modules only through shared read ports, enforces invariants, saves local state, and appends the event to the outbox in one PostgreSQL transaction. Remote calls run outside database transactions through persisted dispatch state.

## Queries

| Query | Input | Result |
|---|---|---|
| GetDomainBinding | bindingId | DomainBindingView |
| ListStorefrontDomains | storefront | DomainBindingPage |
| ResolveVerifiedHostname | hostname | VerifiedHostRouteView |
| GetDomainInstructions | bindingId | DnsInstructionView |
| GetCertificateStatus | bindingId | CertificateStatusView |

Queries enforce tenant, creator, storefront, and visibility scope. Collections use cursor pagination with a stable sort key. Queries never publish events or perform hidden writes.

## Shared read ports

- `StorefrontQueryPort.findStorefrontSummary(id)`
- `PublicationQueryPort.findActivePublication(storefrontId)`
- `DomainBindingQueryPort.resolveVerifiedHostname(hostname)`

These interfaces live in `src/shared/ports`, expose read methods only, and return neutral immutable DTOs. Repositories and external vendor gateways remain module-private.

## Domain and integration events

- `DomainBindingRequested(eventId, bindingId, storefrontId, hostname, challengeType, expiresAt)`
- `DomainOwnershipVerified(eventId, bindingId, hostname, verifiedAt)`
- `DomainCertificateRequested(eventId, bindingId, hostname)`
- `DomainCertificateStateChanged(eventId, bindingId, status, errorCode)`
- `DomainActivated(eventId, bindingId, storefrontId, hostname)`
- `DomainReleased(eventId, bindingId, hostname, reasonCode)`

Every event uses `eventId, eventType, schemaVersion, producer, aggregateId, aggregateVersion, correlationId, causationId, occurredAt, payload`. Consumers claim `(consumerName, eventId)` in their inbox before invoking a local command. Payloads contain facts and identifiers, never access tokens, provider credentials, signed upload URLs, or another module's entity.

## Persistence

- `domain_bindings`
- `domain_ownership_challenges`
- `domain_certificate_history`
- `verified_host_routes`
- `domain_provisioning_outbox`
- `domain_provisioning_inbox`

All mutable aggregates use optimistic versioning. Unique business keys have database constraints in addition to handler prechecks. This module never joins another module's tables.

## Presentation and adapters

| Method and path | Purpose |
|---|---|
| POST /api/v1/storefronts/{id}/domains | Request |
| GET /api/v1/storefronts/{id}/domains | List |
| POST /api/v1/domains/{id}/verify | Verify |
| GET /api/v1/domains/{id}/instructions | Instructions |
| DELETE /api/v1/domains/{id} | Release |
| POST /api/v1/internal/domains/provider-events | Provider callback |

HTTP controllers validate transport shape and call one handler. Event listeners and scheduled jobs are inbound adapters and use the same application layer. Infrastructure maps PostgreSQL and external services into module-owned types.

## Authorization and security

- Authentication establishes identity; handlers revalidate resource ownership and permission.
- Organization and storefront identifiers from request bodies are not trusted over route/session context.
- Secrets use secret references and redacted views.
- Logs and events exclude credentials, raw tokens, private archives, and unnecessary customer data.
- Administrative commands require an internal permission and audit reason.

## Errors

- `HOSTNAME_INVALID`
- `HOSTNAME_ALREADY_CLAIMED`
- `HOSTNAME_RESERVED`
- `CHALLENGE_EXPIRED`
- `OWNERSHIP_NOT_VERIFIED`
- `CERTIFICATE_NOT_READY`
- `PUBLICATION_NOT_HEALTHY`
- `DOMAIN_PROVIDER_ERROR`

Validation maps to 400, authentication to 401, authorization to 403, missing resources to 404, concurrency/idempotency conflicts to 409, rate limits to 429, and retryable dependencies to 503. Responses expose stable codes and correlation IDs without stack traces.

## Consistency and recovery

- Aggregate changes and outbox insertion commit atomically.
- Consumers are at-least-once and inbox-idempotent.
- Remote work uses attempts, leases, timeouts, retry classification, and operator recovery.
- A crash after remote success is repaired by lookup/reconciliation with a stable idempotency key.
- Multi-module flows use events or a documented saga, never a distributed database transaction.

## Required tests

1. Aggregate invariants, valid and invalid transitions, and optimistic concurrency.
2. Every command's authorization, idempotency, emitted payload, and rollback.
3. Every query's isolation, visibility, sorting, and pagination.
4. Persistence mappings, constraints, migrations, and projection versions.
5. Outbox publication, inbox replay, out-of-order events, and poison messages.
6. HTTP validation/error mapping and event contract fixtures.
7. External adapter timeout, malformed response, partial success, and reconciliation.
8. Cross-tenant substitution and secret/PII redaction.

## Detailed implementation specification

### Application contract inventory

| Use case | Concrete application files | Boundary |
|---|---|---|

### Command handler algorithm

1. Presentation maps and validates the transport DTO.
2. Resolve the authenticated actor and selected creator/organization/storefront.
3. Check permission and resource ownership before existence-sensitive output.
4. Claim the idempotency key; an identical replay returns the stored result and a conflicting hash returns 409.
5. Load only this context's aggregate through its private repository.
6. Read another context only through a read-only interface in `src/shared/ports`.
7. Invoke aggregate methods; handlers never duplicate transition rules.
8. Save aggregate and outbox records in one PostgreSQL transaction.
9. Map the committed result to a transport DTO.
10. Run network work from a persisted dispatch attempt outside the transaction.

### Shared read contract

```ts
export interface DomainProvisioningSummary {
  readonly id: string;
  readonly version: number;
  readonly status: string;
}

export interface DomainProvisioningQueryPort {
  findSummary(id: string, scope: ReadScope): Promise<DomainProvisioningSummary | null>;
  exists(id: string, scope: ReadScope): Promise<boolean>;
}
```

The module may add the specific methods already documented, but all shared methods remain reads. `ReadScope` is created from trusted server context, never directly from a request body.

### Event routing and listener contracts

| Event | Partition/order key | Consumer algorithm |
|---|---|---|
| `DomainBindingRequested` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `DomainOwnershipVerified` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `DomainCertificateRequested` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `DomainCertificateStateChanged` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `DomainActivated` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `DomainReleased` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |

Expected projections and consumers:

- Storefront Publication
- Dispatch routing projection
- Portal domain status

Inbox records include `consumer_name, event_id, payload_hash, aggregate_version, received_at, processed_at, outcome, retry_count, last_error_code`. A repeated event ID with a different payload hash is quarantined.

### Physical persistence specification

| Owned table | Required technical columns | Constraints and indexes |
|---|---|---|
| `domain_bindings` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `domain_ownership_challenges` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `domain_certificate_history` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `verified_host_routes` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `domain_provisioning_outbox` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `domain_provisioning_inbox` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |

Outbox columns: `id, aggregate_type, aggregate_id, aggregate_version, event_type, schema_version, payload, correlation_id, causation_id, occurred_at, published_at, attempts, next_attempt_at`.

Inbox columns: `consumer_name, event_id, payload_hash, aggregate_id, aggregate_version, received_at, processed_at, outcome, retry_count, last_error_code`.

Migrations are reviewed, ordered SQL. Production does not use ORM schema push.

### Endpoint DTO and concurrency contract

### RBAC matrix

| Permission | Enforcement |
|---|---|
| `storefront:domains:read` | Handler checks permission plus creator/organization/storefront ownership before repository result is exposed. |
| `storefront:domains:manage` | Handler checks permission plus creator/organization/storefront ownership before repository result is exposed. |
| `platform:domains:callback` | Handler checks permission plus creator/organization/storefront ownership before repository result is exposed. |

Public operations still require verified host/storefront context, visibility, rate limits, and capability state. A hidden button or route guard is never authorization.

### Scheduled jobs

- `DnsVerificationPollJob`: leased single logical runner, bounded batch, stable cursor, retry classes, metrics, terminal failure state, and operator recovery.
- `CertificateRenewalMonitorJob`: leased single logical runner, bounded batch, stable cursor, retry classes, metrics, terminal failure state, and operator recovery.
- `ReleasedHostnameCleanupJob`: leased single logical runner, bounded batch, stable cursor, retry classes, metrics, terminal failure state, and operator recovery.

Jobs invoke application commands and never update business tables through ad hoc SQL. Run records include `job_name, run_id, lease_owner, cursor, started_at, completed_at, processed, failed, outcome`.

### Complete proposed source file list

```text
src/modules/domain-provisioning/
├── domain/
│   ├── entities/                    # one file per documented aggregate/entity
│   ├── value-objects/               # IDs, statuses and normalized policy values
│   ├── events/
│   │   ├── DomainBindingRequested.ts
│   │   ├── DomainOwnershipVerified.ts
│   │   ├── DomainCertificateRequested.ts
│   │   ├── DomainCertificateStateChanged.ts
│   │   ├── DomainActivated.ts
│   │   ├── DomainReleased.ts
│   ├── exceptions/DomainProvisioningError.ts
│   └── repositories/               # module-private aggregate repositories
├── application/
│   ├── commands/
│   ├── queries/
│   ├── services/
│   └── ports/                      # module-private external gateways
├── infrastructure/
│   ├── persistence/
│   │   ├── entities/
│   │   ├── mappers/
│   │   ├── repositories/
│   │   └── migrations/
│   ├── messaging/
│   │   ├── consumers/
│   │   └── outbox/
│   └── adapters/
├── presentation/
│   ├── http/controllers/
│   ├── http/dto/
│   ├── events/
│   └── jobs/
└── index.ts
```

### Detailed test matrix

| Layer | Required cases |
|---|---|
| Domain | Factory validation; every valid/invalid transition; immutable fields; boundary values; exact event payload. |
| Commands | Success; permission denied; wrong tenant; not found; stale version; identical/conflicting replay; repository failure; outbox rollback. |
| Queries | Tenant isolation; not-found privacy; cursor stability; filters; visibility; empty/final pages. |
| Persistence | Round-trip every field; optimistic locking; unique constraints; time precision; migration; tenant-index query plan. |
| Messaging | Duplicate; same ID/different hash; stale/out-of-order version; retry; poison event; dispatcher restart. |
| HTTP | Validation; auth; permission; idempotency; expected version; status/error mapping; response redaction. |
| External adapters | Success; timeout; malformed response; permanent/retryable errors; circuit open; remote-success/local-crash recovery. |
| Security | Cross-tenant substitution; mass assignment; log redaction; rate limit; unsafe URL/path/content inputs where applicable. |

### Definition of done

Completion requires every documented aggregate, command, query, migration, shared read port, event schema, listener, endpoint, permission test, operational metric, and recovery procedure to exist and match this design.

## Command-by-command audit and operations matrix

| Command | Audit fields | Failure points that must be tested | Success evidence |
|---|---|---|---|

Audit records never include passwords, access/refresh tokens, provider credentials, raw authorization assertions, signed upload URLs, private source content, or unrestricted request bodies.

## Query result and pagination matrix

| Query | Required result metadata | Isolation assertions | Performance acceptance |
|---|---|---|---|

Every page token encodes or references the stable sort tuple and filter/version context. Changing tenant, storefront, creator, visibility, sort, or filters invalidates the token. Total counts are returned only when the query contract explicitly promises them.

## Event-by-event observability and recovery

| Event | Producer metric | Consumer metric | Recovery signal |
|---|---|---|---|
| `DomainBindingRequested` | `domain_provisioning_events_produced_total{type="DomainBindingRequested"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `DomainOwnershipVerified` | `domain_provisioning_events_produced_total{type="DomainOwnershipVerified"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `DomainCertificateRequested` | `domain_provisioning_events_produced_total{type="DomainCertificateRequested"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `DomainCertificateStateChanged` | `domain_provisioning_events_produced_total{type="DomainCertificateStateChanged"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `DomainActivated` | `domain_provisioning_events_produced_total{type="DomainActivated"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `DomainReleased` | `domain_provisioning_events_produced_total{type="DomainReleased"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |

### Required metrics

- Command count/latency/result by command and stable error code.
- Query count/latency/result/page size by query without tenant IDs as high-cardinality labels.
- Repository latency, optimistic conflicts, unique-key conflicts, and connection-pool saturation.
- Outbox unpublished count/age, publish attempts, broker failures, and dead-letter count.
- Inbox duplicate/no-op/retry/poison count and oldest retry age.
- Remote dependency latency, timeout, retry, circuit state, and reconciliation backlog where applicable.
- Scheduled-job lease, duration, processed/no-op/failed counts, cursor lag, and terminal failures.

### Required traces

A trace links inbound HTTP/event/job, application handler, repository transaction, outbox event, asynchronous consumer, and remote adapter attempt through correlation and causation IDs. Secrets and PII are removed before span attributes are recorded.

## Failure-mode runbook

| Failure | Automatic behavior | Operator action | Proof of recovery |
|---|---|---|---|
| Database unavailable | Fail before commit; no event; bounded request retry only where safe | Restore DB/connectivity and inspect failed command metrics | Original idempotency key succeeds once; no duplicate aggregate/event. |
| Broker unavailable | Local state/outbox remain committed; dispatcher retries | Restore broker; inspect oldest outbox and DLQ | Outbox drains and consumers record one processed outcome. |
| Consumer code rejects schema | Quarantine without acknowledging success | Deploy compatible consumer or migrate/replay approved event | Quarantine cleared; projection version catches aggregate version. |
| Remote dependency timeout | Persist uncertain/retryable attempt; no invented success | Inspect provider/worker state and run reconciliation | Attempt reaches verified terminal state with matching remote reference. |
| Process crash after commit | Outbox/inbox/lease recovery resumes work | Restart instance; inspect stale leases | No duplicate transition; pending age returns below SLO. |
| Concurrent update | One optimistic writer wins; loser receives conflict | Client re-queries and submits deliberate merge/retry | New version advances once and audit shows both attempts. |
| Cross-tenant identifier | Reject before mutation and log safe security signal | Investigate repeated actor/IP/client pattern | No data disclosed or changed; security alert closed. |

## Data classification and retention

| Data class | Examples in this module | Storage/log/event rule |
|---|---|---|
| Public | Explicitly published catalog/runtime fields | May be cached only with correct storefront/publication key. |
| Internal | IDs, statuses, diagnostics, operational metadata | Authenticated access; safe structured logs; retention by operations policy. |
| Confidential | Merchant settings, private source/artifact metadata, customer profile as applicable | Encrypt/protect at rest; least privilege; minimize event payload and backups. |
| Secret | Credentials, OAuth tokens, signing keys, raw assertions, signed upload URLs | Secret manager/reference only; never aggregate/event/log/client response. |

Deletion/anonymization removes or transforms data according to the owning module's retention rules while preserving immutable financial/security audit records only where legally or operationally required.

## Non-functional acceptance criteria

- Tenant isolation tests run for every endpoint, query port, cache key, event projection, and background job.
- P95 handler latency and throughput targets are defined before load testing; remote waits are separated from local transaction timing.
- Commands are safe under client timeout and retry through idempotency.
- Event consumers tolerate duplicate and out-of-order delivery within the documented aggregate-version rules.
- Deployments support mixed compatible producer/consumer versions during rolling release.
- Health endpoints distinguish process health, dependency readiness, and backlog degradation.
- Backup/restore tests include owned tables, outbox, inbox, projections, and secret references without exporting secrets.
- Operational dashboards and alerts exist before production enablement.

## Documentation-to-code review checklist

- [ ] Every aggregate field and transition in this document exists in domain code and tests.
- [ ] Every command/query has one application handler and documented result.
- [ ] Every cross-module read is a shared read-only port.
- [ ] Every cross-module state change is an outbox event consumed through an inbox.
- [ ] Every endpoint/event/job is a thin adapter and enforces the listed permission.
- [ ] Every owned table, constraint, index, migration, retention, and encryption rule is implemented.
- [ ] Every stable error code is mapped consistently across handler, transport, tests, and documentation.
- [ ] Metrics, traces, runbooks, reconciliation, and recovery tests are implemented.
