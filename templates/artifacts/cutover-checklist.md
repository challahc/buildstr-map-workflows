# Cutover Checklist Template

**Instructions**: Copy this template and use for Go/No-Go meetings before each cutover.

---

# Cutover Go/No-Go Checklist

**Project**: [PROJECT NAME]
**Wave**: [WAVE NUMBER/NAME]
**Cutover Date**: [DATE]
**Meeting Time**: [TIME]

---

## Attendees

| Role | Name | Present |
|------|------|---------|
| Migration Lead | [Name] | [ ] |
| Technical Lead | [Name] | [ ] |
| DBA | [Name] | [ ] |
| App SME | [Name] | [ ] |
| Network | [Name] | [ ] |
| Change Manager | [Name] | [ ] |
| Business Owner | [Name] | [ ] |

---

## Technical Readiness

| # | Criterion | Required | Status | Verified By | Notes |
|---|-----------|----------|--------|-------------|-------|
| T1 | Target environment provisioned and tested | Yes | [ ] GO / [ ] NO-GO | | |
| T2 | Data sync running and current (< [X] min lag) | Yes | [ ] GO / [ ] NO-GO | | |
| T3 | Network connectivity verified | Yes | [ ] GO / [ ] NO-GO | | |
| T4 | DNS changes prepared | Yes | [ ] GO / [ ] NO-GO | | |
| T5 | Load balancer configuration ready | Yes | [ ] GO / [ ] NO-GO | | |
| T6 | Monitoring and alerting operational | Yes | [ ] GO / [ ] NO-GO | | |
| T7 | Backup completed (< [X] hours old) | Yes | [ ] GO / [ ] NO-GO | | |
| T8 | Secrets/credentials configured | Yes | [ ] GO / [ ] NO-GO | | |
| T9 | SSL certificates valid | Yes | [ ] GO / [ ] NO-GO | | |
| T10 | Application deployed and tested | Yes | [ ] GO / [ ] NO-GO | | |

**Technical Readiness**: [ ] GO / [ ] NO-GO

---

## Operational Readiness

| # | Criterion | Required | Status | Verified By | Notes |
|---|-----------|----------|--------|-------------|-------|
| O1 | Runbook finalized and approved | Yes | [ ] GO / [ ] NO-GO | | |
| O2 | All team members available | Yes | [ ] GO / [ ] NO-GO | | |
| O3 | On-call support confirmed | Yes | [ ] GO / [ ] NO-GO | | |
| O4 | Escalation contacts available | Yes | [ ] GO / [ ] NO-GO | | |
| O5 | War room / communication channel ready | Yes | [ ] GO / [ ] NO-GO | | |
| O6 | Change request approved | Yes | [ ] GO / [ ] NO-GO | | |
| O7 | Rollback resources available | Yes | [ ] GO / [ ] NO-GO | | |
| O8 | Rollback tested within [X] days | Yes | [ ] GO / [ ] NO-GO | | |

**Operational Readiness**: [ ] GO / [ ] NO-GO

---

## Business Readiness

| # | Criterion | Required | Status | Verified By | Notes |
|---|-----------|----------|--------|-------------|-------|
| B1 | Business owner approval | Yes | [ ] GO / [ ] NO-GO | | |
| B2 | User notification sent | Yes | [ ] GO / [ ] NO-GO | | |
| B3 | Within approved change window | Yes | [ ] GO / [ ] NO-GO | | |
| B4 | No conflicting business events | Yes | [ ] GO / [ ] NO-GO | | |
| B5 | Support staff aware and ready | Yes | [ ] GO / [ ] NO-GO | | |

**Business Readiness**: [ ] GO / [ ] NO-GO

---

## Risk Assessment

| Risk | Current Status | Mitigation Ready | Acceptable |
|------|----------------|------------------|------------|
| [Risk 1] | [Status] | [ ] Yes / [ ] No | [ ] Yes / [ ] No |
| [Risk 2] | [Status] | [ ] Yes / [ ] No | [ ] Yes / [ ] No |
| [Risk 3] | [Status] | [ ] Yes / [ ] No | [ ] Yes / [ ] No |

**Outstanding Critical Issues**: [ ] None / [ ] [Count]

| Issue | Severity | Blocking | Resolution |
|-------|----------|----------|------------|
| | | | |

---

## Final Checks

| Check | Result |
|-------|--------|
| Previous wave stable (if applicable) | [ ] Yes / [ ] N/A |
| Rollback window for previous wave closed | [ ] Yes / [ ] N/A |
| Weather/external factors | [ ] OK / [ ] Concern: _____ |
| Team readiness (fatigue, etc.) | [ ] OK / [ ] Concern: _____ |

---

## Decision

### Summary

| Category | Status |
|----------|--------|
| Technical Readiness | [ ] GO / [ ] NO-GO |
| Operational Readiness | [ ] GO / [ ] NO-GO |
| Business Readiness | [ ] GO / [ ] NO-GO |
| Risk Acceptable | [ ] Yes / [ ] No |
| No Blocking Issues | [ ] Yes / [ ] No |

### Final Decision

**OVERALL DECISION**: [ ] **GO** / [ ] **NO-GO**

**Decision Maker**: _______________________
**Time**: _______________________
**Signature**: _______________________

### If NO-GO

**Reason**: _______________________

**Blocking Issues**:
1. _______________________
2. _______________________

**Actions Required**:
1. _______________________
2. _______________________

**Rescheduled To**: _______________________

---

## Post-Decision

### If GO

- [ ] Cutover start time confirmed: _______________________
- [ ] Team assembled at war room
- [ ] Communication sent: "Cutover starting"

### Key Milestones During Cutover

| Milestone | Target Time | Actual Time |
|-----------|-------------|-------------|
| Cutover Start | [Time] | |
| Data Sync Complete | [Time] | |
| Traffic Switch | [Time] | |
| Validation Complete | [Time] | |
| Cutover Complete | [Time] | |

---

## Emergency Contacts

| Role | Name | Phone | Backup |
|------|------|-------|--------|
| Migration Lead | [Name] | [Phone] | [Backup] |
| Executive Sponsor | [Name] | [Phone] | [Backup] |
| AWS Support | | [Case#] | |
| Vendor Support | [Name] | [Phone] | |
