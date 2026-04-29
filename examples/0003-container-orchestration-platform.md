# ADR-0003: Use ECS Fargate Over EKS for Application Container Platform

**Date**: 2026-04-29
**Status**: Accepted
**Deciders**: Platform Engineering, Application Teams, SRE

## Context

Our team is migrating a suite of 12 microservices from EC2 instances to a container-based
deployment model. The services are a mix of REST APIs, async workers, and scheduled batch
jobs. The team has moderate Docker experience but limited Kubernetes expertise.

We need to select a container orchestration platform that:
- Reduces operational overhead compared to managing EC2 instances directly
- Supports auto-scaling for variable traffic patterns (10x spikes during business hours)
- Integrates with our existing CI/CD pipeline (GitHub Actions → ECR)
- Keeps the team productive without a steep learning curve
- Fits within our current $15K/month compute budget

Three AWS container platforms were evaluated: ECS on Fargate (serverless), ECS on EC2
(self-managed capacity), and Amazon EKS (managed Kubernetes).

## Decision

We will use **Amazon ECS with Fargate** as our container orchestration platform for all
12 microservices.

Fargate eliminates server management entirely, letting the team focus on container
definitions and application code. While EKS offers more ecosystem flexibility, the
operational overhead and Kubernetes learning curve don't justify the benefits for our
current workload and team size.

## Alternatives Considered

### Option A: ECS on Fargate (Chosen)

| Dimension | Assessment |
|-----------|------------|
| **Pros** | Zero server management, per-task billing (pay only for running containers), native AWS integrations (ALB, CloudWatch, IAM), simple task definitions, fast auto-scaling |
| **Cons** | Higher per-vCPU cost than EC2, limited customization of host OS/kernel, no DaemonSets, 4 vCPU / 30 GB max per task |
| **Effort** | Low — Dockerfiles + task definitions, no cluster capacity planning |
| **Compliance** | SOC 2 / HIPAA eligible, task-level IAM roles |
| **Reversibility** | Easy — task definitions portable to ECS/EC2 or convertible to K8s manifests |

### Option B: ECS on EC2

| Dimension | Assessment |
|-----------|------------|
| **Pros** | Lower per-unit compute cost (especially with Savings Plans/RIs), GPU support, full host control, DaemonSet-like patterns via EC2 |
| **Cons** | Requires capacity planning and instance management, AMI patching, cluster auto-scaling configuration, more operational overhead |
| **Effort** | Medium — must manage ASGs, instance draining, capacity providers |
| **Compliance** | Same as Fargate, plus responsibility for host-level patching |
| **Reversibility** | Easy — same ECS API, just change launch type |

### Option C: Amazon EKS (Managed Kubernetes)

| Dimension | Assessment |
|-----------|------------|
| **Pros** | Kubernetes ecosystem (Helm, Istio, ArgoCD), portable across clouds, large community, flexible networking (Calico, Cilium) |
| **Cons** | Steep learning curve for non-K8s teams, control plane cost ($73/mo), requires cluster management even with managed node groups, complex RBAC and networking model |
| **Effort** | High — Kubernetes manifests, Helm charts, cluster upgrades, add-on management |
| **Compliance** | SOC 2 / HIPAA eligible, but more surface area to secure |
| **Reversibility** | Moderate — K8s manifests are portable, but ecosystem lock-in (Helm charts, operators) reduces practical portability |

## Consequences

### Positive
- Team can deploy new services in hours, not days — no infrastructure provisioning
- Auto-scaling handles traffic spikes without capacity planning
- Operational burden shifts from "manage servers" to "manage containers"
- Cost aligns directly with usage — no idle EC2 capacity during off-hours
- Simple upgrade path: Fargate platform versions are managed by AWS

### Negative
- ~20-30% higher compute cost compared to equivalent EC2 Reserved Instances
- Limited to AWS — no multi-cloud portability (acceptable for our use case)
- Cannot run privileged containers or custom kernel modules
- Fargate task startup latency (~30-60s) may affect cold-start-sensitive workloads

### Neutral
- ECR image registry is used regardless of orchestration platform
- ALB integration works identically for ECS Fargate, ECS EC2, and EKS
- CloudWatch Container Insights available for all three options
- Migration to EKS remains feasible later if team grows and K8s expertise develops

## References

- [Amazon ECS on Fargate Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/latest/userguide/)
- [Choosing Between ECS and EKS — AWS Blog](https://aws.amazon.com/blogs/containers/)
- [Fargate Pricing](https://aws.amazon.com/fargate/pricing/)
- [EKS Pricing](https://aws.amazon.com/eks/pricing/)
