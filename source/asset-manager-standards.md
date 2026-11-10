# Asset Manager modernization standards

## Metadata, scope and precedence

Rulebook name: Caldova Asset Manager Managed Instance Planning Demo.
Policy marker: ASSET-MI-HS-PLAN-20261109.
Application: Asset Manager only. This local policy supersedes the upstream
Caldova Container Apps default and mandatory ASP.NET Core rewrite for this
application, without changing the original enterprise rulebook repository.
The preserved source is `demo\rulebooks\upstream\source\caldova-agent-rulebook.md`;
its generated files are historical reference, not additional active policies.
Do not import Auto/Home personas, claims, cross-app handoff or database targets.

## Strategy and approved targets

APP-01: Replatform the legacy Windows ASP.NET MVC application incrementally to
**Azure App Service Managed Instance**, assessment identifier
`AppServiceManagedInstance.Windows`. This is NOT Azure SQL Managed Instance.
Do not substitute ordinary App Service Linux, containers, AKS or Container Apps.
Preserve `Asset-Manager-main\Asset-Manager-main.sln`, `AssetManager.Web`,
assembly/root namespace `AssetManager` and catalog `AssetManager`.

APP-02: Product approval is granted for Managed Instance Windows hosting.
Microsoft documents only Premium v4/Premium memory v4 (Pv4/Pmv4) pricing
families. Exact capacity/SKU, region, quota, subscription and network topology
remain decisions requiring current availability and owner approval; no SKU or
region is approved by this document. Do not invent a Managed Instance SKU.
Use Windows package deployment rather than a Linux/container artifact.

RUNTIME-01: Source deliberately remains .NET Framework 4.5.1 during planning.
Plan its end-of-support remediation and supported dependency/binding updates.
Prefer a separately validated .NET Framework 4.8 compatibility stage on the
documented preinstalled Managed Instance runtime. Treat the assessment's
.NET 10 / ASP.NET Core rewrite as an optional later architecture decision,
NOT a mandatory host migration or automatic target. Microsoft lists Framework
3.5, 4.8 and .NET 8 preinstalled, with custom runtimes via install scripts.
Check OS/.NET lifecycle and compatibility at approval; .NET 8 is not a
long-term default merely because it is preinstalled. Document any genuine
runtime conflict; never change the approved hosting target to conceal it.

DB-01: Approved database product/tier is **Azure SQL Database Hyperscale**,
not SQL Managed Instance. Use only AssetManager's native SQL assessment at
`demo\assessment\externals\evaluate-offline-sql-migration-readiness\index.html`.
It reports Completed/Ready, no Azure SQL Database blockers, and all three
target sizing results. Other target recommendations are comparison evidence,
not approvals. Preserve the 13-table/18-product demo baseline and all Identity,
cart, order, catalog, store and raincheck data. Old physical MDF filenames may
retain PartsUnlimitedWebsite; they do not change catalog identity.

DB-02: Sizing is configuration/readiness-based, NOT measured workload evidence,
even where generated recommendation wording says "performance data".
The native report's West US USD 32-vCore Hyperscale/10-GB example (about
$4,708.05/month) is provisional, not approved production capacity or a quote.
Compare single database and pool recommendations. Measure representative CPU,
memory, IO, concurrency, latency and growth before capacity/cost approval.
Reconcile region differences between SQL sizing and hosting availability.
Require schema compatibility, EF6/Identity and initializer review, encrypted
connections/certificate validation, managed identity-compatible SQL client,
least-privilege contained users, private DNS/network design, backup/restore,
data reconciliation and rollback/cutover plans. Do not execute migrations.

CACHE-01: Plan Azure Cache for Redis explicitly, because the user requested it.
Externalize process-local product/list/latest caches with existing expiration
semantics and multi-instance invalidation. Handle `Session["CartID"]`
separately from cached catalog data; preserve SQL-backed cart contents and
authentication/cookie semantics across restarts and multiple instances.
Plan TLS, identity/client compatibility, key namespace, serialization,
timeouts, bounded retry, outage behavior and cache/session tests.

CACHE-02: Azure Cache for Redis Basic/Standard/Premium retires September 30,
2028 (disabled October 1); Enterprise/Enterprise Flash retires March 31, 2027.
New-customer/new-instance eligibility is a blocking deployment-time check.
Do not declare a tier production-approved or provision an ineligible cache.
Keep the requested service in the plan as a conditional, time-bounded option;
require owner lifecycle/eligibility approval and an exit plan. Azure Managed
Redis is a separately proposed successor requiring explicit owner approval,
not a silent replacement. Planning can proceed with this decision open.

## Workflow stages

