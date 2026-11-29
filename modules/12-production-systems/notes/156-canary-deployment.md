# Lesson 156 — Canary Deployment

## Objectives
Understand progressive production exposure, canary evaluation, weighted routing, and rollout decisions.

## Concept Summary
A canary deployment exposes a small share of real production traffic to a new version, evaluates its behavior against the stable version, and gradually increases exposure when evidence is satisfactory.

## Core Ideas

### Progressive rollout
1. Deploy the new version alongside the stable version.
2. Route a small traffic share to the canary (e.g. 5%).
3. Compare canary and stable behavior over a meaningful observation window.
4. Advance, pause, or abort based on evidence.
5. Gradually increase exposure until the rollout reaches 100%.

Percentages and observation windows depend on traffic volume and risk. A timer alone should not trigger advancement.

### Evaluation signals
- Error rate and failure types
- p95/p99 latency
- CPU and memory usage
- Dependency failures
- Business metrics such as checkout and payment success

Compare canary against a comparable stable baseline. Account for sample size, traffic mix, and observation windows; insufficient data is not proof of safety.

### Traffic routing
Weighted routing can be implemented at an ingress controller, API gateway, service mesh, load balancer, or deployment platform. A standard Kubernetes Service selector chooses matching Pods but does not natively split traffic by weights between Deployments.

### Production complications
- Sticky sessions can make request percentages differ from user exposure.
- Uneven traffic can make a canary sample unrepresentative.
- Shared databases, caches, and queues can retain canary side effects after traffic is moved away.
- Background workers and scheduled jobs need independent rollout controls.
- Low traffic can make automated analysis unreliable.

## Blue-Green vs Canary
- Blue-green prepares a replacement environment and switches traffic.
- Canary progressively increases exposure while evaluating real production behavior.
- Both strategies can be combined.

## Common Mistakes
- Advancing based only on elapsed time.
- Treating a small error-free sample as proof of safety.
- Looking only at infrastructure metrics while ignoring business outcomes.
- Assuming traffic percentages equal user percentages.
- Ignoring background workers and shared-state side effects.

## Key Takeaways
- Canary limits blast radius through progressive exposure.
- Advancement should be evidence-based.
- Compare stable and canary versions using technical and business signals.
- Routing, sessions, background work, and shared state require separate consideration.

## Reflection Questions
1. A canary has a 3x increase in payment failures. What should happen, and why might the overall error rate hide it?
2. Why is zero errors in five minutes insufficient evidence to advance?
3. Why can't a normal Kubernetes Service selector implement a 95/5 weighted split?
4. How can sticky sessions distort canary evaluation?
5. Why must background workers be controlled separately from HTTP traffic?
6. When would combining blue-green and canary be useful?

## Related Lessons
- L154 — CI/CD
- L155 — Blue-Green Deployment
- Kubernetes Services and Ingress
- Metrics and Distributed Tracing

## What's Next
L157 — Feature Flags.
