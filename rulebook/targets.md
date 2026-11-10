# Asset Manager Modernization Targets

## Target Frameworks

| Language | Target Version | Notes |
|----------|----------------|-------|
| .NET Framework | 4.8 | Preferred separately validated compatibility stage on the documented preinstalled Managed Instance runtime. |
| .NET Framework | 4.5.1 | Source deliberately remains at this version during planning; plan end-of-support remediation and supported dependency/binding updates. |
| .NET | 8 | Preinstalled Managed Instance runtime; not a long-term default merely because it is preinstalled. Check OS/.NET lifecycle and compatibility at approval. |
| .NET 10 / ASP.NET Core | Optional later architecture decision | Not a mandatory host migration or automatic target. |

## Target Compute Services

| Platform | Use When |
|----------|----------|
| Azure App Service Managed Instance for Windows (`AppServiceManagedInstance.Windows`) | Approved Asset Manager hosting target. Product approval is granted; exact capacity/SKU, region, quota, subscription, and network topology require current availability checks and owner approval. Microsoft documents only Premium v4/Premium memory v4 (Pv4/Pmv4) pricing families; no SKU or region is approved by this rulebook. |

## Target Data Services

| Service | Use When |
|---------|----------|
| Azure SQL Database Hyperscale | Approved Asset Manager database product/tier; not SQL Managed Instance. |

## Target Integration Services

| Service | Use When |
|---------|----------|
| Azure Cache for Redis | Requested service for externalized process-local product/list/latest caches and multi-instance invalidation; retain as a conditional, time-bounded option subject to lifecycle and new-instance eligibility approval. |
| Azure Managed Redis | Separately proposed successor to Azure Cache for Redis; use only with explicit owner approval, not as a silent replacement. |

## Target Libraries

| Category | Source | Target | Notes |
|----------|--------|--------|-------|
| Azure SDK authentication | Existing Azure SDK usage | `DefaultAzureCredential` | Where compatible with the approved SDK/runtime. |
| SQL authentication | Existing SQL client | Managed identity-compatible SQL client | Confirm EF6/Identity and initializer compatibility. |

## Target Artifacts

| Artifact | Location | Notes |
|----------|----------|-------|
| Release Windows web deployment ZIP | Local `artifacts\asset-manager` folder | Windows package deployment; do not substitute a Linux/container artifact. |
| SHA-256 manifest | Local `artifacts\asset-manager` folder | Package integrity evidence. |
| Dependency SBOM | Local `artifacts\asset-manager` folder | Include dependency inventory with the local package. |
| Test and security results | Local `artifacts\asset-manager` folder | Keep as local results; no remote artifact repository is approved for this demo. |
