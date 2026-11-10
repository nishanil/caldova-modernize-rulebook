# Caldova Application Modernization Standards

## Purpose and scope

These are the TOP-LEVEL shared policies for ALL Caldova Java and .NET
application modernization plans and execution, not an Asset Manager-only
rulebook. They define enterprise guardrails while allowing each plan to
select an incremental migration sequence appropriate to the application.

## Application scoping and precedence

The generic requirements apply estate-wide; named application requirements
apply ONLY to the matching application. Do not copy Auto/Home personas,
claims, handoff flows or database targets into unrelated Caldova applications.
Preserve each assessed application's real business contracts instead.

An explicit approved application profile overrides the corresponding generic
target/framework/workflow default, but never silently weakens security or
data-preservation requirements. For applications without a profile, use the
shared defaults and require an approved decision before selecting another
target. Do not infer estate-wide approval from one application's exception.

The Asset Manager profile is `source/asset-manager-standards.md`; its reviewed
generated inspection snapshot is `applications/asset-manager/rulebook/`.
Root `rulebook/charter.md`, `targets.md` and `policies.md` MUST contain both
the generic rules and the complete named Asset Manager exceptions, including
its policy IDs and marker ASSET-MI-HS-PLAN-20261109. Do not rely on an
undocumented automatic profile selector. Include the following binding
application target table:

| Application | Approved application host | Approved database target | Runtime approach |
|---|---|---|---|
| Caldova Asset Manager | Azure App Service Managed Instance Windows (`AppServiceManagedInstance.Windows`) | Azure SQL Database Hyperscale | Separately validated .NET Framework 4.8 compatibility stage; no forced .NET 10/ASP.NET Core rewrite |
| Caldova Auto | Azure Container Apps by default, alternative by approved decision | Azure SQL Database | Supported .NET LTS / ASP.NET Core by default |
| Caldova Home | Azure Container Apps by default, alternative by approved decision | Azure Database for PostgreSQL Flexible Server | Supported Java LTS / Spring Boot |
| Other Caldova Java/.NET apps | Azure Container Apps by default, alternative by approved decision | Determined by that application's assessment and approved data decision | Supported LTS by default; staged legacy compatibility requires an approved profile |

Azure App Service Managed Instance is an approved compute PRODUCT for
documented legacy Windows replatforming, not SQL Managed Instance and not
a Linux/container option. Microsoft documents Pv4/Pmv4 eligibility only;
exact SKU/capacity, region, quota, network, subscription and cost are
approval gates, not blanket estate-wide resource approvals.

For Asset Manager specifically, Code/Build/Test/local Windows ZIP artifact
packaging are future enabled stages; deployment/provisioning, SQL migration/
cutover and remote artifact publication are gated. Its Azure Cache for Redis
request is conditional on creation eligibility, retirement acceptance and
an exit strategy; do not silently substitute Azure Managed Redis.
Other applications must evaluate cache requirements and lifecycle separately.

No plan generation authorizes execution or deployment. Every application plan
must clearly separate code, tests, local artifacts, infrastructure generation,
resource provisioning, database cutover and deployment with explicit approvals.
IaC files may be generated for review without being applied when requested.
Template region lists are candidates, not actual owner approvals or evidence
of service availability. Deployment pipeline gates describe separately
authorized future operations; they never authorize a deployment during a
local-code rehearsal. Container scans apply only to container artifacts.
The original Asset profile describes a plan-only rehearsal; subsequent
explicit user approval can unlock local code/build/test/packaging on a
separate branch without unlocking provisioning, deployment, live database
migration/cutover or external artifact publication.

The default hosting target is Azure Container Apps. A plan may select another
Azure service only when it documents the operational or technical reason.
Target language and framework versions must be supported LTS releases at the
time the plan is approved.

## Mandatory behavioral preservation

Modernization must preserve externally observable behavior unless the approved
plan explicitly changes a requirement.

For the Caldova Insurance application estate, preserve:

- Customer and Adjuster personas and role enforcement.
- Separate Auto and Home customer, policy, claim, photo, and queue ownership.
- No direct cross-application database access.
- The signed, short-lived, one-time Auto-to-Home handoff.
- Claim submission idempotency and deterministic duplicate handling.
- The Submitted, In Review, and Approved workflow with required Adjuster notes.
- Claim audit history, protected photo access, CSRF protection, and reset
  behavior.
- Existing database contract tests until an approved data migration replaces
  the corresponding persistence contract.

Plans must identify behavioral invariants, migration risks, rollback steps, and
validation evidence. Do not combine framework, database, identity, and hosting
migrations into a single big-bang task.

## Security and identity

### Required

- Use workload identity or managed identity for Azure-hosted workloads.
- Use `DefaultAzureCredential` for Azure SDK authentication.
- Apply least-privilege Azure RBAC assignments.
- Validate authorization server-side for every protected operation.
- Keep handoff signing keys and database credentials outside source control.
- Preserve CSRF, replay protection, expiration, and one-time token consumption.

### Prohibited

- Hardcoded credentials, keys, tokens, or credential-bearing connection
  strings.
- Secrets in application settings committed to Git.
- Trusting a role, customer identifier, policy identifier, or redirect supplied
  by the browser without server-side validation.
