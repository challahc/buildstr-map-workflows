# Landing Zone Design

**Purpose**: Design target AWS environment architecture

**Execution**: CONDITIONAL

**Execute IF**: New AWS account structure needed, no existing landing zone
**Skip IF**: Existing landing zone validated, simple rehost to existing accounts

**Phase**: MOBILIZE (AWS MAP Phase 2)

## Prerequisites

- Wave Planning complete
- Target workloads defined
- Security and compliance requirements documented (from MRA)

## Overview

A Landing Zone provides:
- Multi-account structure
- Network topology
- Security baselines
- Logging and monitoring
- Guardrails and policies

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Landing Zone Design (IN PROGRESS)
```

### Step 2: Assess Current State

Check what exists:

```markdown
## Current AWS State

**Existing Accounts**:
- [ ] Management/Root account
- [ ] Production accounts
- [ ] Development accounts
- [ ] Shared services account

**Existing Infrastructure**:
- [ ] VPC(s)
- [ ] Direct Connect / VPN
- [ ] Centralized logging
- [ ] IAM structure

**Existing Tools**:
- [ ] AWS Control Tower
- [ ] AWS Organizations
- [ ] Service Catalog
```

### Step 3: Define Account Structure

Design multi-account strategy:

```markdown
## Account Structure

### Option A: Basic (Small Migrations)
```
Organization Root
├── Management Account
├── Production Account
└── Development Account
```

### Option B: Standard (Medium Migrations)
```
Organization Root
├── Management Account
├── Security Account (GuardDuty, Security Hub)
├── Log Archive Account
├── Shared Services Account
├── Production OU
│   ├── Prod-App1 Account
│   └── Prod-App2 Account
└── Non-Production OU
    ├── Dev Account
    └── Test Account
```

### Option C: Enterprise (Large Migrations)
```
Organization Root
├── Management Account
├── Security OU
│   ├── Security Tooling Account
│   └── Log Archive Account
├── Infrastructure OU
│   ├── Network Account
│   └── Shared Services Account
├── Workloads OU
│   ├── Production OU
│   │   └── [Workload accounts]
│   └── Non-Production OU
│       └── [Workload accounts]
└── Sandbox OU
    └── [Developer sandboxes]
```
```

### Step 4: Design Network Architecture

Define VPC and connectivity:

```markdown
## Network Design

### VPC Architecture

**Production VPC**:
- CIDR: [range]
- Availability Zones: [list]
- Subnets:
  - Public: [count] x [size]
  - Private App: [count] x [size]
  - Private Data: [count] x [size]

### Connectivity

**To On-Premises**:
- [ ] Site-to-Site VPN
- [ ] AWS Direct Connect
- [ ] Transit Gateway

**Between Accounts**:
- [ ] VPC Peering
- [ ] Transit Gateway
- [ ] PrivateLink

### DNS

- Route 53 Hosted Zones
- Hybrid DNS (on-prem integration)
```

### Step 5: Define Security Baseline

Security controls:

```markdown
## Security Baseline

### Identity

- [ ] AWS SSO / IAM Identity Center
- [ ] Federation with corporate IdP
- [ ] Service accounts strategy
- [ ] Root account protection (MFA, no daily use)

### Access Control

- [ ] Permission boundaries
- [ ] Service Control Policies (SCPs)
- [ ] IAM role structure

### Detection

- [ ] AWS CloudTrail (all regions)
- [ ] AWS Config rules
- [ ] Amazon GuardDuty
- [ ] AWS Security Hub

### Protection

- [ ] Security groups baseline
- [ ] Network ACLs
- [ ] AWS WAF (if applicable)
- [ ] Encryption standards (KMS)

### Compliance

- [ ] Compliance framework alignment
- [ ] Audit logging retention
- [ ] Data residency requirements
```

### Step 6: Define Operations Baseline

Operational controls:

```markdown
## Operations Baseline

### Monitoring

- [ ] Amazon CloudWatch
- [ ] CloudWatch Alarms
- [ ] CloudWatch Dashboards
- [ ] Third-party integration (if any)

### Logging

