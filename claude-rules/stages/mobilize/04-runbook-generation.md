# Runbook Generation

**Purpose**: Create step-by-step migration procedures for each wave

**Execution**: ALWAYS

**Phase**: MOBILIZE (AWS MAP Phase 2)

## Prerequisites

- Wave Plan complete
- Landing Zone Design complete (if executed)
- Gap Remediation in progress

## Overview

Runbooks provide:
- Pre-migration checklist
- Step-by-step migration procedures
- Validation steps
- Rollback procedures
- Post-migration tasks

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Runbook Generation (IN PROGRESS)
```

### Step 2: Create Runbook Directory

```bash
mkdir -p map-docs/mobilize/runbooks
```

### Step 3: Identify Runbook Scope

Based on wave plan, determine runbooks needed:

| Wave | Runbook | Applications |
|------|---------|--------------|
| Pilot | pilot-runbook.md | [apps] |
| 2 | wave-2-runbook.md | [apps] |
| 3 | wave-3-runbook.md | [apps] |

### Step 4: Generate Runbook Template

For each wave, create runbook following this structure:

Generate `map-docs/mobilize/runbooks/[wave]-runbook.md`:

```markdown
# Migration Runbook: [Wave Name]

**Wave**: [number/name]
**Version**: 1.0
**Last Updated**: [date]
**Owner**: [name]

---

## Overview

**Applications in This Wave**:

| Application | Strategy | Source | Target |
|-------------|----------|--------|--------|
| [app 1] | [7R] | [source env] | [target env] |
| [app 2] | [7R] | [source env] | [target env] |

**Scheduled Date**: [date]
**Change Window**: [start time] - [end time]
**Estimated Duration**: [hours]

---

## Team & Contacts

| Role | Name | Contact | Responsibility |
|------|------|---------|----------------|
| Migration Lead | [name] | [phone/email] | Overall coordination |
| Cloud Engineer | [name] | [phone/email] | AWS infrastructure |
| DBA | [name] | [phone/email] | Database migration |
| App SME | [name] | [phone/email] | Application validation |
| Change Manager | [name] | [phone/email] | Communication, approvals |
| On-Call Support | [name] | [phone/email] | Production support |

**Escalation Path**:
1. Migration Lead
2. Technical Lead
3. Project Manager
4. Executive Sponsor

---

## Pre-Migration Checklist

Complete ALL items before starting migration.

### T-7 Days: Preparation

- [ ] Runbook reviewed and approved
- [ ] All team members confirmed available
- [ ] Change request approved
- [ ] Communication sent to stakeholders
- [ ] Rollback plan reviewed

### T-3 Days: Technical Readiness

- [ ] Target environment provisioned
- [ ] Network connectivity verified
- [ ] IAM roles and permissions configured
- [ ] Monitoring and alerting configured
- [ ] Backup of source system completed

### T-1 Day: Final Preparation

- [ ] Pre-migration backup verified
- [ ] Source system metrics baseline captured
- [ ] Dry run completed (if applicable)
- [ ] Go/No-Go meeting scheduled
- [ ] War room / communication channel ready

### T-0: Go/No-Go

- [ ] All pre-migration tasks complete
- [ ] Team assembled and ready
- [ ] Change window confirmed
- [ ] Rollback resources available
- [ ] **GO/NO-GO DECISION**: [ ] GO / [ ] NO-GO

**Approver**: [name]
**Time**: [time]

---

## Migration Procedure

### Phase 1: Preparation ([estimated time])

**Start Time**: ___________

| Step | Action | Owner | Duration | Status |
|------|--------|-------|----------|--------|
| 1.1 | Announce migration start | Change Mgr | 5 min | [ ] |
| 1.2 | Verify source system accessible | Cloud Eng | 5 min | [ ] |
| 1.3 | Verify target environment ready | Cloud Eng | 10 min | [ ] |
| 1.4 | Take final backup | DBA | 30 min | [ ] |
| 1.5 | Verify backup completed | DBA | 10 min | [ ] |

**Checkpoint**: All preparation steps complete
**Actual Duration**: ___________

