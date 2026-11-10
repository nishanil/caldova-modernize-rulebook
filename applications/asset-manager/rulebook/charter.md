# Asset Manager Modernization Charter

## Metadata

| Field | Value |
|-------|-------|
| Rulebook Name | Caldova Asset Manager Managed Instance Planning Demo |
| Policy Marker | ASSET-MI-HS-PLAN-20261109 |

## Scope

### Covered Applications and Languages

This local rulebook applies only to Asset Manager and supersedes the upstream Caldova Container Apps default and mandatory ASP.NET Core rewrite for this application. It does not change the original enterprise rulebook repository.

### Application Types

**Included:** `Asset-Manager-main\Asset-Manager-main.sln`, `AssetManager.Web`, assembly/root namespace `AssetManager`, and catalog `AssetManager`.

**Excluded:** Auto/Home personas, claims, cross-application handoff, and database targets for other applications.

### Constraints

- The rehearsal is plan creation only; do not execute any workflow stage.
- The preserved source is `demo\rulebooks\upstream\source\caldova-agent-rulebook.md`; its generated files are historical reference, not additional active policies.

## Modernization Strategy (6R Guidelines)

| Application Type | Default Strategy | Override Conditions |
|------------------|------------------|---------------------|
| Asset Manager legacy Windows ASP.NET MVC application | Replatform to Azure App Service Managed Instance (`AppServiceManagedInstance.Windows`) | Do not substitute ordinary App Service Linux, containers, AKS, or Container Apps. Keep .NET 10 / ASP.NET Core rewrite as an optional later architecture decision, not an automatic target. |

## Workflow

| Stage | Enabled | Scope and constraints |
|-------|---------|-----------------------|
| Code | Yes | Future plan tasks may modify Asset Manager code; the planning rehearsal itself does not. |
| Build | Yes | Future plan tasks may build Asset Manager; the planning rehearsal does not restore or build the application. |
| Test | Yes | Future plan tasks may run planned tests; missing evidence blocks acceptance. |
| Publish Artifact | Yes | A local packaging phase, not Deploy: Release Windows web deployment ZIP, SHA-256 manifest, dependency SBOM, and test/security results in `artifacts\asset-manager`. Do not publish remotely. |
| Deploy | No | Deployment is disabled and requires separate human approval. |

Infrastructure provisioning, database migrations, remote publication, and execution of the generated plan are separately disabled/gated by human approval.

## Principles

- Preserve the Asset Manager solution, project, assembly/root namespace, and catalog identities.
- Preserve catalog browsing/search, customer authentication, cart quantity/session lifecycle, checkout FREE promo semantics, order totals and ownership, Admin role catalog maintenance/invalidation, rainchecks, and SignalR announcements.
- Keep database migration as a separate task stage from runtime/security/code, state/cache, identity/config/network, observability, validation, and packaging.
- Prefer reversible, evidence-based planning; product approval is not exact capacity/region, production readiness, price, cache lifecycle, or migration approval.
