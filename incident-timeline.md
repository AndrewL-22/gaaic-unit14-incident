# Incident Timeline — Compromised Dependency

**Course:** CPS 5981 Unit 14  
**Incident:** Compromised Dependency  
**Severity:** SEV-1 (scenario classification)  
**Declared:** 2026-12-13 21:01:34 EST  
**Commander:** AndrewL-22  
**Status:** Tabletop exercise; no real compromise or production action is asserted.

## Declaration and roles

GitHub Issue #1 was opened at minute zero. SEV-1 is used because the lab scenario describes a confirmed compromise requiring immediate response and updates every 30 minutes.

As a solo participant, AndrewL-22 fills all four roles:

| Role | Assignment | Responsibility |
|---|---|---|
| Incident Commander | AndrewL-22 | Coordinates priorities and decisions |
| Communications Lead | AndrewL-22 | Maintains stakeholder updates |
| Operations / Investigation | AndrewL-22 | Documents scope and technical response |
| Scribe | AndrewL-22 | Maintains timeline and evidence references |

In a real incident, these responsibilities should be separated when staffing permits.

## Preserve-first rule

**No remediation or eradication until system state, relevant logs, and available evidence have been preserved and integrity recorded.**

## Timeline

| Time (EST) | Event | Owner | Status |
|---|---|---|---|
| 2026-12-13 21:01:34 | Minute zero: SEV-1 exercise incident declared; Issue #1 opened | AndrewL-22 | Complete |
| 2026-12-13 21:01:34 | Commander, Comms, Operations, and Scribe assigned | AndrewL-22 | Complete |
| Pending | Identify dependency, versions, builds, and affected environments | AndrewL-22 | Not verified |
| Pending | Containment and evidence preservation | AndrewL-22 | Documented only |
| Pending | Credential rotation and revocation | AndrewL-22 | Documented only |
| Pending | Trusted rebuild and provenance verification | AndrewL-22 | Not performed |
| Pending | Clean scan and recovery assessment | AndrewL-22 | External results unavailable |
| Pending | Restore validation and postmortem closure | AndrewL-22 | Not performed |

## Decision log

1. Treat the compromise as confirmed within the lab scenario only.
2. Preserve evidence before destructive remediation.
3. Do not alter real identities, tokens, hosts, cloud resources, or production services.
4. Report unavailable validations as not performed rather than claiming success.

## 30-minute update template

- Update time:
- Severity / status:
- Confirmed facts:
- Unknowns / scope:
- Actions completed and evidence:
- Planned actions, owner, and due time:
- Risks / decisions needed:
- Next update:
