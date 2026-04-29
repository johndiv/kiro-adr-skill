# ADR-0002: Use Transit Gateway Over VPC Peering for Multi-Account Connectivity

**Date**: 2026-04-29
**Status**: Accepted
**Deciders**: Cloud Architecture, Network Engineering, Platform Team

## Context

Our organization is expanding from a single AWS account to a multi-account strategy
using AWS Organizations. We currently have 4 VPCs that need to communicate, and expect
to grow to 15-20 VPCs within 12 months across production, staging, development, and
shared services environments.

We need a scalable, manageable approach to inter-VPC connectivity that:
- Supports hub-and-spoke and any-to-any communication patterns
- Scales beyond our current needs without re-architecture
- Provides centralized routing control and network segmentation
- Integrates with our existing Direct Connect link to on-premises

Two primary options exist: VPC Peering (point-to-point) and AWS Transit Gateway (hub model).

## Decision

We will use **AWS Transit Gateway** as our primary inter-VPC connectivity mechanism,
with route tables for network segmentation between environments.

Transit Gateway provides a single hub that all VPCs attach to, with centralized route
management. While it has a higher per-GB data transfer cost than VPC Peering, the
operational simplicity and scalability justify the premium at our projected scale.

## Alternatives Considered

### Option A: VPC Peering (Point-to-Point)

| Dimension | Assessment |
|-----------|------------|
| **Pros** | No additional service cost, lowest data transfer pricing ($0.01/GB same-region), no bandwidth limits, simple for small deployments |
| **Cons** | O(n²) peering connections as VPCs grow (190 connections for 20 VPCs), no transitive routing, no centralized route management, each peering managed independently |
| **Effort** | Low initially, exponentially higher as VPC count grows |
| **Compliance** | Meets all requirements but harder to audit at scale |
| **Reversibility** | Easy — can migrate individual peerings to TGW incrementally |

### Option B: AWS Transit Gateway (Chosen)

| Dimension | Assessment |
|-----------|------------|
| **Pros** | Hub-and-spoke scales linearly, centralized route tables, supports segmentation via route table association, integrates natively with Direct Connect Gateway, supports inter-region peering |
| **Cons** | Per-attachment hourly cost ($0.05/hr per VPC), higher data transfer ($0.02/GB same-region), additional service to manage |
| **Effort** | Medium — one-time setup, then incremental VPC attachments |
| **Compliance** | Centralized routing simplifies audit and network flow logging |
| **Reversibility** | Moderate — VPC attachments can be removed, but migration back to peering is manual |

### Option C: AWS PrivateLink (Service-Oriented)

| Dimension | Assessment |
|-----------|------------|
| **Pros** | Exposes only specific services rather than full network access, strong security boundary, no route table conflicts |
| **Cons** | Per-service configuration, not suitable for broad network connectivity, doesn't solve general VPC-to-VPC routing |
| **Effort** | High — each service needs its own endpoint configuration |
| **Compliance** | Excellent isolation, but operational overhead at scale |
| **Reversibility** | Easy per-endpoint |

## Consequences

### Positive
- Linear scaling — adding a new VPC requires one TGW attachment, not N-1 peering connections
- Centralized network policy enforcement via route table segmentation (e.g., prod VPCs cannot route to dev)
- Single integration point for Direct Connect, simplifying hybrid connectivity
- Network flow logs centralized through TGW flow logs
- Supports future inter-region expansion via TGW peering

### Negative
- ~2x higher data transfer cost compared to VPC Peering ($0.02/GB vs $0.01/GB)
- Monthly cost of TGW attachments (~$36/mo per VPC)
- Introduces a shared infrastructure component — TGW becomes a dependency for all inter-VPC traffic
- 50 Gbps bandwidth limit per VPC attachment (sufficient for current needs)

### Neutral
- Security groups and NACLs still apply at the VPC level — TGW doesn't change workload-level security
- DNS resolution across VPCs requires Route 53 Resolver rules regardless of connectivity method
- Both options support IPv4 and IPv6

## References

- [AWS Transit Gateway Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/)
- [VPC Peering Documentation](https://docs.aws.amazon.com/vpc/latest/peering/)
- [AWS Networking Best Practices — Multi-Account](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/transit-gateway.html)
- [AWS Data Transfer Pricing](https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer)
