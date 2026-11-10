# Asset Manager modernization rulebooks

Private, standalone policies for the
[Asset Manager planning demo](https://github.com/nishanil/asset-manager-modernize-demo).
This repository contains policies only, not application code or credentials.

| File | Purpose |
|---|---|
| [source/asset-manager-standards.md](source/asset-manager-standards.md) | Human-authored Asset Manager-specific policy source |
| [rulebook/charter.md](rulebook/charter.md) | Scope, replatforming strategy and future workflow stages |
| [rulebook/targets.md](rulebook/targets.md) | Approved hosting/database products and conditional cache |
| [rulebook/policies.md](rulebook/policies.md) | Binding rules, security requirements and approval gates |

The approved application host is **Azure App Service Managed Instance for
Windows** (`AppServiceManagedInstance.Windows`), not SQL Managed Instance.
The approved database product/tier is **Azure SQL Database Hyperscale**.
Exact hosting SKU/capacity/region and database production sizing remain
unapproved. Azure Cache for Redis is conditional on creation eligibility,
retirement acceptance and an approved exit strategy; Azure Managed Redis is
not silently substituted.

Future Code/Build/Test/local Windows ZIP artifact stages are enabled as
declarative policy. Deployment/provisioning, SQL cutover and remote artifact
publication remain gated. Planning does not execute these stages.

## Point Modernize at this repository

In the application repository, use the `modernize` branch and a fresh
PowerShell terminal:

```powershell
$env:MODERNIZE_FF_RULEBOOK = 'true'
$env:MODERNIZE_PORTFOLIO_URL = 'https://github.com/nishanil/asset-manager-modernize-rulebooks'
```

These are the supported portfolio-rulebook environment variables recorded by
the upstream local rulebook README. Generated rulebooks are at repository-root
`rulebook/`, preserving the portfolio repository layout. Your GitHub/Copilot
identity must have read access to this private repository.

See the app's `demo\Invoke-ModernizeDemo.ps1` for scoped configuration, exact
plan-generation commands and explicit execution safety boundaries.
No machine-enforced phase switches are implied by Markdown workflow tables.

## Updating the rules

Edit the human-authored file, then regenerate with official Modernize 1.0.93:

```powershell
modernize rulebook create --file-path source\asset-manager-standards.md --output-path rulebook --with-defaults --no-tty
git diff -- rulebook
```

Review targets, policy IDs, workflow and approval gates before committing.
Regeneration is not deterministic; do not assume unchanged safety policy.
The checked-in generated files were produced by the official CLI and retain
the marker `ASSET-MI-HS-PLAN-20261109`.

## Provenance

Adapted locally from `nishanil/Caldova-Modernization-Rulebooks`, source commit
`5c5b57f03d3c59f5d2d9b10f56dcb63c9c513fe9`, with an explicit Asset-only override
of its Container Apps default and mandatory ASP.NET Core rewrite.
Original enterprise files were not edited. The Asset-specific generated
files were created and reviewed with Modernize
`1.0.93+e75d417a0282d28aa692075d5e024b477e945d6d`.
Legacy Framework 4.5.1 remains unchanged during planning; Framework 4.8
compatibility is a future task and .NET 10 is not an automatic rewrite.

Microsoft references:

- https://learn.microsoft.com/en-us/azure/app-service/overview-managed-instance
- https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq
