# Analysis Memo 14 — Incident Response & Recovery

**Course:** CPS 5981  
**Exercise:** Unit 14  
**Student:** AndrewL-22  
**Repository:** AndrewL-22/gaaic-unit14-incident  
**Incident record:** GitHub Issue #1

## Executive summary

This exercise modeled a confirmed compromised software dependency and applied an incident-response workflow from declaration through recovery assurance. I declared a SEV-1 exercise incident, opened a timestamped GitHub issue, assigned the Commander, Communications, Operations, and Scribe roles, and recorded a preserve-first rule. Because I completed the exercise independently, I filled all four roles. The repository contains an incident timeline, containment and evidence-preservation plan, credential rotation and rebuild plan, blameless postmortem, and manually authored assurance relationship diagram.

A critical distinction is made between documentation and verified operational execution. The GitHub issue and repository artifacts were created, but the exercise did not provide an identified dependency, affected assets, disposable cloud environment, or verified access to all assessment services. No live identity was disabled, token revoked, host isolated, evidence snapshot collected, credential rotated, rebuild executed, or restore validated. These steps are not represented as completed.

## Response sequence and reasoning

The response begins with command and severity because decision authority and communication cadence must be clear before technical work. The issue records minute zero and SEV-1, with an update expectation of at least every 30 minutes. The preserve-first rule prevents responders from destroying volatile or persistent evidence through premature cleanup. Containment should reduce attacker reach while preserving affected systems: disable compromised identities, revoke sessions, isolate workloads without deleting them, and freeze releases. Each action needs an operator, timestamp, target, approval, and verification record.

Preservation requires disk or volume snapshots, memory where feasible, container images identified by digest, and relevant identity, application, system, network, and CI logs copied to storage the compromised identity cannot modify. SHA-256 hashes and a chain-of-custody record support integrity checks. No actual artifacts were collected here, so the evidence directory records that limitation rather than presenting fabricated hashes.

Credential rotation assumes secrets reachable by the compromised identity may be exposed. The inventory should include API keys, signing keys, access tokens, CI/CD secrets, cloud credentials, and service/database secrets. New credentials should be issued through an approved secret manager, consumers updated, and old credentials revoked and tested for rejection. Repository history, logs, and artifacts should be checked for leaked copies. Affected builds and environments must be identified from authoritative CI and deployment records.

The rebuild should come from a reviewed known-good source commit with pinned and verified dependencies, not an assumed-safe prior release. A clean CI environment, tests, an SBOM, and signed build provenance provide traceability from source to artifact. Provenance should be verified and enforced before deployment. A successful build alone does not prove an artifact is clean or that service can be restored safely.

## Recovery and assurance

Recovery planning should define recovery time objective (RTO) and recovery point objective (RPO), protect backups with immutability controls, and validate restoration through a test. Cloud configuration alone is not proof of recoverability; a timed restore test and data-integrity check are needed. The postmortem maps systemic factors to corrective controls: dependency governance, least-privilege build identities, credential lifecycle, artifact provenance, immutable evidence, and tested recovery. Each action has an owner, target date, and proposed closure evidence.

The lab calls for ShipShield scan results, CTOScore before/after assessments, and AssuranceGraph control mappings. These external validations could not be verified in the available lab environment. Accordingly, this repository includes a manual control relationship diagram and explicitly marks scan and score exports as unavailable. The diagram is not represented as an AssuranceGraph export, and no readiness-score improvement or clean scan is claimed.

## Critical evaluation and next steps

The main lesson is that incident response is an evidence-driven process, not a checklist of intentions. A timeline and runbook establish accountability, but provider logs, preserved artifacts, cryptographic hashes, successful revocation tests, verified build provenance, security verdicts, and restore tests demonstrate whether controls worked. The next step is to repeat operational portions in a disposable environment with the dependency, cloud resources, and assessment services accessible. This would allow planned/not-performed entries to be replaced with verifiable evidence, RTO/RPO to be measured, readiness to be compared before and after, and corrective actions to be closed based on test results.
