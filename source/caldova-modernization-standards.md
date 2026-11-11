# Caldova application modernization policies

## Purpose and scope

This human-authored document supplies enterprise requirements to
`modernize rulebook create --file-path`. It covers application and library
assessment, planning and approved modernization work. Generate, review and
publish the effective charter, targets and policies separately; `portfolio_url`
selects published policies, not an automatic source-compilation workflow.

Choose retain, retire, repurchase, rehost, replatform or refactor from business
value, compatibility, supportability, operational risk and total cost.
No single runtime, host or database is the default for every workload.
Use incremental stages with a runnable state and a recovery path.

Application assessments, source mappings, business requirements, resource
settings and migration schedules belong to application planning inputs.
Exceptions require a rationale, accountable approver, compensating controls,
bounded scope and expiration. A target selection never silently waives policy.

## Mandatory behavioral preservation

Capture an observable baseline before changing code. Preserve API/data
contracts, user and role boundaries, ownership checks, transaction semantics,
audit history and applicable idempotency/replay behavior unless an approved
requirement changes them. Inventory the actual workload rather than importing
another application's business workflows.

Make modifying tasks depend on the baseline. Separate framework, hosting,
identity and data changes into independently verifiable stages with rollback.
Preserve required information and protect authorization boundaries throughout
the migration.

## Approved target services

These are options subject to assessed fit and an approved architecture
decision, not mandatory targets or authority to provision resources.

| Area | Option and applicability |
|---|---|
| Managed containers | Azure Container Apps for compatible containerized services without a need for a full Kubernetes control plane |
| Managed web hosting | Azure App Service for applications compatible with its managed runtime and operating model |
| Legacy Windows hosting | Azure App Service Managed Instance for supported Windows runtime or OS requirements |
| Kubernetes | Azure Kubernetes Service only for demonstrated orchestration needs and approved operational ownership |
| Relational SQL | Azure SQL Database for assessed SQL compatibility and validated client/transaction behavior |
| SQL scale/storage | Azure SQL Database Hyperscale when storage, scale or read requirements and validated cost justify the tier |
| Other relational engines | PostgreSQL/MySQL Flexible Server for compatible workloads or an explicitly approved engine conversion |
| Other storage | Cosmos DB, Blob Storage or Azure Files only when document, object or filesystem semantics fit |
| Cache | Azure Managed Redis for supported client/runtime, identity, persistence, lifecycle and cost requirements |
| Retirement-risk cache | Azure Cache for Redis only under a time-bounded lifecycle exception with creation eligibility, owner risk acceptance and an exit plan |
| Messaging and APIs | Service Bus, Event Grid, Event Hubs or API Management according to delivery, ordering, throughput and interface requirements |

App Service Managed Instance is a Windows application host, not Azure SQL
Managed Instance or a Linux/container target. Validate supported capabilities,
runtime/OS lifecycle and availability before selection.

Product inclusion grants no approval for exact SKU, region, quota,
subscription, network topology, capacity or spend. Configuration-based sizing
is provisional; measure representative CPU, memory, IO, concurrency, latency,
growth and recovery before production capacity/cost approval.

Do not silently substitute a successor service for an approved workload
choice. Recheck service eligibility and retirement milestones at approval
and release. Azure Cache for Redis is not a blanket-approved new target.

## Security and identity

### Required

- Prefer managed identity/workload identity and least privilege.
- Use maintained Azure SDKs and `DefaultAzureCredential` where compatible.
- Enforce authorization and resource ownership on the server.
- Preserve applicable anti-forgery, replay, expiration and idempotency controls.
- Validate inputs and redirect destinations; parameterize database access.
- Require encrypted connections with certificate validation.
- Assess private endpoints, DNS, access restrictions, residency and identity
  paths for the selected workload.

### Prohibited

- Committed credentials, tokens, private settings or credential-bearing
  connection strings.
- Browser-provided roles or resource identifiers treated as authorization.
- Weakened authorization, disabled certificate validation or unapproved
  cross-service database access used as migration shortcuts.
- Swallowed failures or success-shaped defaults that hide invalid configuration
  or dependency errors.

## Secret management

Use Key Vault for production secrets/certificates and approved developer secret
storage locally. Keep personal configuration and secret values outside Git.
Document provisioning, rotation, recovery and local-development behavior
without exposing values. Missing or invalid required settings must produce
actionable, redacted errors.

## Dependency and lifecycle security

Validate host OS, runtimes, libraries, drivers and service support at approval
and release. Plan remediation of unsupported components.

Assess installed direct/transitive packages, browser assets, runtimes and
applicable container images against authoritative advisories. Record exact
versions, advisory IDs, affected/fixed ranges, severity and compatibility.
Upgrade suggestions alone do not prove a vulnerability or remediation.

Unresolved Critical/High findings require a time-bounded security-owner
exception before release. Distinguish compensating controls from vendor fixes.
Incomplete scans and scanner failures remain blockers, not clean results.

