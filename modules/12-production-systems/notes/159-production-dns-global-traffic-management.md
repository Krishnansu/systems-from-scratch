# Lesson 159 — Production DNS and Global Traffic Management

## Objectives
Understand production DNS, CNAMEs, recursive resolution, GSLB, endpoint health, regional architectures, and DNS-based failover.

## Concept Summary
Global Traffic Management (GTM) directs users to suitable application regions using DNS responses, health checks, and routing policies. GSLB is a common implementation of this concept.

## Core Ideas

### Production DNS
- A maps a hostname to an IPv4 address; AAAA maps it to IPv6.
- CNAME aliases one hostname to another; it is not an HTTP redirect.
- NS records identify authoritative name servers and support DNS delegation.
- A production hostname may CNAME to a GTM-controlled hostname, whose DNS answers vary by policy.
- DNS records are maintained in authoritative DNS zones. Authoritative name servers provide the definitive answers for the zones they serve.
- Recursive resolvers find answers on behalf of clients and cache them according to TTL.

### Recursive DNS Resolution
A recursive resolver performs the lookup on behalf of the client. It may answer from its cache or discover the answer by querying DNS infrastructure.

Typical resolution flow:

```text
Client
  |
  v
Recursive Resolver
  |
  |-- Check cache
  |
  |-- Root DNS server
  |      |
  |      v
  |   TLD DNS server (.com)
  |      |
  |      v
  |   Authoritative DNS server (example.com)
  |      |
  |      v
  |   CNAME / A / AAAA answer
  |
  v
Return final IP address to client
```

- The resolver usually performs iterative queries: root servers refer it to TLD servers, and TLD servers refer it to the domain's authoritative name servers.
- The authoritative server returns the configured record for its zone.
- If the answer is a CNAME, the resolver follows the alias and resolves the target hostname too, potentially involving another DNS zone.
- The resolver returns the final address to the client and caches the result according to applicable TTLs.
- The resolver is not the source of the domain's DNS configuration; the authoritative DNS system is.

### DNS-based routing policies
- Geographic: select based on geographic signals, often derived from the resolver's location or EDNS Client Subnet when available. This may differ from the user's actual physical location.
- Latency-based: select an endpoint estimated to provide lower network latency. This is based on network measurements or provider estimates, not simply geographic distance.
- Weighted: distribute DNS answers according to configured weights.
- Priority/failover: prefer a primary endpoint and use a backup when unhealthy.
- Load-based: consider endpoint capacity/load when supported.
- DNS routing happens at resolution time, not necessarily per HTTP request. Cached answers can continue directing clients to an earlier endpoint.

### GSLB Components
- Endpoint registry: regional endpoint inventory.
- Health monitoring: evaluates endpoint eligibility.
- Policy engine: selects an endpoint using health and routing rules.
- DNS response: returns the selected endpoint address.
- Failover logic: excludes unhealthy endpoints and selects alternatives.

Health-check types:
- TCP: checks whether a port accepts connections.
- HTTP: checks an endpoint and expected response.
- Readiness: checks whether an instance or service is ready.
- Dependency-aware: checks critical dependencies required to serve traffic.
- Synthetic business checks: simulate important user workflows.

A process returning HTTP 200 does not guarantee that the region can serve customer traffic.

Health-check design trade-off:
- Include dependencies whose failure makes the region unable to serve essential traffic.
- Avoid treating every optional dependency failure as a reason to remove the entire region.
- Overly broad checks can trigger unnecessary failovers and cascading load on surviving regions.

### Routing and Health Layers
- GSLB decides which application region receives new connections.
- Regional load balancers distribute traffic among regional instances or clusters.
- Kubernetes Services select ready Pods.
- Service meshes can route between service versions/endpoints.
- These are separate layers with different health scopes.

### Active-Active vs Active-Passive

