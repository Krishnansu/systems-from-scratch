# Lesson 161 — Cloud Architecture

## Objectives
Understand cloud regions, availability zones, networking, compute, storage, managed services, and high-availability architecture.

## Concept Summary
Cloud architecture combines networking, compute, storage, managed services, and traffic management to meet availability, scalability, security, performance, and recovery requirements.

## Core Ideas

### Regions and Availability Zones
- Region: geographically separate cloud location containing multiple availability zones.
- Availability Zone (AZ): isolated infrastructure failure domain within a region.
- Multiple servers in one AZ protect against instance failures; multiple AZs protect against many AZ-level failures; multiple regions provide geographic resilience.
- AZ redundancy does not protect against a complete regional outage.

### Cloud Networking
- VPC: isolated logical network.
- Subnet: IP range within a VPC, associated with an AZ in common AWS VPC designs.
- Public subnet: route table provides a path to an Internet Gateway; public reachability also depends on addressing and security rules.
- Private subnet: no direct public ingress route; outbound internet access can use NAT.
- Route table: determines packet forwarding destinations.
- Internet Gateway: enables eligible VPC resources to communicate with the internet.
- NAT Gateway: enables private resources to initiate outbound internet connections.
- Security Group: stateful traffic filtering.
- Network ACL: stateless subnet-level filtering.

Typical layout:

```text
VPC
+-- Public Subnets
|   +-- Internet-facing Load Balancer
+-- Private Application Subnets
|   +-- Kubernetes / VMs
+-- Private Data Subnets
    +-- Managed Database
```

### Compute
- VMs: control over OS and runtime, with greater operational responsibility.
- Containers/Kubernetes: package and orchestrate application workloads; cluster and workload operations remain responsibilities of the platform team.
- Serverless: provider manages more of the underlying execution infrastructure; developers manage code, configuration, triggers, and execution behavior.
- Serverless does not mean servers do not exist.

### Storage
- Object: images, documents, backups, and static assets.
- Block: disk-like storage attached to compute instances.
- File: shared filesystem access.
- Database storage: application data managed through database-specific interfaces and guarantees.

### Managed Services
- Provider operates significant portions of the underlying infrastructure.
- Managed databases may offer backups, patching, replication, and failover capabilities.
- Application teams still own schema, query performance, access, connection management, recovery objectives, and configuration.
- Managed does not mean maintenance-free.

### High Availability
- Load balancer distributes traffic across healthy instances.
- Health checks remove unhealthy targets from new traffic.
- Multi-AZ deployment reduces dependence on one AZ.
- Autoscaling adjusts capacity as demand changes.
- Database HA protects the stateful tier.
- Availability depends on the complete request path and its dependencies, not just application instances.

### Stateless and Stateful Components
- Stateless application instances can handle requests independently and are easier to replace or scale horizontally.
- Stateful components include databases, persistent volumes, and message brokers; they need explicit persistence, replication, consistency, backup, and recovery strategies.
- Keep application instances replaceable while placing durable state in appropriate storage systems.

### Multi-AZ vs Multi-Region
- Multi-AZ: resilience within one region; generally simpler networking and data management.
- Multi-region: can protect against regional outages and reduce geographic latency, but adds replication, consistency, failover, and operational complexity.
- Multi-region is not automatically better; choose based on business requirements.

### Shared Responsibility
- Cloud provider secures the underlying cloud infrastructure.
- Customers remain responsible for areas such as identity permissions, application security, data handling, and service configuration.
- Exact boundaries depend on the service model.

## Practical Example
An e-commerce system can use DNS and a public load balancer for ingress, private Kubernetes workloads across multiple AZs, a private managed database with HA, object storage for product images, and a CDN for efficient delivery. Terraform provisions the underlying infrastructure.

## Production Perspective
- Identify failure domains and critical dependencies.
- Spread application capacity across AZs and ensure surviving capacity is sufficient.
- Keep databases and internal services off public ingress paths.
- Design database HA independently from application HA.
- Define availability, scalability, security, durability, RTO/RPO, and cost requirements before choosing services.
- Distinguish high availability from disaster recovery.

## Common Mistakes
- Assuming multiple instances in one AZ provide AZ resilience.
- Treating private subnets as having no possible internet access.
- Assuming managed services eliminate operational responsibility.
- Confusing multi-AZ with multi-region.
- Assuming autoscaling solves every capacity or availability failure.
- Assuming multi-region deployment automatically guarantees disaster recovery.

## Key Takeaways
- Regions provide geographic isolation; AZs provide isolation within a region.
- VPCs and subnets establish network boundaries.
- Public entry points should be separated from private application and data tiers.
- Compute options include VMs, containers/Kubernetes, and serverless.
- Object, block, and file storage solve different problems.
- High availability is an end-to-end property involving compute, networking, and stateful dependencies.
- Multi-AZ and multi-region address different failure domains.
- Terraform provisions infrastructure; architecture requirements determine what should be provisioned.

## Reflection Questions
1. Explain the difference between a cloud region and an availability zone. What failures does each protect against?
2. Explain VPC, public/private subnets, route tables, Internet Gateway, and NAT Gateway. How would you expose a load balancer while keeping application instances private?
3. Compare VMs, Kubernetes, and serverless from an operational responsibility perspective.
4. Compare object, block, and file storage. Give one appropriate use case for each.
5. Design a multi-AZ architecture for a backend. Explain how load balancing, health checks, autoscaling, and database HA work together.
6. Compare multi-AZ and multi-region architectures. Why doesn't deploying the application in two regions automatically guarantee successful disaster recovery?

## Related Lessons
- L14 — DNS
- L31 — Reverse Proxy and Load Balancing
- L105–L120 — Kubernetes Architecture and Operations
- L121 — Service Discovery
- L159 — Production DNS and Global Traffic Management
- L160 — Infrastructure as Code

## What's Next
L162 — Disaster Recovery.
