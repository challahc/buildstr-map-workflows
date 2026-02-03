# Optimization

**Purpose**: Optimize cost and performance of migrated workloads

**Execution**: CONDITIONAL

**Execute IF**: Cost optimization required, performance tuning needed, or stakeholder request
**Skip IF**: Costs on target, performance acceptable, no optimization scope

**Phase**: MIGRATE (AWS MAP Phase 3)

## Prerequisites

- Post-Migration Validation complete
- Workloads stable in target environment
- Cost and performance data available

## Overview

Optimization covers:
- Right-sizing compute resources
- Storage optimization
- Reserved capacity / Savings Plans
- Performance tuning
- Architecture improvements

## Step-by-Step Execution

### Step 1: Update State

Mark optimization as in-progress:

```markdown
- [ ] Optimization (IN PROGRESS)
```

### Step 2: Analyze Current State

Gather optimization opportunities:

```markdown
## Current State Analysis

### Compute Analysis

| Instance | Type | Avg CPU | Avg Memory | Recommendation |
|----------|------|---------|------------|----------------|
| [instance 1] | [type] | [%] | [%] | Right-size / OK |
| [instance 2] | [type] | [%] | [%] | Right-size / OK |

### Database Analysis

| Database | Type | Avg CPU | Storage | Recommendation |
|----------|------|---------|---------|----------------|
| [db 1] | [type] | [%] | [usage] | Right-size / OK |

### Storage Analysis

| Volume/Bucket | Type | Size | Usage | Recommendation |
|---------------|------|------|-------|----------------|
| [vol 1] | [type] | [GB] | [%] | Resize / Archive / OK |

### Network Analysis

| Resource | Monthly Transfer | Cost | Recommendation |
|----------|------------------|------|----------------|
| NAT Gateway | [GB] | $[amt] | Review / OK |
| Data Transfer | [GB] | $[amt] | Review / OK |
```

### Step 3: Identify Optimization Opportunities

Categorize opportunities:

```markdown
## Optimization Opportunities

### Quick Wins (< 1 week)

| ID | Opportunity | Savings | Effort | Risk |
|----|-------------|---------|--------|------|
| OPT-001 | [opportunity] | $[amt]/mo | [days] | Low |
| OPT-002 | [opportunity] | $[amt]/mo | [days] | Low |

### Medium-Term (1-4 weeks)

| ID | Opportunity | Savings | Effort | Risk |
|----|-------------|---------|--------|------|
| OPT-003 | [opportunity] | $[amt]/mo | [days] | Medium |

### Long-Term (1+ months)

| ID | Opportunity | Savings | Effort | Risk |
|----|-------------|---------|--------|------|
| OPT-004 | [opportunity] | $[amt]/mo | [weeks] | Medium |

### Total Potential Savings

| Category | Monthly | Annual |
|----------|---------|--------|
| Quick Wins | $[amt] | $[amt] |
| Medium-Term | $[amt] | $[amt] |
| Long-Term | $[amt] | $[amt] |
| **Total** | $[amt] | $[amt] |
```

### Step 4: Right-Sizing Analysis

Detailed compute optimization:

```markdown
## Right-Sizing Recommendations

### EC2 Instances

| Instance | Current | Recommended | Monthly Savings |
|----------|---------|-------------|-----------------|
| [name] | m5.xlarge | m5.large | $[amt] |
| [name] | r5.2xlarge | r5.xlarge | $[amt] |

**Justification**:
- [Instance 1]: CPU avg 25%, Memory avg 40% - can reduce size
- [Instance 2]: CPU avg 30%, Memory avg 60% - can reduce size

### RDS Instances

| Instance | Current | Recommended | Monthly Savings |
|----------|---------|-------------|-----------------|
| [name] | db.r5.xlarge | db.r5.large | $[amt] |

### Reserved Instances / Savings Plans

| Resource Type | On-Demand Cost | Reserved Cost | Savings | Commitment |
|---------------|----------------|---------------|---------|------------|
| EC2 | $[amt]/mo | $[amt]/mo | [%] | 1 year / 3 year |
| RDS | $[amt]/mo | $[amt]/mo | [%] | 1 year / 3 year |

**Recommendation**: Purchase [X] year commitment for $[amt] annual savings
```

### Step 5: Storage Optimization

```markdown
## Storage Optimization

### EBS Volumes

| Volume | Current Type | Current Size | Recommended | Savings |
|--------|--------------|--------------|-------------|---------|
| [vol] | gp3 | 500 GB | 200 GB | $[amt]/mo |
| [vol] | io2 | 100 GB | gp3 | $[amt]/mo |

### S3 Storage

| Bucket | Current Class | Recommended | Savings |
|--------|---------------|-------------|---------|
| [bucket] | Standard | Intelligent-Tiering | $[amt]/mo |
| [bucket] | Standard | Glacier (archive) | $[amt]/mo |

### Snapshot Cleanup

| Snapshot Type | Count | Age | Recommendation |
|---------------|-------|-----|----------------|
| Manual EC2 | [n] | >90 days | Delete [n] |
| Automated | [n] | - | Reduce retention |
```

### Step 6: Performance Optimization

