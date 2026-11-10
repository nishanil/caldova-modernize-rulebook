# Caldova modernization rulebook

The **top-level shared policy repository for all Caldova modernizations**.
It contains estate-wide standards plus explicitly scoped application profiles,
not an Asset Manager-specific enterprise charter. No application code,
credentials or live deployment settings belong here.

| File | Purpose |
|---|---|
| [source/caldova-modernization-standards.md](source/caldova-modernization-standards.md) | Human-authored estate-wide standards, application scoping and precedence |
| [rulebook/charter.md](rulebook/charter.md) | Shared enterprise charter and scoped strategies |
| [rulebook/targets.md](rulebook/targets.md) | Approved products and named application target mappings |
| [rulebook/policies.md](rulebook/policies.md) | Shared security/quality gates and explicit application exceptions |
| [source/asset-manager-standards.md](source/asset-manager-standards.md) | Human-authored Asset Manager profile |
| [applications/asset-manager/rulebook](applications/asset-manager/rulebook) | Original reviewed Asset Manager-only snapshot used by the demo plan |

For **Asset Manager**, the approved application host is **Azure App Service Managed Instance for
Windows** (`AppServiceManagedInstance.Windows`), not SQL Managed Instance.
The approved database product/tier is **Azure SQL Database Hyperscale**.
Exact hosting SKU/capacity/region and database production sizing remain
unapproved. Azure Cache for Redis is conditional on creation eligibility,
retirement acceptance and an approved exit strategy; Azure Managed Redis is
not silently substituted.

For **Asset Manager**, future Code/Build/Test/local Windows ZIP artifact stages are enabled as
declarative policy. Deployment/provisioning, SQL cutover and remote artifact
publication remain gated. Planning does not execute these stages.

For other Caldova applications, the shared standards default to Azure
Container Apps and supported Java/.NET LTS unless an approved application
profile/architecture decision says otherwise. Caldova Auto targets Azure SQL
Database; Caldova Home targets PostgreSQL Flexible Server. Their business and
data boundaries apply only to those apps. Asset Manager's Framework 4.8
compatibility exception and conditional Redis request are not estate-wide
defaults. Unprofiled applications need assessment-based data decisions.

## Point Modernize at this repository

In the application repository, use the `modernize` branch and a fresh
PowerShell terminal:

```powershell
$env:MODERNIZE_FF_RULEBOOK = 'true'
$env:MODERNIZE_PORTFOLIO_URL = 'https://github.com/nishanil/caldova-modernize-rulebook'
```

These are the supported portfolio-rulebook environment variables recorded by
the upstream local rulebook README. Generated rulebooks are at repository-root
`rulebook/`, preserving the portfolio repository layout. Your GitHub/Copilot
identity must have read access to this private repository.

Root generated policies contain the named exceptions directly. The
`applications/` organization is for human navigation; it is not an invented
Modernize CLI profile-selection flag or schema.

See the [Asset Manager demo](https://github.com/nishanil/asset-manager-modernize-demo/tree/modernize)
and its `demo\Invoke-ModernizeDemo.ps1` for scoped configuration, exact
plan-generation commands and explicit execution safety boundaries.
No machine-enforced phase switches are implied by Markdown workflow tables.

## Updating the rules

Edit the shared standards and relevant application source, then regenerate
the combined root rulebook with official Modernize 1.0.93:

```powershell
modernize rulebook create "Generate the shared Caldova enterprise charter, targets and policies. Generic rules apply estate-wide; named profiles apply only to their matching app and override explicit defaults. Preserve complete Asset Manager exceptions and policy IDs without narrowing the root scope." --file-path source --output-path rulebook --with-defaults --no-tty
git diff -- rulebook
```

Review targets, policy IDs, workflow and approval gates before committing.
Regeneration is not deterministic; do not assume unchanged safety policy.
The checked-in generated files are produced by the official CLI. The Asset
Manager sections retain marker `ASSET-MI-HS-PLAN-20261109`.
Review after generation: template region lists are candidates, not actual
owner approvals; deployment pipeline gates describe separately authorized
future operations, not prerequisites that authorize a local-code rehearsal.
The committed output includes these reviewed clarifications.

## Provenance

Shared standards adapted from `nishanil/Caldova-Modernization-Rulebooks`, source commit
`5c5b57f03d3c59f5d2d9b10f56dcb63c9c513fe9`, with an explicit Asset-only override
of its Container Apps default and mandatory ASP.NET Core rewrite.
The original external source repository was not edited. The Asset-specific generated
files were created and reviewed with Modernize
`1.0.93+e75d417a0282d28aa692075d5e024b477e945d6d`.
Legacy Framework 4.5.1 remains unchanged during planning; Framework 4.8
compatibility is a future task and .NET 10 is not an automatic rewrite.

Microsoft references:

- https://learn.microsoft.com/en-us/azure/app-service/overview-managed-instance
- https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq
