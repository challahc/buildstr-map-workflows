# TCO & Business Case

**Purpose**: Build financial justification for migration

**Execution**: ALWAYS

**Phase**: ASSESS (AWS MAP Phase 1)

## Prerequisites

- Portfolio Discovery complete
- MRA complete
- Application Analysis complete (if executed)
- Cost data available or estimable

## Overview

This stage produces two related artifacts:
1. **TCO Model** - Detailed cost comparison (current vs. target)
2. **Business Case** - Executive summary with ROI and recommendations

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] TCO & Business Case (IN PROGRESS)
```

### Step 2: Gather Cost Data

#### Current State Costs

Collect or estimate:

| Category | Data Needed | Source |
|----------|-------------|--------|
| **Compute** | Server costs (hardware, colocation, EC2) | Invoices, AWS Cost Explorer |
| **Storage** | Storage costs (SAN, NAS, EBS, S3) | Invoices, AWS billing |
| **Network** | Bandwidth, connectivity costs | ISP invoices, AWS billing |
| **Licensing** | Software licenses (OS, DB, middleware) | License agreements |
| **Operations** | Staff time, contractors, managed services | HR, contracts |
| **Facilities** | Data center costs (power, cooling, space) | Facilities invoices |

#### Target State Costs

Estimate using AWS pricing:

| Category | Data Needed | Source |
|----------|-------------|--------|
| **Compute** | EC2/RDS instance types and hours | AWS Pricing Calculator |
| **Storage** | EBS, S3, backup storage | AWS Pricing Calculator |
| **Network** | Data transfer, connectivity | AWS Pricing Calculator |
| **Licensing** | BYOL vs. License Included | AWS licensing options |
| **Operations** | Reduced staff, AWS support tier | Estimate |
| **Migration** | One-time migration costs | Project estimate |

### Step 3: Build TCO Model

Generate `map-docs/assess/tco-model.md`:

```markdown
# Total Cost of Ownership Model

**Project**: [name]
**Analysis Period**: [3/5 years]
**Date**: [date]

---

## Executive Summary

| Metric | Value |
|--------|-------|
| **Current Annual Cost** | $[amount] |
| **Target Annual Cost** | $[amount] |
| **Annual Savings** | $[amount] ([%]) |
| **Migration Cost** | $[amount] |
| **Payback Period** | [months] |
| **[N]-Year TCO Savings** | $[amount] |

---

## Current State Costs (Annual)

### Compute

| Item | Qty | Unit Cost | Annual Cost | Source |
|------|-----|-----------|-------------|--------|
| [Server type] | [n] | $[cost] | $[total] | [source] |

**Compute Subtotal**: $[amount]

### Storage

| Item | Size | Unit Cost | Annual Cost | Source |
|------|------|-----------|-------------|--------|
| [Storage type] | [TB] | $[cost/TB] | $[total] | [source] |

**Storage Subtotal**: $[amount]

### Licensing

| License | Qty | Annual Cost | Source |
|---------|-----|-------------|--------|
| [License] | [n] | $[cost] | [source] |

**Licensing Subtotal**: $[amount]

### Operations

| Category | FTE | Annual Cost | Source |
|----------|-----|-------------|--------|
| System Admin | [n] | $[cost] | [source] |
| DBA | [n] | $[cost] | [source] |

**Operations Subtotal**: $[amount]

### Other

| Category | Annual Cost | Source |
|----------|-------------|--------|
| Data Center | $[cost] | [source] |
| Network | $[cost] | [source] |

**Other Subtotal**: $[amount]

### Current State Total

**Total Annual Cost**: $[amount]

---

## Target State Costs (Annual)

### Compute

| Service | Config | Hours/Month | Monthly Cost | Annual Cost |
|---------|--------|-------------|--------------|-------------|
| EC2 | [type] | [hours] | $[monthly] | $[annual] |
| RDS | [type] | [hours] | $[monthly] | $[annual] |

**Compute Subtotal**: $[amount]

### Storage

| Service | Size | Monthly Cost | Annual Cost |
|---------|------|--------------|-------------|
| EBS | [GB] | $[monthly] | $[annual] |
| S3 | [GB] | $[monthly] | $[annual] |

**Storage Subtotal**: $[amount]

### Licensing

| License | Model | Annual Cost |
|---------|-------|-------------|
| SQL Server | [BYOL/LI] | $[cost] |

**Licensing Subtotal**: $[amount]

### Operations

| Category | FTE | Annual Cost | Notes |
|----------|-----|-------------|-------|
| Cloud Engineer | [n] | $[cost] | Replaces [n] sysadmins |
| AWS Support | - | $[cost] | [tier] tier |

**Operations Subtotal**: $[amount]

### Network

| Category | Monthly Cost | Annual Cost |
|----------|--------------|-------------|
| Data Transfer | $[monthly] | $[annual] |
| Direct Connect | $[monthly] | $[annual] |

**Network Subtotal**: $[amount]

### Target State Total

**Total Annual Cost**: $[amount]

---

## Migration Costs (One-Time)

| Category | Cost | Notes |
|----------|------|-------|
| Migration tooling | $[cost] | [tool] |
| Professional services | $[cost] | [vendor] |
| Staff overtime | $[cost] | Estimated |
| Training | $[cost] | AWS certifications |
| Contingency | $[cost] | [%] buffer |