```markdown
## Performance Optimization

### Identified Issues

| Issue | Impact | Resolution |
|-------|--------|------------|
| [issue 1] | [impact] | [resolution] |
| [issue 2] | [impact] | [resolution] |

### Recommended Improvements

| Improvement | Current | Target | Benefit |
|-------------|---------|--------|---------|
| [improvement] | [current] | [target] | [benefit] |

### Database Tuning

| Database | Issue | Recommendation | Impact |
|----------|-------|----------------|--------|
| [db] | [issue] | [recommendation] | [impact] |

### Application Tuning

| Application | Issue | Recommendation | Impact |
|-------------|-------|----------------|--------|
| [app] | [issue] | [recommendation] | [impact] |
```

### Step 7: Execute Quick Wins

Implement low-risk optimizations:

```markdown
## Quick Win Implementation

| ID | Optimization | Status | Savings Realized |
|----|--------------|--------|------------------|
| OPT-001 | [description] | Complete | $[amt]/mo |
| OPT-002 | [description] | Complete | $[amt]/mo |

**Quick Win Total**: $[amt]/mo ($[amt] annual)
```

### Step 8: Create Optimization Report

Generate `map-docs/migrate/optimization-report.md`:

```markdown
# Optimization Report

**Project**: [name]
**Date**: [date]
**Period Analyzed**: [start] - [end]

---

## Executive Summary

**Total Optimization Potential**: $[amt]/year

| Category | Monthly Savings | Annual Savings | Status |
|----------|-----------------|----------------|--------|
| Quick Wins | $[amt] | $[amt] | Implemented |
| Medium-Term | $[amt] | $[amt] | Planned |
| Long-Term | $[amt] | $[amt] | Backlog |
| **Total** | $[amt] | $[amt] | |

---

## Current Costs

| Category | Monthly | Annual |
|----------|---------|--------|
| Compute | $[amt] | $[amt] |
| Storage | $[amt] | $[amt] |
| Database | $[amt] | $[amt] |
| Network | $[amt] | $[amt] |
| Other | $[amt] | $[amt] |
| **Total** | $[amt] | $[amt] |

---

## Cost vs. TCO Projection

| Metric | Projected | Actual | Variance |
|--------|-----------|--------|----------|
| Annual Cost | $[amt] | $[amt] | [%] |
| Savings vs. Baseline | $[amt] | $[amt] | [%] |

---

## Optimization Details

### Right-Sizing

[Details from Step 4]

### Storage

[Details from Step 5]

### Performance

[Details from Step 6]

---

## Implemented Optimizations

| ID | Optimization | Date | Monthly Savings |
|----|--------------|------|-----------------|
| OPT-001 | [description] | [date] | $[amt] |
| OPT-002 | [description] | [date] | $[amt] |

**Total Implemented**: $[amt]/month

---

## Planned Optimizations

| ID | Optimization | Target Date | Monthly Savings | Owner |
|----|--------------|-------------|-----------------|-------|
| OPT-003 | [description] | [date] | $[amt] | [owner] |

---

## Reserved Capacity Recommendations

| Resource | Type | Commitment | Monthly Savings | Annual Savings |
|----------|------|------------|-----------------|----------------|
| EC2 | Savings Plan | 1 year | $[amt] | $[amt] |
| RDS | Reserved | 1 year | $[amt] | $[amt] |

**Note**: Requires [X] months of stable usage before commitment recommended.

---

## Ongoing Optimization

### Monitoring

- AWS Cost Explorer dashboard configured
- Budget alerts set at $[threshold]
- Weekly cost review scheduled

### Tools

| Tool | Purpose | Status |
|------|---------|--------|
| AWS Compute Optimizer | Right-sizing | Enabled |
| AWS Trusted Advisor | Best practices | Enabled |
| S3 Intelligent-Tiering | Storage optimization | Enabled |

---

## Recommendations

1. **Immediate**: Implement quick wins ([list])
2. **30 Days**: Review reserved capacity options
3. **60 Days**: Implement medium-term optimizations
4. **Ongoing**: Monthly cost review cadence

---

## Sign-Off

| Role | Name | Approval | Date |
|------|------|----------|------|
| Cloud Engineer | | [ ] | |
| Finance | | [ ] | |
| Project Lead | | [ ] | |
```

### Step 9: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Optimization - Complete
**Timestamp**: [ISO 8601]

**Optimization Summary**:
- Quick Wins Implemented: $[amt]/month savings
- Medium-Term Identified: $[amt]/month potential
- Long-Term Identified: $[amt]/month potential

**Total Annual Savings Potential**: $[amt]
**Implemented to Date**: $[amt]

---
```

### Step 10: Update State

```markdown
- [x] Optimization
- [ ] Project Closure (NEXT)
```

### Step 11: Present Completion Message

```markdown
## Optimization Complete

**Summary**:

| Category | Monthly Savings | Status |
|----------|-----------------|--------|
| Implemented | $[amt] | Complete |
| Planned | $[amt] | Scheduled |
| Total Potential | $[amt] | |

**Key Optimizations**:
- [Optimization 1]: $[amt]/month
- [Optimization 2]: $[amt]/month

**REVIEW REQUIRED:**
Please examine: `map-docs/migrate/optimization-report.md`

**MAP FUNDING NOTE:**
Cost optimization demonstrates value realization for MAP Phase 3.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust optimization plan
- **Approve & Continue** - Proceed to Project Closure
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Optimization Report | `map-docs/migrate/optimization-report.md` |

---

## Notes

- Optimization is ongoing beyond project closure
- Establish cadence for regular cost reviews
- Consider FinOps practices for long-term governance
- Reserved capacity requires usage stability first