FLOW-01: Enable future Code, Build, Test, and Publish Artifact stages in the
generated charter's supported workflow/phase representation. Publish Artifact
means a Release Windows web deployment ZIP, SHA-256 manifest, dependency SBOM,
and test/security results written to a LOCAL `artifacts\asset-manager` folder.
No remote artifact repository is approved for this demo. It is not Deploy.
If built-in Publish means deploy, leave it disabled and model local packaging
as an explicit task; explain that schema distinction instead of enabling Azure
deployment. The rehearsal is PLAN CREATION ONLY, not execution of any stage.

FLOW-02: Deployment, infrastructure provisioning, database migrations, remote
publication and execution of the generated plan are DISABLED/GATED by separate
human approval. Do not run `modernize upgrade` or `modernize plan execute`.
Do not create a PR/issue, push a branch, or execute historical ARM scripts.

## Cloud readiness, security and behavioral invariants

CLOUD-01: Trace concrete assessment rule IDs/incidents to tasks. Address
local/nonpersistent state, Windows runtime, SQL externalization, HTTP/TLS,
scale-out sessions/cache, connection resilience and configuration differences.
Use source paths relative to `Asset-Manager-main`, not the original external
assessment source checkout. Add managed identity/Key Vault, secret rotation,
explicit configuration validation and failure reporting. Use
DefaultAzureCredential where compatible with the approved SDK/runtime.
Plan OpenTelemetry/Azure Monitor with redaction, correlation, liveness and
dependency-aware readiness, plus restart/scale/outage tests.

SEC-01: Remediate dependency vulnerabilities using the copied assessment's
actual advisory/CVE evidence, installed manifests AND bundled static assets.
Dependency-health flags jQuery 3.2.1, jQuery.UI.Combined 1.12.1 and
jQuery.Validation 1.16.0; recommendations are candidates, not proof of safety.
Record exact CVE/GHSA URL, affected/fixed ranges, severity and compatibility
for every confirmed issue; where the report has no advisory ID, require a
fresh trusted advisory lookup rather than inventing CVEs. Include transitive,
NuGet and browser assets, binding redirects and runtime lifecycle remediation.
Require no unresolved Critical/High vulnerabilities, or explicit time-bounded
security-owner exceptions; preserve scan evidence. Never claim fixes now.

SEC-02: No credentials, real tokens or private configuration in source,
prompts, diagnostics or artifacts. Preserve authorization, CSRF, Identity,
order ownership and parameterized access. Review historical provisioning
secret handling, debug/customErrors and certificate-trust settings; plan
production-safe replacements without running those scripts.

BEHAVIOR-01: Preserve catalog browsing/search, customer authentication, cart
quantity/session lifecycle, checkout FREE promo semantics, order totals and
ownership, Admin role catalog maintenance/invalidation, rainchecks and
SignalR announcements. Do not silently add payments, inventory decrement or
insurance claims workflows. Any behavioral/security correction must be
explicitly called out with regression tests and approval where required.

## Planning and acceptance gates

PLAN-01: Consume `demo\assessment\report.json`, adjacent report.md/facts, the
dotnet-version-upgrade assessment/dependency health and native SQL HTML;
never use a 13-app aggregate as the application assessment. Explicit mapping:
assessment `AssetManager.Web\...` => current
`Asset-Manager-main\AssetManager.Web\...`. The SQL project is alongside the web
project; assess it separately where the solution omits it.

PLAN-02: Produce tasks with IDs, explicit prerequisite IDs, changed surfaces,
rule/evidence citations, commands, measurable acceptance gates and rollback.
Separate runtime/security/code, state/cache, identity/config/network,
database migration, observability, validation and packaging stages. All tasks
remain pending. Deployment tasks must be blocked by approvals, never ready.
Include a rule-by-rule compliance table carrying ASSET-MI-HS-PLAN-20261109,
an open-decisions register, and rejected alternatives with reasons.

TEST-01: Inventory existing tests; if absent, add a future test-harness task,
not a false passing-test claim. Plan unit, integration, SQL contracts,
multi-instance cache/session, authorization/CSRF, browser, dependency and
rollback tests. Require zero build errors, no new warnings, preserved data
counts/referential integrity and equivalent behavior. Document exact
commands/prerequisites and environment placeholders. Missing evidence blocks
acceptance. This planning demo does not restore/build/publish the application.

## Microsoft references (checked 2026-11-09)

- https://learn.microsoft.com/en-us/azure/app-service/overview-managed-instance
- https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq
- https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tier-hyperscale
- https://learn.microsoft.com/en-us/lifecycle/products/microsoft-net-framework

Product approval is not exact capacity/region, production readiness, price,
cache lifecycle or migration approval.
