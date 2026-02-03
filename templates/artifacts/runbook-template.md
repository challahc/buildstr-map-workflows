# Runbook Template

**Instructions**: Copy this template to `map-docs/mobilize/runbooks/[wave]-runbook.md` and fill in the sections.

---

# Migration Runbook: [WAVE NAME]

**Wave**: [NUMBER/NAME]
**Version**: 1.0
**Last Updated**: [DATE]
**Owner**: [NAME]

---

## Overview

**Applications in This Wave**:

| Application | Strategy | Source | Target |
|-------------|----------|--------|--------|
| [App 1] | [7R] | [Source env] | [Target env] |
| [App 2] | [7R] | [Source env] | [Target env] |

**Scheduled Date**: [DATE]
**Change Window**: [START TIME] - [END TIME]
**Estimated Duration**: [HOURS]

---

## Team & Contacts

| Role | Name | Phone | Email | Responsibility |
|------|------|-------|-------|----------------|
| Migration Lead | [Name] | [Phone] | [Email] | Overall coordination |
| Cloud Engineer | [Name] | [Phone] | [Email] | AWS infrastructure |
| DBA | [Name] | [Phone] | [Email] | Database migration |
| App SME | [Name] | [Phone] | [Email] | Application validation |
| Network | [Name] | [Phone] | [Email] | DNS, Load balancer |
| Change Manager | [Name] | [Phone] | [Email] | Communication |
| On-Call Support | [Name] | [Phone] | [Email] | Production support |

### Escalation Path

1. Migration Lead: [Name] - [Phone]
2. Technical Lead: [Name] - [Phone]
3. Project Manager: [Name] - [Phone]
4. Executive Sponsor: [Name] - [Phone]

---

## Pre-Migration Checklist

### T-7 Days: Preparation

- [ ] Runbook reviewed and approved
- [ ] All team members confirmed available
- [ ] Change request submitted
- [ ] Communication drafted
- [ ] Rollback plan reviewed
- [ ] Target environment provisioned

### T-3 Days: Technical Readiness

- [ ] Change request approved
- [ ] Target environment tested
- [ ] Network connectivity verified
- [ ] IAM roles configured
- [ ] Monitoring configured
- [ ] Backup of source completed

### T-1 Day: Final Preparation

- [ ] Final backup verified (< 24 hours old)
- [ ] Source system metrics captured (baseline)
- [ ] Dry run completed (if applicable)
- [ ] Team availability reconfirmed
- [ ] War room / communication channel ready
- [ ] User notification sent

### T-0: Go/No-Go

**Go/No-Go Meeting Time**: [TIME]

| Criterion | Status | Verified By |
|-----------|--------|-------------|
| Technical readiness | [ ] GO / [ ] NO-GO | |
| Team readiness | [ ] GO / [ ] NO-GO | |
| Environment readiness | [ ] GO / [ ] NO-GO | |
| Business approval | [ ] GO / [ ] NO-GO | |
| Rollback plan ready | [ ] GO / [ ] NO-GO | |

**Overall Decision**: [ ] GO / [ ] NO-GO
**Approver**: _______________
**Time**: _______________

---

## Migration Procedure

### Phase 1: Preparation

**Estimated Duration**: [TIME]
**Start Time**: _______________

| Step | Action | Owner | Est. Time | Actual | Status |
|------|--------|-------|-----------|--------|--------|
| 1.1 | Announce migration start to team | Change Mgr | 5 min | | [ ] |
| 1.2 | Verify source system accessible | Cloud Eng | 5 min | | [ ] |
| 1.3 | Verify target environment ready | Cloud Eng | 10 min | | [ ] |
| 1.4 | Take final backup of source | DBA | 30 min | | [ ] |
| 1.5 | Verify backup completed successfully | DBA | 10 min | | [ ] |
| 1.6 | Capture pre-migration metrics | Cloud Eng | 10 min | | [ ] |

**Checkpoint 1**: Preparation complete
**Actual End Time**: _______________
**Proceed**: [ ] Yes / [ ] No - Issue: ____________

---

### Phase 2: Data Migration

**Estimated Duration**: [TIME]
**Start Time**: _______________

