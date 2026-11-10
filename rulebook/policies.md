# Policies

Apply these requirements according to the workload and approved scope.
Use the governance and exception process in the charter; a target choice
never silently relaxes security, data preservation or execution boundaries.

## Identity, secrets and configuration

- **SEC-01:** Prefer managed identity/workload identity and least privilege.
  Use maintained Azure SDKs and `DefaultAzureCredential` where runtime-compatible.
- **SEC-02:** Use Key Vault for production secrets/certificates and approved
  local secret storage for development. Never commit credentials, private
  configuration or credential-bearing connection strings. Document rotation
  and recovery without exposing values.
- **SEC-03:** Preserve server-side authorization, ownership checks, anti-forgery
  and applicable replay/idempotency controls. Validate input and redirect
  destinations; use parameterized database operations.
- **SEC-04:** Require encrypted traffic and certificate validation. Assess
  private endpoints, DNS, network access, identity paths and data residency;
  document access restrictions and approvals for each workload.
- **SEC-05:** Validate required configuration explicitly. Do not swallow
  failures or return success-shaped defaults; log actionable, redacted errors.

## Dependency and lifecycle security

- **LIFE-01:** Validate runtime, host OS, libraries, drivers and service lifecycle
  at approval time. Plan unsupported-component remediation and revisit
  lifecycle at release, not merely at initial assessment.
- **LIFE-02:** A retirement-risk service requires current creation eligibility,
  owner risk acceptance, a time-bounded usage decision and a tested exit plan.
  Azure Cache for Redis is conditional, not a blanket-approved new target.
  Successor selection requires an explicit workload decision.
- **VULN-01:** Review direct/transitive packages, browser assets, runtimes and
  applicable container images against authoritative advisories. Record exact
  versions, advisory IDs, affected/fixed ranges, severity and compatibility.
  Upgrade recommendations alone do not prove vulnerabilities or fixes.
- **VULN-02:** Do not release unresolved Critical/High findings without a scoped,
  time-bounded security-owner exception. Distinguish local mitigations from
  vendor fixes and retain residual risks. Scanner failures/incomplete coverage
  remain explicit blockers; never report them as clean scans.

## Data and distributed state

- **DATA-01:** Preserve required data, transaction boundaries, schema/driver
  semantics, authorization boundaries and audit history. Assess ORM/client
  compatibility; do not introduce cross-service data access without approval.
- **DATA-02:** Native readiness/configuration-derived sizing is provisional.
  Measure representative CPU, memory, IO, concurrency, latency, growth and
  recovery before approving production capacity or cost.
- **DATA-03:** Separate schema/data migration from application startup and
  deployment. Require reconciliation, backup/restore, rollback and approved
  cutover controls. Web workers must not unexpectedly initialize production
  schema or seed reference data.
- **STATE-01:** Inventory cache, session, authentication and messaging state.
  Preserve expiration, invalidation, serialization and ownership semantics;
  define key versioning, bounded timeouts, outage/recovery, restart and
  multi-worker behavior. Cache is not the source of truth.
- **STATE-02:** Treat shared sessions and messaging backplanes separately from
  catalog/data caching. Retry non-idempotent calls only with a verified
  idempotency mechanism; keep retries and timeouts bounded.

## Observability and operations

- **OPS-01:** Provide structured, correlated, redacted telemetry through
  OpenTelemetry and an approved destination. Do not log secrets or sensitive
  payloads. Validate exporter configuration and failure behavior.
- **OPS-02:** Separate process liveness from dependency readiness. Configuration
  checks alone are not proof of connectivity or dependency availability.
- **OPS-03:** For containers, use supported minimal images, non-root execution
  where supported, health checks and graceful shutdown. Apply container scans
  only to container artifacts; use host-compatible controls for Windows packages.
- **OPS-04:** Document startup, configuration, validation, recovery and rollback.
  Resource naming/tags must identify workload, environment, owner and cost
  accountability without embedding credentials or private settings.

## Tests and artifact integrity

- **TEST-01:** Capture a behavioral baseline before modifying code. Preserve
  API, authorization and data contracts unless an approved requirement changes
  them. Make modifying tasks depend on the baseline.
- **TEST-02:** Require successful builds with no newly introduced warnings and
  passing applicable regression, security and integration tests. Cover changed
  error paths, resilience, restart/scale-out and reconciliation as appropriate.
  Define measurable coverage according to risk. Supplemental tests do not
  replace end-to-end acceptance.
- **TEST-03:** Record exact commands, outputs and skipped/blocked checks.
  Unavailable validation is not a pass; do not mark a task complete when a
  required gate is unmet.
- **ART-01:** Match artifact format to the approved host. Include a dependency
  SBOM, integrity hashes, package inventory and build/test/security evidence.
  An SBOM is inventory, not vulnerability scan evidence.
- **ART-02:** After remediation, rebuild, retest, rescan and replace the final
  artifact, manifest and SBOM. Tie all evidence to the exact final package.

## Execution approval

- **EXEC-01:** Planning does not authorize execution. Separately approve code
  changes, builds/tests, local packaging, remote publication, IaC application,
  provisioning, database operations and deployment.
- **EXEC-02:** IaC files may be generated for review when authorized; never
  apply them implicitly. Local packaging does not authorize remote publication
  or deployment. A future deployment gate must not trigger deployment during
  a planning or local-code scope.
- **EXEC-03:** Before production operations, require explicit resource,
  identity/network, security, cost, ownership, validation and rollback approval.
  No exact SKU, region, capacity or spend is approved by product inclusion.