- [ ] Centralized log collection
- [ ] Log retention policy
- [ ] Log analysis tools

### Backup

- [ ] AWS Backup policies
- [ ] Retention requirements
- [ ] Cross-region/account backup

### Patching

- [ ] AWS Systems Manager
- [ ] Patch baselines
- [ ] Maintenance windows

### Cost Management

- [ ] AWS Cost Explorer
- [ ] Budgets and alerts
- [ ] Tagging strategy
```

### Step 7: Create Landing Zone Specification

Generate `map-docs/mobilize/landing-zone-spec.md`:

```markdown
# Landing Zone Specification

**Project**: [name]
**Date**: [date]
**Version**: 1.0

---

## Executive Summary

This document defines the target AWS landing zone architecture for [project name]. The design supports [n] migrated workloads across [n] environments.

---

## Account Structure

### Organization Design

```
[ASCII diagram of account structure]
```

### Account Inventory

| Account | OU | Purpose | Owner |
|---------|----|---------| ------|
| Management | Root | Billing, Organizations | Cloud Team |
| Security | Security | GuardDuty, Security Hub | Security Team |
| Log Archive | Security | Centralized logs | Cloud Team |
| Network | Infrastructure | Transit Gateway, DNS | Network Team |
| Shared Services | Infrastructure | CI/CD, shared tools | DevOps Team |
| Prod-Workload1 | Production | Production workloads | App Team |
| Dev-Workload1 | Non-Production | Development | App Team |

---

## Network Architecture

### VPC Design

```
+--------------------------------------------------+
|                     VPC (10.0.0.0/16)            |
|  +----------------+  +----------------+          |
|  | Public Subnet  |  | Public Subnet  |          |
|  | 10.0.1.0/24    |  | 10.0.2.0/24    |          |
|  | AZ-a           |  | AZ-b           |          |
|  +----------------+  +----------------+          |
|         |                   |                    |
|  +----------------+  +----------------+          |
|  | Private App    |  | Private App    |          |
|  | 10.0.10.0/24   |  | 10.0.20.0/24   |          |
|  | AZ-a           |  | AZ-b           |          |
|  +----------------+  +----------------+          |
|         |                   |                    |
|  +----------------+  +----------------+          |
|  | Private Data   |  | Private Data   |          |
|  | 10.0.100.0/24  |  | 10.0.200.0/24  |          |
|  | AZ-a           |  | AZ-b           |          |
|  +----------------+  +----------------+          |
+--------------------------------------------------+
```

### IP Addressing

| VPC/Subnet | CIDR | Available IPs | Purpose |
|------------|------|---------------|---------|
| Production VPC | 10.0.0.0/16 | 65,534 | Production workloads |
| Public-AZa | 10.0.1.0/24 | 251 | Load balancers, NAT |
| Private-App-AZa | 10.0.10.0/24 | 251 | Application tier |
| Private-Data-AZa | 10.0.100.0/24 | 251 | Database tier |

### Connectivity

| Connection | Type | Source | Destination | Purpose |
|------------|------|--------|-------------|---------|
| On-prem | [VPN/DX] | Corp DC | Transit GW | Hybrid connectivity |
| Inter-VPC | Transit GW | Prod VPC | Shared VPC | Shared services |

### DNS

| Zone | Type | Account |
|------|------|---------|
| [domain.com] | Public | Route 53 |
| [internal.domain.com] | Private | Shared Services |

---

## Security Design

### Identity & Access

| Component | Configuration |
|-----------|---------------|
| Identity Provider | AWS IAM Identity Center |
| Federation | [Corporate IdP] via SAML |
| MFA | Required for all human access |
| Root Account | MFA enabled, no daily use |

### IAM Roles

| Role | Purpose | Trust |
|------|---------|-------|
| AdminRole | Full admin access | IdP group |
| DeveloperRole | Dev environment access | IdP group |
| ReadOnlyRole | Audit access | IdP group |

### Service Control Policies

