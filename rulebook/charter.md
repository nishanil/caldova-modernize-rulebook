# Charter

## Metadata

| Field | Value |
|-------|-------|
| Rulebook Name | Caldova Enterprise Application Modernization Standards |
| Policy Marker | ASSET-MI-HS-PLAN-20261109 |

## Scope

### Covered Applications and Languages

This is the top-level shared rulebook for all Caldova Java and .NET application modernization plans and execution, including Caldova Auto, Caldova Home, Caldova Asset Manager, and other Caldova Java/.NET applications. Generic security and quality requirements apply to every application. Named application requirements apply only to their matching application.

### Application Types

**Included:** Java and .NET applications, their custom libraries, and the application-specific modernization work described by their assessment and approved decisions.

**Excluded:** Do not transfer Auto/Home personas, claims, cross-application handoff flows, or database targets into unrelated Caldova applications. Preserve each assessed application's actual business contracts.

### Custom Libraries

Custom libraries used by in-scope Caldova Java and .NET applications are in scope.

### Application Scoping and Precedence

An explicit approved application profile overrides the corresponding generic target, framework, or workflow default only for that application. It must not silently weaken security or data-preservation requirements. Do not infer estate-wide approval from one application's exception. For applications without a profile, use shared defaults; require an approved decision before selecting another target. The Asset Manager exceptions and their complete policy clauses are stated directly in this root rulebook; no profile selector is required to discover them.

| Application | Approved application host | Approved database target | Runtime approach |
|---|---|---|---|
| Caldova Asset Manager | Azure App Service Managed Instance Windows (`AppServiceManagedInstance.Windows`) | Azure SQL Database Hyperscale | Separately validated .NET Framework 4.8 compatibility stage; no forced .NET 10/ASP.NET Core rewrite |
| Caldova Auto | Azure Container Apps by default, alternative by approved decision | Azure SQL Database | Supported .NET LTS / ASP.NET Core by default |
| Caldova Home | Azure Container Apps by default, alternative by approved decision | Azure Database for PostgreSQL Flexible Server | Supported Java LTS / Spring Boot |
| Other Caldova Java/.NET apps | Azure Container Apps by default, alternative by approved decision | Determined by that application's assessment and approved data decision | Supported LTS by default; staged legacy compatibility requires an approved profile |

Azure App Service Managed Instance is an approved compute product for documented legacy Windows replatforming. It is not SQL Managed Instance and is not a Linux/container option. Microsoft documents Pv4/Pmv4 eligibility only; exact SKU/capacity, region, quota, network, subscription, and cost are approval gates, not blanket estate-wide resource approvals.

### Constraints

- The default hosting target is Azure Container Apps. A plan may select another Azure service only when it documents the operational or technical reason, subject to the matching application's approved profile.
- Target language and framework versions must be supported LTS releases when the plan is approved, except for an explicitly approved staged compatibility path.
- No plan generation authorizes execution or deployment. Plans must separate code, tests, local artifacts, infrastructure generation, resource provisioning, database cutover, and deployment, with explicit approvals.
- IaC files may be generated for review without being applied when requested.
- Modernization must preserve externally observable behavior unless the approved plan explicitly changes a requirement. Plans must identify behavioral invariants, migration risks, rollback steps, and validation evidence.
- Do not combine framework, database, identity, and hosting migrations into a single big-bang task.

## Modernization Strategy (6R Guidelines)

Of the 6R strategies, this rulebook covers **Rehost**, **Replatform**, and **Refactor**. Retire, Retain, and Repurchase are outside app modernization scope.

| Application Type | Default Strategy | Override Conditions |
|------------------|------------------|---------------------|
| Stateless web applications and APIs | Replatform to Azure Container Apps | Select another Azure service only with a documented operational or technical reason, or an applicable approved application profile. |
| Applications with documented legacy Windows hosting requirements (Caldova Asset Manager only) | Replatform incrementally to Azure App Service Managed Instance Windows (`AppServiceManagedInstance.Windows`) | Do not substitute ordinary App Service Linux, containers, AKS, or Container Apps. Exact service capacity and deployment details remain approval gates. |
| Caldova Auto | Replatform to Azure Container Apps | Alternative hosting only by approved decision. |
| Caldova Home | Replatform to Azure Container Apps | Alternative hosting only by approved decision. |
| Other Java/.NET applications | Replatform to Azure Container Apps | Choose another target only when the assessment documents an operational or technical reason and the decision is approved. |

Supported strategies: **Rehost** (lift-and-shift, no code changes), **Replatform** (minimal code changes, such as containerization or managed services), and **Refactor** (code or architecture modification, decomposition, or framework upgrade). Apply the matching application profile where one is explicitly approved; otherwise use the shared default and document any approved deviation.

## Principles

- Preserve each application's externally observable behavior and actual business contracts unless an approved plan explicitly changes a requirement.
- Preserve the distinct Auto and Home application boundaries; do not introduce direct cross-application database access.
- Use workload identity or managed identity, least-privilege authorization, explicit secret handling, and security controls that are not weakened by application-specific target exceptions.
- Separate framework, hosting, identity, observability, and data migrations into reviewable stages with rollback and validation evidence.
- Keep each migration stage runnable and require traceability from each rule to plan tasks and verification evidence.
- Require explicit approval for deployment, infrastructure provisioning, database cutover, and other gated operations; planning alone does not grant execution authority.
- For Asset Manager, preserve the solution, project, assembly/root namespace, catalog identity, and documented behavioral invariants while treating its host, database, runtime, cache, and workflow requirements as application-specific exceptions.

## Mandatory Behavioral Preservation

For the Caldova Insurance application estate, preserve:

- Customer and Adjuster personas and role enforcement.
- Separate Auto and Home customer, policy, claim, photo, and queue ownership.
- No direct cross-application database access.
- The signed, short-lived, one-time Auto-to-Home handoff.
- Claim submission idempotency and deterministic duplicate handling.
- The Submitted, In Review, and Approved workflow with required Adjuster notes.
- Claim audit history, protected photo access, CSRF protection, and reset behavior.
- Existing database contract tests until an approved data migration replaces the corresponding persistence contract.

For Caldova Asset Manager, preserve catalog browsing/search, customer authentication, cart quantity/session lifecycle, checkout FREE promo semantics, order totals and ownership, Admin role catalog maintenance/invalidation, rainchecks, and SignalR announcements. Do not silently add payments, inventory decrement, or insurance claims workflows.

## Asset Manager Workflow Exception

For Caldova Asset Manager, future Code, Build, Test, and local Windows ZIP artifact packaging stages are enabled. Local packaging means a Release Windows web deployment ZIP, SHA-256 manifest, dependency SBOM, and test/security results in `artifacts\asset-manager`; it is not Deploy and no remote artifact repository is approved. Deployment/provisioning, SQL migration/cutover, remote publication, and execution of the generated plan are disabled or gated by separate human approval. If a built-in Publish stage means deploy, leave it disabled and model local packaging as an explicit task. The planning rehearsal is plan creation only.
