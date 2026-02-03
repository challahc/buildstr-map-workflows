# Cutover Planning

**Purpose**: Define go/no-go criteria, rollback strategy, and cutover procedures

**Execution**: ALWAYS

**Phase**: MOBILIZE (AWS MAP Phase 2)

## Prerequisites

- Pilot Migration complete
- Lessons learned captured
- Runbooks updated based on pilot

## Overview

Cutover planning covers:
- Go/No-Go decision criteria
- Rollback strategy and triggers
- Communication plan
- Contingency procedures

For **phased migrations**, this applies to each wave cutover.
For **big-bang migrations**, this is the single critical cutover event.

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Cutover Planning (IN PROGRESS)
```

### Step 2: Define Go/No-Go Criteria

Establish objective criteria for cutover approval:

```markdown
## Go/No-Go Criteria

### Technical Readiness

| Criterion | Threshold | Measurement | Required |
|-----------|-----------|-------------|----------|
| Target environment tested | All tests pass | Test report | Yes |
| Data sync current | < [X] minutes lag | Replication status | Yes |
| Network connectivity | All paths verified | Connectivity test | Yes |
| Monitoring operational | All alerts firing | Alert test | Yes |
| Backup completed | < [X] hours old | Backup status | Yes |

### Operational Readiness

| Criterion | Threshold | Measurement | Required |
|-----------|-----------|-------------|----------|
| Runbook approved | Final version | Sign-off | Yes |
| Team available | All roles staffed | Roster confirmation | Yes |
| Support on-call | Confirmed | Contact list | Yes |
| Change approved | CAB approval | Ticket status | Yes |

### Business Readiness

| Criterion | Threshold | Measurement | Required |
|-----------|-----------|-------------|----------|
| Stakeholder approval | Sign-off received | Approval email | Yes |
| User notification | Sent [X] hours prior | Communication log | Yes |
| Business impact window | Within approved window | Calendar | Yes |

### Risk Criteria

| Criterion | Threshold | Measurement | Required |
|-----------|-----------|-------------|----------|
| Outstanding critical issues | 0 | Issue tracker | Yes |
| High severity issues | < [X] | Issue tracker | Yes |
| Rollback tested | Within [X] days | Test report | Yes |
```

### Step 3: Define Rollback Strategy

Detail rollback approach:

```markdown
## Rollback Strategy

### Rollback Decision Authority

| Decision | Authority | Backup |
|----------|-----------|--------|
| Initiate rollback | Migration Lead | Technical Lead |
| Approve extended cutover | Project Manager | Exec Sponsor |
| Abort migration | Exec Sponsor | - |

### Rollback Triggers

**Automatic Triggers** (no discussion needed):
- [ ] Data corruption detected
- [ ] Critical system failure
- [ ] Security breach detected

**Evaluation Triggers** (discuss with team):
- [ ] Performance > 50% degraded
- [ ] Multiple validation failures
- [ ] Unexpected dependency issue

**Time-Based Triggers**:
- [ ] Cutover exceeds [X] hours
- [ ] Approaching end of change window

### Rollback Window

| Wave | Rollback Window | Window Close Date |
|------|-----------------|-------------------|
| Pilot | [X] days | [date] |
| Wave 2 | [X] days | [date] |
| Wave N | [X] days | [date] |

**After window closes**:
- Source environment decommissioned
- Forward-only approach
- Incident response for issues

### Rollback Types

**Type 1: Quick Rollback** (< 1 hour)
- Revert DNS/load balancer
- Source still running
- Minimal data sync needed

**Type 2: Data Rollback** (1-4 hours)
- Restore from backup
- Replay transactions if needed
- More complex coordination

**Type 3: Full Rollback** (4+ hours)
- Complete environment restoration
- Extended downtime
- Major incident response
```

### Step 4: Create Cutover Checklist

Detailed checklist for cutover event:

```markdown
## Cutover Checklist

### Pre-Cutover (T-4 hours)

- [ ] Final sync status verified
- [ ] Team assembled in war room
- [ ] Communication channels tested
- [ ] Monitoring dashboards open
- [ ] Runbook printed/accessible

### Cutover Start (T-0)

- [ ] Go/No-Go meeting complete
- [ ] Decision: GO
- [ ] Start time logged: __________
- [ ] Notification sent

### During Cutover

- [ ] Each runbook step completed
- [ ] Validation checkpoints passed
- [ ] Issues logged as encountered
- [ ] Time tracked against plan

### Post-Cutover

- [ ] All validation tests passed
- [ ] Users confirmed access
- [ ] Monitoring confirmed operational
- [ ] Completion notification sent
- [ ] End time logged: __________

### Stabilization

- [ ] Enhanced monitoring active
- [ ] On-call roster confirmed
- [ ] Escalation path communicated
- [ ] Daily status check scheduled
```

### Step 5: Define Communication Plan

```markdown
## Communication Plan

### Stakeholder Communication