| Step | Action | Owner | Est. Time | Actual | Status |
|------|--------|-------|-----------|--------|--------|
| 2.1 | [Stop writes to source if needed] | App SME | 5 min | | [ ] |
| 2.2 | [Data migration action - specific to workload] | DBA | [time] | | [ ] |
| 2.3 | Verify data transfer complete | DBA | 15 min | | [ ] |
| 2.4 | Validate record counts | DBA | 15 min | | [ ] |
| 2.5 | Validate checksums/sample data | DBA | 15 min | | [ ] |

**Checkpoint 2**: Data migration complete and validated
**Actual End Time**: _______________
**Proceed**: [ ] Yes / [ ] No - Issue: ____________

**Data Validation**:
```sql
-- Source count
SELECT COUNT(*) FROM [table];
-- Result: _______________

-- Target count
SELECT COUNT(*) FROM [table];
-- Result: _______________

-- Match: [ ] Yes / [ ] No
```

---

### Phase 3: Application Migration

**Estimated Duration**: [TIME]
**Start Time**: _______________

| Step | Action | Owner | Est. Time | Actual | Status |
|------|--------|-------|-----------|--------|--------|
| 3.1 | Deploy application to target | Cloud Eng | 30 min | | [ ] |
| 3.2 | Configure application settings | Cloud Eng | 15 min | | [ ] |
| 3.3 | Update connection strings | Cloud Eng | 10 min | | [ ] |
| 3.4 | Configure secrets/credentials | Cloud Eng | 10 min | | [ ] |
| 3.5 | Start application | Cloud Eng | 5 min | | [ ] |
| 3.6 | Verify application starts successfully | App SME | 10 min | | [ ] |

**Checkpoint 3**: Application running on target
**Actual End Time**: _______________
**Proceed**: [ ] Yes / [ ] No - Issue: ____________

---

### Phase 4: Cutover

**Estimated Duration**: [TIME]
**Start Time**: _______________

| Step | Action | Owner | Est. Time | Actual | Status |
|------|--------|-------|-----------|--------|--------|
| 4.1 | Final data sync (if applicable) | DBA | [time] | | [ ] |
| 4.2 | Update DNS record(s) | Network | 10 min | | [ ] |
| 4.3 | Update load balancer target | Network | 10 min | | [ ] |
| 4.4 | Verify traffic routing to target | Network | 15 min | | [ ] |
| 4.5 | Monitor for errors | Cloud Eng | 15 min | | [ ] |
| 4.6 | Set source to standby | Cloud Eng | 5 min | | [ ] |

**Checkpoint 4**: Traffic flowing to target
**Actual End Time**: _______________
**Proceed**: [ ] Yes / [ ] No - Issue: ____________

**DNS/LB Changes**:
| Record | Old Value | New Value | TTL |
|--------|-----------|-----------|-----|
| [record] | [old] | [new] | [ttl] |

---

### Phase 5: Validation

**Estimated Duration**: [TIME]
**Start Time**: _______________

| Step | Action | Owner | Est. Time | Actual | Status |
|------|--------|-------|-----------|--------|--------|
| 5.1 | Functional smoke test | App SME | 30 min | | [ ] |
| 5.2 | Performance spot check | App SME | 15 min | | [ ] |
| 5.3 | Integration test | App SME | 30 min | | [ ] |
| 5.4 | User acceptance (if applicable) | Business | 30 min | | [ ] |
| 5.5 | Verify monitoring and alerting | Cloud Eng | 15 min | | [ ] |
| 5.6 | Verify logging | Cloud Eng | 10 min | | [ ] |

**Checkpoint 5**: Validation complete
**Actual End Time**: _______________
**Proceed**: [ ] Yes / [ ] No - Issue: ____________

---

### Phase 6: Completion

**Estimated Duration**: [TIME]
**Start Time**: _______________

| Step | Action | Owner | Est. Time | Actual | Status |
|------|--------|-------|-----------|--------|--------|
| 6.1 | Document actual vs. planned times | Migration Lead | 10 min | | [ ] |
| 6.2 | Document any issues | Migration Lead | 10 min | | [ ] |
| 6.3 | Confirm rollback window start | Change Mgr | 5 min | | [ ] |
| 6.4 | Send completion notification | Change Mgr | 5 min | | [ ] |
| 6.5 | Update migration tracking | Migration Lead | 5 min | | [ ] |