## Observability

Use OpenTelemetry with an approved destination for correlated, structured,
redacted logs, traces and appropriate operational metrics. Cover inbound
requests and relevant outbound dependencies without recording secrets or
sensitive payloads. Validate exporter configuration and failure behavior.
Preserve correlation without merging distinct workload/security identities.

## Health and operations

Expose distinct liveness and dependency-readiness signals appropriate to the
host. Configuration checks alone do not establish live connectivity.

For container workloads, use supported minimal runtime images, non-root
execution where supported, health checks and graceful shutdown. Do not impose
container-only checks or Linux artifacts on Windows packages.

Maintain startup, configuration, validation, troubleshooting, recovery and
rollback documentation alongside runtime changes. Resource naming/tags must
identify workload, environment, owner and cost accountability without secrets.

## Data and database access

- Preserve schema/driver/ORM semantics, transaction boundaries, stored
  procedure contracts, authorization boundaries and required audit history.
- Validate database engine conversions explicitly; an ORM is not a mandatory
  rewrite or a substitute for transaction/concurrency compatibility.
- Separate migration and cutover from application startup and deployment.
  Workers must not unexpectedly initialize production schema or seed data.
- Require reconciliation, backup/restore, rollback and approved cutover
  controls before database operations.
- Surface actionable database errors without exposing sensitive values.

## Cache and distributed state

Inventory process-local cache, session, authentication and messaging state.
Specify serialization, key/version namespaces, expiration, invalidation,
ownership, timeouts, outage/recovery and restart/multi-worker behavior.
Cache is not the source of truth.

Session continuity and messaging backplanes require separate designs from
catalog/data caching. Retry non-idempotent operations only with a verified
idempotency mechanism; keep retries and timeouts bounded.

## Java standards

Use supported Java LTS and supported Spring Boot where appropriate. Validate
drivers, libraries, framework APIs and regression scope against the selected
host. Use maintained runtime-compatible identity, telemetry and resilience
libraries. Choose parameterized JDBC, an ORM or another supported data layer
according to existing database and transaction contracts.

## .NET standards

Use supported .NET LTS/ASP.NET Core where appropriate. A supported .NET
Framework compatibility stage is permitted for Windows-dependent legacy
workloads after OS/runtime, package and binding validation. Do not force a
full framework rewrite merely to change hosting.

Validate Azure SDKs, SQL clients, ORMs, OpenTelemetry and resilience libraries
against the selected runtime. Use maintained identity libraries where
compatible; do not mandate an unrelated framework or dependency-injection
rewrite. Preserve authorization and anti-forgery behavior.

## API and integration contracts

Preserve externally consumed routes, payloads and security contracts unless an
approved requirement changes them. Validate delivery, ordering and interface
semantics before selecting messaging/API infrastructure. Use bounded timeouts,
explicit errors and verified-safe retries.

## Testing and quality gates

Require successful builds, no newly introduced warnings and passing applicable
regression, security and integration tests. Cover changed behavior and error
paths, resilience, restart/scale-out and data reconciliation as applicable.
Define measurable coverage according to risk. Supplemental tests do not
replace end-to-end acceptance.

Record exact commands, outputs and skipped/blocked checks. Do not mark a task
complete when a required gate is unmet. Require reproducible evidence, not
keyword matches or a successful tool exit alone.

## Artifacts and publication

Match format to the host: Windows web ZIP, OCI image or another approved
package. Include dependency SBOM, integrity hashes, inventory and
build/test/security evidence. An SBOM is inventory, not a vulnerability scan.

After remediation, rebuild, retest, rescan and replace the package, manifest
and SBOM; tie evidence to the exact final artifact. Local packaging does not
authorize remote publication. A remote destination needs explicit access,
retention, security and scope approval.

## Planning requirements

Every plan must inventory the current runtime, host, data and integration
contracts; record assessment provenance and consumed policy revision; explain
target choices and alternatives; identify dependencies, risks, owners and
unresolved decisions; and include measurable acceptance, rollback and
rule-by-rule compliance evidence before execution.

## Workflow and approvals

| Activity | Approval boundary |
|---|---|
| Assessment and planning | Read-only analysis; no implicit execution authority |
| Code changes, builds and tests | Explicit task scope and local/external dependency boundaries |
| Local artifact packaging | Approved host-compatible format and final evidence |
| IaC generation | Reviewable files only when authorized; no implicit apply |
| Remote artifact publication | Explicit destination, access, retention and security approval |
| Provisioning and deployment | Approved resources, identity/network, cost, recovery and validation |
| Database migration and cutover | Approved schema/data reconciliation, backup/restore and rollback |

These are Markdown governance requirements, not invented CLI phase switches.
Approving one activity does not approve the others. Never make deployment an
implicit prerequisite for completing a local planning or code-only scope.
Require explicit target, owner, security/cost approval, rollback and validation
before production operations.
