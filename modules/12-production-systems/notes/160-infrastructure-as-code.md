# Lesson 160 — Infrastructure as Code (IaC)

## Objectives
Understand IaC, declarative vs imperative management, Terraform architecture, state, drift, idempotency, and production workflows.

## Concept Summary
Infrastructure as Code manages infrastructure through version-controlled configuration rather than manual provisioning. Terraform is a popular declarative IaC tool that compares desired configuration with tracked and observed infrastructure, generates a plan, and applies approved changes.

## Core Ideas

### Why IaC?
- Reproducibility: recreate infrastructure consistently.
- Consistency: reduce differences between environments.
- Auditability: review and track infrastructure changes through Git.
- Recovery: recreate resources from configuration.
- Automation: integrate provisioning into CI/CD.

### Declarative vs Imperative
- Imperative: specify the steps required to create infrastructure.
- Declarative: specify the desired infrastructure; the tool determines required operations.
- Terraform is primarily declarative and builds a dependency graph to determine execution order.

### Terraform Building Blocks
- Provider: plugin connecting Terraform to a platform/API (AWS, Azure, GCP, Kubernetes).
- Resource: infrastructure object Terraform creates and manages.
- Data source: reads information about existing infrastructure without managing its lifecycle.
- Variable: configurable input to make definitions reusable.
- Output: exposes useful information from managed resources.
- Module: reusable collection of infrastructure configuration.

Example:

```hcl
provider "aws" {
  region = "ap-south-1"
}

variable "instance_type" {
  default = "t3.micro"
}

resource "aws_instance" "app" {
  ami           = "ami-123456"
  instance_type = var.instance_type
}

output "instance_ip" {
  value = aws_instance.app.public_ip
}
```

### Terraform Lifecycle
1. Write `.tf` configuration describing desired infrastructure.
2. `terraform init`: initialize working directory, providers, modules, and backend.
3. `terraform validate`: check configuration validity.
4. `terraform plan`: compare configuration, state, and observed infrastructure; generate proposed changes.
5. Review the plan, especially replacements and deletions.
6. `terraform apply`: execute approved changes through provider APIs.
7. Terraform updates state to track managed resources.

Other commands:
- `terraform fmt`: format configuration.
- `terraform show`: inspect state or a saved plan.
- `terraform output`: display outputs.
- `terraform destroy`: destroy managed infrastructure; destructive and requires careful authorization/review.

### Terraform State
- Usually stored in `terraform.tfstate` for local usage.
- Maps Terraform resource addresses to real infrastructure objects and stores attributes needed for management.
- It is not merely a copy of the configuration or the infrastructure itself.
- Remote backends support team workflows and CI/CD (e.g. S3, Azure Blob, GCS, Terraform Cloud).
- Production state needs access control, encryption, versioning/recovery, and locking where supported.
- State may contain passwords, tokens, and other sensitive values. Treat it as sensitive data; marking a variable sensitive does not guarantee the value is absent from state.

### Drift Detection
- Drift is a difference between declared configuration and actual infrastructure, often caused by manual changes.
- Terraform refreshes observed resource information during planning and can propose changes to reconcile infrastructure with configuration.
- Drift detection proposes changes; `apply` is required to execute them.
- Prefer managing infrastructure changes through IaC rather than manual console edits.

### Idempotency and Dependencies
- Idempotency: repeating an operation should produce the same intended result rather than duplicate resources.
- Terraform aims to converge infrastructure towards declared configuration.
- External changes, provider behavior, and changing inputs can still produce new changes or errors.
- Terraform builds a dependency graph from resource references and executes operations in a valid order; independent operations may run in parallel.
- Use `depends_on` when a dependency cannot be inferred from references.

### IaC in CI/CD
Typical workflow:

```text
Pull Request
  -> fmt / validate / security checks
  -> terraform plan
  -> review and approval
  -> terraform apply
  -> infrastructure verification
  -> application deployment
```

Production practices:
- Review plans before applying, especially in production.
- Use approval gates for sensitive environments.
- Use controlled identities and short-lived credentials where possible.
- Do not hardcode secrets in configuration.
- Use remote state with appropriate access controls and locking.
- Separate environments and state boundaries carefully.
- Pin and review provider/module versions.
- Treat saved plans as sensitive artifacts and validate them against the current workflow/infrastructure before use.

### IaC vs Configuration Management vs Orchestration
- IaC (Terraform): provisions infrastructure such as VPCs, VMs, databases, and clusters.
- Configuration management (Ansible, Chef, Puppet): configures machines and installed software.
- Container orchestration (Kubernetes): deploys and manages containerized workloads.
- These tools complement each other in a production lifecycle.

## Practical Example
A team uses reusable Terraform modules to provision development, staging, and production environments. The same VPC and compute definitions are reused with different variables for capacity, availability, and configuration. Changes are reviewed through pull requests and applied through controlled CI/CD workflows.

## Production Perspective
- Protect remote state as sensitive data.
- Prevent concurrent state modifications using locking where supported.
- Review destructive plans and resource replacements.
- Minimize manual infrastructure changes to avoid drift.
- Use least-privilege cloud identities and secure credential handling.
- Separate environment state and approval boundaries.
- Validate infrastructure changes before application deployment.

## Common Mistakes
- Treating Terraform state as the actual infrastructure.
- Assuming Terraform automatically fixes drift without apply.
- Assuming sensitive variables are never stored in state.
- Assuming declarative configuration makes execution order irrelevant.
- Applying plans without reviewing replacements or deletions.
- Treating Terraform as a replacement for Kubernetes or configuration management.

## Key Takeaways
- IaC makes infrastructure reproducible, reviewable, and automatable.
- Terraform is primarily declarative: describe desired state and let Terraform calculate changes.
- Providers connect to platforms; resources represent managed infrastructure.
- State maps Terraform configuration to real infrastructure.
- Drift is a difference between declared and actual infrastructure.
- `terraform plan` previews changes; `terraform apply` executes them.
- Remote state must be protected because it can contain sensitive information.
- IaC complements configuration management and container orchestration.

## Reflection Questions
1. Why is IaC preferable to manually provisioning resources through a cloud console? Give at least three reasons.
2. Explain declarative vs imperative infrastructure management. Why is Terraform considered declarative?
3. Explain the roles of providers, resources, data sources, variables, outputs, and modules.
4. What is Terraform state? Why do teams use remote state and state locking?
5. An engineer manually changes a resource through the cloud console. Explain how Terraform detects this drift and what happens during plan and apply.
6. How do Terraform, configuration management tools, and Kubernetes fit together in a production infrastructure lifecycle?

## Related Lessons
- L154 — CI/CD
- L155 — Blue-Green Deployment
- L158 — CDN
- L159 — Production DNS and Global Traffic Management
- L121 — Kubernetes Service Discovery

## What's Next
L161 — Cloud Architecture.