**Active-active traffic**
- Multiple regions serve application traffic simultaneously.
- Requests can be routed to different regions based on GTM policy.
- This does not imply that every region independently accepts database writes.

**Active-active data writes**
- Multiple database regions or replicas can independently accept writes.
- Changes must be replicated and reconciled across regions.
- Concurrent updates to the same record can create conflicts.
- The system needs an explicit consistency and conflict-resolution strategy.

**Important distinction:**
- Active-active traffic routing and active-active database writes are independent architectural choices.
- Multiple regions can serve traffic while routing all writes to one primary database (single-writer architecture).
- A multi-writer database can accept writes in multiple regions, but introduces additional consistency, replication, conflict-resolution, and split-brain challenges.
- Active-active does not automatically mean every region can safely write to the same data.

**Active-passive**
- One primary region serves normal traffic while a standby is prepared.
- Can simplify normal operation but requires tested standby capacity, promotion, and recovery procedures.

Neither model automatically solves database consistency or replication.

### Regional Failover
1. Health monitoring detects a regional failure.
2. GSLB marks the endpoint unhealthy.
3. New DNS answers exclude the failed endpoint.
4. Resolvers/clients refresh and connect to alternatives.
5. Monitor recovery and surviving-region capacity.

Important behavior:
- Existing connections are not migrated by DNS changes.
- Cached DNS answers can continue pointing to the failed region until expiry or refresh.
- DNS failover changes where future resolutions lead; it does not move application state or database writes.
- In active-active systems, the surviving region must have enough capacity to absorb additional traffic.
- In active-passive systems, standby promotion and data recovery may be required.
- Failback should be controlled: validate service health, replication state, capacity, and dependencies before restoring traffic. Gradually expose traffic and monitor behavior.

### TTL, RTO, and RPO
- TTL controls DNS answer caching duration; it influences but does not guarantee failover time.
- Lower TTL can reduce cache delay but increases DNS query volume and cannot force every client to refresh immediately.
- RTO: target maximum service recovery time.
- RPO: target maximum tolerable data loss, measured in time.
- Actual recovery depends on detection, DNS caching, client behavior, connection retries, capacity, and data recovery.

## Production Perspective
Plan for:
- Surviving-region capacity and traffic distribution.
- Session continuity and existing connections.
- Data replication lag and write ownership.
- Split-brain prevention and conflict resolution.
- Critical versus optional dependency health checks.
- DNS caching and client retry behavior.
- Synthetic validation, observability, and controlled failback.

A DNS change alone does not make a regional recovery successful. Traffic recovery and data recovery are separate concerns.

## Common Mistakes
- Treating CNAME as an HTTP redirect.
- Assuming GSLB is only a DNS record.
- Confusing recursive resolvers with authoritative DNS servers.
- Assuming DNS failover is instantaneous or per-request.
- Assuming geographic routing always uses the user's exact location.
- Treating process health as regional business health.
- Assuming active-active traffic means active-active database writes.
- Assuming active-active writes automatically provide safe multi-region consistency.
- Ignoring failover capacity, data replication, existing connections, and failback.

## Key Takeaways
- Recursive resolvers discover and cache DNS answers; authoritative servers provide the configured records.
- CNAME resolution can require resolving another hostname before returning the final IP.
- GSLB combines endpoint management, health checks, and routing policies.
- DNS responses can direct users to different application regions, but caching makes failover gradual and client-dependent.
- Active-active traffic and active-active database writes are different design decisions.
- Multi-region writes require explicit consistency and conflict-resolution strategies.
- Successful failover requires healthy dependencies, sufficient capacity, and safe data behavior.

## Reflection Questions
1. Explain CNAME-based GTM resolution and the recursive resolver's role.
2. Compare geographic and latency-based routing.
3. Explain why an HTTP 200 health check can miss a checkout dependency failure.
4. Compare active-active and active-passive, including data consistency challenges. Distinguish active-active traffic from active-active writes.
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
