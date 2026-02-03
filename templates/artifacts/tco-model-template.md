# TCO Model Template

**Instructions**: Copy this template to `map-docs/assess/tco-model.md` and fill in the sections.

---

# Total Cost of Ownership Model

**Project**: [PROJECT NAME]
**Analysis Period**: [3/5] Years
**Date**: [DATE]
**Currency**: USD

---

## Executive Summary

| Metric | Value |
|--------|-------|
| **Current Annual Cost** | $[AMOUNT] |
| **Target Annual Cost** | $[AMOUNT] |
| **Annual Savings** | $[AMOUNT] ([%]) |
| **Migration Cost** | $[AMOUNT] |
| **Payback Period** | [MONTHS] months |
| **[N]-Year TCO Savings** | $[AMOUNT] |
| **ROI** | [%] |

---

## Current State Costs (Annual)

### Compute

| Item | Quantity | Unit Cost | Annual Cost | Source |
|------|----------|-----------|-------------|--------|
| Physical servers | [n] | $[amt] | $[total] | [source] |
| Virtual servers | [n] | $[amt] | $[total] | [source] |
| Colocation/hosting | [n] | $[amt] | $[total] | [source] |
| **Subtotal** | | | **$[total]** | |

### Storage

| Item | Size (TB) | Unit Cost/TB | Annual Cost | Source |
|------|-----------|--------------|-------------|--------|
| SAN storage | [n] | $[amt] | $[total] | [source] |
| NAS storage | [n] | $[amt] | $[total] | [source] |
| Backup storage | [n] | $[amt] | $[total] | [source] |
| **Subtotal** | | | **$[total]** | |

### Database

| Item | Quantity | Annual Cost | Source |
|------|----------|-------------|--------|
| SQL Server licenses | [n] | $[amt] | [source] |
| Oracle licenses | [n] | $[amt] | [source] |
| Database maintenance | - | $[amt] | [source] |
| **Subtotal** | | **$[total]** | |

### Operating System & Middleware

| Item | Quantity | Annual Cost | Source |
|------|----------|-------------|--------|
| Windows Server | [n] | $[amt] | [source] |
| Linux (RHEL/SUSE) | [n] | $[amt] | [source] |
| Middleware | [n] | $[amt] | [source] |
| **Subtotal** | | **$[total]** | |

### Network

| Item | Annual Cost | Source |
|------|-------------|--------|
| Internet bandwidth | $[amt] | [source] |
| WAN connectivity | $[amt] | [source] |
| Load balancers | $[amt] | [source] |
| Firewall | $[amt] | [source] |
| **Subtotal** | **$[total]** | |

### Operations

| Item | FTE | Fully-Loaded Cost | Annual Cost | Source |
|------|-----|-------------------|-------------|--------|
| System administrators | [n] | $[amt] | $[total] | [source] |
| DBAs | [n] | $[amt] | $[total] | [source] |
| Network engineers | [n] | $[amt] | $[total] | [source] |
| Security | [n] | $[amt] | $[total] | [source] |
| **Subtotal** | | | **$[total]** | |

### Facilities

| Item | Annual Cost | Source |
|------|-------------|--------|
| Data center space | $[amt] | [source] |
| Power & cooling | $[amt] | [source] |
| Physical security | $[amt] | [source] |
| **Subtotal** | **$[total]** | |

### Other

| Item | Annual Cost | Source |
|------|-------------|--------|
| Support contracts | $[amt] | [source] |
| Disaster recovery | $[amt] | [source] |
| Compliance/audit | $[amt] | [source] |
| **Subtotal** | **$[total]** | |

### Current State Total

| Category | Annual Cost |
|----------|-------------|
| Compute | $[amt] |
| Storage | $[amt] |
| Database | $[amt] |
| OS & Middleware | $[amt] |
| Network | $[amt] |
| Operations | $[amt] |
| Facilities | $[amt] |
| Other | $[amt] |
| **TOTAL** | **$[TOTAL]** |

---

## Target State Costs (Annual)

### Compute (EC2)

| Instance Type | Count | Hours/Month | Monthly Cost | Annual Cost |
|---------------|-------|-------------|--------------|-------------|
| [type] | [n] | 730 (24x7) | $[amt] | $[amt] |
| [type] | [n] | 730 (24x7) | $[amt] | $[amt] |
| **Subtotal** | | | | **$[total]** |

*Pricing: [On-Demand / Reserved / Savings Plan]*

### Compute (RDS)

| Instance Type | Count | Monthly Cost | Annual Cost |
|---------------|-------|--------------|-------------|
| [type] | [n] | $[amt] | $[amt] |
| **Subtotal** | | | **$[total]** |

### Storage

| Service | Size | Monthly Cost | Annual Cost |
|---------|------|--------------|-------------|
| EBS (gp3) | [GB] | $[amt] | $[amt] |
| EBS (io2) | [GB] | $[amt] | $[amt] |
| S3 Standard | [GB] | $[amt] | $[amt] |
| S3 Glacier | [GB] | $[amt] | $[amt] |
| Backup | [GB] | $[amt] | $[amt] |
| **Subtotal** | | | **$[total]** |

### Database Licensing

| License | Model | Annual Cost |
|---------|-------|-------------|
| SQL Server | [BYOL/LI] | $[amt] |
| Oracle | [BYOL/LI] | $[amt] |
| **Subtotal** | | **$[total]** |

### Network

