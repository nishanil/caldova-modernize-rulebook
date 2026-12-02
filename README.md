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
| [Policy source](source/caldova-modernization-standards.md) | Authoritative human-maintained input for rulebook generation |

Existing source/effective-document locations are retained. The guide specifies
the effective filenames but does not mandate this repository's folder names.

## Source, generation and planning

These are different artifacts and operations. The
[pinned rulebook guide](https://github.com/puicchan/azure-dev-docs-pr/blob/c9c54c5781cd638519097af91ae35652624f8f83/articles/github-copilot-app-modernization/modernization-agent/rulebooks.md)
describes the following flow:

1. Author policy Markdown. The guide calls its example `agent-rulebook.md`
   and says it "isn't a required file schema"; adapt the substance to enterprise
   needs. Here the source is `source/caldova-modernization-standards.md`,
   passed explicitly to `--file-path`, not discovered by a special filename.
2. Run `modernize rulebook create --file-path` explicitly to produce the
   effective `charter.md`, `targets.md` and `policies.md`.
3. Publish and review those effective documents in the central repository.
   The guide requires "A central GitHub repository for generated rulebooks."
4. Configure the application with `portfolio_url` and run `plan create`.
   The CLI "automatically fetches `charter.md`, `targets.md`, and `policies.md`"
   for planning context. It does not describe compiling a source-only
   repository during plan creation.

Keeping source beside reviewed effective policies supports audit and
regeneration. `portfolio_url` identifies the published rulebook repository;
it is not a replacement for the generation command's `--file-path`.
Editing the source alone does not refresh published effective policies.

The guide shows plan, compliance and rulebook-metadata outputs in the
application. It does not specify the planner's cache directory or require
copying the policy source into the application. Do not confuse a local
rulebook-generation output directory with proof of a planning-time cache.

## Human source authoring

The source organization follows the useful authoring structure of the
[provided Caldova source example](https://github.com/puicchan/Caldova-Modernization-Rulebooks/blob/5c5b57f03d3c59f5d2d9b10f56dcb63c9c513fe9/source/caldova-agent-rulebook.md):
purpose/scope, behavioral preservation, required/prohibited identity controls,
separate secrets, observability, operations, data, Java/.NET standards,
integration contracts, quality gates and planning requirements.

The source also makes approved service options and workflow approvals
explicit. It intentionally does not import application-specific personas,
business workflows, database assignments, a universal container default or a
mandatory full framework rewrite. Windows App Service Managed Instance and
SQL Database Hyperscale remain conditional options, not universal targets.
Cache lifecycle exceptions and resource/publication/deployment approvals
remain independent.

This is an authored source reorganization, not a successful regeneration.
The existing effective policy files are unchanged. Review source-to-output
consistency and regenerate through the normal permission flow before claiming
a newly generated revision; the failed check below does not establish one.

## Use with Modernize

The policy repository is
`https://github.com/nishanil/caldova-modernize-rulebook`; the policy documents
are in root `rulebook/`. This repository is public for read access; publishing
changes requires write permission. Review and record the consumed Git revision
for reproducibility.

Add the documented `portfolio_url` setting to the consuming repository's
`.github/modernize/config.json`, merging it with existing settings:

```json
{
  "portfolio_url": "https://github.com/nishanil/caldova-modernize-rulebook"
}
```

The [rulebook configuration guide](https://github.com/puicchan/azure-dev-docs-pr/blob/c9c54c5781cd638519097af91ae35652624f8f83/articles/github-copilot-app-modernization/modernization-agent/rulebooks.md#use-a-configuration-file)
documents this property and repository scope without a rulebook feature flag.
The [CLI configuration reference](https://learn.microsoft.com/en-us/azure/developer/github-copilot-app-modernization/modernization-agent/cli-commands#configure-the-cli)
also documents user settings at `~/.modernize/config.json`. Environment
settings take precedence over user settings, then repository settings; remove
obsolete rulebook overrides from the launching process. Keep personal
configuration and authentication outside Git.

The CLI automatically supplies configured rulebook context during planning;
no extra rulebook option is needed on `modernize plan create`. Review the
generated plan, compliance report and rulebook metadata to establish actual
consumption. Successful JSON parsing or a CLI help command alone does not
prove that the CLI fetched and applied these policies.

Keep application assessments, source mappings, business invariants, target
decisions and execution scope in the application's planning inputs. Apply
this rulebook's criteria to those inputs; a product listed here is not a
mandate to use it, nor approval of a particular SKU, region or deployment.
Any conflict requires an explicit reviewed decision, not a silent override.

Planning does not authorize code execution, resource provisioning, database
migration, deployment or artifact publication. Approve those activities
separately. Markdown workflow guidance does not imply machine-enforced CLI
phase switches.

## Generate, review and publish

Update `source/caldova-modernization-standards.md`. Before generating a local
candidate, check effective configuration in all scopes.

**`--output-path` is not a no-push guarantee.** Observed with CLI 1.0.93:
a configured `portfolio_url` can be selected as the push target even without
an explicit `--push-git-url`. The CLI then ignores `--output-path` and
clones/updates the central repository on a rulebook-generation branch.
Do not run regeneration from an application checkout merely because its
configuration already points at the policy repository.

For local candidate generation, use a separate working checkout with no
effective portfolio/push target, without changing private or application
configuration:

```powershell
modernize rulebook create --file-path .\source\caldova-modernization-standards.md --output-path .\rulebook --model gpt-6.1-sol --no-tty
git diff -- rulebook
```

`--output-path` selects local output. Its installed CLI default is
`.github\modernize\rulebook`; the explicit path above is for reviewing central
policies, not a claim about a planner cache.

The guide's central generation/publication command is:

```powershell
modernize rulebook create --file-path .\source\caldova-modernization-standards.md --push-git-url https://github.com/nishanil/caldova-modernize-rulebook --model gpt-6.1-sol --no-tty
```

`--push-git-url` publishes to Git and overrides `--output-path`; it is not a
read-only check. Review the published diff before adopting a revision.
Do not silently regenerate approved policies as part of application planning.

Generation is nondeterministic. Verify policy completeness, service lifecycle,
runtime compatibility and approval boundaries before committing or adopting
changes. Effective documents require review and may include explicit human
policy maintenance; do not assume every tracked byte is untouched generator
output. Keep application plans, execution evidence, local source snapshots
and logs out of this shared policy repository.

Generation requires read access to the supplied source. If access is denied
or the skill produces no files, resolve permissions through the normal flow.
Do not bypass a denial or relabel existing policies as newly generated.

## Platform references

- [App Service Managed Instance](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-instance)
- [Azure SQL Database Hyperscale](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tier-hyperscale)
- [Azure Cache for Redis retirement](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq)
