# Policies

Shared enforceable standards and hard boundaries for all Caldova Java and .NET application modernization. Generic security and quality requirements apply to every application. Named application policies apply only to the matching application. An approved application profile may override a corresponding target, framework, or workflow default for its application; it never silently weakens security or data-preservation requirements.

## Naming and Metadata Standards

Use the resource naming pattern `{env}-{app}-{service}-{resourcetype}`. Use `dev`, `stg`, or `prod` for `{env}`; the workload identifier for `{app}`; a component name such as `api` or `web` for `{service}`; and a Cloud Adoption Framework abbreviation such as `rg`, `app`, or `kv` for `{resourcetype}`.

Every resource must have these tags:

| Tag | Example |
|-----|---------|
| `environment` | `dev`, `staging`, `production` |
| `owner` | `platform-team` |
| `cost-center` | `CC-4200` |
| `workload` | `contoso-orders` |
| `migration-wave` | `wave-2` |

## Security Requirements

### Identity and Authorization

- Use workload identity or managed identity for Azure-hosted workloads.
- Use `DefaultAzureCredential` for Azure SDK authentication.
- Apply least-privilege Azure RBAC assignments.
- Validate authorization server-side for every protected operation.
- Preserve CSRF protection, replay protection, expiration, and one-time token consumption for signed handoffs.
- Do not trust a role, customer identifier, policy identifier, or redirect supplied by the browser without server-side validation.
- Do not weaken authorization or signed-handoff validation to simplify migration.
- Keep handoff signing keys and database credentials outside source control.

### Secrets Management

- Use Azure Key Vault for production secrets and certificates. Access Key Vault with managed identity and `DefaultAzureCredential`.
- Local development may use process-scoped environment variables, user secrets, or an approved developer secret store. Local secret values must never be committed.
- Plans must describe secret provisioning, rotation, local development, and failure behavior. Missing or invalid secrets must fail explicitly.
- Hardcoded credentials, keys, tokens, credential-bearing connection strings, and secrets in application settings committed to Git are prohibited.
- Service principal secrets are permitted only for CI/CD and must be rotated every 90 days.

### Network, Encryption, and API Security

- Use private endpoints for all data services and NSGs on every subnet.
- Do not assign public IPs to workloads; route through App Gateway, Front Door, or APIM.
- Enforce TLS 1.2 or higher. TLS 1.0 and 1.1 are prohibited.
- Use platform-managed keys by default for encryption at rest. Use customer-managed keys via Key Vault for confidential or regulated data.
- Require TLS 1.2 or higher for encryption in transit.
- Use parameterized database operations.
- Version or maintain compatibility for externally consumed routes and payloads.
- Use timeouts, cancellation, bounded retries, and explicit error handling for outbound calls.
- Do not retry non-idempotent operations unless an idempotency mechanism makes the retry safe.
- Validate handoff destinations against an allowlist.
- Document temporary compatibility adapters and include their removal criteria.
- Container images must use supported runtime base images, run as a non-root user where the platform and application permit, use deterministic builds and pinned major runtime versions, include health checks and graceful shutdown behavior, and keep configuration external to the image.

## Compliance Requirements

- Meet the WAF and CIS Azure Foundations Benchmark baseline.
- For data classification, treat General data as the default and apply standard encryption. For Confidential data, including PII, financial, or health data, require customer-managed keys, audit logging, and restricted access.
- Use only regions explicitly approved for the application. Template candidates `eastus`, `eastus2`, `westus2`, `westeurope`, and `northeurope` are not evidence of owner approval or service availability. No cross-region replication without an approved decision.
- Configure diagnostic settings for all data-plane operations. Use a central Log Analytics workspace, 90-day online retention, and 1-year archive.

### Observability and Health

All modernized services must use OpenTelemetry and provide:

