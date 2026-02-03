# Post-Migration Validation

**Purpose**: Comprehensive validation after all migration complete

**Execution**: ALWAYS

**Phase**: MIGRATE (AWS MAP Phase 3)

## Prerequisites

- All waves complete and validated
- Cutover execution complete (if applicable)
- Stabilization period underway or complete

## Overview

Post-migration validation provides:
- Full-scope validation across all migrated workloads
- Performance comparison vs. baseline
- Cost validation vs. TCO projections
- Operational readiness confirmation
- Evidence for MAP funding closure

## Step-by-Step Execution

### Step 1: Update State

Mark validation as in-progress:

```markdown
- [ ] Post-Migration Validation (IN PROGRESS)
```

### Step 2: Comprehensive Functional Validation

Validate all migrated applications:

```markdown
## Functional Validation - All Workloads

### Application-Level Validation

| Application | Test Cases | Passed | Failed | Pass Rate |
|-------------|------------|--------|--------|-----------|
| [App 1] | [n] | [n] | [n] | [%] |
| [App 2] | [n] | [n] | [n] | [%] |
| [App N] | [n] | [n] | [n] | [%] |
| **Total** | [n] | [n] | [n] | [%] |

### Integration Validation

| Integration | Source App | Target App | Status |
|-------------|------------|------------|--------|
| [Integration 1] | [app] | [app] | [PASS/FAIL] |
| [Integration 2] | [app] | [external] | [PASS/FAIL] |

### End-to-End Testing

| Business Process | Test | Result | Notes |
|-----------------|------|--------|-------|
| [Process 1] | [description] | [PASS/FAIL] | |
| [Process 2] | [description] | [PASS/FAIL] | |

**Functional Status**: [PASS / CONDITIONAL / FAIL]
```

### Step 3: Performance Comparison

Compare against original baseline:

```markdown
## Performance Comparison

### Response Time

| Application | Baseline (p50) | Current (p50) | Variance | Target | Status |
|-------------|----------------|---------------|----------|--------|--------|
| [App 1] | [ms] | [ms] | [%] | +/-20% | [PASS/FAIL] |
| [App 2] | [ms] | [ms] | [%] | +/-20% | [PASS/FAIL] |

### Throughput

| Application | Baseline | Current | Variance | Target | Status |
|-------------|----------|---------|----------|--------|--------|
| [App 1] | [tps] | [tps] | [%] | +/-10% | [PASS/FAIL] |

### Resource Utilization

| Resource | Expected | Actual | Status |
|----------|----------|--------|--------|
| CPU Average | [%] | [%] | [OK/HIGH/LOW] |
| Memory Average | [%] | [%] | [OK/HIGH/LOW] |
| Storage IOPS | [n] | [n] | [OK/HIGH/LOW] |

### Database Performance

| Metric | Baseline | Current | Status |
|--------|----------|---------|--------|
| Query latency (avg) | [ms] | [ms] | [PASS/FAIL] |
| Connection pool | [n] | [n] | [OK] |
| Lock waits | [n] | [n] | [OK] |

**Performance Status**: [PASS / CONDITIONAL / FAIL]
```

### Step 4: Data Integrity Validation

Full data validation:

```markdown
## Data Integrity Validation

### Record Counts

| Table/Dataset | Source Count | Target Count | Match |
|---------------|--------------|--------------|-------|
| [Table 1] | [n] | [n] | [Y/N] |
| [Table 2] | [n] | [n] | [Y/N] |

### Checksum Validation

| Dataset | Source Hash | Target Hash | Match |
|---------|-------------|-------------|-------|
| [Dataset 1] | [hash] | [hash] | [Y/N] |

### Business Data Validation

| Validation | Expected | Actual | Status |
|------------|----------|--------|--------|
| [Business metric 1] | [value] | [value] | [MATCH/MISMATCH] |
| [Business metric 2] | [value] | [value] | [MATCH/MISMATCH] |

**Data Integrity Status**: [PASS / FAIL]
```

### Step 5: Cost Validation

Compare actual costs to TCO projections:

```markdown
## Cost Validation

### Current Month Costs

| Category | Projected | Actual | Variance |
|----------|-----------|--------|----------|
| Compute (EC2/RDS) | $[amt] | $[amt] | [%] |
| Storage (EBS/S3) | $[amt] | $[amt] | [%] |
| Network | $[amt] | $[amt] | [%] |
| Other | $[amt] | $[amt] | [%] |
| **Total** | $[amt] | $[amt] | [%] |

### Projected Annual

| Metric | TCO Projection | Current Run Rate | Variance |
|--------|----------------|------------------|----------|
| Annual Cost | $[amt] | $[amt] | [%] |
| Savings vs. Baseline | $[amt] | $[amt] | [%] |

### Cost Anomalies

| Category | Issue | Resolution |
|----------|-------|------------|
| [category] | [issue] | [action] |

**Cost Status**: [ON TARGET / OVER / UNDER]
```

### Step 6: Operational Validation

Confirm operational readiness:

