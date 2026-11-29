# Lesson 155 — Blue-Green Deployment Commands Reference

These commands assume a Kubernetes context where Blue and Green Deployments already exist and Pods carry labels `app=bookstore` and `version=blue|green`. Review the namespace and cluster context before changing traffic.

## Inspect the environments

```bash
kubectl get deployments -l app=bookstore
kubectl get pods -l app=bookstore --show-labels
kubectl get service bookstore -o yaml
kubectl get endpointslices -l kubernetes.io/service-name=bookstore
```

Check rollout readiness:

```bash
kubectl rollout status deployment/bookstore-blue
kubectl rollout status deployment/bookstore-green
```

## Switch traffic to Green

Inspect the current Service selector first, then patch it:

```bash
kubectl patch service bookstore --type merge \
  -p '{"spec":{"selector":{"app":"bookstore","version":"green"}}}'
```

Verify the selector and matching endpoints:

```bash
kubectl get service bookstore -o yaml
kubectl get endpointslices -l kubernetes.io/service-name=bookstore -o wide
```

## Roll back to Blue

```bash
kubectl patch service bookstore --type merge \
  -p '{"spec":{"selector":{"app":"bookstore","version":"blue"}}}'
```

Verify the Service selector and EndpointSlices again. Allow for endpoint and data-plane propagation; existing connections may not move immediately.

## Inspect health and recent failures

```bash
kubectl get pods -l app=bookstore -o wide
kubectl describe deployment bookstore-green
kubectl get events --sort-by=.lastTimestamp
kubectl logs deployment/bookstore-green --since=15m
```

## Safety notes
- Confirm the active Kubernetes context and namespace before patching.
- Ensure both Deployments have the expected labels and sufficient ready replicas.
- A selector change affects new endpoint selection; it does not undo database writes or external side effects.
- Do not delete Blue until the rollback window has ended and the release is stable.
- These commands change cluster state. Use a disposable cluster for practice and restore the original selector after the exercise.