| Milestone | Audience | Method | Template |
|-----------|----------|--------|----------|
| T-7 days: Reminder | All stakeholders | Email | Template A |
| T-24 hours: Final notice | Users | Email | Template B |
| T-0: Cutover start | IT leadership | Slack/Teams | Template C |
| Cutover complete | All stakeholders | Email | Template D |
| Rollback (if needed) | All stakeholders | Email | Template E |

### Communication Templates

**Template A: Advance Notice**
```
Subject: Scheduled Migration: [Application] - [Date]

The [Application] migration is scheduled for [Date] at [Time].

Expected impact: [description]
Duration: [hours]

Please contact [name] with questions.
```

**Template B: Final Notice**
```
Subject: REMINDER: [Application] Migration Tomorrow

Migration begins: [Date] [Time]
Expected completion: [Time]

During this time, [impact description].

Support contact: [contact]
```

**Template C: Cutover Start**
```
Migration of [Application] has STARTED at [Time].

War room: [location/link]
Status updates: Every [X] minutes

Current status: [status]
```

**Template D: Cutover Complete**
```
Subject: Migration Complete: [Application]

Migration completed successfully at [Time].

Validation: PASSED
Status: OPERATIONAL

Please report any issues to [contact].
```

**Template E: Rollback Notice**
```
Subject: ROLLBACK: [Application] Migration

A rollback has been initiated at [Time].

Reason: [reason]
Expected restoration: [time]
Status: [status]

Updates will follow.
```
```

### Step 6: Create Cutover Plan

Generate `map-docs/mobilize/cutover-plan.md`:

```markdown
# Cutover Plan

**Project**: [name]
**Date**: [date]
**Version**: 1.0

---

## Overview

This document defines the cutover procedures for [project name] migration.

**Migration Pattern**: [Phased / Big-Bang]
**Total Cutovers**: [count]
**Critical Cutover Date**: [date] (if big-bang)

---

## Go/No-Go Criteria

### Technical Criteria

| Criterion | Required | How Measured |
|-----------|----------|--------------|
| Target environment ready | Yes | Environment checklist |
| Data sync current | Yes | Replication lag < [X] min |
| Network connectivity | Yes | Connectivity test |
| Monitoring operational | Yes | Alert validation |
| Backup complete | Yes | Backup timestamp |

### Operational Criteria

| Criterion | Required | How Measured |
|-----------|----------|--------------|
| Runbook approved | Yes | Sign-off complete |
| Team available | Yes | Roster confirmed |
| Change approved | Yes | CAB approval |
| Support on-call | Yes | Contact confirmed |

### Business Criteria

| Criterion | Required | How Measured |
|-----------|----------|--------------|
| Stakeholder approval | Yes | Email sign-off |
| User notification | Yes | Communication sent |
| Within change window | Yes | Calendar |

### Go/No-Go Meeting

**Timing**: [X] hours before cutover
**Attendees**: [list]
**Decision Maker**: [name/role]

---

## Rollback Strategy

### Rollback Decision Tree

```
Issue Detected
      |
      v
Is it data corruption or security breach?
      |
   YES --> Immediate Rollback
      |
   NO
      |
      v
Is critical functionality broken?
      |
   YES --> Evaluate rollback (< 15 min decision)
      |
   NO
      |
      v
Is performance acceptable?
      |
   NO --> Evaluate extended cutover or rollback
      |
   YES --> Continue monitoring
```

### Rollback Authority

| Scenario | Authority | Escalation |
|----------|-----------|------------|
| Automatic trigger | Migration Lead | Inform PM |
| Evaluation trigger | Migration Lead + Tech Lead | PM if time-critical |
| Extended cutover | PM | Exec Sponsor |
| Abort migration | Exec Sponsor | - |

### Rollback Window

| Wave | Start | Rollback Window | Close Date |
|------|-------|-----------------|------------|
| Pilot | [date] | [X] days | [date] |
| Wave 2 | [date] | [X] days | [date] |

### Rollback Procedures

**Quick Rollback** (DNS/LB revert):
1. Revert DNS/Load Balancer configuration
2. Verify traffic to source
3. Confirm source operational
4. Notify stakeholders

**Data Rollback**:
1. Stop target application
2. Restore from backup
3. Replay transactions (if needed)
4. Restart source
5. Revert DNS/LB
6. Verify and notify

---

## Communication Plan

### Timeline

| When | What | Audience | Owner |
|------|------|----------|-------|
| T-7 days | Migration reminder | Stakeholders | Change Mgr |
| T-24 hours | Final notice | Users | Change Mgr |
| T-0 | Cutover start | IT Leadership | Migration Lead |
| Completion | Success notice | All | Change Mgr |
| Rollback | Rollback notice | All | Change Mgr |

### Contacts

| Role | Name | Phone | Email |
|------|------|-------|-------|
| Migration Lead | [name] | [phone] | [email] |
| Escalation | [name] | [phone] | [email] |
| Exec Sponsor | [name] | [phone] | [email] |

### Communication Templates

[Include templates from Step 5]

---

## Cutover Schedule

### Per-Wave Cutover