```markdown
## Operational Validation

### Monitoring & Alerting

| Check | Status | Notes |
|-------|--------|-------|
| CloudWatch metrics | [Active/Issue] | |
| Custom dashboards | [Active/Issue] | |
| Alert routing | [Tested/Issue] | |
| On-call integration | [Tested/Issue] | |

### Backup & Recovery

| Check | Status | Notes |
|-------|--------|-------|
| Automated backups | [Running/Issue] | |
| Backup retention | [Correct/Issue] | |
| Recovery test | [Passed/Not tested] | |

### Security

| Check | Status | Notes |
|-------|--------|-------|
| IAM roles correct | [Y/N] | |
| Security groups | [Y/N] | |
| Encryption enabled | [Y/N] | |
| Compliance scan | [Passed/Issue] | |

### Documentation

| Document | Status | Location |
|----------|--------|----------|
| Architecture diagram | [Updated/Pending] | |
| Runbooks | [Updated/Pending] | |
| DR procedures | [Updated/Pending] | |

**Operational Status**: [READY / NEEDS WORK]
```

### Step 7: User Acceptance

Gather user feedback:

```markdown
## User Acceptance

### User Feedback Summary

| Category | Positive | Neutral | Negative |
|----------|----------|---------|----------|
| Performance | [n] | [n] | [n] |
| Functionality | [n] | [n] | [n] |
| Reliability | [n] | [n] | [n] |

### Issues Reported by Users

| Issue | Severity | Status | Resolution |
|-------|----------|--------|------------|
| [issue] | H/M/L | [status] | [resolution] |

### User Sign-Off

| User Group | Representative | Approval | Date |
|------------|---------------|----------|------|
| [Group 1] | [name] | [ ] | |
| [Group 2] | [name] | [ ] | |

**User Acceptance Status**: [ACCEPTED / CONDITIONAL / NOT ACCEPTED]
```

### Step 8: Create Validation Report

Generate `map-docs/migrate/validation-report.md`:

```markdown
# Post-Migration Validation Report

**Project**: [name]
**Date**: [date]
**Status**: [VALIDATED / CONDITIONAL / NOT VALIDATED]

---

## Executive Summary

| Category | Status | Notes |
|----------|--------|-------|
| Functional | [PASS/FAIL] | |
| Performance | [PASS/FAIL] | |
| Data Integrity | [PASS/FAIL] | |
| Cost | [ON TARGET/OVER/UNDER] | |
| Operational | [READY/NEEDS WORK] | |
| User Acceptance | [ACCEPTED/NOT] | |
| **Overall** | [VALIDATED/CONDITIONAL] | |

---

## Migration Summary

| Metric | Value |
|--------|-------|
| Applications Migrated | [n] |
| Databases Migrated | [n] |
| Data Volume | [TB] |
| Total Waves | [n] |
| Calendar Duration | [weeks] |
| Rollbacks | [n] |

---

## Functional Validation

[Details from Step 2]

---

## Performance Comparison

[Details from Step 3]

**Summary**: Performance is [within/outside] acceptable thresholds.

---

## Data Integrity

[Details from Step 4]

**Summary**: Data integrity [verified/issues found].

---

## Cost Analysis

[Details from Step 5]

**Summary**: Costs are [on target/over/under] by [%].

---

## Operational Readiness

[Details from Step 6]

**Summary**: Operations [ready/needs attention].

---

## User Acceptance

[Details from Step 7]

**Summary**: Users [accepted/have concerns].

---

## Outstanding Issues

| Issue | Severity | Owner | Target Resolution |
|-------|----------|-------|-------------------|
| [issue] | H/M/L | [owner] | [date] |

---

## Recommendations

1. [Recommendation 1]
2. [Recommendation 2]
3. [Recommendation 3]

---

## Conclusion

**Overall Validation Status**: [VALIDATED / CONDITIONAL / NOT VALIDATED]

**Conditions (if any)**:
- [condition 1]
- [condition 2]

---

## Sign-Off

| Role | Name | Approval | Date |
|------|------|----------|------|
| Migration Lead | | [ ] | |
| Technical Lead | | [ ] | |
| Operations Lead | | [ ] | |
| Business Owner | | [ ] | |
| Executive Sponsor | | [ ] | |
```

### Step 9: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Post-Migration Validation - Complete
**Timestamp**: [ISO 8601]

**Overall Status**: [VALIDATED / CONDITIONAL / NOT VALIDATED]

**Category Results**:
- Functional: [PASS/FAIL]
- Performance: [PASS/FAIL]
- Data: [PASS/FAIL]
- Cost: [ON TARGET/OVER/UNDER]
- Operational: [READY/NEEDS WORK]
- User Acceptance: [ACCEPTED/NOT]

**Outstanding Issues**: [count]

---
```

### Step 10: Update State

```markdown
- [x] Post-Migration Validation
- [ ] Optimization (CONDITIONAL) OR
- [ ] Project Closure (NEXT)
```

### Step 11: Present Completion Message

```markdown
## Post-Migration Validation Complete

**Overall Status**: [VALIDATED / CONDITIONAL]

| Category | Status |
|----------|--------|
| Functional | [PASS/FAIL] |
| Performance | [PASS/FAIL] |
| Data Integrity | [PASS/FAIL] |
| Cost | [ON TARGET/OVER/UNDER] |
| Operational | [READY/NEEDS WORK] |
| User Acceptance | [ACCEPTED/NOT] |

**Outstanding Issues**: [count]

**REVIEW REQUIRED:**
Please examine: `map-docs/migrate/validation-report.md`

**MAP FUNDING NOTE:**
This validation report provides evidence for MAP Phase 3 funding and project closure.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Address validation issues
- **Approve & Continue** - Proceed to [Optimization / Project Closure]
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Validation Report | `map-docs/migrate/validation-report.md` |
