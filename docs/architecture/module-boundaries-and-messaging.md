# Modular architecture, communication, and documentation standard

**Status:** Normative for all future Storefront backend source.

## Repository structure

Every bounded context is a standalone source module under `src/modules/<context>` and owns `domain`, `application`, `infrastructure`, and `presentation` layers.

```text
src/
├── modules/
│   └── <context>/
│       ├── domain/
│       ├── application/
│       │   ├── commands/
│       │   └── queries/
│       ├── infrastructure/
│       └── presentation/
├── shared/
│   ├── ports/
│   ├── contracts/
│   ├── events/
│   └── testing/
└── bootstrap/
```

Dependencies point inward inside a module. No context imports another context's source. `shared` cannot import a context.

## Communication rules

1. Cross-module synchronous communication is read-only through `shared/ports`.
2. Shared read ports return neutral read models and cannot expose repositories, aggregates, ORM records, or mutation methods.
3. Cross-module state changes use versioned events. The owning module consumes the fact and runs its own command.
4. PostgreSQL services use a transactional outbox and an idempotent inbox. Aggregate changes and outbox rows commit together.
5. Cross-repository facts use versioned schemas from `atlashub_contracts`; repository-internal events remain local.
6. Long workflows use event choreography or a documented saga with timeouts and compensation. No distributed transaction spans Java, Storefront, Cloudflare, or a provider.

## Port placement

Cross-module read ports belong to `src/shared/ports`. Module-private repositories and external gateways remain under the owning module's application layer because other modules do not consume them. This keeps shared from becoming a service locator.

## Required module document

Each `docs/modules/<context>-design.md` records its purpose, exclusions, source layout, domain model, commands, queries, shared ports, events, tables, adapters, presentation surfaces, security, recovery, and tests. Material command, query, event, or invariant changes update documentation in the same pull request.

## Outbox requirement

The management backend needs outbox/inbox because it owns PostgreSQL state and communicates asynchronously with Java, workers, and its own contexts. Process-local notifications may update telemetry or caches, but cannot be the only delivery mechanism for a required business change.