---

### Phase 2: Data Migration ([estimated time])

**Start Time**: ___________

| Step | Action | Owner | Duration | Status |
|------|--------|-------|----------|--------|
| 2.1 | Stop application writes (if needed) | App SME | 5 min | [ ] |
| 2.2 | [Migration action specific to workload] | [owner] | [time] | [ ] |
| 2.3 | Verify data transfer complete | DBA | 15 min | [ ] |
| 2.4 | Validate data integrity | DBA | 30 min | [ ] |

**Checkpoint**: Data migration complete and validated
**Actual Duration**: ___________

**Validation Queries**:
```sql
-- Record count comparison
-- Checksum validation
-- Sample data verification
```

---

### Phase 3: Application Migration ([estimated time])

**Start Time**: ___________

| Step | Action | Owner | Duration | Status |
|------|--------|-------|----------|--------|
| 3.1 | Deploy application to target | Cloud Eng | 30 min | [ ] |
| 3.2 | Configure application settings | Cloud Eng | 15 min | [ ] |
| 3.3 | Update connection strings | Cloud Eng | 10 min | [ ] |
| 3.4 | Start application | Cloud Eng | 5 min | [ ] |
| 3.5 | Verify application starts | App SME | 10 min | [ ] |

**Checkpoint**: Application running on target
**Actual Duration**: ___________

---

### Phase 4: Cutover ([estimated time])

**Start Time**: ___________

| Step | Action | Owner | Duration | Status |
|------|--------|-------|----------|--------|
| 4.1 | Update DNS/Load Balancer | Network | 10 min | [ ] |
| 4.2 | Verify traffic routing to target | Network | 15 min | [ ] |
| 4.3 | Decommission source (or standby) | Cloud Eng | 10 min | [ ] |

**Checkpoint**: Traffic flowing to target
**Actual Duration**: ___________

---

### Phase 5: Validation ([estimated time])

**Start Time**: ___________

| Step | Action | Owner | Duration | Status |
|------|--------|-------|----------|--------|
| 5.1 | Functional testing | App SME | 30 min | [ ] |
| 5.2 | Performance testing | App SME | 30 min | [ ] |
| 5.3 | Integration testing | App SME | 30 min | [ ] |
| 5.4 | User acceptance (if applicable) | Business | 30 min | [ ] |
| 5.5 | Verify monitoring and alerting | Cloud Eng | 15 min | [ ] |

**Checkpoint**: All validation passed
**Actual Duration**: ___________

---

### Phase 6: Completion ([estimated time])

**Start Time**: ___________

| Step | Action | Owner | Duration | Status |
|------|--------|-------|----------|--------|
| 6.1 | Document actual vs. planned times | Migration Lead | 10 min | [ ] |
| 6.2 | Confirm rollback window start | Change Mgr | 5 min | [ ] |
| 6.3 | Send completion notification | Change Mgr | 5 min | [ ] |
| 6.4 | Update migration status | Migration Lead | 5 min | [ ] |

**Migration Complete Time**: ___________
**Total Duration**: ___________

---

## Validation Checklist

### Functional Validation

| Test | Expected Result | Actual Result | Pass/Fail |
|------|-----------------|---------------|-----------|
| [Test 1] | [expected] | | [ ] |
| [Test 2] | [expected] | | [ ] |
| [Test 3] | [expected] | | [ ] |

### Performance Validation

| Metric | Baseline | Post-Migration | Acceptable Range | Pass/Fail |
|--------|----------|----------------|------------------|-----------|
| Response Time | [baseline] | | +/- 20% | [ ] |
| Throughput | [baseline] | | +/- 10% | [ ] |
| CPU Utilization | [baseline] | | +/- 30% | [ ] |

### Integration Validation

| Integration | Test Method | Result | Pass/Fail |
|-------------|-------------|--------|-----------|
| [Integration 1] | [method] | | [ ] |
| [Integration 2] | [method] | | [ ] |

---

## Rollback Procedure

### Rollback Trigger Criteria

