# Validation Checkpoint

**Purpose**: Comprehensive validation after each wave to confirm migration success

**Execution**: LOOP - Execute after each wave

**Phase**: MIGRATE (AWS MAP Phase 3)

## Prerequisites

- Wave execution complete
- Initial validation passed
- Stabilization period underway

## Overview

Validation checkpoints:
- Confirm migration success criteria met
- Verify system stability
- Approve rollback window closure
- Authorize next wave

## Step-by-Step Execution

### Step 1: Update State

Mark validation as in-progress:

```markdown
- [ ] Validation Checkpoint (Wave [N]) (IN PROGRESS)
```

### Step 2: Conduct Validation Review

Review all validation categories:

#### Functional Validation

```markdown
## Functional Validation

| Test Category | Tests | Passed | Failed | Pass Rate |
|---------------|-------|--------|--------|-----------|
| Core functionality | [n] | [n] | [n] | [%] |
| Edge cases | [n] | [n] | [n] | [%] |
| Error handling | [n] | [n] | [n] | [%] |
| **Total** | [n] | [n] | [n] | [%] |

**Functional Status**: [PASS / FAIL / CONDITIONAL]

**Failed Tests** (if any):
| Test | Expected | Actual | Severity | Disposition |
|------|----------|--------|----------|-------------|
| [test] | [expected] | [actual] | H/M/L | Fix/Accept/Defer |
```

#### Performance Validation

```markdown
## Performance Validation

| Metric | Baseline | Current | Target | Status |
|--------|----------|---------|--------|--------|
| Response Time (p50) | [ms] | [ms] | +/- 20% | [PASS/FAIL] |
| Response Time (p95) | [ms] | [ms] | +/- 30% | [PASS/FAIL] |
| Response Time (p99) | [ms] | [ms] | +/- 50% | [PASS/FAIL] |
| Throughput | [tps] | [tps] | +/- 10% | [PASS/FAIL] |
| Error Rate | [%] | [%] | < 1% | [PASS/FAIL] |
| CPU Utilization | [%] | [%] | < 80% | [PASS/FAIL] |
| Memory Utilization | [%] | [%] | < 80% | [PASS/FAIL] |

**Performance Status**: [PASS / FAIL / CONDITIONAL]

**Degradations** (if any):
| Metric | Degradation | Impact | Action |
|--------|-------------|--------|--------|
| [metric] | [%] | [impact] | [action] |
```

#### Data Validation

```markdown
## Data Validation

| Check | Source | Target | Status |
|-------|--------|--------|--------|
| Record count (Table A) | [n] | [n] | [MATCH/MISMATCH] |
| Record count (Table B) | [n] | [n] | [MATCH/MISMATCH] |
| Checksum validation | [hash] | [hash] | [MATCH/MISMATCH] |
| Sample queries | [result] | [result] | [MATCH/MISMATCH] |

**Data Integrity Status**: [PASS / FAIL]

**Discrepancies** (if any):
| Table/Check | Source | Target | Delta | Resolution |
|-------------|--------|--------|-------|------------|
| [table] | [value] | [value] | [delta] | [resolution] |
```

#### Integration Validation

```markdown
## Integration Validation

| Integration | Test Method | Expected | Actual | Status |
|-------------|-------------|----------|--------|--------|
| [Integration 1] | [method] | [expected] | [actual] | [PASS/FAIL] |
| [Integration 2] | [method] | [expected] | [actual] | [PASS/FAIL] |
| [External API] | [method] | [expected] | [actual] | [PASS/FAIL] |

**Integration Status**: [PASS / FAIL]
```

#### Operational Validation

```markdown
## Operational Validation

| Check | Status | Notes |
|-------|--------|-------|
| Monitoring active | [Y/N] | |
| Alerts firing correctly | [Y/N] | |
| Logs flowing | [Y/N] | |
| Backup running | [Y/N] | |
| Auto-scaling working | [Y/N] | |

**Operational Status**: [PASS / FAIL]
```

### Step 3: Assess Stabilization

Review stabilization period:

```markdown
## Stabilization Assessment

**Period**: [start date] - [current date] ([X] days)

### Issue Trend

| Day | Issues Opened | Issues Closed | Active |
|-----|---------------|---------------|--------|
| 1 | [n] | [n] | [n] |
| 2 | [n] | [n] | [n] |
| 3 | [n] | [n] | [n] |

### Active Issues

| ID | Issue | Severity | Status | Age |
|----|-------|----------|--------|-----|
| [id] | [issue] | H/M/L | [status] | [days] |

### Stability Indicators

| Indicator | Target | Current | Status |
|-----------|--------|---------|--------|
| Error rate | < 1% | [%] | [PASS/FAIL] |
| Availability | > 99.9% | [%] | [PASS/FAIL] |
| Incidents | 0 critical | [n] | [PASS/FAIL] |
| Performance | Stable | [trend] | [PASS/FAIL] |

**Stabilization Status**: [STABLE / STABILIZING / UNSTABLE]
```

### Step 4: Rollback Window Decision

Determine if rollback window can close:

