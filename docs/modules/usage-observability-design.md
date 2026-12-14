# Usage and Observability Design (`usage-observability`)

**Status:** Proposed; no runtime implementation exists yet.

## Role and purpose

This bounded context owns normalized usage, quota projections, cost evidence, SLO windows, operational alerts, and audit views. Billing remains invoice authority.

It owns its aggregates, tables, commands, projections, and event handlers. It never imports another module's entities, handlers, repositories, infrastructure, or presentation code.

## Package structure

```text
src/modules/usage-observability/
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

### `QuotaProjection`

```text
QuotaProjection
├── storefrontId, policyVersion
├── periodStart, periodEnd
├── limits, used
├── status: WITHIN_LIMIT | WARNING | EXCEEDED
└── updatedAt, version
```

**Business methods**

- `record(meter, amount)`
- `applyPolicy(version, limits)`
- `rollPeriod()`

**Rules**

- Usage is monotonic per deduplicated fact.
- Older policy version is rejected.

### `OperationalAlert`

```text
OperationalAlert
├── id, scopeType, scopeId
├── signal, severity
├── status: OPEN | ACKNOWLEDGED | RESOLVED
└── openedAt, acknowledgedAt?, resolvedAt?, resolution?
```

**Business methods**

- `acknowledge(actor)`
- `resolve(actor, resolution)`

**Rules**

- Resolved alert cannot reopen; new fingerprint creates new alert.

### `ServiceLevelWindow`

```text
ServiceLevelWindow
├── service, window
├── goodEvents, totalEvents, objective
└── status, calculatedAt
```

**Business methods**

- Immutable projection; replaced only from its owning fact.

**Rules**

- Calculation is reproducible from evidence.

## Commands and handlers

| Command | Input | Event | Ordered handler behavior |
|---|---|---|---|
| RecordUsage | usageEventId, store, meter, quantity, occurredAt | UsageRecorded | Deduplicate; validate quantity; update period projection. |
| ApplyQuotaPolicy | store, policyVersion, limits, effectiveAt | QuotaPolicyApplied | Reject older policy; recalculate status. |
| OpenOperationalAlert | scope, signal, severity, fingerprint | OperationalAlertOpened | Deduplicate active fingerprint; attach evidence. |
| AcknowledgeOperationalAlert | alert, actor | OperationalAlertAcknowledged | Require operations permission. |
| ResolveOperationalAlert | alert, actor, resolution | OperationalAlertResolved | Retain immutable timeline. |
| CalculateServiceLevelWindow | service, window | ServiceLevelCalculated | Scheduled deterministic calculation. |

Every HTTP mutation accepts an idempotency key. A handler authorizes the actor, loads its own aggregate, reads other modules only through shared read ports, enforces invariants, saves local state, and appends the event to the outbox in one PostgreSQL transaction. Remote calls run outside database transactions through persisted dispatch state.

## Queries

| Query | Input | Result |
|---|---|---|
| GetStoreUsage | storefront, period | UsageSummaryView |
| GetQuotaStatus | storefront | QuotaStatusView |
| GetServiceLevelStatus | service, window | ServiceLevelView |
| ListOperationalAlerts | scope, status, cursor | AlertPage |
| GetCostAllocation | storefront, period | CostEvidenceView |

Queries enforce tenant, creator, storefront, and visibility scope. Collections use cursor pagination with a stable sort key. Queries never publish events or perform hidden writes.

## Shared read ports

- `StorefrontQueryPort.findStorefrontSummary(id)`
- `BillingEntitlementQueryPort.getQuotaPolicy(organizationId)`
- `UsageQueryPort.getQuotaStatus(storefrontId)`

These interfaces live in `src/shared/ports`, expose read methods only, and return neutral immutable DTOs. Repositories and external vendor gateways remain module-private.

## Domain and integration events

- `UsageRecorded(eventId, storefrontId, meter, quantity, occurredAt)`
- `QuotaWarningReached(eventId, storefrontId, meter, used, limit)`
- `QuotaExceeded(eventId, storefrontId, meter, used, limit)`
- `QuotaPolicyApplied(eventId, storefrontId, policyVersion, effectiveAt)`
- `OperationalAlertOpened(eventId, alertId, scope, severity, signal)`
- `OperationalAlertResolved(eventId, alertId, resolutionCode)`
- `ServiceLevelCalculated(eventId, service, window, objective, achieved)`

Every event uses `eventId, eventType, schemaVersion, producer, aggregateId, aggregateVersion, correlationId, causationId, occurredAt, payload`. Consumers claim `(consumerName, eventId)` in their inbox before invoking a local command. Payloads contain facts and identifiers, never access tokens, provider credentials, signed upload URLs, or another module's entity.

## Persistence

- `usage_records`
- `usage_deduplication`
- `quota_projections`
- `quota_policies`
- `operational_alerts`
- `alert_timeline`
- `service_level_windows`
- `usage_outbox`
- `usage_inbox`

All mutable aggregates use optimistic versioning. Unique business keys have database constraints in addition to handler prechecks. This module never joins another module's tables.

## Presentation and adapters

| Method and path | Purpose |
|---|---|
| GET /api/v1/storefronts/{id}/usage | Usage |
| GET /api/v1/storefronts/{id}/quota | Quota |
| GET /api/v1/operations/alerts | Alerts |
| POST /api/v1/operations/alerts/{id}/acknowledge | Acknowledge |
| POST /api/v1/operations/alerts/{id}/resolve | Resolve |
| GET /api/v1/operations/slo | SLO |

HTTP controllers validate transport shape and call one handler. Event listeners and scheduled jobs are inbound adapters and use the same application layer. Infrastructure maps PostgreSQL and external services into module-owned types.

## Authorization and security

- Authentication establishes identity; handlers revalidate resource ownership and permission.
- Organization and storefront identifiers from request bodies are not trusted over route/session context.
- Secrets use secret references and redacted views.
- Logs and events exclude credentials, raw tokens, private archives, and unnecessary customer data.
- Administrative commands require an internal permission and audit reason.

## Errors

- `USAGE_EVENT_DUPLICATE`
- `USAGE_QUANTITY_INVALID`
- `QUOTA_POLICY_STALE`
- `QUOTA_EXCEEDED`
- `ALERT_NOT_FOUND`
- `ALERT_ALREADY_RESOLVED`
- `SLO_WINDOW_INVALID`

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
export interface UsageObservabilitySummary {
  readonly id: string;
  readonly version: number;
  readonly status: string;
}

export interface UsageObservabilityQueryPort {
  findSummary(id: string, scope: ReadScope): Promise<UsageObservabilitySummary | null>;
  exists(id: string, scope: ReadScope): Promise<boolean>;
}
```

