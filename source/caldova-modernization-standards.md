# Caldova enterprise modernization standards

## Scope and decision authority

Apply these standards to enterprise applications, services and their libraries.
Keep named application requirements, assessment paths, business workflows,
resource settings and migration schedules in the consuming application's
planning inputs, not in this rulebook.

Choose retain, retire, repurchase, rehost, replatform or refactor based on
business value, assessment evidence, risk, supportability and total cost.
Prefer incremental, independently verifiable changes over a combined
framework, identity, hosting and database replacement.

A plan must record its consumed policy revision, assessment provenance,
current-state inventory, selected targets, rejected alternatives, measurable
acceptance criteria, dependencies, owners, rollback and unresolved decisions.
An application-specific architecture decision selects among approved options;
it does not automatically waive enterprise security or data-preservation
requirements. Exceptions require a named owner, rationale, compensating
controls, scope and expiration.

## Runtime and hosting

Use supported Java LTS/Spring Boot and .NET LTS/ASP.NET Core where appropriate.
For Windows-dependent legacy applications, a supported .NET Framework
compatibility stage is permitted when host OS/runtime lifecycle and all
dependencies are validated. A framework rewrite is not a prerequisite for
every replatforming decision. Plan remediation of unsupported components.

Approved hosting options are conditional on workload fit:

- Azure Container Apps for compatible containerized services without a need
  for full Kubernetes control-plane management.
- Azure App Service for applications compatible with its managed web runtime.
- Azure App Service Managed Instance for Windows workloads requiring supported
  legacy runtime or operating-system capabilities. It is an application host,
  not Azure SQL Managed Instance, and not a Linux/container hosting option.
- Azure Kubernetes Service when demonstrated orchestration requirements justify
  the additional operational responsibility and architecture approval.

Product approval is not resource approval. Verify current service availability,
runtime support, eligible pricing families, quota, subscription, region,
capacity, network topology and cost for each workload. No exact SKU, region
or production capacity is approved by this rulebook.

## Data, state and integrations

Select database targets using native compatibility/readiness assessments and
the workload's transaction, recovery, scaling and cost requirements.
Azure SQL Database, including Hyperscale, is an approved option for compatible
relational workloads. Select Hyperscale only when its storage/scale/read
requirements and validated cost justify the tier; it is not mandatory.
PostgreSQL/MySQL Flexible Server, Cosmos DB, Blob Storage and Azure Files are
options when their semantics match the source contracts.

Configuration-derived sizing is provisional, not measured performance.
Validate representative CPU, memory, IO, concurrency, latency, growth and
recovery before production capacity approval. Preserve transactions,
authorization boundaries, schema semantics, audit history and all required
data. Validate client/ORM and initializer compatibility. Database migration,
reconciliation, backup/restore, rollback and cutover need separate gates;
application startup must not unexpectedly create schema or seed production data.

Externalize process-local state only after inventorying cache, session,
authentication and messaging semantics. Specify serialization, key/version
namespaces, expiration, invalidation, timeouts, outage/recovery and multi-worker
behavior. Cache is not the source of truth; session and messaging backplanes
are separate design decisions.

Select distributed cache services only after compatibility, creation
eligibility, lifecycle and cost review. Azure Cache for Redis is a conditional,
time-bounded option, not a default for new workloads: verify current retirement
milestones, new-instance eligibility, owner risk acceptance and an exit plan.
Evaluate supported alternatives, including Azure Managed Redis, without
silently substituting the approved application target.

For messaging and APIs, assess Azure Service Bus, Event Grid, Event Hubs and
API Management against delivery, ordering, throughput and contract requirements.
Use bounded timeouts and retries; retry non-idempotent operations only with
a verified idempotency mechanism.

## Security and configuration

Prefer managed identity or workload identity and least privilege. Use supported
Azure SDKs and DefaultAzureCredential where compatible with the runtime.
Use Key Vault for production secrets/certificates and approved local secret
storage for development. Do not commit credentials, private configuration or
credential-bearing connection strings. Validate required configuration and
report failures explicitly without disclosing values.

Preserve server-side authorization, ownership checks, anti-forgery controls,
replay protection and parameterized database access. Require encrypted traffic
and certificate validation. Assess private endpoints, DNS, access restrictions,
data residency and network paths; do not infer them from product selection.
Document secret provisioning, rotation and recovery separately from code.

Assess installed direct/transitive packages, browser assets, runtimes and
applicable container images against authoritative advisories. Record exact
versions, advisory identifiers, affected/fixed ranges, severity and remediation.
Do not treat upgrade recommendations as vulnerability proof or local
mitigations as vendor fixes. No unresolved Critical/High findings at release
without an explicit time-bounded security-owner exception. Scanner failures
and incomplete coverage remain blockers, not clean scans.

## Operations, tests and artifacts

Provide structured, correlated, redacted telemetry using OpenTelemetry and an
approved destination. Distinguish process liveness from dependency readiness;
configuration checks alone do not prove live dependency availability.
For containers, use supported minimal images, non-root execution where
supported, health checks and graceful shutdown. Do not impose container-only
checks or Linux artifacts on Windows package workloads.

Preserve observable behavior and API/data contracts. Freeze a baseline before
modifying code. Test changed behavior, authorization, error paths, resilience,
restart/scale-out and data reconciliation as applicable. Require successful
builds, no newly introduced warnings and passing applicable regression tests.
Define measurable coverage appropriate to risk; keep supplemental tests
distinct from end-to-end acceptance. Record skipped/blocked checks and exact
reproduction commands; never mark unavailable validation as passed.

Match package format to the selected host: Windows web ZIP, OCI image or
another approved artifact. Include a dependency SBOM, integrity hashes,
inventory and build/test/security evidence. Rebuild, retest, rescan and replace
the final package after remediation, tying evidence to that exact artifact.
Local packaging is distinct from remote publication and deployment.

## Execution and change control

Planning alone grants no execution authority. Separately approve code changes,
builds/tests, local packaging, remote artifact publication, IaC application,
resource provisioning, database operations and deployment. IaC may be generated
for review without being applied when authorized. Never require a deployment
as an implicit prerequisite for completing a local planning or code-only scope.
Require explicit target, owner, security/cost approval, rollback and validation
before any production operation. Update operational documentation with changes.