```markdown
## Rollback Window Decision

**Rollback Window**: [start date] - [planned close date]
**Current Date**: [today]

### Closure Criteria

| Criterion | Required | Status |
|-----------|----------|--------|
| Functional validation passed | Yes | [MET/NOT MET] |
| Performance acceptable | Yes | [MET/NOT MET] |
| Data integrity verified | Yes | [MET/NOT MET] |
| No critical issues open | Yes | [MET/NOT MET] |
| Stabilization period complete | Yes | [MET/NOT MET] |
| Business sign-off | Yes | [MET/NOT MET] |

### Decision

**Close Rollback Window**: [YES / NO / EXTEND]

**If NO/EXTEND**:
- Reason: [reason]
- Extended to: [date]
- Actions needed: [actions]

**Approved By**: [name/role]
**Date**: [date]
```

### Step 5: Next Wave Authorization

If not final wave:

```markdown
## Next Wave Authorization

### Readiness Assessment

| Category | Status | Notes |
|----------|--------|-------|
| Current wave stable | [Y/N] | |
| Rollback window closed | [Y/N] | |
| Next wave runbook ready | [Y/N] | |
| Resources available | [Y/N] | |
| No blocking issues | [Y/N] | |

### Authorization

**Proceed to Wave [N+1]**: [APPROVED / NOT APPROVED / CONDITIONAL]

**Conditions** (if any):
- [condition]

**Approved By**: [name/role]
**Date**: [date]
```

### Step 6: Create Validation Report

Generate `map-docs/migrate/waves/wave-[N]-validation.md`:

```markdown
# Wave [N] Validation Report

**Wave**: [N] - [Name]
**Date**: [date]
**Status**: [PASSED / CONDITIONAL PASS / FAILED]

---

## Summary

| Category | Status |
|----------|--------|
| Functional | [PASS/FAIL] |
| Performance | [PASS/FAIL] |
| Data Integrity | [PASS/FAIL] |
| Integration | [PASS/FAIL] |
| Operational | [PASS/FAIL] |
| **Overall** | [PASS/FAIL] |

---

## Detailed Results

### Functional Validation
[Details from Step 2]

### Performance Validation
[Details from Step 2]

### Data Validation
[Details from Step 2]

### Integration Validation
[Details from Step 2]

### Operational Validation
[Details from Step 2]

---

## Stabilization

**Period**: [dates]
**Status**: [STABLE / STABILIZING]

| Metric | Target | Achieved |
|--------|--------|----------|
| Days stable | [X] | [Y] |
| Critical issues | 0 | [n] |
| Availability | 99.9% | [%] |

---

## Rollback Window

**Decision**: [CLOSED / EXTENDED]
**Closure Date**: [date]
**Approved By**: [name]

---

## Next Wave

**Authorization**: [APPROVED / NOT APPROVED]
**Next Wave**: Wave [N+1]
**Scheduled**: [date]

---

## Sign-Off

| Role | Name | Approval | Date |
|------|------|----------|------|
| Migration Lead | | [ ] | |
| Technical Lead | | [ ] | |
| Business Owner | | [ ] | |
```

### Step 7: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Validation Checkpoint (Wave [N]) - Complete
**Timestamp**: [ISO 8601]

**Validation Result**: [PASSED / CONDITIONAL / FAILED]
**Stabilization Status**: [STABLE / STABILIZING]
**Rollback Window**: [CLOSED / EXTENDED to date]
**Next Wave**: [AUTHORIZED / NOT AUTHORIZED]

**Key Metrics**:
- Functional: [PASS/FAIL]
- Performance: [PASS/FAIL]
- Data: [PASS/FAIL]

---
```

### Step 8: Update State

```markdown
- [x] Wave Execution (Wave [N])
- [x] Validation Checkpoint (Wave [N])
- [ ] Wave Execution (Wave [N+1]) (NEXT) OR
- [ ] Cutover Execution (if final wave)
```

### Step 9: Present Completion Message

```markdown
## Wave [N] Validation Complete

**Overall Status**: [PASSED / CONDITIONAL / FAILED]

| Category | Status |
|----------|--------|
| Functional | [PASS/FAIL] |
| Performance | [PASS/FAIL] |
| Data Integrity | [PASS/FAIL] |
| Integration | [PASS/FAIL] |
| Operational | [PASS/FAIL] |

**Stabilization**: [STABLE] ([X] days)
**Rollback Window**: [CLOSED / EXTENDED]

**REVIEW REQUIRED:**
Please examine: `map-docs/migrate/waves/wave-[N]-validation.md`

**WHAT'S NEXT?**

[If more waves]:
- **Next Wave**: Wave [N+1] authorized, scheduled for [date]

[If final wave]:
- **Next**: Cutover Execution (final cutover) OR Post-Migration Validation

You may:
- **Request Changes** - Address validation issues
- **Approve & Continue** - Proceed to next stage
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Validation Report | `map-docs/migrate/waves/wave-[N]-validation.md` |

---

## Handling Validation Failure

If validation fails:

1. **Assess impact** - Is it blocking?
2. **Document issues** - Full details in validation report
3. **Determine path**:
   - Fix and re-validate
   - Accept with conditions
   - Rollback
4. **Update timeline** - Communicate impact to stakeholders
5. **Log decision** - In audit and state file
