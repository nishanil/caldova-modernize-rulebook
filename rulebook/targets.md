# Targets

These are approved technology options subject to assessed workload fit,
current lifecycle/availability and a recorded architecture decision.
Selection is not authorization to create resources or deploy.

## Runtime

| Workload characteristics | Option | Selection criteria |
|---|---|---|
| Modern .NET applications | Supported .NET LTS and ASP.NET Core | Validate dependencies, API changes and regression scope |
| Java applications | Supported Java LTS and Spring Boot | Validate drivers, libraries and framework compatibility |
| Windows-dependent legacy applications | Supported .NET Framework compatibility stage | Validate host OS/runtime lifecycle, packages and bindings; do not force a full rewrite solely to change hosting |

Remediate unsupported runtimes explicitly. Recheck support at approval time;
a preinstalled runtime is not automatically an appropriate long-term target.

## Compute

| Option | Applicability and constraints |
|---|---|
| Azure Container Apps | Compatible containerized services that do not require a full Kubernetes control plane |
| Azure App Service | Web applications compatible with the managed web runtime and operational model |
| Azure App Service Managed Instance for Windows | Windows applications requiring compatible legacy runtime or OS-level capabilities; verify supported features/runtime and regional availability |
| Azure Kubernetes Service | Demonstrated orchestration/control requirements justify operating Kubernetes and receive architecture approval |

App Service Managed Instance is an application host, not Azure SQL Managed
Instance and not a Linux/container hosting option. Confirm eligible pricing
families against current product documentation; no exact SKU, region,
capacity, quota, subscription, network topology or spend is approved here.
Use a package/runtime compatible with the selected host.

## Data and storage

| Option | Applicability and constraints |
|---|---|
| Azure SQL Database | Compatible relational SQL workloads supported by native assessment and transaction/client validation |
| Azure SQL Database Hyperscale | SQL workloads whose storage, scale or read requirements justify the tier; validate performance, recovery and cost rather than mandate it universally |
| Azure Database for PostgreSQL Flexible Server | Compatible PostgreSQL workloads or an explicitly approved engine conversion |
| Azure Database for MySQL Flexible Server | Compatible MySQL workloads or an explicitly approved engine conversion |
| Azure Cosmos DB | Document/API, consistency, partitioning and transaction requirements fit the selected model |
| Azure Blob Storage | Object/unstructured data with an approved access and retention model |
| Azure Files | Workloads needing validated shared-file protocol and filesystem semantics |

Recommendations are not production sizing approval. Configuration-derived
estimates require representative workload/performance and cost validation.
Engine conversions require schema, transaction, reconciliation, recovery and
rollback evidence. Preserve data; do not infer cutover authority from a target.

## Cache and integration

| Option | Applicability and constraints |
|---|---|
| Azure Managed Redis | Distributed caching where client/runtime, identity, persistence, lifecycle and cost meet the workload requirements |
| Azure Cache for Redis | Conditional, time-bounded use only after current retirement milestones, creation eligibility, owner risk acceptance and exit strategy are approved; not a default for new workloads |
| Azure Service Bus | Assessed queue/topic delivery, ordering and dead-letter requirements |
| Azure Event Grid | Event-driven delivery with compatible retry and idempotency semantics |
| Azure Event Hubs | Streaming/throughput and consumer requirements fit its operational model |
| Azure API Management | API gateway, policy, authentication or consumer-management requirements justify it |

Do not silently replace an application's approved service with a successor.
Cache, session continuity, authentication state and messaging backplanes
require separate designs and validation.

## Libraries and artifacts

Use maintained Azure SDKs, managed identity/workload identity and
`DefaultAzureCredential` where compatible. Validate SQL drivers/ORMs,
OpenTelemetry instrumentation and resilience libraries against the selected
runtime; do not mandate an unrelated framework or dependency-injection rewrite.

Produce a Windows web ZIP, OCI image or another approved format according
to the host. Include a dependency SBOM, integrity manifest, inventory and
build/test/security evidence. Regenerate the final package after remediation.
Local packaging is not remote artifact publication or deployment approval.