**Migration Complete**
**End Time**: _______________
**Total Duration**: _______________

---

## Validation Checklist

### Functional Validation

| Test Case | Expected Result | Actual Result | Pass/Fail |
|-----------|-----------------|---------------|-----------|
| [Test 1] | [Expected] | | [ ] P / [ ] F |
| [Test 2] | [Expected] | | [ ] P / [ ] F |
| [Test 3] | [Expected] | | [ ] P / [ ] F |
| [Test 4] | [Expected] | | [ ] P / [ ] F |

### Performance Validation

| Metric | Baseline | Post-Migration | Acceptable Range | Pass/Fail |
|--------|----------|----------------|------------------|-----------|
| Response Time | [ms] | _______ ms | +/- 20% | [ ] P / [ ] F |
| Throughput | [tps] | _______ tps | +/- 10% | [ ] P / [ ] F |
| CPU | [%] | _______ % | < 80% | [ ] P / [ ] F |
| Memory | [%] | _______ % | < 80% | [ ] P / [ ] F |

### Integration Validation

| Integration | Test Method | Result | Pass/Fail |
|-------------|-------------|--------|-----------|
| [Integration 1] | [Method] | | [ ] P / [ ] F |
| [Integration 2] | [Method] | | [ ] P / [ ] F |

---

## Rollback Procedure

### Rollback Trigger Criteria

**Initiate rollback if ANY of the following occur**:
- [ ] Data corruption detected
- [ ] Application fails to start after 3 attempts
- [ ] Critical functionality broken
- [ ] Performance degraded > 50%
- [ ] Change window exceeded with no resolution

### Rollback Decision

**Decision Maker**: [ROLE/NAME]
**Decision Time**: _______________
**Decision**: [ ] CONTINUE / [ ] ROLLBACK
**Reason** (if rollback): _______________________________

### Rollback Steps

| Step | Action | Owner | Est. Time | Status |
|------|--------|-------|-----------|--------|
| R.1 | Announce rollback initiated | Change Mgr | 5 min | [ ] |
| R.2 | Redirect traffic to source (DNS/LB) | Network | 10 min | [ ] |
| R.3 | Verify source accessible | Cloud Eng | 10 min | [ ] |
| R.4 | Stop target application | Cloud Eng | 5 min | [ ] |
| R.5 | Restore data from backup (if needed) | DBA | [time] | [ ] |
| R.6 | Verify source operational | App SME | 30 min | [ ] |
| R.7 | Run validation tests on source | App SME | 30 min | [ ] |
| R.8 | Send rollback notification | Change Mgr | 5 min | [ ] |
| R.9 | Document rollback reason | Migration Lead | 15 min | [ ] |

**Rollback Complete Time**: _______________

### Post-Rollback Actions

- [ ] Incident report created
- [ ] Root cause analysis scheduled
- [ ] Stakeholders informed
- [ ] Re-migration plan developed

---

## Post-Migration Tasks

### Immediate (Day 1)

- [ ] Monitor application closely
- [ ] Address any alerts
- [ ] Confirm backup running on target
- [ ] Collect user feedback

### Short-term (Days 2-7)

- [ ] Review performance trends
- [ ] Address non-critical issues
- [ ] Update documentation
- [ ] Capture lessons learned

### Stabilization Period

**Duration**: [DAYS]
**Rollback Window Closes**: [DATE/TIME]

During stabilization:
- Source environment maintained (not decommissioned)
- Enhanced monitoring active
- Quick response team available

---

## Issues Log

| Time | Issue | Severity | Resolution | Resolved By | Duration |
|------|-------|----------|------------|-------------|----------|
| | | | | | |
| | | | | | |
| | | | | | |

---

## Sign-Off

### Migration Completion

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Migration Lead | | | |
| App SME | | | |
| Change Manager | | | |

---

## Appendix

### A. Useful Commands

```bash
# [List useful commands for this migration]

# Check application status
[command]

# View logs
[command]

# Test connectivity
[command]
```

### B. Configuration Details

| Setting | Source Value | Target Value |
|---------|--------------|--------------|
| [Setting 1] | [Value] | [Value] |
| [Setting 2] | [Value] | [Value] |

### C. Connection Strings

| Application | Source | Target |
|-------------|--------|--------|
| [App] | [Connection string] | [Connection string] |
