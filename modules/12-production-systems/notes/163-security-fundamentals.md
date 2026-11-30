# Lesson 163 — Security Fundamentals

## Objectives
Understand how to reason about and apply security across production applications, infrastructure, and delivery pipelines.

## Concept Summary
Production security protects systems and data through multiple independent controls. It starts with identifying assets, threats, and trust boundaries, then applies least privilege, defense in depth, secure defaults, and continuous monitoring.

## Core Ideas

### CIA Triad
- **Confidentiality:** Prevent unauthorized information access.
- **Integrity:** Prevent unauthorized data or system modification.
- **Availability:** Keep systems accessible and resilient.

### Threat Modeling
Identify assets, actors, entry points, trust boundaries, threats, and impact before choosing controls.
- **STRIDE:** Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege.
- Apply it to user-to-API, service-to-service, CI/CD-to-cloud, and application-to-data-store boundaries.

### Security Principles
- **Least privilege:** Give each identity only the permissions it needs, for the required duration.
- **Defense in depth:** Combine independent controls so one failure does not expose everything.
- **Secure by default:** Deny unless explicitly allowed; disable unnecessary access and services.
- **Minimize attack surface:** Reduce exposed endpoints, ports, dependencies, permissions, and admin interfaces.
- **Assume breach:** Limit blast radius, monitor suspicious activity, and make credential revocation possible.

### Data and Secrets
- Protect data in transit with TLS (mTLS can authenticate both service endpoints).
- Encrypt data at rest, including databases, disks, backups, and object storage.
- Encryption does not replace access control; protect data exposed through memory, logs, and error messages.
- Store secrets in a secrets manager; never commit them or bake them into images.
- Prefer short-lived credentials/workload identity, restrict retrieval, rotate and revoke secrets, and never log them.

### Application and API Security
- Broken access control: enforce ownership and permissions server-side for each operation.
- Injection: use parameterized queries and safe APIs; do not construct executable commands from untrusted input.
- Validate type, format, length, range, and business constraints at server boundaries.
- SSRF: restrict outbound destinations and validate addresses and redirects.
- Prevent sensitive-data exposure and resource abuse using minimal responses, safe errors, rate limits, quotas, size limits, timeouts, and concurrency controls.
- Authentication establishes identity; authorization decides what that identity may do.

### Supply Chain and Infrastructure
- Pin/review dependencies; scan source, dependencies, images, and infrastructure configuration.
- Use trusted registries and verify artifacts where supported.
- Protect pipeline definitions, build identities, signing credentials, and artifact registries.
- Apply least-privilege IAM, restrictive Kubernetes RBAC/network policies, private networking, and audit logging.
- A compromised build pipeline can produce malicious artifacts that appear to be legitimate releases.

### Vulnerability Management and Incident Response
- Lifecycle: discover → assess exploitability/exposure/impact → prioritize → remediate → verify → monitor.
- Incident response: detect → triage → contain → eradicate → recover → learn.
- Containment may include revoking credentials, isolating workloads, or blocking malicious traffic.
- Preserve relevant evidence and logs; investigate impact, not just the initial vulnerability.

## Practical Example
Secure an e-commerce order API using controlled public ingress, private workloads and database, workload identity, scoped database permissions, server-side order ownership checks, managed secrets, dependency/image scanning, audit logs, rate limits, and security alerts.

## Production Perspective
Security is an end-to-end property. A firewall, encryption, vulnerability scan, or authentication mechanism alone cannot secure a system. Controls must cover identities, application logic, data, infrastructure, delivery pipelines, and operations.

## Common Mistakes
- Treating a firewall or private network as complete security.
- Assuming encryption replaces access control.
- Trusting internal services automatically.
- Treating a clean vulnerability scan as proof of security.
- Rotating a leaked secret without investigating its use or fixing the exposure path.
- Treating security as solely the security team's responsibility.

## Key Takeaways
- Model assets, threats, and trust boundaries before choosing controls.
- Apply least privilege, defense in depth, secure defaults, and attack-surface reduction.
- Protect data and credentials throughout their lifecycle.
- Enforce authorization and validate untrusted input server-side.
- Secure the software supply chain and infrastructure.
- Make vulnerability management and incident response continuous processes.

## Reflection Questions
1. Explain the CIA triad with one production example for each principle.
2. What is threat modeling? Explain how STRIDE helps identify threats in an API-based system.
3. Explain least privilege, defense in depth, and secure-by-default. How would you apply them to a Kubernetes-based backend?
4. A database is encrypted at rest, but an application service has unrestricted read access. Is the data adequately protected? Explain.
5. A user can access another user's order by changing an order ID in the API request. Identify the vulnerability and explain the correct fix.
6. A production secret is accidentally committed to a public repository. Explain the response and the preventive controls you would introduce.

## Related Lessons
- L044 — Authentication and Authorization
- L069 — TLS Fundamentals
- L119 — Kubernetes RBAC and Workload Identity
- L120 — Kubernetes Network Policies
- L154 — CI/CD
- L160 — Infrastructure as Code
- L161 — Cloud Architecture

## What's Next
L164 — Cost Optimization.
