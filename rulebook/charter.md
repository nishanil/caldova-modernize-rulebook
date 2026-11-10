# Charter

## Scope

This rulebook governs enterprise application and library modernization.
It defines reusable technology-selection criteria and security, data,
quality and operational guardrails.

Application assessments, business invariants, source mappings, resource
settings and approved workload decisions belong in application planning
inputs. Enterprise policy must not embed named application profiles.

## Modernization strategy

| Strategy | Select when |
|---|---|
| Retain | Business value and supportability justify keeping the current service, with recorded risks |
| Retire | An approved business decision removes the service and addresses retention/dependencies |
| Repurchase | A supported replacement meets the required contracts and migration controls |
| Rehost | Infrastructure relocation is appropriate without application redesign |
| Replatform | A compatible managed service reduces operational burden with limited code change |
| Refactor | Evidence justifies framework, code or architecture change and its regression risk |

Prefer incremental changes with a runnable, verifiable stage and rollback.
Do not combine runtime, hosting, identity and data replacement into a single
unverifiable migration.

## Technology decisions

Select from the options in `targets.md` using assessed compatibility,
supportability, operational requirements and validated total cost.
No single host, database tier or runtime is mandatory for every workload.
Supported legacy Windows compatibility is a valid staged approach when its
OS/runtime/dependency lifecycle is validated.

Approved products do not approve exact SKU, region, quota, capacity, network,
subscription or spend. Workload owners must approve those decisions based
on current availability and evidence.

## Governance

- **GOV-01:** Record assessment provenance, consumed rulebook revision,
  selected targets, alternatives, owners, dependencies and unresolved decisions.
- **GOV-02:** Preserve behavior, authorization and data contracts unless an
  approved requirement explicitly changes them. Capture a baseline first.
- **GOV-03:** Require measurable acceptance criteria, traceable evidence and
  rollback for each stage. Missing validation is a blocker, not a pass.
- **GOV-04:** Exceptions require a scoped rationale, named approver,
  compensating controls and expiration. A workload choice does not silently
  waive security or data-preservation policy.

## Workflow and approval boundaries

| Activity | Required boundary |
|---|---|
| Assessment and planning | Read-only analysis; no implicit authorization for execution |
| Code changes, builds and tests | Explicitly approved scope and local/external dependency boundaries |
| Local artifact packaging | Approved host-compatible format; no implicit remote publication |
| IaC generation | Reviewable files; applying them requires separate approval |
| Remote artifact publication | Explicit destination, access, retention and security approval |
| Provisioning and deployment | Approved resources, identity, network, cost, rollback and validation |
| Database migration and cutover | Approved schema/data reconciliation, recovery and maintenance controls |

Approving one activity does not authorize the others. Markdown workflow
guidance is not a claim that the CLI enforces phase switches.
