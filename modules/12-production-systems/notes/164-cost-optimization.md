# Lesson 164 — Cost Optimization

## Objectives
Understand how to reduce infrastructure costs while preserving reliability, performance, and security.

## Concept Summary
Cost optimization means matching infrastructure spending to workload requirements and business value. It is a continuous engineering activity, not simply reducing the cloud bill.

## Core Ideas

### Cost Drivers
- **Compute:** Instance/container size, utilization, runtime, replicas.
- **Storage:** Capacity, performance tier, retention, backups, snapshots.
- **Network:** Internet egress, cross-region traffic, data transfer.
- **Database:** Instance size, storage, IOPS, replicas, query efficiency.
- **Observability:** Telemetry ingestion, cardinality, retention.
- **Managed services:** Requests, throughput, provisioned capacity.

### Rightsizing and Capacity
- Match provisioned resources to actual workload requirements.
- Evaluate peaks, bursts, memory, CPU throttling, latency, queues, and SLOs—not only average utilization.
- Preserve spare capacity needed for traffic spikes and failure recovery.
- Kubernetes: requests influence scheduling; limits constrain consumption; HPA scales Pods; Cluster Autoscaler adjusts nodes.


### Capacity and Pricing Strategies

Cloud providers offer different pricing models based on how predictable and interruptible your workload is.

#### 1. On-Demand
- Pay for compute based on actual usage, without a long-term commitment.
- Flexible, but generally more expensive per unit.
- Best for unpredictable workloads, experiments, and short-lived capacity.

#### 2. Reserved Capacity / Savings Plans
- Commit to a certain level of resource usage or spending for a fixed term (e.g., 1 or 3 years) in exchange for discounted pricing.
- Suitable for workloads with a predictable, continuously running baseline.
- Trade-off: You may still pay for the committed amount even when actual usage is lower, depending on the pricing model.

**Example:**
- On-demand compute costs ₹100/hour.
- A commitment may reduce the effective rate to ₹70/hour.
- If the workload consistently needs that capacity, the commitment saves money.
- If the workload stops or uses much less capacity, the commitment can become wasteful.

#### 3. Spot / Preemptible Instances
- Providers offer unused compute capacity at significantly discounted prices.
- The provider can reclaim this capacity with short notice when it is needed elsewhere.
- Best for workloads that can tolerate interruption and resume or retry elsewhere.

**Example — Background Job Workers:**

Imagine a system processing 10,000 independent image-processing jobs:
1. Jobs are stored in a durable queue.
2. Spot instances pick up jobs and process them.
3. If an instance is reclaimed, unfinished work becomes available for retry.
4. Another worker picks up the job and continues processing.

The application must support retries, checkpointing where useful, and safe handling of duplicate execution.

**Good use cases:** Batch processing, data processing, CI jobs, and fault-tolerant background workers.

**Poor use cases:** Critical workloads that require uninterrupted capacity and have no fallback.

#### 4. Autoscaling
- Automatically adds or removes capacity based on workload demand.
- Useful when traffic varies over time.
- Configure minimum and maximum capacity, scaling signals, and cooldown/stabilization behavior.

#### Combining Pricing Models

A practical production strategy can combine all these approaches:

- **Reserved capacity:** Cover predictable baseline demand.
- **Autoscaling with on-demand capacity:** Handle traffic spikes.
- **Spot instances:** Run interruptible background or batch workloads cheaply.

The key is to match the pricing model to workload predictability and interruption tolerance.


### Storage and Network Optimization
- Use lifecycle policies and appropriate storage tiers for infrequently accessed data.
- Set retention for logs, backups, and snapshots; remove unnecessary copies safely.
- Consider retrieval latency and charges when selecting cheaper storage tiers.
- Reduce unnecessary cross-region transfers and keep communicating services close where appropriate.
- Use CDNs for cacheable content; evaluate cache hit ratio and origin traffic.
- Compression can reduce transfer costs but consumes compute.

### Unit Economics
Measure infrastructure cost against business outcomes:
- Cost per successful request, order, active customer, GB processed, or job.
- Cost per request = total infrastructure cost / successful requests.
- Total spending can increase while cost per unit decreases if business volume grows faster.

### FinOps
FinOps aligns engineering, finance, and business teams around cloud cost visibility and accountability.
- Tag resources by team, service, environment, and owner.
- Allocate costs to services and teams.
- Use budgets, alerts, dashboards, and anomaly detection.
- Review idle/oversized resources and measure optimization outcomes.
- Investigate cost increases by resource and usage change before downsizing.

## Production Perspective
For a sudden cost increase, investigate compute scaling, database query/I/O changes, network egress, cache misses, telemetry ingestion, storage accumulation, and unusual traffic. Validate latency, errors, throughput, and recovery capacity after changes. Cost reductions must not violate reliability, security, or recovery objectives.

## Common Mistakes
- Treating lower spend as proof of better architecture.
- Sizing from average CPU alone.
- Assuming autoscaling automatically minimizes cost.
- Using Spot capacity for workloads that cannot tolerate interruption.
- Removing backups or replicas without checking recovery requirements.
- Assuming managed services are always cheaper than self-managed alternatives.

## Key Takeaways
- Optimize cost while preserving performance, reliability, and security.
- Right-size using workload behavior and failure capacity.
- Match pricing models to workload predictability and interruption tolerance.
- Manage storage retention and network egress deliberately.
- Measure cost per business outcome, not only total spend.
- Make cost visible and continuously manageable through FinOps.

## Hands-on Exercise
An e-commerce platform's monthly cloud bill increases by 40%, while successful order volume increases by only 5%. Explain how to investigate compute, database, network, storage, and observability costs; propose optimizations; and describe how to verify that performance and availability remain healthy.

## Reflection Questions
1. What is rightsizing? Why is average CPU utilization alone insufficient for deciding whether to downsize a production service?
2. Compare autoscaling, reserved capacity/Savings Plans, and Spot instances. When would you use each?
3. How would you reduce storage costs without compromising backup and disaster recovery requirements?
4. Why can network egress become a significant cloud cost? How can a CDN help?
5. Explain unit economics using cost per request or cost per order. Why can total cloud spend increase while infrastructure efficiency improves?
6. What is FinOps? How would resource tagging, budgets, and alerts help an engineering team control cloud spending?

## Related Lessons
- L145 — Metrics
- L149 — Grafana
- L158 — CDN
- L160 — Infrastructure as Code
- L161 — Cloud Architecture
- L162 — Disaster Recovery
- L163 — Security Fundamentals

## What's Next
Module 12 — Production Systems is complete. Review the roadmap to choose the next learning area.