- Weakening authorization or signed-handoff validation to simplify migration.

## Secret management

Use Azure Key Vault for production secrets and certificates. Access Key Vault
with managed identity and `DefaultAzureCredential`.

Local development may use process-scoped environment variables, user secrets,
or an approved developer secret store. Local secret values must never be
committed.

Plans must describe secret provisioning, rotation, local development, and
failure behavior. Missing or invalid secrets must fail explicitly.

## Observability

All modernized services must use OpenTelemetry and provide:

- Distributed traces for inbound HTTP requests and outbound dependencies.
- Metrics for request rate, latency, failures, runtime health, and database
  dependencies.
- Structured logs with correlation identifiers.
- Azure Monitor or another approved OTLP-compatible destination.
- Redaction of credentials, handoff tokens, personal data, and uploaded claim
  content.

Telemetry must distinguish Auto and Home while preserving cross-application
correlation through the signed handoff.

## Health and operations

Each deployable service must expose separate liveness and readiness signals.
Readiness must reflect critical startup dependencies without disclosing secret
or database details.

Container images must:

- Use supported runtime base images.
- Run as a non-root user where the platform and application permit.
- Use deterministic builds and pinned major runtime versions.
- Include health checks and graceful shutdown behavior.
- Keep configuration external to the image.

Every plan must update startup, validation, reset, shutdown, and
troubleshooting documentation in the same change as runtime behavior.

## Data and database access

- Use parameterized database operations.
- Migrate Caldova Auto from SQL Server to Azure SQL Database.
- Migrate Caldova Home from Oracle to Azure Database for PostgreSQL Flexible
  Server.
- Do not propose PostgreSQL for Caldova Auto or Azure SQL Database for Caldova
  Home unless an approved architecture decision explicitly changes these
  targets.
- Preserve transaction boundaries, idempotency, audit events, stored procedure
  semantics, and database contract tests.
- Do not introduce direct Auto-to-Home database queries.
- Treat database replacement as a separate, explicitly approved migration
  stage with reconciliation, rollback, and cutover procedures.
- For Home, explicitly convert and validate Oracle SQL, PL/SQL packages,
  sequences, error semantics, and transaction behavior against PostgreSQL.
- For Auto, retain compatible T-SQL and stored procedure behavior where Azure
  SQL Database supports it; document every required compatibility change.
- Do not silently swallow database errors or return success-shaped fallbacks.

An ORM is optional rather than mandatory. Use it when it improves the design
without obscuring required stored procedure, transaction, or concurrency
semantics.

## Java standards

Modernized Java services must:

- Use a supported Java LTS release and supported Spring Boot major version.
- Use `azure-identity` and `DefaultAzureCredentialBuilder` for Azure SDK
  authentication.
- Use Spring Boot Actuator health groups for liveness and readiness.
- Use the OpenTelemetry Java agent or approved OpenTelemetry SDK
  instrumentation.
- Use JDBC, `JdbcTemplate`, or JPA with parameterized operations. JPA is not
  required when existing Oracle package contracts remain authoritative.
- Use maintained Oracle or replacement-database drivers with versions managed
  through the build.
- Preserve CSRF protection and server-side authorization.

## .NET standards

Modernized .NET services must, except where an explicit approved application
profile defines a staged Framework compatibility path:

- Use a supported .NET LTS release and ASP.NET Core.
- Use `Azure.Identity` and `DefaultAzureCredential` for Azure SDK
  authentication.
- Use ASP.NET Core health checks for liveness and readiness.
- Use OpenTelemetry hosting, ASP.NET Core, HTTP client, and database
  instrumentation as applicable.
- Use EF Core, Dapper, or parameterized ADO.NET based on the required
  transaction and stored procedure behavior. EF Core is not mandatory.
- Use dependency injection, options validation, async I/O, and centralized
  exception handling.
- Preserve server-side authorization and anti-forgery controls.

## API and integration contracts

- Version or maintain compatibility for externally consumed routes and payloads.
- Use timeouts, cancellation, bounded retries, and explicit error handling for
  outbound calls.
- Do not retry non-idempotent operations unless an idempotency mechanism makes
  the retry safe.
- Validate handoff destinations against an allowlist.
- Document temporary compatibility adapters and include their removal criteria.

## Testing and quality gates

Before a modernization task is complete:

- Existing unit, integration, database contract, and journey tests must pass.
- Add tests for changed behavior and newly introduced failure paths.
- Build with zero errors and no newly introduced warnings.
- Scan dependencies and container images for known vulnerabilities.
- Verify health endpoints and all changed application endpoints at runtime.
- Validate rollback or backward compatibility for staged migrations.
- Produce traceability from each rule to plan tasks and verification evidence.

Do not mark a task complete when required validation is skipped. Record an
explicit blocker and the command needed to finish validation.

## Planning requirements

Each modernization plan must:

- Inventory the current framework, runtime, database, deployment, and
  integration contracts.
- Separate framework, hosting, identity, observability, and data migration
  stages.
- Explain target choices and rejected alternatives.
- Identify application-specific risks and cross-repository dependencies.
- Preserve a runnable estate at each migration stage.
- Include measurable acceptance criteria and rollback steps.
- Generate a rule-by-rule compliance report before execution.