**Total Migration Cost**: $[amount]

---

## Savings Analysis

### Annual Savings

| Category | Current | Target | Savings |
|----------|---------|--------|---------|
| Compute | $[amt] | $[amt] | $[amt] |
| Storage | $[amt] | $[amt] | $[amt] |
| Licensing | $[amt] | $[amt] | $[amt] |
| Operations | $[amt] | $[amt] | $[amt] |
| Other | $[amt] | $[amt] | $[amt] |
| **Total** | $[amt] | $[amt] | $[amt] |

**Annual Savings**: $[amount] ([%] reduction)

### Cumulative Savings

| Year | Savings | Migration Cost | Net Savings |
|------|---------|----------------|-------------|
| 1 | $[amt] | $[amt] | $[amt] |
| 2 | $[amt] | $0 | $[amt] |
| 3 | $[amt] | $0 | $[amt] |
| **Total** | $[amt] | $[amt] | $[amt] |

---

## Assumptions

| Assumption | Value | Impact if Wrong |
|------------|-------|-----------------|
| [assumption 1] | [value] | [impact] |
| [assumption 2] | [value] | [impact] |

---

## Evidence Sources

| Data | Source | Date |
|------|--------|------|
| Current costs | [source] | [date] |
| AWS pricing | AWS Pricing Calculator | [date] |
```

### Step 4: Build Business Case

Generate `map-docs/assess/business-case.md`:

```markdown
# Migration Business Case

**Project**: [name]
**Date**: [date]
**Prepared For**: [audience]

---

## Executive Summary

[2-3 paragraph summary of migration rationale, costs, and recommendation]

**Recommendation**: [Proceed / Proceed with conditions / Do not proceed]

---

## Business Drivers

| Driver | Description | Priority |
|--------|-------------|----------|
| [driver 1] | [description] | High/Med/Low |
| [driver 2] | [description] | High/Med/Low |

---

## Financial Summary

| Metric | Value |
|--------|-------|
| Current Annual Cost | $[amount] |
| Target Annual Cost | $[amount] |
| Annual Savings | $[amount] ([%]) |
| Migration Investment | $[amount] |
| Payback Period | [months] |
| 3-Year ROI | [%] |
| 5-Year TCO Savings | $[amount] |

---

## Benefits

### Quantified Benefits

| Benefit | Annual Value | Evidence |
|---------|--------------|----------|
| Infrastructure cost reduction | $[amount] | TCO Model |
| Operational efficiency | $[amount] | [source] |

### Qualitative Benefits

- **Agility**: [description]
- **Scalability**: [description]
- **Security**: [description]
- **Innovation**: [description]

---

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [risk 1] | H/M/L | H/M/L | [mitigation] |
| [risk 2] | H/M/L | H/M/L | [mitigation] |

---

## Investment Required

| Phase | Cost | Timing |
|-------|------|--------|
| ASSESS | $[amount] | [dates] |
| MOBILIZE | $[amount] | [dates] |
| MIGRATE | $[amount] | [dates] |
| **Total** | $[amount] | |

---

## Success Criteria

| Criteria | Metric | Target |
|----------|--------|--------|
| Cost reduction | Annual savings | $[amount] |
| Migration completion | % workloads migrated | 100% |
| Performance | [metric] | [target] |
| Availability | Uptime | [%] |

---

## Recommendation

[Detailed recommendation with conditions if applicable]

---

## Approval

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Executive Sponsor | | | |
| Finance | | | |
| IT Leadership | | | |
```

### Step 5: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## TCO & Business Case - Complete
**Timestamp**: [ISO 8601]

**TCO Summary**:
- Current Annual Cost: $[amount]
- Target Annual Cost: $[amount]
- Annual Savings: $[amount] ([%])
- Migration Cost: $[amount]
- Payback Period: [months]

**Recommendation**: [Proceed / etc.]

**Key Assumptions**:
- [assumption 1]
- [assumption 2]

---
```

### Step 6: Update State

```markdown
- [x] TCO & Business Case
```

### Step 7: Present Completion Message

```markdown
## TCO & Business Case Complete

**Financial Summary**:

| Metric | Value |
|--------|-------|
| Annual Savings | $[amount] ([%]) |
| Migration Cost | $[amount] |
| Payback Period | [months] |
| 3-Year ROI | [%] |

**Recommendation**: [Proceed / Proceed with conditions / Do not proceed]

**REVIEW REQUIRED:**
Please examine:
- `map-docs/assess/tco-model.md`
- `map-docs/assess/business-case.md`

**MAP FUNDING NOTE:**
The TCO and business case are critical for MAP funding applications. Ensure assumptions are documented and defensible.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust assumptions or add cost categories
- **Approve & Continue** - Proceed to [Risk Assessment / Assess Phase Summary]
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| TCO Model | `map-docs/assess/tco-model.md` |
| Business Case | `map-docs/assess/business-case.md` |

---

## Cost Calculator References

For detailed AWS pricing calculations, see:
- `templates/artifacts/cost-calculators/ec2-rds-comparison.md`
- `templates/artifacts/cost-calculators/storage-migration.md`
- `templates/artifacts/cost-calculators/licensing-models.md`
