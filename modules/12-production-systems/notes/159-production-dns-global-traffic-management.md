# Lesson 159 — Production DNS and Global Traffic Management

## Objectives
Understand production DNS, CNAMEs, GSLB, endpoint health, regional architectures, and DNS-based failover.

## Concept Summary
Global Traffic Management (GTM) directs users to suitable application regions using DNS responses, health checks, and routing policies. GSLB is a common implementation of this concept.

## Core Ideas

### Production DNS
- A maps a hostname to an IPv4 address; AAAA maps to IPv6.
- CNAME aliases one hostname to another; it is not an HTTP redirect.
- NS records identify authoritative name servers and support DNS delegation.
- A production hostname may CNAME to a GTM-controlled hostname, whose DNS answers vary by policy.
- Recursive resolvers query DNS infrastructure and cache answers according to TTL.

### DNS-based routing policies
- Geographic: select based on resolver/client geographic signals.
- Latency-based: select an endpoint estimated to provide lower network latency.
- Weighted: distribute DNS answers according to configured weights.
- Priority/failover: prefer a primary endpoint and use a backup when unhealthy.
- Load-based: consider endpoint capacity/load when supported.
- DNS routing happens at resolution time, not necessarily per HTTP request.

### GSLB components
- Endpoint registry: regional endpoint inventory.
- Health monitoring: evaluates endpoint eligibility.
- Policy engine: selects an endpoint using health and routing rules.
- DNS response: returns the selected endpoint address.
- Failover logic: excludes unhealthy endpoints and selects alternatives.
- Health checks can be TCP, HTTP, readiness, dependency-aware, or synthetic business checks. A process returning 200 does not guarantee the region can serve customer traffic.

### Routing and health layers
- GSLB decides which application region receives new connections.
- Regional load balancers distribute traffic among regional instances or clusters.
- Kubernetes Services select ready Pods.
- Service meshes can route between service versions/endpoints.
- These are separate layers with different health scopes.

### Active-active vs active-passive
- Active-active: multiple regions serve traffic simultaneously; improves utilization and regional availability but introduces data consistency, concurrent-write, replication, and failover-capacity challenges.
- Active-passive: one primary serves normal traffic while a standby is prepared; can simplify normal operation but requires tested standby capacity, promotion, and recovery procedures.
- Neither model automatically solves database consistency or replication.

### Regional failover
1. Health monitoring detects failure.
2. GSLB marks the endpoint unhealthy.
3. New DNS answers exclude the failed endpoint.
4. Resolvers/clients refresh and connect to alternatives.
5. Monitor recovery and surviving-region capacity.
- Existing connections are not migrated by DNS changes.
- Cached DNS answers can continue pointing to the failed region until expiry or refresh.
- Failback should be controlled: validate service, replication, capacity, and dependencies before restoring traffic.

### TTL, RTO, and RPO
- TTL controls DNS answer caching duration; it influences but does not guarantee failover time.
- Lower TTL can reduce cache delay but increases DNS query volume and cannot force every client to refresh immediately.
- RTO: target maximum service recovery time.
- RPO: target maximum tolerable data loss, measured in time.
- Actual recovery depends on detection, DNS caching, client behavior, connection retries, capacity, and data recovery.

## Production Perspective
Plan for surviving-region capacity, session continuity, replication lag, split-brain prevention, shared dependencies, synthetic validation, observability, and controlled failback. A DNS change alone does not make a regional recovery successful.

## Common Mistakes
- Treating CNAME as an HTTP redirect.
- Assuming GSLB is only a DNS record.
- Assuming DNS failover is instantaneous or per-request.
- Treating process health as regional business health.
- Assuming active-active automatically provides safe multi-region writes.
- Ignoring failover capacity, data replication, existing connections, and failback.

## Key Takeaways
- GSLB combines endpoint management, health checks, and routing policies.
- DNS responses can direct users to different application regions.
- DNS caching makes failover gradual and client-dependent.
- Active-active and active-passive have different operational and data trade-offs.
- Successful failover requires healthy dependencies, sufficient capacity, and safe data behavior.

## Reflection Questions
1. Explain CNAME-based GTM resolution and the recursive resolver's role.
2. Compare geographic and latency-based routing.
3. Explain why an HTTP 200 health check can miss a checkout dependency failure.
4. Compare active-active and active-passive, including data consistency challenges.
5. Explain cached DNS answers during failover and why lowering TTL is insufficient by itself.
6. Identify the conditions for successful failover and safe failback.

## Related Lessons
- L14 — DNS
- L31 — Reverse Proxy
- L121 — Kubernetes Service Discovery
- L155 — Blue-Green Deployment
- L156 — Canary Deployment
- L158 — CDN

## What's Next
L160 — Infrastructure as Code.