| SCP | Effect | Applied To |
|-----|--------|------------|
| DenyRootUser | Deny root actions | All OUs except Management |
| RequireIMDSv2 | Require IMDSv2 for EC2 | All OUs |
| DenyLeaveOrg | Prevent leaving org | All accounts |

### Security Services

| Service | Configuration | Account |
|---------|---------------|---------|
| CloudTrail | Org trail, all regions | Management |
| GuardDuty | Org-wide, delegated admin | Security |
| Security Hub | Org-wide, standards enabled | Security |
| Config | Org-wide, conformance packs | Security |

---

## Operations Design

### Monitoring

| Component | Tool | Configuration |
|-----------|------|---------------|
| Metrics | CloudWatch | Cross-account dashboards |
| Logs | CloudWatch Logs | Centralized in Log Archive |
| Alarms | CloudWatch Alarms | SNS notifications |
| APM | [X-Ray / third-party] | Application tracing |

### Logging

| Log Type | Destination | Retention |
|----------|-------------|-----------|
| CloudTrail | S3 (Log Archive) | 7 years |
| VPC Flow Logs | CloudWatch Logs | 90 days |
| Application Logs | CloudWatch Logs | 30 days |

### Backup

| Workload Type | RPO | RTO | Backup Tool |
|---------------|-----|-----|-------------|
| Database | 1 hour | 4 hours | AWS Backup |
| File Storage | 24 hours | 8 hours | AWS Backup |
| EC2 | 24 hours | 2 hours | AWS Backup |

### Tagging Strategy

| Tag Key | Required | Values | Purpose |
|---------|----------|--------|---------|
| Environment | Yes | prod, dev, test | Environment identification |
| Application | Yes | [app name] | Cost allocation |
| Owner | Yes | [team email] | Ownership |
| CostCenter | Yes | [code] | Billing |

---

## Implementation Approach

### Option 1: AWS Control Tower (Recommended)

- Pre-built landing zone
- Guardrails out of the box
- Account Factory for provisioning

### Option 2: Custom Landing Zone

- Terraform/CloudFormation
- More customization
- More maintenance

### Recommendation

[Recommendation with rationale]

---

## Implementation Tasks

| Task | Owner | Effort | Dependency |
|------|-------|--------|------------|
| Enable Organizations | Cloud Team | 1 day | None |
| Deploy Control Tower | Cloud Team | 1 day | Organizations |
| Configure SSO | Cloud Team | 2 days | Control Tower |
| Create Prod Account | Cloud Team | 1 day | Control Tower |
| Setup Network | Network Team | 3 days | Accounts |
| Configure Security | Security Team | 2 days | Network |

**Total Effort**: [days]

---

## Diagram

[Include architecture diagram if available]

---

## References

- [AWS Landing Zone](https://aws.amazon.com/solutions/implementations/aws-landing-zone/)
- [AWS Control Tower](https://aws.amazon.com/controltower/)
- [AWS Well-Architected - Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/)
```

### Step 8: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Landing Zone Design - Complete
**Timestamp**: [ISO 8601]

**Design Decisions**:
- Account structure: [type]
- Network: [VPC design]
- Implementation: [Control Tower / Custom]

**Key Specifications**:
- Accounts: [count]
- VPCs: [count]
- Connectivity: [type]

---
```

### Step 9: Update State

```markdown
- [x] Landing Zone Design
```

### Step 10: Present Completion Message

```markdown
## Landing Zone Design Complete

**Architecture Summary**:
- Account Structure: [type]
- Accounts: [count]
- VPCs: [count]
- Connectivity: [type]

**Implementation Approach**: [Control Tower / Custom]

**REVIEW REQUIRED:**
Please examine: `map-docs/mobilize/landing-zone-spec.md`

**MAP FUNDING NOTE:**
Landing zone design demonstrates infrastructure readiness for MAP funding.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust architecture
- **Approve & Continue** - Proceed to Runbook Generation
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Landing Zone Spec | `map-docs/mobilize/landing-zone-spec.md` |

---

## Notes

- If existing landing zone, document it rather than redesign
- Consider AWS Control Tower for faster implementation
- Align with existing enterprise architecture standards
- Security baseline is critical for compliance