Initiate rollback if ANY of the following occur:
- [ ] Data corruption detected
- [ ] Application fails to start after 3 attempts
- [ ] Critical functionality broken
- [ ] Performance degraded > 50%
- [ ] Time window exceeded

### Rollback Decision

**Decision Maker**: [name/role]
**Decision Time**: ___________
**Decision**: [ ] CONTINUE / [ ] ROLLBACK

### Rollback Steps

| Step | Action | Owner | Duration | Status |
|------|--------|-------|----------|--------|
| R.1 | Announce rollback initiated | Change Mgr | 5 min | [ ] |
| R.2 | Redirect traffic to source | Network | 10 min | [ ] |
| R.3 | Verify source accessible | Cloud Eng | 10 min | [ ] |
| R.4 | Stop target application | Cloud Eng | 5 min | [ ] |
| R.5 | Restore data from backup (if needed) | DBA | [time] | [ ] |
| R.6 | Verify source operational | App SME | 30 min | [ ] |
| R.7 | Send rollback notification | Change Mgr | 5 min | [ ] |
| R.8 | Document rollback reason | Migration Lead | 15 min | [ ] |

**Rollback Complete Time**: ___________

### Post-Rollback Actions

- [ ] Incident report created
- [ ] Root cause analysis scheduled
- [ ] Re-migration plan developed
- [ ] Stakeholders informed

---

## Post-Migration Tasks

### Immediate (Day 1)

- [ ] Monitor application closely
- [ ] Address any alerts
- [ ] Confirm backup running on target
- [ ] User feedback collection

### Short-term (Week 1)

- [ ] Performance tuning if needed
- [ ] Cost optimization review
- [ ] Documentation update
- [ ] Lessons learned capture

### Stabilization Period

**Duration**: [days]
**Rollback Window Closes**: [date/time]

During stabilization:
- Source environment maintained (not decommissioned)
- Enhanced monitoring
- Quick response to issues

---

## Issues Log

| Time | Issue | Severity | Resolution | Resolved By |
|------|-------|----------|------------|-------------|
| | | | | |
| | | | | |

---

## Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Migration Lead | | | |
| App SME | | | |
| Change Manager | | | |

---

## Appendix

### A. Commands Reference

```bash
# [Useful commands for this migration]
```

### B. Configuration Files

[Key configuration details]

### C. Contact List

[Extended contact information]
```

### Step 5: Customize for Each Wave

For each wave, customize the runbook:

| Wave Type | Customizations |
|-----------|----------------|
| Rehost | EC2 migration steps, minimal changes |
| Replatform | Database migration (e.g., SQL to RDS), connection string updates |
| Refactor | Application deployment, infrastructure as code |

### Step 6: Generate Pilot Runbook

Create detailed pilot runbook with extra validation steps since this is the first migration.

### Step 7: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Runbook Generation - Complete
**Timestamp**: [ISO 8601]

**Runbooks Created**:
- Pilot: map-docs/mobilize/runbooks/pilot-runbook.md
- Wave 2: map-docs/mobilize/runbooks/wave-2-runbook.md
- [etc.]

**Total Runbooks**: [count]

---
```

### Step 8: Update State

```markdown
- [x] Runbook Generation
```

### Step 9: Present Completion Message

```markdown
## Runbook Generation Complete

**Runbooks Created**:

| Wave | Runbook | Applications |
|------|---------|--------------|
| Pilot | pilot-runbook.md | [apps] |
| Wave 2 | wave-2-runbook.md | [apps] |
| Wave 3 | wave-3-runbook.md | [apps] |

**REVIEW REQUIRED:**
Please examine: `map-docs/mobilize/runbooks/`

**MAP FUNDING NOTE:**
Detailed runbooks demonstrate operational readiness for MAP funding.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust runbook steps
- **Approve & Continue** - Proceed to Pilot Migration
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Runbooks | `map-docs/mobilize/runbooks/*.md` |

---

## Notes

- Runbooks should be reviewed by the team executing them
- Consider doing a tabletop walkthrough before pilot
- Update runbooks based on lessons learned from each wave
- Keep runbooks version controlled
