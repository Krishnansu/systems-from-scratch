# Lesson 162 — Disaster Recovery

## Objectives
Understand recovery objectives, data protection mechanisms, DR strategies, failover/failback, and recovery testing.

## Concept Summary
Disaster Recovery (DR) restores service and data after a major disruption that cannot be handled by ordinary high-availability mechanisms.

## Core Ideas

### Recovery Objectives
- **RTO (Recovery Time Objective):** Maximum acceptable time to restore service.
- **RPO (Recovery Point Objective):** Maximum acceptable data loss, expressed as time.
- These are business targets; architecture and exercises must demonstrate they are achievable.

### Data Protection
- **Backup:** Independent recoverable copy of data; restore takes time and may not contain the latest changes.
- **Replication:** Copies changes to another system/location; can also replicate corruption or accidental deletion.
- **Snapshot:** Point-in-time storage capture; may depend on the original storage system/provider.
- Use appropriate frequency, retention, consistency, isolation, immutability, and restore validation.
- Database backups plus transaction logs/PITR can support recovery to a specific point within the retention window.
- Replication is not a replacement for independent backups.

### DR Strategies
| Strategy | Design | Trade-off |
|---|---|---|
| Backup and restore | Build/provision infrastructure and restore data during recovery | Lowest standby cost; slowest recovery |
| Pilot light | Keep critical foundational components running; scale/deploy during recovery | Lower cost; moderate recovery time |
| Warm standby | Maintain a smaller functional environment with replicated data | Faster recovery; ongoing standby cost |
| Multi-site active-active | Multiple regions actively serve traffic | Fast potential recovery; highest complexity and cost |
- Select based on business RTO/RPO, impact, cost, and operational capability.

### Failover and Failback
- **Failover:** Move service to a recovery environment.
- **Failback:** Return service to the original or rebuilt primary environment.
- Safe failover: detect/declare incident, assess primary, fence old primary when needed, promote/restore data, bring up dependencies, validate, redirect traffic.
- Failback requires data reconciliation, controlled replication direction, validation, and deliberate traffic switching.
- Fencing prevents both environments from accepting conflicting writes (split-brain).

### End-to-End Recovery
Recovery may require databases, object/file storage, secrets, IAM, DNS, certificates, message brokers, scheduled jobs, external integrations, deployment artifacts, infrastructure definitions, and runbooks.
- Infrastructure as Code helps rebuild infrastructure but does not restore data or prove application correctness.
- Recovering application compute alone is not successful DR.

### Testing
- Backup restore tests validate recoverability.
- Tabletop exercises validate decisions and roles.
- Component tests validate individual services.
- Regional failover and failback exercises validate end-to-end recovery.
- Measure actual recovery time and data loss against RTO/RPO; record gaps and update runbooks.

## Practical Example
A platform has workloads across two AZs in Region A, a managed database, object storage, and a warm standby in Region B. A regional outage requires promoting or restoring the Region B database, recovering dependencies, validating the application, and redirecting traffic.

## Production Perspective
- Treat DR as a business and operational capability, not just infrastructure configuration.
- Keep backups isolated and preferably immutable.
- Validate replication lag and data consistency before promotion.
- Prevent the old primary from accepting writes during failover.
- Test the complete request path and practice failback.

## Common Mistakes
- Treating replication as backup.
- Assuming multi-AZ protects against regional outages.
- Assuming an existing backup is necessarily restorable.
- Treating failover as DNS switching alone.
- Assuming IaC restores application data.
- Relying on an untested DR document.

## Key Takeaways
- RTO is the recovery-time target; RPO is the data-loss target.
- Backups, replication, and snapshots have different purposes.
- DR strategies trade recovery speed against cost and complexity.
- Failover and failback require data and dependency coordination.
- DR must cover the whole system and be validated through exercises.

## Reflection Questions
1. Explain RTO and RPO. What do targets of 45 minutes RTO and 10 minutes RPO require?
2. Compare backups, replication, and snapshots. Why can replication not replace backups?
3. Compare backup-and-restore, pilot-light, and warm-standby strategies.
4. Walk through a safe regional failover. Why is fencing the old primary important?
5. Why is database restoration insufficient if secrets, DNS, or the message broker are unavailable?
6. How would you validate that a DR plan meets its RTO and RPO?

## Related Lessons
- L105–L120 — Kubernetes Architecture and Operations
- L143 — Saga Pattern
- L147 — Health Checks
- L159 — Production DNS and Global Traffic Management
- L160 — Infrastructure as Code
- L161 — Cloud Architecture

## What's Next
L163 — Security Fundamentals.
