# Wave Execution

**Purpose**: Execute migration for each wave following the runbook

**Execution**: LOOP - Execute for each wave (Wave 2, 3, ... N)

**Phase**: MIGRATE (AWS MAP Phase 3)

## Prerequisites

- MOBILIZE phase complete
- Pilot migration successful
- Runbook for this wave finalized
- Go/No-Go criteria met

## Overview

Wave execution follows the established runbook with:
- Pre-migration preparation
- Migration execution
- Validation
- Documentation

This stage repeats for each wave after the pilot.

## Step-by-Step Execution

### Step 1: Update State

Mark wave as in-progress:

```markdown
- [ ] Wave Execution (Wave [N]) (IN PROGRESS)
```

### Step 2: Pre-Wave Checklist

Verify readiness:

```markdown
## Wave [N] Pre-Migration Checklist

### Prerequisites
- [ ] Previous wave stable (stabilization period complete)
- [ ] Rollback window for previous wave closed
- [ ] Runbook for this wave finalized
- [ ] Team scheduled and confirmed

### Technical Readiness
- [ ] Target environment provisioned
- [ ] Network connectivity verified
- [ ] IAM roles configured
- [ ] Monitoring enabled
- [ ] Source backup completed

### Business Readiness
- [ ] Change request approved
- [ ] Stakeholders notified
- [ ] User communication sent

### Go/No-Go
- [ ] All criteria met
- [ ] Decision: GO
- [ ] Approved by: [name]
```

### Step 3: Execute Wave Runbook

Follow the wave-specific runbook:

1. **Preparation Phase**
   - Announce migration start
   - Verify source and target environments
   - Take final backup

2. **Data Migration Phase**
   - Execute data transfer
   - Validate data integrity
   - Confirm sync complete

3. **Application Migration Phase**
   - Deploy application to target
   - Configure settings
   - Update connections

