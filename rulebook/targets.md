# Targets

Approved target technologies for Caldova Java and .NET modernization. Application-specific targets below apply only to their named application and are included directly in this shared rulebook.

## Target Frameworks

| Application / Language | Target Version | Notes |
|-------------------------|----------------|-------|
| Caldova Auto / .NET | Supported .NET LTS and ASP.NET Core at plan approval | Default for Auto; an approved application profile may define a staged compatibility path. |
| Caldova Home / Java | Supported Java LTS and Spring Boot major version at plan approval | Default for Home. |
| Other Caldova .NET applications | Supported .NET LTS and ASP.NET Core at plan approval | Staged legacy compatibility requires an approved application profile. |
| Other Caldova Java applications | Supported Java LTS and supported Spring Boot major version at plan approval | Staged legacy compatibility requires an approved application profile. |
| Caldova Asset Manager / .NET Framework | .NET Framework 4.8 | Preferred separately validated compatibility stage on the documented preinstalled Managed Instance runtime. |
| Caldova Asset Manager / .NET Framework | .NET Framework 4.5.1 | Source remains at this version during planning; plan end-of-support remediation and supported dependency/binding updates. |
| Caldova Asset Manager / .NET | .NET 8 | Preinstalled Managed Instance runtime; not a long-term default merely because it is preinstalled. Check OS/.NET lifecycle and compatibility at approval. |
| Caldova Asset Manager / .NET | .NET 10 / ASP.NET Core | Optional later architecture decision, not a mandatory host migration or automatic target. |

## Target Compute Services

| Application / Workload | Platform | Use When |
|------------------------|----------|----------|
| Caldova Auto | Azure Container Apps | Default approved application host; alternative by approved decision. |
| Caldova Home | Azure Container Apps | Default approved application host; alternative by approved decision. |
| Other Caldova Java/.NET applications | Azure Container Apps | Default host; select another Azure service only with a documented operational or technical reason and approval. |
| Caldova Asset Manager | Azure App Service Managed Instance for Windows (`AppServiceManagedInstance.Windows`) | Approved Asset Manager host for the legacy Windows ASP.NET MVC application. Product approval is granted; exact capacity/SKU, region, quota, subscription, and network topology require current availability checks and owner approval. Microsoft documents only Premium v4/Premium memory v4 (Pv4/Pmv4) pricing families; no SKU or region is approved by this rulebook. |
| Containerized stateless apps / APIs | Azure Container Apps | Scale-to-zero, managed ingress, Dapr/KEDA; no full Kubernetes control plane needed. |
| Complex orchestration / multi-container workloads | Azure Kubernetes Service (AKS) | Full Kubernetes control plane, custom networking, service mesh, or DaemonSets are required and the selection is justified. |
| Non-containerized web applications | Azure App Service | Platform-managed TLS, deployment slots, integrated auth, or lowest migration friction is required, unless an application profile specifies another target. |
| Applications with OS-level dependencies | Azure App Service Managed Instance | COM, registry, custom installers, or OS control is required; application-specific product/availability approval still applies. |

## Target Data Services

| Application / Source | Target | Use When / Constraints |
|----------------------|--------|-----------------------|
| Caldova Auto / SQL Server | Azure SQL Database | Approved Auto database target. Do not propose PostgreSQL unless an approved architecture decision explicitly changes the target. |
| Caldova Home / Oracle | Azure Database for PostgreSQL Flexible Server | Approved Home database target. Do not propose Azure SQL Database unless an approved architecture decision explicitly changes the target. |
| Caldova Asset Manager | Azure SQL Database Hyperscale | Approved Asset Manager database product/tier; not SQL Managed Instance. Preserve the 13-table/18-product demo baseline and all Identity, cart, order, catalog, store, and raincheck data. |
| SQL Server | Azure SQL Database | Default; use Managed Instance only if instance-scoped features are needed and the decision is approved. |
| PostgreSQL | Azure Database for PostgreSQL Flexible Server | Default for PostgreSQL. |
| MySQL | Azure Database for MySQL Flexible Server | Default for MySQL. |
| Oracle / other RDBMS | Evaluate case-by-case | Prefer Azure SQL or PostgreSQL subject to the application's assessed requirements and approved data decision. |
| MongoDB, DynamoDB, document stores | Azure Cosmos DB | Multi-model NoSQL; select the appropriate API. |
| File shares, NFS, local disk | Azure Blob Storage | Unstructured data; select Hot/Cool/Archive tiers as appropriate. |
| SMB file shares | Azure Files | SMB/NFS mount semantics are required. |

