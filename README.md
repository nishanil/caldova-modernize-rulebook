# Caldova modernization rulebook

Enterprise standards for assessing, planning and implementing application
modernization. These policies define security, quality and operational
boundaries; target selection is based on workload evidence and an approved
architecture decision.

| Document | Purpose |
|---|---|
| [Charter](rulebook/charter.md) | Scope, modernization strategy and decision authority |
| [Targets](rulebook/targets.md) | Approved technology options and applicability criteria |
| [Policies](rulebook/policies.md) | Security, data, testing, artifact and approval requirements |
| [Source standards](source/caldova-modernization-standards.md) | Human-maintained requirements for the rulebook |

## Use with Modernize

The policy repository is
`https://github.com/nishanil/caldova-modernize-rulebook`; the policy documents
are in root `rulebook/`. The authenticated identity must have read access.
Review and record the consumed Git revision for reproducibility.

Use the installed release's documented JSON configuration for remote rulebook
binding. The [CLI configuration reference](https://learn.microsoft.com/en-us/azure/developer/github-copilot-app-modernization/modernization-agent/cli-commands#configure-the-cli)
documents user settings at `~/.modernize/config.json` and repository settings
at `.github/modernize/config.json`, with environment settings taking precedence
over user settings, then repository settings. Keep personal configuration and
authentication outside Git.

Those general configuration scopes do not establish the property name for
remote rulebook binding. Verify that property and its availability in the
installed release before adding a URL; do not infer a key or treat successful
JSON parsing as evidence that the CLI loaded the policies. No obsolete
feature-flag or environment-based rulebook setup is prescribed here.

Keep application assessments, source mappings, business invariants, target
decisions and execution scope in the application's planning inputs. Apply
this rulebook's criteria to those inputs; a product listed here is not a
mandate to use it, nor approval of a particular SKU, region or deployment.
Any conflict requires an explicit reviewed decision, not a silent override.

Planning does not authorize code execution, resource provisioning, database
migration, deployment or artifact publication. Approve those activities
separately. Markdown workflow guidance does not imply machine-enforced CLI
phase switches.

## Maintain the rulebook

Update the source standards and corresponding charter, targets and policies
together. Review applicability, policy traceability and approval boundaries
before committing. These are reviewed, maintained policy documents; do not
assume they are untouched generator output.

To generate a candidate revision with the supported Modernize rulebook command:

```powershell
modernize rulebook create "Generate reusable enterprise charter, targets and policies from these standards. Use workload applicability criteria, preserve approval gates, and exclude named applications and deployment settings." --file-path source\caldova-modernization-standards.md --output-path rulebook --no-tty
git diff -- rulebook
```

Review generated changes before adoption. Generation is nondeterministic;
verify service lifecycle, runtime compatibility and governance requirements
against current documentation. Do not copy application plans or execution
evidence into enterprise policy.

## Platform references

- [App Service Managed Instance](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-instance)
- [Azure SQL Database Hyperscale](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tier-hyperscale)
- [Azure Cache for Redis retirement](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq)