- Distributed traces for inbound HTTP requests and outbound dependencies.
- Metrics for request rate, latency, failures, runtime health, and database dependencies.
- Structured logs with correlation identifiers.
- Azure Monitor or another approved OTLP-compatible destination.
- Redaction of credentials, handoff tokens, personal data, and uploaded claim content.
- Separate liveness and readiness signals for each deployable service. Readiness must reflect critical startup dependencies without disclosing secret or database details.
- Telemetry must distinguish Auto and Home while preserving cross-application correlation through the signed handoff.

## Data and Database Access

- Preserve transaction boundaries, idempotency, audit events, stored procedure semantics, and database contract tests.
- Do not introduce direct Auto-to-Home database queries.
- Treat database replacement as a separate, explicitly approved migration stage with reconciliation, rollback, and cutover procedures.
- For Caldova Home, explicitly convert and validate Oracle SQL, PL/SQL packages, sequences, error semantics, and transaction behavior against PostgreSQL.
- For Caldova Auto, retain compatible T-SQL and stored procedure behavior where Azure SQL Database supports it; document every required compatibility change.
- An ORM is optional rather than mandatory. Use it when it improves the design without obscuring required stored procedure, transaction, or concurrency semantics.
- Do not silently swallow database errors or return success-shaped fallbacks.

## Java Standards

Modernized Java services must:

- Use a supported Java LTS release and supported Spring Boot major version.
- Use `azure-identity` and `DefaultAzureCredentialBuilder` for Azure SDK authentication.
- Use Spring Boot Actuator health groups for liveness and readiness.
- Use the OpenTelemetry Java agent or approved OpenTelemetry SDK instrumentation.
- Use JDBC, `JdbcTemplate`, or JPA with parameterized operations. JPA is not required when existing Oracle package contracts remain authoritative.
- Use maintained Oracle or replacement-database drivers with versions managed through the build.
- Preserve CSRF protection and server-side authorization.

## .NET Standards

Modernized .NET services must, except where an explicit approved application profile defines a staged Framework compatibility path:

- Use a supported .NET LTS release and ASP.NET Core.
- Use `Azure.Identity` and `DefaultAzureCredential` for Azure SDK authentication.
- Use ASP.NET Core health checks for liveness and readiness.
- Use OpenTelemetry hosting, ASP.NET Core, HTTP client, and database instrumentation as applicable.
- Use EF Core, Dapper, or parameterized ADO.NET based on the required transaction and stored procedure behavior. EF Core is not mandatory.
- Use dependency injection, options validation, async I/O, and centralized exception handling.
- Preserve server-side authorization and anti-forgery controls.

## Guardrails (Hard Boundaries)

### Prohibited Technologies

| Technology | Reason |
|------------|--------|
| FTP / FTPS | Insecure; use managed storage. |
| Basic authentication | Credential exposure. |
| Self-signed certificates in production | Trust chain violation. |
| Legacy Azure SDKs (Track 1) | Deprecated. |
| .NET Framework earlier than 4.8 | End of life; the Asset Manager compatibility exception is governed by RUNTIME-01 during planning. |
| Java earlier than 11 | End of life. |
| log4j 1.x | End of life and multiple known vulnerabilities. |

### Prohibited Patterns

| Pattern | Reason |
|---------|--------|
| Hardcoded secrets or credentials | Security violation. |
| Embedded connection keys | Use Managed Identity. |
| `SELECT *` | Performance and coupling risk. |

### Required Planning and Preservation

- Every plan must inventory the current framework, runtime, database, deployment, and integration contracts.
- Separate framework, hosting, identity, observability, and data migration stages.
- Explain target choices and rejected alternatives.
- Identify application-specific risks and cross-repository dependencies.
- Preserve a runnable estate at each migration stage.
- Include measurable acceptance criteria and rollback steps.
- Generate a rule-by-rule compliance report before execution.
- Every plan must identify behavioral invariants, migration risks, rollback steps, and validation evidence.
- Every plan must clearly separate code, tests, local artifacts, infrastructure generation, resource provisioning, database cutover, and deployment with explicit approvals. Planning alone does not authorize execution or deployment.
- IaC files may be generated for review without being applied when requested.