| Service | Monthly Cost | Annual Cost |
|---------|--------------|-------------|
| Data Transfer Out | $[amt] | $[amt] |
| NAT Gateway | $[amt] | $[amt] |
| VPN/Direct Connect | $[amt] | $[amt] |
| ALB/NLB | $[amt] | $[amt] |
| Route 53 | $[amt] | $[amt] |
| **Subtotal** | | **$[total]** |

### Operations

| Item | FTE | Annual Cost | Notes |
|------|-----|-------------|-------|
| Cloud engineers | [n] | $[amt] | Replaces [n] sysadmins |
| DBAs | [n] | $[amt] | Reduced with managed services |
| AWS Support | - | $[amt] | [Business/Enterprise] tier |
| **Subtotal** | | **$[total]** | |

### Additional Services

| Service | Monthly Cost | Annual Cost |
|---------|--------------|-------------|
| CloudWatch | $[amt] | $[amt] |
| Secrets Manager | $[amt] | $[amt] |
| GuardDuty | $[amt] | $[amt] |
| Other | $[amt] | $[amt] |
| **Subtotal** | | **$[total]** |

### Target State Total

| Category | Annual Cost |
|----------|-------------|
| EC2 Compute | $[amt] |
| RDS Compute | $[amt] |
| Storage | $[amt] |
| Licensing | $[amt] |
| Network | $[amt] |
| Operations | $[amt] |
| Additional Services | $[amt] |
| **TOTAL** | **$[TOTAL]** |

---

## Migration Costs (One-Time)

| Category | Cost | Notes |
|----------|------|-------|
| Migration tooling | $[amt] | [AWS MGN, DMS, etc.] |
| Professional services | $[amt] | [Partner, consultant, etc.] |
| AWS Professional Services | $[amt] | [if applicable] |
| Internal staff overtime | $[amt] | [estimate] |
| Training | $[amt] | [AWS certifications, etc.] |
| Testing | $[amt] | [additional QA] |
| Parallel running | $[amt] | [dual environment period] |
| Contingency ([%]) | $[amt] | [buffer] |
| **TOTAL** | **$[TOTAL]** | |

---

## Savings Analysis

### Annual Savings Breakdown

| Category | Current | Target | Savings | % Reduction |
|----------|---------|--------|---------|-------------|
| Compute | $[amt] | $[amt] | $[amt] | [%] |
| Storage | $[amt] | $[amt] | $[amt] | [%] |
| Database | $[amt] | $[amt] | $[amt] | [%] |
| Network | $[amt] | $[amt] | $[amt] | [%] |
| Operations | $[amt] | $[amt] | $[amt] | [%] |
| Facilities | $[amt] | $[amt] | $[amt] | [%] |
| Other | $[amt] | $[amt] | $[amt] | [%] |
| **TOTAL** | **$[amt]** | **$[amt]** | **$[amt]** | **[%]** |

### Multi-Year Projection

| Year | Current State | Target State | Annual Savings | Migration Cost | Net Savings | Cumulative |
|------|---------------|--------------|----------------|----------------|-------------|------------|
| 1 | $[amt] | $[amt] | $[amt] | $[amt] | $[amt] | $[amt] |
| 2 | $[amt] | $[amt] | $[amt] | $0 | $[amt] | $[amt] |
| 3 | $[amt] | $[amt] | $[amt] | $0 | $[amt] | $[amt] |
| 4 | $[amt] | $[amt] | $[amt] | $0 | $[amt] | $[amt] |
| 5 | $[amt] | $[amt] | $[amt] | $0 | $[amt] | $[amt] |

### Key Metrics

| Metric | Value | Calculation |
|--------|-------|-------------|
| Annual Savings | $[amt] | Current - Target |
| Savings Percentage | [%] | Savings / Current |
| Migration Investment | $[amt] | One-time costs |
| Payback Period | [months] | Investment / (Savings/12) |
| 3-Year ROI | [%] | (3yr Savings - Investment) / Investment |
| 5-Year TCO Savings | $[amt] | Sum of 5-year net savings |

---

## Assumptions

| Assumption | Value | Impact if Wrong |
|------------|-------|-----------------|
| Pricing model | [On-Demand/Reserved/SP] | +/- [%] on compute |
| Usage hours | [730 hrs/mo] | +/- [%] if varies |
| Storage growth | [%]/year | +/- [%] on storage |
| Data transfer | [GB]/month | +/- [%] on network |
| Licensing | [BYOL/LI] | +/- [%] on licensing |
| Staff reductions | [n] FTEs | +/- [%] on operations |
| AWS support tier | [Business/Enterprise] | +/- [%] on support |
| Exchange rate | [if applicable] | +/- [%] |

---

## Sensitivity Analysis

| Scenario | Annual Savings | Payback | Notes |
|----------|----------------|---------|-------|
| Base Case | $[amt] | [months] | As calculated |
| Pessimistic (-20% savings) | $[amt] | [months] | Higher usage |
| Optimistic (+20% savings) | $[amt] | [months] | Reserved instances |

---

## Evidence Sources

| Data Point | Source | Date | Confidence |
|------------|--------|------|------------|
| Current costs | [Invoices/estimates] | [date] | High/Med/Low |
| AWS pricing | AWS Pricing Calculator | [date] | High |
| Staff costs | HR data | [date] | High/Med/Low |
| Facilities | Facilities team | [date] | High/Med/Low |

---

## AWS Pricing Calculator Links

[Include links to saved AWS Pricing Calculator estimates]

- EC2 estimate: [link]
- RDS estimate: [link]
- Storage estimate: [link]
- Full estimate: [link]

---

## Notes

- Prices based on [region]
- All prices in USD
- Does not include: [any exclusions]
- Growth assumptions: [details]
