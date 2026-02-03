# Cutover Execution

**Purpose**: Execute final cutover for big-bang migrations or final phased cutover

**Execution**: CONDITIONAL

**Execute IF**: Big-bang pattern OR final cutover in phased migration with coordinated switchover
**Skip IF**: Fully incremental phased migration with no final coordinated cutover

**Phase**: MIGRATE (AWS MAP Phase 3)

## Prerequisites

- All migration waves complete
- All validation checkpoints passed
- Cutover plan approved
- Go/No-Go criteria ready to evaluate

## Overview

Cutover execution is the critical moment when:
- Production traffic shifts to target environment
- Source environment enters decommission path
- The "point of no return" is crossed (after rollback window)

For **big-bang migrations**, this is THE cutover.
For **phased migrations**, this may be a final coordinated cutover if the migration pattern requires it.

## Step-by-Step Execution

### Step 1: Update State

Mark cutover as in-progress:

```markdown
- [ ] Cutover Execution (IN PROGRESS)
```

### Step 2: Final Go/No-Go Review

Conduct formal Go/No-Go meeting:

```markdown
## Final Go/No-Go Review

**Date**: [date]
**Time**: [time]
**Attendees**: [list]

### Technical Readiness

| Criterion | Status | Verified By |
|-----------|--------|-------------|
| All waves complete | [GO/NO-GO] | [name] |
| All validations passed | [GO/NO-GO] | [name] |
| Target environment stable | [GO/NO-GO] | [name] |
| Data sync current | [GO/NO-GO] | [name] |
| Monitoring operational | [GO/NO-GO] | [name] |
| Final backup complete | [GO/NO-GO] | [name] |

### Operational Readiness

| Criterion | Status | Verified By |
|-----------|--------|-------------|
| Cutover team assembled | [GO/NO-GO] | [name] |
| Runbook finalized | [GO/NO-GO] | [name] |
| Rollback resources ready | [GO/NO-GO] | [name] |
| Support on-call confirmed | [GO/NO-GO] | [name] |

### Business Readiness

| Criterion | Status | Verified By |
|-----------|--------|-------------|
| Stakeholder approval | [GO/NO-GO] | [name] |
| User notification sent | [GO/NO-GO] | [name] |
| Change window confirmed | [GO/NO-GO] | [name] |
| Business continuity plan | [GO/NO-GO] | [name] |

### Risk Assessment

| Risk | Status | Mitigation Ready |
|------|--------|------------------|
| [Risk 1] | [status] | [Y/N] |
| [Risk 2] | [status] | [Y/N] |

### Decision

**Overall Status**: [GO / NO-GO]
**Decision Maker**: [name/role]
**Decision Time**: [timestamp]
**Signature**: _________________

**If NO-GO**:
- Reason: [reason]
- Rescheduled to: [date]
- Actions required: [actions]
```

### Step 3: Execute Cutover

If GO decision, proceed with cutover runbook:

```markdown
## Cutover Execution Log

**Date**: [date]
**Start Time**: [time]
**War Room**: [location/link]

### Phase 1: Final Preparation

| Time | Step | Owner | Status | Notes |
|------|------|-------|--------|-------|
| [time] | Announce cutover start | Change Mgr | [ ] | |
| [time] | Final data sync | DBA | [ ] | |
| [time] | Verify sync complete | DBA | [ ] | |
| [time] | Take final backup | DBA | [ ] | |
| [time] | Verify all systems ready | Migration Lead | [ ] | |

**Checkpoint 1**: Ready for traffic switch
**Approver**: [name]
**Time**: ___________

### Phase 2: Traffic Switch

| Time | Step | Owner | Status | Notes |
|------|------|-------|--------|-------|
| [time] | Stop source writes | App Team | [ ] | |
| [time] | Verify drain complete | Network | [ ] | |
| [time] | Update DNS/LB | Network | [ ] | |
| [time] | Verify target receiving traffic | Network | [ ] | |
| [time] | Confirm old connections closed | Network | [ ] | |

**Checkpoint 2**: Traffic flowing to target
**Approver**: [name]
**Time**: ___________

### Phase 3: Validation

| Time | Step | Owner | Status | Notes |
|------|------|-------|--------|-------|
| [time] | Functional smoke test | App Team | [ ] | |
| [time] | Performance check | App Team | [ ] | |
| [time] | Integration verification | App Team | [ ] | |
| [time] | User acceptance (sample) | Business | [ ] | |
| [time] | Monitoring verification | Ops Team | [ ] | |

**Checkpoint 3**: Validation complete
**Approver**: [name]
**Time**: ___________

### Phase 4: Stabilization Start

| Time | Step | Owner | Status | Notes |
|------|------|-------|--------|-------|
| [time] | Confirm cutover success | Migration Lead | [ ] | |
| [time] | Begin enhanced monitoring | Ops Team | [ ] | |
| [time] | Send success notification | Change Mgr | [ ] | |
| [time] | Document cutover results | Migration Lead | [ ] | |

**Cutover Complete**
**End Time**: ___________
**Total Duration**: ___________
```

### Step 4: Handle Issues During Cutover

If issues arise:

