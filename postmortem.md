# Blameless Postmortem — Compromised Dependency Exercise

**Course:** CPS 5981 Unit 14  
**Severity:** SEV-1 (scenario classification)  
**Date declared:** 2026-12-13  
**Participant:** AndrewL-22  
**Outcome:** Documentation exercise; no live compromise or production remediation was performed.

## Summary

The exercise modeled a confirmed compromised software dependency and followed the response lifecycle from declaration through recovery assurance. A timestamped GitHub issue was opened, four response roles were assigned, and the preserve-first rule was recorded. The remaining technical actions are documented as plans because no affected dependency, real assets, evidence source, or verified external assessment result was available.

## Timeline

| Time | Event |
|---|---|
| 2026-12-13 21:01:34 EST | SEV-1 exercise incident declared; GitHub Issue #1 opened |
| 2026-12-13 21:01:34 EST | Solo participant assigned Commander, Communications, Operations, and Scribe |
| Pending | Containment, preservation, rotation, rebuild, scan, and recovery verification |

## Systemic contributing factors to investigate

These are plausible control gaps to test, not findings proven by forensic evidence:

1. **Dependency governance:** Versions and provenance may not be consistently pinned and verified.
2. **Build isolation:** CI runners or build identities may have broader permissions or longer-lived credentials than needed.
3. **Credential lifecycle:** Secrets may be reachable by too many workflows, and rotation/revocation readiness may be untested.
4. **Artifact traceability:** Without SBOM and signed provenance, identifying every affected artifact is difficult.
5. **Detection and evidence readiness:** Logs, snapshots, and immutable evidence retention may not be consistently prepared.
6. **Recovery assurance:** RTO/RPO targets, immutable backups, and restore tests may be undefined or insufficiently exercised.

## What went well

- A dedicated issue was created with a minute-zero timestamp.
- Severity and preserve-first principle were recorded before remediation.
- All four response responsibilities were explicitly assigned.
- Documentation distinguishes completed setup from unperformed operations.

## Corrective action register

Targets are proposed exercise dates, not production-team commitments.

| Action | Control area | Owner | Target | Closure evidence |
|---|---|---|---|---|
| Establish dependency inventory, lockfile policy, and provenance verification | Secure dependency management | AndrewL-22 | 2026-12-20 | Reviewed policy and sample dependency report |
| Reduce CI identity permissions and use short-lived credentials | IAM / build security | AndrewL-22 | 2026-12-20 | Permission review and runner configuration |
| Create and test credential rotation/revocation runbook | Secrets management | AndrewL-22 | 2026-12-27 | Test record showing old credential rejection |
| Add SBOM and signed provenance to release pipeline | Supply-chain assurance | AndrewL-22 | 2027-01-03 | CI run, SBOM, verified attestation |
| Validate immutable backups and perform restore test | Backup / recovery | AndrewL-22 | 2027-01-03 | Object-lock configuration and restore test |
| Define RTO/RPO and run recovery exercise | Resilience / continuity | AndrewL-22 | 2027-01-10 | Approved objectives and timed test |
| Retain logs in write-protected destination | Logging / evidence integrity | AndrewL-22 | 2027-01-10 | Retention policy and access-control test |

## Control mapping

| Contributing factor | Control objective | Corrective action |
|---|---|---|
| Unverified dependencies | Only trusted components enter builds | Pin dependencies, verify provenance, produce SBOM |
| Overprivileged build identity | Limit compromised automation blast radius | Least privilege, short-lived credentials, isolated runners |
| Weak credential lifecycle | Exposed credentials can be rapidly invalidated | Inventory, rotation, revocation testing |
| Limited artifact traceability | Identify affected builds and prove rebuild integrity | Signed provenance and digest-based tracking |
| Evidence readiness gaps | Preserve trustworthy forensic records | Immutable logs, snapshots, hash manifests |
| Untested recovery | Restore within defined objectives | Immutable backups, RTO/RPO, restore drills |

The AssuranceGraph SaaS mapping was not completed because the lab endpoint could not be verified. The table above is a manually authored control map, not an AssuranceGraph export or automated control validation.

## Lessons learned

Incident response is an evidence-driven process, not merely a checklist. A timeline and runbook establish accountability, but provider logs, preserved artifacts, hashes, revocation tests, verified provenance, security verdicts, and restore tests are needed to demonstrate control effectiveness. A future exercise should use a disposable environment and accessible assessment tools so planned actions can be replaced with verifiable results.