### Required Service Elements

- Modernized services must expose separate liveness and readiness signals.
- Every generated service must include `/health` (liveness) and `/ready` (readiness) endpoints.
- Every generated service must include OpenTelemetry or Azure Monitor structured logging.
- Every generated service must support graceful shutdown (SIGTERM / cancellation token).
- Every generated service must use retry with exponential backoff and jitter for external calls.
- Container images must meet the image requirements in Security Requirements.
- Plans must update startup, validation, reset, shutdown, and troubleshooting documentation in the same change as runtime behavior.

### Approved Region Constraints

Region selection requires application-owner approval and current service availability. Template candidates are `eastus`, `eastus2`, `westus2`, `westeurope`, and `northeurope`, not blanket deployment approvals. No cross-region replication without an approved decision. For Caldova Asset Manager, no region is approved by its profile; selecting a region still requires current availability checks and owner approval.

## Validation and Quality Gates

### Required Scanners

- Scan container images with Trivy or an equivalent.
- Scan dependencies with Dependabot or an equivalent.

### Pipeline Gates

Require build, unit tests, code analysis, dependency scan, and applicable container scans. Define staging/smoke/production gates for future deployment, but never execute a deployment merely to satisfy a planning or local-code task. Container scans apply only to container artifacts, not Asset Manager's Windows ZIP. Require a minimum of 80% code coverage for changed testable code; report the measurement and any unvalidated integration journeys explicitly.

### Confidence Thresholds

Do not deploy to production with High or Critical findings in the dependency scan.

Before a modernization task is complete:

- Existing unit, integration, database contract, and journey tests must pass.
- Add tests for changed behavior and newly introduced failure paths.
- Build with zero errors and no newly introduced warnings.
- Scan dependencies and container images for known vulnerabilities.
- Verify health endpoints and all changed application endpoints at runtime.
- Validate rollback or backward compatibility for staged migrations.
- Produce traceability from each rule to plan tasks and verification evidence.
- Do not mark a task complete when required validation is skipped. Record an explicit blocker and the command needed to finish validation.

## Coding Style Guidelines

- Require `.editorconfig`; generate it from framework conventions if missing.
- Use descriptive names and avoid abbreviations unless domain-standard.
- Prefer async/non-blocking patterns and use a 120-character soft line limit.
- Use four-space indentation and LF line endings.
- In .NET, do not use sync-over-async (`Task.Result`, `.GetAwaiter().GetResult()`), `new HttpClient()`, or `Thread.Sleep` in async paths. Use `IHttpClientFactory` and `Task.Delay` as appropriate. Do not use `catch(Exception)` without rethrowing.
- In Java, do not use blocking I/O in reactive pipelines; use `CompletableFuture` or reactive alternatives. Do not use `catch(Exception)` without rethrowing.

## Asset Manager Profile Exception

The following requirements apply only to Caldova Asset Manager. Policy marker: `ASSET-MI-HS-PLAN-20261109`. They are explicit root policies, not requirements for Auto, Home, or other applications. Generic security and quality policies above still apply.

The original clauses below describe the plan-only rehearsal. A subsequent
explicit user approval can unlock local code/build/test/packaging execution
on a separate branch without unlocking deployment, resource provisioning,
live database migrations/cutover, or external artifact publication. Do not
interpret a code-execution approval as approval for any of those operations.
The preserved application snapshot records the original planning policy.

### Strategy and Hosting Guardrails

- **APP-01:** Replatform the legacy Windows ASP.NET MVC application incrementally to **Azure App Service Managed Instance**, assessment identifier `AppServiceManagedInstance.Windows`. This is not Azure SQL Managed Instance. Do not substitute ordinary App Service Linux, containers, AKS, or Container Apps. Preserve `Asset-Manager-main\Asset-Manager-main.sln`, `AssetManager.Web`, assembly/root namespace `AssetManager`, and catalog `AssetManager`.
- **APP-02:** Product approval is granted for Managed Instance Windows hosting. Microsoft documents only Premium v4/Premium memory v4 (Pv4/Pmv4) pricing families. Exact capacity/SKU, region, quota, subscription, and network topology remain decisions requiring current availability and owner approval; no SKU or region is approved by this document. Use Windows package deployment rather than a Linux/container artifact.

### Runtime

- **RUNTIME-01:** Source deliberately remains .NET Framework 4.5.1 during planning. Plan its end-of-support remediation and supported dependency/binding updates. Prefer a separately validated .NET Framework 4.8 compatibility stage on the documented preinstalled Managed Instance runtime. Treat the assessment's .NET 10 / ASP.NET Core rewrite as an optional later architecture decision, not a mandatory host migration or automatic target. Microsoft lists Framework 3.5, 4.8, and .NET 8 preinstalled, with custom runtimes via install scripts. Check OS/.NET lifecycle and compatibility at approval; .NET 8 is not a long-term default merely because it is preinstalled. Document any genuine runtime conflict; never change the approved hosting target to conceal it.

### Data and Cache Requirements

- **DB-01:** Approved database product/tier is **Azure SQL Database Hyperscale**, not SQL Managed Instance. Use only AssetManager's native SQL assessment at `demo\assessment\externals\evaluate-offline-sql-migration-readiness\index.html`. It reports Completed/Ready, no Azure SQL Database blockers, and all three target sizing results. Other target recommendations are comparison evidence, not approvals. Preserve the 13-table/18-product demo baseline and all Identity, cart, order, catalog, store, and raincheck data. Old physical MDF filenames may retain PartsUnlimitedWebsite; they do not change catalog identity.
- **DB-02:** Sizing is configuration/readiness-based, not measured workload evidence, even where generated recommendation wording says "performance data". The native report's West US USD 32-vCore Hyperscale/10-GB example (about $4,708.05/month) is provisional, not approved production capacity or a quote. Compare single database and pool recommendations. Measure representative CPU, memory, IO, concurrency, latency, and growth before capacity/cost approval. Reconcile region differences between SQL sizing and hosting availability. Require schema compatibility, EF6/Identity and initializer review, encrypted connections/certificate validation, managed identity-compatible SQL client, least-privilege contained users, private DNS/network design, backup/restore, data reconciliation, and rollback/cutover plans. Do not execute migrations.
- **CACHE-01:** Plan Azure Cache for Redis explicitly, because the user requested it. Externalize process-local product/list/latest caches with existing expiration semantics and multi-instance invalidation. Handle `Session["CartID"]` separately from cached catalog data; preserve SQL-backed cart contents and authentication/cookie semantics across restarts and multiple instances. Plan TLS, identity/client compatibility, key namespace, serialization, timeouts, bounded retry, outage behavior, and cache/session tests.
- **CACHE-02:** Azure Cache for Redis Basic/Standard/Premium retires September 30, 2028 (disabled October 1); Enterprise/Enterprise Flash retires March 31, 2027. New-customer/new-instance eligibility is a blocking deployment-time check. Do not declare a tier production-approved or provision an ineligible cache. Keep the requested service in the plan as a conditional, time-bounded option; require owner lifecycle/eligibility approval and an exit plan. Azure Managed Redis is a separately proposed successor requiring explicit owner approval, not a silent replacement. Planning can proceed with this decision open.

### Workflow Stages and Approval Gates

- **FLOW-01:** Enable future Code, Build, Test, and Publish Artifact stages in the generated charter's supported workflow/phase representation. Publish Artifact means a Release Windows web deployment ZIP, SHA-256 manifest, dependency SBOM, and test/security results written to a LOCAL `artifacts\asset-manager` folder. No remote artifact repository is approved for this demo. It is not Deploy. If built-in Publish means deploy, leave it disabled and model local packaging as an explicit task; explain that schema distinction instead of enabling Azure deployment. The rehearsal is PLAN CREATION ONLY, not execution of any stage.
- **FLOW-02:** Deployment, infrastructure provisioning, database migrations, remote publication, and execution of the generated plan are DISABLED/GATED by separate human approval. Do not run `modernize upgrade` or `modernize plan execute`. Do not create a PR/issue, push a branch, or execute historical ARM scripts.

### Cloud Readiness and Security Requirements

- **CLOUD-01:** Trace concrete assessment rule IDs/incidents to tasks. Address local/nonpersistent state, Windows runtime, SQL externalization, HTTP/TLS, scale-out sessions/cache, connection resilience, and configuration differences. Use source paths relative to `Asset-Manager-main`, not the original external assessment source checkout. Add managed identity/Key Vault, secret rotation, explicit configuration validation, and failure reporting. Use `DefaultAzureCredential` where compatible with the approved SDK/runtime. Plan OpenTelemetry/Azure Monitor with redaction, correlation, liveness and dependency-aware readiness, plus restart/scale/outage tests.
- **SEC-01:** Remediate dependency vulnerabilities using the copied assessment's actual advisory/CVE evidence, installed manifests, and bundled static assets. Dependency-health flags jQuery 3.2.1, jQuery.UI.Combined 1.12.1, and jQuery.Validation 1.16.0; recommendations are candidates, not proof of safety. Record exact CVE/GHSA URL, affected/fixed ranges, severity, and compatibility for every confirmed issue; where the report has no advisory ID, require a fresh trusted advisory lookup rather than inventing CVEs. Include transitive, NuGet, and browser assets, binding redirects, and runtime lifecycle remediation. Require no unresolved Critical/High vulnerabilities, or explicit time-bounded security-owner exceptions; preserve scan evidence. Never claim fixes now.
- **SEC-02:** No credentials, real tokens, or private configuration in source, prompts, diagnostics, or artifacts. Preserve authorization, CSRF, Identity, order ownership, and parameterized access. Review historical provisioning secret handling, debug/customErrors, and certificate-trust settings; plan production-safe replacements without running those scripts.

### Behavioral Invariants

- **BEHAVIOR-01:** Preserve catalog browsing/search, customer authentication, cart quantity/session lifecycle, checkout FREE promo semantics, order totals and ownership, Admin role catalog maintenance/invalidation, rainchecks, and SignalR announcements. Do not silently add payments, inventory decrement, or insurance claims workflows. Any behavioral/security correction must be explicitly called out with regression tests and approval where required.

### Planning and Acceptance Gates

- **PLAN-01:** Consume `demo\assessment\report.json`, adjacent report.md/facts, the dotnet-version-upgrade assessment/dependency health, and native SQL HTML; never use a 13-app aggregate as the application assessment. Explicit mapping: assessment `AssetManager.Web\...` => current `Asset-Manager-main\AssetManager.Web\...`. The SQL project is alongside the web project; assess it separately where the solution omits it.
- **PLAN-02:** Produce tasks with IDs, explicit prerequisite IDs, changed surfaces, rule/evidence citations, commands, measurable acceptance gates, and rollback. Separate runtime/security/code, state/cache, identity/config/network, database migration, observability, validation, and packaging stages. All tasks remain pending. Deployment tasks must be blocked by approvals, never ready. Include a rule-by-rule compliance table carrying ASSET-MI-HS-PLAN-20261109, an open-decisions register, and rejected alternatives with reasons.
- **TEST-01:** Inventory existing tests; if absent, add a future test-harness task, not a false passing-test claim. Plan unit, integration, SQL contracts, multi-instance cache/session, authorization/CSRF, browser, dependency, and rollback tests. Require zero build errors, no new warnings, preserved data counts/referential integrity, and equivalent behavior. Document exact commands/prerequisites and environment placeholders. Missing evidence blocks acceptance. This planning demo does not restore/build/publish the application.