```markdown
## Issue During Cutover

**Issue Detected**: [time]
**Description**: [description]
**Severity**: [Critical / High / Medium]

### Assessment

| Question | Answer |
|----------|--------|
| Is rollback trigger met? | [Y/N] |
| Can issue be resolved quickly? | [Y/N] |
| Time remaining in window? | [time] |
| User impact? | [description] |

### Decision

[ ] **CONTINUE** - Issue manageable, continue cutover
[ ] **PAUSE** - Stop and assess, decide within [time]
[ ] **ROLLBACK** - Initiate rollback procedure

**Decision Maker**: [name]
**Time**: [time]
**Rationale**: [rationale]
```

### Step 5: Create Cutover Execution Report

Generate `map-docs/migrate/cutover-execution.md`:

```markdown
# Cutover Execution Report

**Project**: [name]
**Date**: [date]
**Status**: [SUCCESS / PARTIAL SUCCESS / ROLLBACK EXECUTED]

---

## Executive Summary

**Cutover Result**: [SUCCESS / etc.]

| Metric | Value |
|--------|-------|
| Planned Start | [time] |
| Actual Start | [time] |
| Planned Duration | [hours] |
| Actual Duration | [hours] |
| Downtime | [minutes] |
| Issues Encountered | [count] |
| Rollback Executed | [Yes/No] |

---

## Go/No-Go Decision

**Decision**: GO
**Decision Maker**: [name]
**Decision Time**: [time]
**All Criteria Met**: [Yes / No - list exceptions]

---

## Cutover Timeline

| Phase | Planned | Actual | Status |
|-------|---------|--------|--------|
| Final Preparation | [time] | [time] | Complete |
| Traffic Switch | [time] | [time] | Complete |
| Validation | [time] | [time] | Complete |
| Total | [time] | [time] | Complete |

---

## Traffic Switch Details

| System | Old Target | New Target | Switch Time | Verified |
|--------|------------|------------|-------------|----------|
| DNS | [old] | [new] | [time] | [Y/N] |
| Load Balancer | [old] | [new] | [time] | [Y/N] |

---

## Validation Results

| Check | Result | Notes |
|-------|--------|-------|
| Functional smoke test | [PASS/FAIL] | |
| Performance check | [PASS/FAIL] | |
| Integration verification | [PASS/FAIL] | |
| User acceptance | [PASS/FAIL] | |
| Monitoring operational | [PASS/FAIL] | |

---

## Issues During Cutover

| Time | Issue | Severity | Resolution | Impact |
|------|-------|----------|------------|--------|
| [time] | [issue] | H/M/L | [resolution] | [impact] |

---

## Rollback Status (if applicable)

**Rollback Executed**: [Yes/No]
**Reason**: [reason if yes]
**Rollback Duration**: [time if yes]

---

## Post-Cutover Status

**Source Environment**: [Standby / Decommissioned / Archived]
**Target Environment**: [Operational / Monitoring]
**Stabilization Period**: [start] - [end]

---

## Attendees and Roles

| Role | Name | Participation |
|------|------|---------------|
| Migration Lead | [name] | [on-site/remote] |
| Technical Lead | [name] | [on-site/remote] |
| DBA | [name] | [on-site/remote] |
| Network | [name] | [on-site/remote] |

---

## Lessons Learned

### What Worked Well
- [item]

### Challenges
- [item]

### Recommendations for Future
- [item]

---

## Sign-Off

| Role | Name | Approval | Date |
|------|------|----------|------|
| Migration Lead | | [ ] | |
| Technical Lead | | [ ] | |
| Business Owner | | [ ] | |
```

### Step 6: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Cutover Execution - Complete
**Timestamp**: [ISO 8601]

**Result**: [SUCCESS / PARTIAL SUCCESS / ROLLBACK]

**Timeline**:
- Go/No-Go: [time] - GO
- Cutover Start: [time]
- Traffic Switch: [time]
- Validation Complete: [time]
- Cutover Complete: [time]

**Duration**: [planned] planned, [actual] actual
**Downtime**: [minutes]
**Issues**: [count]

---
```

### Step 7: Update State

```markdown
- [x] Cutover Execution
- [ ] Post-Migration Validation (NEXT)
```

### Step 8: Present Completion Message

```markdown
## Cutover Execution Complete

**Result**: [SUCCESS / PARTIAL SUCCESS / ROLLBACK]

| Metric | Value |
|--------|-------|
| Duration | [actual] ([planned] planned) |
| Downtime | [minutes] |
| Issues | [count] |

**Traffic Status**: All traffic now flowing to target environment

**Source Environment**: [Standby until rollback window closes]

**REVIEW REQUIRED:**
Please examine: `map-docs/migrate/cutover-execution.md`

**WHAT'S NEXT?**

Stabilization monitoring is active. You may:
- **Continue Monitoring** - Watch for issues during stabilization
- **Approve & Continue** - Proceed to Post-Migration Validation

**Important**: Source environment will be decommissioned after rollback window closes.
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Cutover Execution Report | `map-docs/migrate/cutover-execution.md` |

---

## Handling Rollback During Cutover

If rollback decision made:

1. **Announce rollback** - Immediate notification
2. **Execute rollback procedure** - Follow rollback plan
3. **Verify source operational** - Full validation
4. **Notify stakeholders** - Status update
5. **Document thoroughly** - What happened, why, lessons learned
6. **Plan re-attempt** - After root cause addressed
7. **Update audit log** - Full record
