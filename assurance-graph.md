# Assurance Control Relationship Map

**Status:** Manually authored exercise artifact. This is not an AssuranceGraph assessment or export.

~~~mermaid
flowchart TD
    A["Recovery authorization"]
    B["Containment documented and verified"]
    C["Evidence preserved and integrity checked"]
    D["Exposed credentials rotated and old keys rejected"]
    E["Trusted source rebuild completed"]
    F["SBOM and signed provenance verified"]
    G["Security scan passed"]
    H["Immutable backup and restore test passed"]
    I["RTO/RPO defined and recovery validated"]
    A --> B
    A --> C
    A --> D
    A --> E
    E --> F
    E --> G
    A --> H
    H --> I
    B -. "evidence required" .-> C
    C -. "preserve before remediation" .-> D
~~~

## Control relationships

| Claim | Supporting control | Evidence required | Exercise status |
|---|---|---|---|
| Access is contained | Identity disablement, token revocation, network isolation, release freeze | Provider audit logs and timestamps | Planned only |
| Evidence is trustworthy | Snapshots/log collection, WORM storage, SHA-256 manifest, custody record | Evidence inventory, hashes, custody log | Not collected |
| Credentials are safe | Inventory, rotation, revocation, rejection test | Secret-manager and identity audit logs | Not executed |
| Rebuild is trusted | Known-good source, pinned dependencies, isolated CI | Commit SHA, lockfile, CI run | Not built |
| Artifact integrity is proven | SBOM, signed SLSA provenance, digest verification | Attestation and verifier output | Not generated |
| Artifact is clean | Repository and artifact security scan | ShipShield verdict | Not available |
| Recovery is resilient | Immutable backups, tested restoration, RTO/RPO | Cloud configuration and restore test | Not executed |

The arrows represent logical evidence dependencies for recovery authorization. A diagram alone does not establish that a control operated effectively.
