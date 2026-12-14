# Containment and Evidence Preservation

**Related record:** GitHub Issue #1  
**Execution status:** Tabletop plan only. No cloud identities, hosts, containers, networks, CI pipelines, or production services were modified.

## Scope to establish

The lab repository does not identify a real dependency, version, service account, host, container, or affected environment. In a live incident, establish:

- Package, ecosystem, version, source, and known-bad indicators.
- Repositories, lockfiles, build jobs, artifacts, and releases that consumed it.
- Workloads and environments running affected artifacts.
- Service accounts, API keys, signing keys, tokens, and secret stores reachable by the compromised identity.
- Relevant time window, audit logs, network flows, and deployment history.

Keep confirmed, suspected, and not-yet-assessed assets separate. Do not guess affected resources.

## Containment sequence — planned, not executed

| Step | Action | Verification required | Status |
|---|---|---|---|
| 1 | Disable compromised service account/key after recording identity metadata and audit evidence | Provider audit log confirms disabled identity | Not executed |
| 2 | Revoke active sessions and tokens | Identity-provider logs confirm revocation | Not executed |
| 3 | Quarantine affected hosts/containers while keeping them running | Isolation rule and host state recorded | Not executed |
| 4 | Freeze deployments and CI releases for affected service | Pipeline freeze and queued releases reviewed | Not executed |
| 5 | Record exact action time, operator, target, approval, result, and evidence in Issue #1 | Complete timeline entries | Not executed |

Do not delete, rebuild, power off, or roll back an affected workload before evidence capture. Any exception requires incident-commander approval and documentation.

## Evidence preservation gate

Before remediation, the response team should:

1. Capture disk/volume snapshots and volatile memory where feasible and authorized.
2. Export container images by immutable digest.
3. Copy identity, audit, application, system, network, CI, and deployment logs to write-once/read-many storage inaccessible to the compromised identity.
4. Record source, collector, collection time in UTC, method, storage location, and access history.
5. Hash each collected artifact with SHA-256 and preserve the original read-only.

When actual evidence exists, create and verify a manifest:

~~~bash
find evidence -maxdepth 1 -type f ! -name 'SHA256SUMS' -print0 | sort -z | xargs -0 -r sha256sum > evidence/SHA256SUMS
sha256sum -c evidence/SHA256SUMS
~~~

No external evidence artifacts were collected for this exercise. Therefore, no forensic hashes or chain-of-custody claim is made.

## Chain of custody

| Evidence ID | Description | Source | Collector | Collected UTC | SHA-256 | Storage |
|---|---|---|---|---|---|---|
| None | No external evidence collected in this tabletop exercise | N/A | N/A | N/A | N/A | N/A |

**Preserve-first gate: NOT PASSED for a real incident.** The procedure is documented, but no live evidence has been collected or hashed. This exercise does not authorize eradication or restoration of real systems.
