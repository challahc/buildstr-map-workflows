# Pilot Migration

**Purpose**: Execute first wave migration as proof of concept

**Execution**: ALWAYS

**Phase**: MOBILIZE (AWS MAP Phase 2)

## Prerequisites

- Gap Remediation Plan: Critical (P1) gaps completed
- Wave Plan: Pilot wave defined
- Runbook: Pilot runbook created and reviewed
- Landing Zone: Target environment ready

## Overview

The pilot migration:
- Validates migration process and tooling
- Identifies issues before production waves
- Builds team confidence
- Provides data for refining estimates
- Produces evidence for MAP funding

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Pilot Migration (IN PROGRESS)
```

### Step 2: Confirm Readiness

Verify all prerequisites:

```markdown
## Pilot Readiness Checklist

### Gap Remediation
- [ ] All P1 (Critical) gaps closed
- [ ] P2 gaps not blocking pilot documented

### Environment
- [ ] Target AWS environment provisioned
- [ ] Network connectivity tested
- [ ] IAM roles configured
- [ ] Monitoring enabled

### Runbook
- [ ] Pilot runbook finalized
- [ ] Tabletop walkthrough completed
- [ ] Team trained on procedures

### Resources
- [ ] Team scheduled and confirmed
- [ ] Change window approved
- [ ] Support contacts available

### Communication
- [ ] Stakeholders informed
- [ ] User notification sent (if applicable)
```

If any critical item not ready, STOP and address before proceeding.

### Step 3: Conduct Go/No-Go Meeting

Before pilot execution:

```markdown
## Go/No-Go Checklist

| Category | Status | Notes |
|----------|--------|-------|
| Technical Readiness | GO / NO-GO | |
| Team Readiness | GO / NO-GO | |
| Environment Readiness | GO / NO-GO | |
| Business Approval | GO / NO-GO | |
| Rollback Plan | GO / NO-GO | |

**Overall Decision**: [ ] GO / [ ] NO-GO
**Decision Maker**: [name]
**Decision Time**: [timestamp]
```

### Step 4: Execute Pilot Migration

Follow the pilot runbook step-by-step:

1. Pre-migration preparation
2. Data migration
3. Application migration
4. Cutover
5. Validation
6. Completion

**During Execution**:
- Track actual vs. planned times
- Log all issues encountered
- Take screenshots of validation
- Note deviations from runbook

### Step 5: Validate Pilot

Comprehensive validation:

```markdown
## Pilot Validation Results

### Functional Validation

| Test Case | Expected | Actual | Pass/Fail |
|-----------|----------|--------|-----------|
| [test 1] | [expected] | [actual] | [P/F] |
| [test 2] | [expected] | [actual] | [P/F] |

**Functional Result**: [PASS / FAIL]

### Performance Validation

| Metric | Baseline | Post-Migration | Variance | Pass/Fail |
|--------|----------|----------------|----------|-----------|
| Response Time | [ms] | [ms] | [%] | [P/F] |
| Throughput | [tps] | [tps] | [%] | [P/F] |
| CPU | [%] | [%] | [%] | [P/F] |
| Memory | [%] | [%] | [%] | [P/F] |

**Performance Result**: [PASS / FAIL]

### Data Validation

| Check | Source | Target | Match | Pass/Fail |
|-------|--------|--------|-------|-----------|
| Record Count | [n] | [n] | [Y/N] | [P/F] |
| Checksum | [hash] | [hash] | [Y/N] | [P/F] |
| Sample Data | [sample] | [sample] | [Y/N] | [P/F] |

**Data Result**: [PASS / FAIL]

### Overall Pilot Result

**Status**: [SUCCESS / PARTIAL SUCCESS / FAILURE]
**Rollback Required**: [YES / NO]
```

### Step 6: Document Lessons Learned

Capture what worked and what didn't:

```markdown
## Lessons Learned

### What Went Well
- [item 1]
- [item 2]

### What Could Be Improved
- [item 1]
- [item 2]

### Runbook Updates Needed
- [update 1]
- [update 2]

### Estimate Adjustments
- Original estimate: [time]
- Actual time: [time]
- Adjustment factor: [x]
```

### Step 7: Create Pilot Results Report

Generate `map-docs/mobilize/pilot-results.md`:

```markdown
# Pilot Migration Results

**Project**: [name]
**Pilot Wave**: Wave 1
**Date**: [date]

---

## Executive Summary

**Overall Result**: [SUCCESS / PARTIAL SUCCESS / FAILURE]

| Metric | Value |
|--------|-------|
| Applications Migrated | [n] |
| Data Migrated | [size] |
| Planned Duration | [hours] |
| Actual Duration | [hours] |
| Issues Encountered | [n] |
| Rollback Required | [Yes/No] |

---

## Pilot Scope

| Application | Strategy | Source | Target | Result |
|-------------|----------|--------|--------|--------|
| [app 1] | [7R] | [source] | [target] | [SUCCESS/FAIL] |
| [app 2] | [7R] | [source] | [target] | [SUCCESS/FAIL] |

---

## Timeline