4. **Cutover Phase**
   - Update DNS/Load Balancer
   - Verify traffic routing
   - Standby source (don't decommission yet)

5. **Validation Phase**
   - Functional testing
   - Performance testing
   - Integration testing

### Step 4: Track Execution

Create execution log:

```markdown
## Wave [N] Execution Log

**Date**: [date]
**Start Time**: [time]

### Timeline

| Phase | Planned | Actual | Notes |
|-------|---------|--------|-------|
| Preparation | [time] | [time] | |
| Data Migration | [time] | [time] | |
| Application Migration | [time] | [time] | |
| Cutover | [time] | [time] | |
| Validation | [time] | [time] | |
| **Total** | [time] | [time] | |

### Issues Encountered

| Time | Issue | Severity | Resolution | Impact |
|------|-------|----------|------------|--------|
| [time] | [issue] | H/M/L | [resolution] | [impact] |

### Validation Results

| Test | Result | Notes |
|------|--------|-------|
| Functional | PASS/FAIL | |
| Performance | PASS/FAIL | |
| Integration | PASS/FAIL | |

### Outcome

**Status**: [SUCCESS / PARTIAL SUCCESS / FAILURE]
**Rollback Required**: [Yes / No]
**End Time**: [time]
```

### Step 5: Create Wave Execution Report

Generate `map-docs/migrate/waves/wave-[N]-execution.md`:

```markdown
# Wave [N] Execution Report

**Wave**: [N] - [Name]
**Date**: [date]
**Status**: [SUCCESS / PARTIAL SUCCESS / FAILURE]

---

## Summary

| Metric | Planned | Actual |
|--------|---------|--------|
| Duration | [hours] | [hours] |
| Applications | [n] | [n] |
| Data Volume | [size] | [size] |
| Issues | 0 | [n] |

---

## Applications Migrated

| Application | Strategy | Source | Target | Result |
|-------------|----------|--------|--------|--------|
| [app 1] | [7R] | [source] | [target] | SUCCESS/FAIL |
| [app 2] | [7R] | [source] | [target] | SUCCESS/FAIL |

---

## Execution Timeline

| Phase | Start | End | Duration | Status |
|-------|-------|-----|----------|--------|
| Preparation | [time] | [time] | [min] | Complete |
| Data Migration | [time] | [time] | [min] | Complete |
| App Migration | [time] | [time] | [min] | Complete |
| Cutover | [time] | [time] | [min] | Complete |
| Validation | [time] | [time] | [min] | Complete |

---

## Validation Results

### Functional Testing

| Test Case | Expected | Actual | Pass/Fail |
|-----------|----------|--------|-----------|
| [test 1] | [expected] | [actual] | [P/F] |
| [test 2] | [expected] | [actual] | [P/F] |

### Performance Testing

| Metric | Baseline | Post-Migration | Variance | Pass/Fail |
|--------|----------|----------------|----------|-----------|
| Response Time | [ms] | [ms] | [%] | [P/F] |
| Throughput | [tps] | [tps] | [%] | [P/F] |

### Data Validation

| Check | Result |
|-------|--------|
| Record counts | MATCH / MISMATCH |
| Checksums | MATCH / MISMATCH |
| Sample data | VERIFIED |

---

## Issues

| ID | Issue | Severity | Resolution | Time Impact |
|----|-------|----------|------------|-------------|
| W[N]-001 | [issue] | H/M/L | [resolution] | [minutes] |

---

## Runbook Deviations

| Step | Planned | Actual | Reason |
|------|---------|--------|--------|
| [step] | [planned] | [actual] | [reason] |

---

## Lessons Learned

### What Worked Well
- [item]

### What Needs Improvement
- [item]

### Runbook Updates Needed
- [update]

---

## Stabilization

**Stabilization Period**: [start date] - [end date]
**Rollback Window Closes**: [date/time]

| Day | Status | Issues |
|-----|--------|--------|
| Day 1 | Monitoring | [issues] |
| Day 3 | Stable | [issues] |
| Day 7 | Ready to close | [issues] |

---

## Next Wave Readiness

**Next Wave**: Wave [N+1]
**Scheduled**: [date]
**Status**: [Ready / Blocked]

**Blocking Items** (if any):
- [item]
```

### Step 6: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Wave [N] Execution - Complete
**Timestamp**: [ISO 8601]

**Result**: [SUCCESS / PARTIAL SUCCESS / FAILURE]

**Applications**: [count] migrated
**Duration**: [planned] planned, [actual] actual
**Issues**: [count]
**Rollback**: [Yes/No]

**Next**: Wave [N+1] scheduled for [date] OR Validation Checkpoint

---
```

### Step 7: Update State

```markdown
- [x] Wave Execution (Wave [N])
- [ ] Validation Checkpoint (Wave [N]) (NEXT)
```

### Step 8: Present Completion Message

```markdown
## Wave [N] Execution Complete

**Result**: [SUCCESS / PARTIAL SUCCESS / FAILURE]

| Metric | Value |
|--------|-------|
| Applications | [n] migrated |
| Duration | [actual] ([planned] planned) |
| Issues | [n] ([critical] critical) |

**Validation**: [All passed / Some failed]

**REVIEW REQUIRED:**
Please examine: `map-docs/migrate/waves/wave-[N]-execution.md`

**Stabilization Period**: [dates]

**WHAT'S NEXT?**

You may:
- **Request Review** - Examine execution details
- **Proceed** - Continue to Validation Checkpoint

Note: Stabilization monitoring begins immediately.
```

Proceed to Validation Checkpoint stage.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Wave Execution Report | `map-docs/migrate/waves/wave-[N]-execution.md` |

---

## Handling Wave Failure

If wave fails:

1. **Assess severity** - Can issues be resolved or is rollback needed?
2. **Execute rollback** (if needed) - Follow rollback plan
3. **Document** - Full issue analysis in execution report
4. **Root cause** - Identify what went wrong
5. **Update artifacts** - Runbook, risk register
6. **Re-plan** - Schedule re-attempt after fixes

---

## Notes

- Each wave follows the same execution pattern
- Stabilization period before next wave
- Track cumulative metrics across waves
- Update project timeline if variances occur