The module may add the specific methods already documented, but all shared methods remain reads. `ReadScope` is created from trusted server context, never directly from a request body.

### Event routing and listener contracts

| Event | Partition/order key | Consumer algorithm |
|---|---|---|
| `UsageRecorded` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `QuotaWarningReached` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `QuotaExceeded` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `QuotaPolicyApplied` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `OperationalAlertOpened` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `OperationalAlertResolved` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |
| `ServiceLevelCalculated` | Aggregate ID and aggregate version | Validate schema; claim inbox; reject stale version; invoke local command; record outcome; acknowledge. |

Expected projections and consumers:

- Portal usage dashboard
- Billing quota projection
- Operations alerting

Inbox records include `consumer_name, event_id, payload_hash, aggregate_version, received_at, processed_at, outcome, retry_count, last_error_code`. A repeated event ID with a different payload hash is quarantined.

### Physical persistence specification

| Owned table | Required technical columns | Constraints and indexes |
|---|---|---|
| `usage_records` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `usage_deduplication` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `quota_projections` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `quota_policies` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `operational_alerts` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `alert_timeline` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `service_level_windows` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `usage_outbox` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |
| `usage_inbox` | Business fields above plus `created_at`, `updated_at`, and optimistic `version` where mutable | Tenant/owner lookup index; explicit unique business key; no cross-context foreign key. |

Outbox columns: `id, aggregate_type, aggregate_id, aggregate_version, event_type, schema_version, payload, correlation_id, causation_id, occurred_at, published_at, attempts, next_attempt_at`.

Inbox columns: `consumer_name, event_id, payload_hash, aggregate_id, aggregate_version, received_at, processed_at, outcome, retry_count, last_error_code`.

Migrations are reviewed, ordered SQL. Production does not use ORM schema push.

### Endpoint DTO and concurrency contract

### RBAC matrix

| Permission | Enforcement |
|---|---|
| `storefront:usage:read` | Handler checks permission plus creator/organization/storefront ownership before repository result is exposed. |
| `platform:operations:read` | Handler checks permission plus creator/organization/storefront ownership before repository result is exposed. |
| `platform:operations:manage` | Handler checks permission plus creator/organization/storefront ownership before repository result is exposed. |

Public operations still require verified host/storefront context, visibility, rate limits, and capability state. A hidden button or route guard is never authorization.

### Scheduled jobs

- `UsagePeriodRollupJob`: leased single logical runner, bounded batch, stable cursor, retry classes, metrics, terminal failure state, and operator recovery.
- `SloWindowCalculationJob`: leased single logical runner, bounded batch, stable cursor, retry classes, metrics, terminal failure state, and operator recovery.
- `AlertEscalationJob`: leased single logical runner, bounded batch, stable cursor, retry classes, metrics, terminal failure state, and operator recovery.

Jobs invoke application commands and never update business tables through ad hoc SQL. Run records include `job_name, run_id, lease_owner, cursor, started_at, completed_at, processed, failed, outcome`.

### Complete proposed source file list

```text
src/modules/usage-observability/
├── domain/
│   ├── entities/                    # one file per documented aggregate/entity
│   ├── value-objects/               # IDs, statuses and normalized policy values
│   ├── events/
│   │   ├── UsageRecorded.ts
│   │   ├── QuotaWarningReached.ts
│   │   ├── QuotaExceeded.ts
│   │   ├── QuotaPolicyApplied.ts
│   │   ├── OperationalAlertOpened.ts
│   │   ├── OperationalAlertResolved.ts
│   │   ├── ServiceLevelCalculated.ts
│   ├── exceptions/UsageObservabilityError.ts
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
| `UsageRecorded` | `usage_observability_events_produced_total{type="UsageRecorded"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `QuotaWarningReached` | `usage_observability_events_produced_total{type="QuotaWarningReached"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `QuotaExceeded` | `usage_observability_events_produced_total{type="QuotaExceeded"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `QuotaPolicyApplied` | `usage_observability_events_produced_total{type="QuotaPolicyApplied"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `OperationalAlertOpened` | `usage_observability_events_produced_total{type="OperationalAlertOpened"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `OperationalAlertResolved` | `usage_observability_events_produced_total{type="OperationalAlertResolved"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |
| `ServiceLevelCalculated` | `usage_observability_events_produced_total{type="ServiceLevelCalculated"}` and outbox age | consumed/no-op/retry/DLQ counters and handler latency | Oldest unpublished age, inbox retry age, schema rejection, payload-hash mismatch, and aggregate-version gap alert. |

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