| Wave | Date | Start Time | End Time | Apps |
|------|------|------------|----------|------|
| Pilot | [date] | [time] | [time] | [apps] |
| Wave 2 | [date] | [time] | [time] | [apps] |

### Big-Bang Cutover (if applicable)

**Date**: [date]
**Start Time**: [time]
**Planned End Time**: [time]
**Maximum Window**: [time]

---

## Contingency Procedures

### Extended Cutover

If cutover takes longer than planned:
1. Assess remaining work
2. Communicate delay
3. Decide: Continue or Rollback
4. If continue, extend change window (requires approval)

### Partial Cutover

If some applications fail validation:
1. Complete successful applications
2. Rollback failed applications
3. Document issues
4. Plan re-migration

### Major Incident

If critical issue during cutover:
1. Activate incident response
2. Migration Lead becomes Incident Commander
3. Focus on service restoration
4. Document for post-incident review

---

## Approvals

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Migration Lead | | | |
| Technical Lead | | | |
| Change Manager | | | |
| Business Owner | | | |

---

## Appendix

### A. Go/No-Go Checklist

[Printable checklist]

### B. Emergency Contacts

[Extended contact list]

### C. Escalation Matrix

[Detailed escalation procedures]
```

### Step 7: Create Rollback Plan

Generate `map-docs/mobilize/rollback-plan.md`:

```markdown
# Rollback Plan

**Project**: [name]
**Date**: [date]

---

## Purpose

This document provides detailed rollback procedures if migration cutover fails.

---

## Rollback Triggers

### Automatic (No Discussion)

| Trigger | Action |
|---------|--------|
| Data corruption | Immediate rollback |
| Security breach | Immediate rollback |
| System unrecoverable | Immediate rollback |

### Evaluation Required

| Trigger | Threshold | Decision Time |
|---------|-----------|---------------|
| Performance degradation | > 50% | 15 minutes |
| Validation failures | > 2 critical | 30 minutes |
| Time overrun | > 2 hours | 30 minutes |

---

## Rollback Procedures

### Type 1: Quick Rollback

**Use when**: Source still operational, minimal data change

**Duration**: < 1 hour

| Step | Action | Owner | Duration |
|------|--------|-------|----------|
| 1 | Announce rollback | Change Mgr | 5 min |
| 2 | Revert DNS/LB | Network | 15 min |
| 3 | Verify source accessible | App SME | 10 min |
| 4 | Confirm user access | App SME | 10 min |
| 5 | Send notification | Change Mgr | 5 min |

### Type 2: Data Rollback

**Use when**: Data sync needed, backup restore required

**Duration**: 1-4 hours

| Step | Action | Owner | Duration |
|------|--------|-------|----------|
| 1 | Announce rollback | Change Mgr | 5 min |
| 2 | Stop target application | Cloud Eng | 5 min |
| 3 | Assess data delta | DBA | 15 min |
| 4 | Restore from backup | DBA | [varies] |
| 5 | Replay transactions | DBA | [varies] |
| 6 | Revert DNS/LB | Network | 15 min |
| 7 | Verify source | App SME | 30 min |
| 8 | Send notification | Change Mgr | 5 min |

### Type 3: Full Rollback

**Use when**: Complete environment restoration needed

**Duration**: 4+ hours

[Detailed steps for full rollback]

---

## Post-Rollback Actions

1. [ ] Incident report created
2. [ ] Root cause analysis scheduled
3. [ ] Stakeholders informed
4. [ ] Re-migration timeline proposed
5. [ ] Lessons learned documented

---

## Rollback Verification

| Check | Expected | Actual | Pass/Fail |
|-------|----------|--------|-----------|
| Application accessible | Yes | | |
| Data integrity | Match | | |
| Performance | Baseline | | |
| Integrations | Working | | |
```

### Step 8: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Cutover Planning - Complete
**Timestamp**: [ISO 8601]

**Artifacts Created**:
- Cutover Plan: map-docs/mobilize/cutover-plan.md
- Rollback Plan: map-docs/mobilize/rollback-plan.md

**Key Decisions**:
- Rollback window: [X] days per wave
- Go/No-Go authority: [name/role]
- Automatic rollback triggers defined

---
```

### Step 9: Update State

```markdown
- [x] Cutover Planning
```

### Step 10: Present Completion Message

```markdown
## Cutover Planning Complete

**Key Elements**:
- Go/No-Go criteria defined
- Rollback triggers established
- Communication plan created
- Rollback procedures documented

**Rollback Window**: [X] days per wave

**REVIEW REQUIRED:**
Please examine:
- `map-docs/mobilize/cutover-plan.md`
- `map-docs/mobilize/rollback-plan.md`

**MAP FUNDING NOTE:**
Cutover and rollback planning demonstrates risk management for MAP funding.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust criteria or procedures
- **Approve & Continue** - Proceed to Mobilize Phase Summary
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Cutover Plan | `map-docs/mobilize/cutover-plan.md` |
| Rollback Plan | `map-docs/mobilize/rollback-plan.md` |
