# Lesson 155 — Blue-Green Deployment

## Objectives
Understand blue-green deployment, traffic switching, rollback, Kubernetes implementation, and shared-state compatibility.

## Concept Summary
Blue-green deployment maintains two production-capable environments:
- Blue: currently active environment serving production traffic.
- Green: inactive environment where the new version is deployed and validated.

After validation, traffic is switched to Green. Blue is retained temporarily for fast rollback.

## Core Ideas

### Deployment flow
1. Blue serves production traffic.
2. Deploy the new immutable artifact to Green.
3. Validate Green using readiness checks, smoke tests, API tests, and business-level checks.
4. Switch the traffic router/load balancer to Green.
5. Monitor errors, latency, saturation, and business metrics.
6. Retain Blue during the rollback window; retire it after confidence is established.

### Traffic switching
The strategy is independent of the routing technology. Traffic can be switched through a load balancer, reverse proxy, gateway, cloud deployment slot, or Kubernetes Service selector.

In Kubernetes, Blue and Green Deployments use distinct labels. A stable Service selects one version:

```yaml
selector:
  app: bookstore
  version: blue
```

Changing `version: blue` to `version: green` changes the matching Pods. EndpointSlices are updated and the data plane propagates the new endpoints. This is not necessarily instantaneous; existing connections and in-flight requests may continue to the old Pods.

### Rollback
Switch traffic back to Blue while it is still running. This is generally faster than rebuilding or redeploying the old version.

Traffic rollback is not a complete system rollback. Database writes, external side effects, messages, and shared state may remain changed.

### Database compatibility
Blue and Green often share a database. Both versions must tolerate the schema and data formats during coexistence.

Use expand-and-contract:
1. Expand: add backward-compatible schema elements; retain old columns/interfaces.
2. Deploy compatible code that can handle old and new representations.
3. Backfill and validate data.
4. Switch traffic and observe.
5. Contract later: remove obsolete schema only after old code is no longer needed.

Also consider session formats, caches, message schemas, scheduled jobs, and duplicate external side effects.

## Production Perspective
- Readiness means an instance is eligible to receive traffic; it does not prove business correctness.
- Validate business workflows such as order creation and payment confirmation, not only process health.
- Monitor golden signals and business metrics after switching.
- Plan capacity for both environments; insufficient Green capacity can cause overload after cutover.
- Account for routing propagation, connection draining, and in-flight requests.
- DNS-based switching can be affected by caching and TTL behavior.
- Keep the old environment available for a defined rollback window.

## Blue-Green vs Other Strategies
- Blue-green: prepare a second environment and switch traffic.
- Rolling: gradually replace old instances with new instances.
- Canary: expose a small portion of traffic to the new version, evaluate it, and increase exposure gradually.

## Common Mistakes
- Assuming traffic rollback reverses database changes or external side effects.
- Removing the old environment immediately after cutover.
- Treating readiness checks as proof of business correctness.
- Ignoring compatibility between old and new application versions.
- Forgetting background jobs, sessions, caches, and message formats.
- Under-provisioning the new environment.

## Key Takeaways
- Blue-green provides a separately prepared environment and a fast traffic-switch rollback path.
- A stable routing layer hides environment changes from clients.
- Routing propagation and existing connections mean cutover is not always instantaneous.
- Shared state and database compatibility are the difficult parts of safe rollback.
- Expand-and-contract migrations preserve compatibility during coexistence.

## Reflection Questions
1. Why does blue-green reduce deployment risk, and what does it not protect against?
2. How does a Kubernetes Service selector switch traffic? What happens to existing connections?
3. Why might readiness checks miss a payment-confirmation failure? What validation and observability would help?
4. Why is dropping an old database column dangerous, and how does expand-and-contract help?
5. Can users still experience incorrect data or side effects after switching back to Blue? Give examples.
6. If peak traffic needs 10 replicas, what capacity should be planned for blue-green deployment, and what if Green is under-provisioned?

## Related Lessons
- Kubernetes Deployments and Services
- Health Checks and Probes
- CI/CD
- Database Transactions and Migrations
- Observability: Metrics, Logs, and Tracing

## What's Next
Lesson 156 — Canary Deployment.
