# Credential Rotation and Trusted Rebuild Plan

**Related record:** GitHub Issue #1  
**Execution status:** Tabletop plan. No credentials were accessed, rotated, or revoked; no production artifact was rebuilt.

## Credential inventory

Assume credentials reachable by the compromised identity may be exposed until investigation proves otherwise. Inventory ownership, scope, last use, affected environments, and dependencies. Never copy secret values into this repository.

| Credential class | Required action | Status |
|---|---|---|
| API keys | Identify consumers, issue replacements, revoke old keys, verify rejection | Not executed |
| Signing keys / certificates | Identify signing material, rotate under controlled process, verify trust chain | Not executed |
| Access tokens / sessions | Identify OAuth, PAT, CI, cloud, and service tokens; revoke and reissue least-privilege credentials | Not executed |
| CI/CD secrets | Review repository, organization, environment, and runner secrets; replace exposed values | Not executed |
| Cloud credentials | Review IAM roles, access keys, workload identity, and federation; revoke exposed credentials | Not executed |
| Database/service secrets | Identify connection strings and service credentials; rotate centrally and validate consumers | Not executed |

## Rotation procedure

1. Complete evidence preservation and retain audit records.
2. Build a credential-to-owner, credential-to-service, and credential-to-environment inventory.
3. Prioritize high-privilege and externally reachable credentials.
4. Issue replacements through approved secret-management processes.
5. Update consumers and verify authentication with new credentials.
6. Revoke old keys, tokens, sessions, and certificates; verify rejection and check for fallback use.
7. Review Git history, build logs, artifacts, and configuration for leaked copies. Rewriting history does not make an exposed secret safe.
8. Record rotation time, approver, affected builds, environments, verification, and exceptions.

No real credentials were available or changed in this exercise.

## Affected builds and environments

The lab does not identify a dependency version, build ID, artifact digest, or deployment environment. Populate this table from authoritative CI and deployment records before a live rebuild.

| Build / artifact | Dependency version | Environment | Disposition |
|---|---|---|---|
| Unknown — investigation required | Unknown | Unknown | Treat as potentially affected; do not promote |

## Trusted rebuild — not default rollback

A previous release may contain the same compromised dependency. Do not assume rollback is safe.

1. Identify a reviewed, known-good source commit from before the compromise window.
2. Pin dependency versions and verify package provenance/checksums.
3. Remove the compromised dependency and update lockfiles through review.
4. Build in a clean, isolated CI environment with restricted secrets and ephemeral runners where possible.
5. Generate SLSA-aligned build provenance identifying source revision, builder, dependencies, and artifact digest.
6. Verify the attestation and digest before deployment; enforce provenance policy at release time.
7. Require successful tests, security checks, and independent approval before promotion.
8. Retain build logs, SBOM, provenance, test results, and artifact digest.

## Verification record

| Check | Required evidence | Status |
|---|---|---|
| Dependency version and source verified | Lockfile, package metadata, checksum/provenance | Not performed |
| Clean source build | CI run URL and commit SHA | Not performed |
| Tests and security checks green | CI job results | Not performed |
| SLSA provenance generated and verified | Attestation and verifier output | Not performed |
| Old credentials rejected | Identity-provider audit evidence | Not performed |
| Artifact approved for deployment | Change approval and digest | Not performed |

No green CI run, SLSA attestation, credential revocation, or rebuilt artifact is claimed.
