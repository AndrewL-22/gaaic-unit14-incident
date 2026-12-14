# Recovery Plan and Two-Cloud Comparison

**Status:** Architecture comparison and proposed targets only. No cloud backup policy was configured and no restore was executed.

## Proposed service objectives

For the exercise, assume a business-critical web service with a proposed **RTO of 4 hours** and **RPO of 15 minutes**. These are illustrative targets for analysis, not measured results or approved business requirements. A service owner must validate them against business impact and data-change rates.

- **RTO (recovery time objective):** maximum target duration to restore the service after disruption.
- **RPO (recovery point objective):** maximum target amount of data loss measured in time.

## AWS and Google Cloud comparison

| Requirement | AWS option | Google Cloud option | Configuration / validation required |
|---|---|---|---|
| Immutable object backups | Amazon S3 Object Lock in Governance or Compliance mode | Cloud Storage Bucket Lock with retention policy | Enable retention before incident; protect policy administration; test retention and deletion-denial behavior |
| Relational database point-in-time recovery | Amazon RDS automated backups and point-in-time restore | Cloud SQL automated backups and point-in-time recovery | Set backup retention and transaction-log/PITR settings; select a pre-compromise timestamp; test restore duration |
| NoSQL point-in-time recovery | DynamoDB point-in-time recovery (PITR) | No direct one-to-one equivalent assumed here; select a service-specific backup/recovery design | Validate recovery granularity, retention, and restore workflow for the chosen datastore |
| Recovery verification | Restore into isolated account/VPC and validate data/application | Restore into isolated project/VPC and validate data/application | Compare measured restore time with RTO and data timestamp with RPO |

## Restore sequence

1. Establish the compromise window and select a known-good restore point before it.
2. Confirm the backup is immutable and that the compromised identity cannot alter or delete it.
3. Restore into an isolated environment; do not expose it to production traffic yet.
4. Apply database point-in-time recovery to the selected timestamp.
5. Rebuild application components from trusted source and verified dependencies.
6. Run integrity checks, security scans, and functional tests.
7. Compare measured restoration duration and recovered data point against the proposed RTO/RPO.
8. Obtain incident commander and service-owner approval before controlled traffic restoration.

## Platform assessment

Both platforms provide primitives that can support immutable object retention and point-in-time database recovery, but neither meets an RTO/RPO automatically. Retention settings, database backup configuration, identity separation, network design, restore automation, capacity, and testing determine whether the targets are achievable.

For this scenario, no platform can honestly be declared the winner: no service workload, backup policy, data store, measured restore duration, or recovery point was provided. The next required step is a timed restore drill on both platforms (or the platform selected by the course environment), followed by evidence-based comparison.

## Verification record

| Metric | Target | AWS result | Google Cloud result |
|---|---|---|---|
| RTO | 4 hours (proposed) | Not measured | Not measured |
| RPO | 15 minutes (proposed) | Not measured | Not measured |
| Immutable backup policy | Enabled and tested | Not configured | Not configured |
| PITR restore | Successful to pre-compromise point | Not performed | Not performed |

No claim is made that either platform met the proposed targets.
