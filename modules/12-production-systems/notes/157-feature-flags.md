# Lesson 157 — Feature Flags

## Objectives
Understand how feature flags decouple deployment from release, support controlled exposure, and introduce operational responsibilities.

## Concept Summary
A feature flag controls whether a code path executes without requiring another deployment. New code can be deployed to production while its functionality remains disabled or available only to selected users.

## Core Ideas

### Deployment vs release
- Deployment makes a version of the application available in an environment.
- Release makes a feature available to users.
- Feature flags allow these decisions to happen independently.

### Types of flags
- Release flags: control feature availability.
- Operational flags: disable risky functionality during incidents.
- Experiment flags: compare alternative experiences.
- Permission flags: control feature availability for selected user groups. They do not replace backend authorization.

### Evaluation architecture
A flag-management system stores definitions and targeting rules. An application SDK evaluates them using context such as user ID, region, or account type.

Evaluation approaches:
- Local: SDK evaluates cached configuration inside the application.
- Remote: application asks a flag service to evaluate the flag.
- Hybrid: local evaluation with refreshed configuration.

Local evaluation reduces per-request latency and network dependency, but configuration freshness becomes important.

### Percentage rollout
Use deterministic bucketing to keep assignment stable for a user:

```text
bucket = hash(user_id, flag_key) % 100

if bucket < rollout_percentage:
    enable_feature()
else:
    use_existing_feature()
```

Stable assignment avoids a user switching between experiences on successive requests. Targeting rules may also use user attributes and segments. Rule precedence must be explicit.

### Canary vs feature flags
- Canary controls which application version receives traffic.
- Feature flags control which behavior executes within an application version.
- They can be combined for independent control over version exposure and feature exposure.

## Production Perspective
- Configuration propagation depends on polling, streaming, and local caches.
- Define safe defaults when configuration is unavailable or stale.
- Record evaluated flag variations to support debugging and observability.
- Remove temporary flags after rollout to avoid permanent code-path complexity.
- Never use client-side flags as authorization; enforce permissions on the backend.

## Common Mistakes
- Treating a feature flag as a deployment or rollback mechanism.
- Randomly assigning users on every request.
- Assuming a percentage rollout means the same percentage of requests.
- Keeping temporary flags indefinitely.
- Assuming hiding a UI control protects its backend operation.

## Key Takeaways
- Feature flags decouple deployment from feature release.
- Deterministic targeting provides consistent user experiences.
- Configuration freshness, safe defaults, and observability matter in production.
- Flags create code-path and lifecycle complexity and should be managed deliberately.

## Reflection Questions
1. New checkout code is deployed but its flag is disabled. Is the feature released? Explain the distinction between deployment and release.
2. Why is deterministic user-based bucketing preferable to randomly choosing users on every request?
3. A flag is disabled in the management system, but one application instance continues using the old configuration. What could explain this, and how would you investigate it?
4. A team uses a feature flag to hide an admin operation from non-admin users. Why is this insufficient to secure the operation?
5. A feature has been enabled for 100% of users for several weeks. Why should the team consider removing its flag?
6. Give an example where combining canary deployment and feature flags provides more control than using either alone.

## Related Lessons
- L154 — CI/CD
- L155 — Blue-Green Deployment
- L156 — Canary Deployment
- L145 — Metrics

## What's Next
L158 — CDN.