| Phase | Planned | Actual | Variance |
|-------|---------|--------|----------|
| Preparation | [time] | [time] | [+/-] |
| Data Migration | [time] | [time] | [+/-] |
| Application Migration | [time] | [time] | [+/-] |
| Cutover | [time] | [time] | [+/-] |
| Validation | [time] | [time] | [+/-] |
| **Total** | [time] | [time] | [+/-] |

---

## Validation Results

### Functional Testing

| Test | Result | Notes |
|------|--------|-------|
| [test 1] | PASS/FAIL | [notes] |
| [test 2] | PASS/FAIL | [notes] |

**Overall Functional**: [PASS / FAIL]

### Performance Testing

| Metric | Baseline | Post-Mig | Variance | Acceptable | Result |
|--------|----------|----------|----------|------------|--------|
| Response Time | [ms] | [ms] | [%] | +/- 20% | [P/F] |
| Throughput | [tps] | [tps] | [%] | +/- 10% | [P/F] |

**Overall Performance**: [PASS / FAIL]

### Data Integrity

| Validation | Result | Notes |
|------------|--------|-------|
| Record counts match | [Y/N] | |
| Checksums match | [Y/N] | |
| Sample data verified | [Y/N] | |

**Overall Data Integrity**: [PASS / FAIL]

---

## Issues Encountered

| # | Issue | Severity | Resolution | Time Impact |
|---|-------|----------|------------|-------------|
| 1 | [issue] | H/M/L | [resolution] | [minutes] |
| 2 | [issue] | H/M/L | [resolution] | [minutes] |

---

## Lessons Learned

### What Worked Well

1. [item]
2. [item]
3. [item]

### What Needs Improvement

| Finding | Impact | Recommendation |
|---------|--------|----------------|
| [finding] | [impact] | [recommendation] |
| [finding] | [impact] | [recommendation] |

### Runbook Updates

| Section | Change Needed | Owner |
|---------|---------------|-------|
| [section] | [change] | [owner] |

---

## Impact on Future Waves

### Estimate Refinement

| Activity | Original Estimate | Recommended |
|----------|------------------|-------------|
| [activity] | [time] | [time] |

**Adjustment Factor**: [x] (multiply original estimates by this)

### Risk Updates

| New/Updated Risk | Impact | Mitigation |
|------------------|--------|------------|
| [risk] | [impact] | [mitigation] |

### Process Changes

- [change 1]
- [change 2]

---

## Stabilization Status

**Stabilization Period**: [dates]
**Rollback Window Closes**: [date/time]

**Day 1 Status**:
- Application stable: [Y/N]
- Performance acceptable: [Y/N]
- Issues outstanding: [count]

**Day 3 Status**:
- Application stable: [Y/N]
- Performance acceptable: [Y/N]
- Issues outstanding: [count]

**Day 7 Status**:
- Application stable: [Y/N]
- Ready to close rollback window: [Y/N]

---

## Evidence

| Evidence Type | Location |
|---------------|----------|
| Migration logs | [path] |
| Validation screenshots | [path] |
| Performance metrics | [path] |
| Issue tickets | [IDs] |

---

## Recommendation

**Proceed to Wave 2**: [YES / YES WITH CONDITIONS / NO]

**Conditions (if any)**:
- [condition 1]
- [condition 2]

---

## Approvals

| Role | Name | Approval | Date |
|------|------|----------|------|
| Migration Lead | | [ ] | |
| Technical Lead | | [ ] | |
| Business Owner | | [ ] | |
```

### Step 8: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Pilot Migration - Complete
**Timestamp**: [ISO 8601]

**Result**: [SUCCESS / PARTIAL SUCCESS / FAILURE]

**Applications Migrated**: [count]
**Duration**: [planned] planned, [actual] actual
**Issues**: [count]
**Rollback**: [Yes/No]

**Key Findings**:
- [finding 1]
- [finding 2]

**Recommendation**: [Proceed to Wave 2 / etc.]

---
```

### Step 9: Update State

```markdown
- [x] Pilot Migration
```

Update decisions log with pilot outcome.

### Step 10: Present Completion Message

```markdown
## Pilot Migration Complete

**Result**: [SUCCESS / PARTIAL SUCCESS / FAILURE]

**Summary**:
| Metric | Value |
|--------|-------|
| Applications Migrated | [n] |
| Planned Duration | [hours] |
| Actual Duration | [hours] |
| Issues Encountered | [n] |

**Validation**: [All tests passed / Some tests failed]

**Lessons Learned**: [count] items documented

**REVIEW REQUIRED:**
Please examine: `map-docs/mobilize/pilot-results.md`

**MAP FUNDING NOTE:**
Successful pilot demonstrates migration capability for MAP Phase 2 funding.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Address issues before proceeding
- **Approve & Continue** - Proceed to Cutover Planning

**Recommendation**: [Proceed / Address issues first]
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Pilot Results | `map-docs/mobilize/pilot-results.md` |

---

## Handling Pilot Failure

If pilot fails:

1. **Document failure** - Full root cause analysis
2. **Identify fixes** - What needs to change
3. **Update artifacts** - Runbook, wave plan, risk register
4. **Re-execute pilot** - After fixes applied
5. **Log in audit** - Both failure and re-attempt