## Target Integration Services

| Application / Source | Target | Use When / Constraints |
|----------------------|--------|-----------------------|
| Caldova Asset Manager cache | Azure Cache for Redis | Requested service for externalized process-local product/list/latest caches and multi-instance invalidation; conditional, time-bounded option subject to lifecycle and new-instance eligibility approval. |
| Caldova Asset Manager cache successor | Azure Managed Redis | Separately proposed successor to Azure Cache for Redis; use only with explicit owner approval, not as a silent replacement. |
| RabbitMQ, MSMQ, ActiveMQ, IBM MQ | Azure Service Bus | Reliable enterprise messaging (queues, topics, sessions, dead-letter). |
| Custom webhooks, polling | Azure Event Grid | Reactive event-driven push delivery. |
| Kafka, high-throughput streaming | Azure Event Hubs | High-throughput ingestion; Kafka protocol compatible. |
| Custom reverse proxies, legacy gateways | Azure API Management | API facade, rate limiting, authentication, or developer portal. |

## Target Libraries

| Category | Source | Target | Notes |
|----------|--------|--------|-------|
| Azure SDK (.NET) | `Microsoft.Azure.*` (Track 1) | `Azure.*` (Track 2) | Use `Azure.Identity` / `DefaultAzureCredential` for modernized .NET services; Asset Manager uses `DefaultAzureCredential` where compatible with the approved SDK/runtime. |
| Azure SDK (Java) | `com.microsoft.azure:*` | `com.azure:*` | Use `azure-identity` and `DefaultAzureCredentialBuilder` for Azure SDK authentication. |
| Asset Manager SQL authentication | Existing SQL client | Managed identity-compatible SQL client | Confirm EF6/Identity and initializer compatibility. |
| Logging (.NET) | Existing logging | OpenTelemetry | Use Azure Monitor or another approved OTLP-compatible destination. |
| Logging (Java) | Existing logging | OpenTelemetry | Use Azure Monitor or another approved OTLP-compatible destination. |
| Authentication | Connection strings / hardcoded keys | Managed identity / workload identity | Use `DefaultAzureCredential` for Azure SDK access. |
| Configuration and secrets | Application settings / committed secrets | Azure App Configuration and Azure Key Vault | Production secrets via managed identity; local development may use approved local secret storage. |
| Dependency injection (.NET) | Autofac, Unity, Ninject | Built-in `Microsoft.Extensions.DependencyInjection` | Use where it fits required behavior. |
| HTTP (.NET) | Raw `HttpClient`, `WebClient`, `RestSharp` | `IHttpClientFactory` with resilience policies | Use timeouts, cancellation, bounded retries, and explicit error handling. |

## Asset Manager Target Constraints

- Use Windows package deployment for Asset Manager; do not substitute ordinary App Service Linux, containers, AKS, Container Apps, or a Linux/container artifact.
- Asset Manager's approved host is App Service Managed Instance Windows; it is not Azure SQL Managed Instance.
- Asset Manager's approved database is Azure SQL Database Hyperscale; other SQL assessment recommendations are comparison evidence, not approvals.
- Keep Asset Manager's requested Azure Cache for Redis as a conditional, time-bounded target. Do not declare a tier production-approved or provision an ineligible cache. New-customer/new-instance eligibility is a blocking deployment-time check.
- Asset Manager's local artifact targets are a Release Windows web deployment ZIP, SHA-256 manifest, dependency SBOM, and test/security results in local `artifacts\asset-manager`; no remote artifact repository is approved.

## Target Artifacts

| Application | Artifact | Location | Notes |
|-------------|----------|----------|-------|
| Caldova Asset Manager | Release Windows web deployment ZIP | Local `artifacts\asset-manager` folder | Windows package deployment; not a Linux/container artifact. |
| Caldova Asset Manager | SHA-256 manifest | Local `artifacts\asset-manager` folder | Package integrity evidence. |
| Caldova Asset Manager | Dependency SBOM | Local `artifacts\asset-manager` folder | Include with the local package. |
| Caldova Asset Manager | Test and security results | Local `artifacts\asset-manager` folder | No remote artifact repository is approved for this demo. |
