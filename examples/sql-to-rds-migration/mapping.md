# Knowledge Base to MAP Framework Mapping

This document maps existing knowledge base artifacts to the MAP framework stages, showing what's already available and what needs to be created.

---

## ASSESS Phase Mapping

### Portfolio Discovery

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `portfolio-inventory.md` | `docs/inventory/production-inventory.md` | Partial | Has server list, needs app classification |
| | `docs/inventory/map-migration-inventory.md` | Complete | Full MAP inventory format |
| Server inventory | AWS CLI scripts output | Available | Run inventory scripts |

**Gap**: Need to add application-level inventory beyond server list.

### Migration Readiness Assessment

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `mra-report.md` | None | To Create | Use MRA template |
| MRA questionnaire | `docs/inventory/migration-questionnaire.md` | Available | Questions defined, needs responses |

**Gap**: MRA not yet conducted. Use questionnaire to gather data.

### Application Analysis

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `application-disposition.md` | `docs/architecture/migration-process.md` | Partial | Has replatform strategy, needs 7R classification |

**Gap**: Need formal 7R classification per application.

### TCO & Business Case

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `tco-model.md` | Storage cost analysis in inventory | Partial | Has storage costs, needs full TCO |
| `business-case.md` | None | To Create | |

**Gap**: Full TCO model and business case needed.

### Risk Assessment

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `risk-register.md` | None | To Create | |

**Gap**: Formal risk register needed.

---

## MOBILIZE Phase Mapping

### Gap Remediation

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `gap-remediation-plan.md` | None | To Create | After MRA |

### Wave Planning

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `wave-plan.md` | Task tracker subtasks | Partial | Pilot clients identified |

**Existing**: Pilot clients confirmed. Need formal wave plan.

### Landing Zone Design

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `landing-zone-spec.md` | `docs/architecture/infrastructure-spec.md` | Complete | Target architecture defined |

**Available**: Landing zone already designed and documented.

### Runbook Generation

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `runbooks/pilot-runbook.md` | `docs/runbooks/pilot-migration-runbook.md` | Complete | Pilot runbook exists |

**Available**: Pilot runbook already created.

### Pilot Migration

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `pilot-results.md` | None | To Create | After pilot execution |

### Cutover Planning

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| `cutover-plan.md` | Partially in runbook | Partial | Needs formal go/no-go criteria |
| `rollback-plan.md` | In runbook | Partial | Needs formal rollback triggers |

---

## MIGRATE Phase Mapping

| MAP Artifact | KB Artifact | Status | Notes |
|--------------|-------------|--------|-------|
| Wave execution logs | None | To Create | During migration |
| Validation reports | None | To Create | During migration |
| Optimization report | None | To Create | Post-migration |
| Project closure | None | To Create | End of project |

---

## Summary: What's Available vs. What's Needed

### Available (Can Reference)

| Artifact | Location |
|----------|----------|
| Server inventory | `{project}-knowledge-base/docs/inventory/` |
| Target architecture | `{project}-knowledge-base/docs/architecture/infrastructure-spec.md` |
| Migration process | `{project}-knowledge-base/docs/architecture/migration-process.md` |
| Pilot runbook | `{project}-knowledge-base/docs/runbooks/pilot-migration-runbook.md` |
| AWS inventory script | `{project}-migration/scripts/aws-inventory.sh` |
| SQL diagnostics | `{project}-migration/scripts/sql-diagnostics.sql` |

### Needs Creation (MAP Framework)

| Artifact | Priority | Depends On |
|----------|----------|------------|
| MRA Report | High | Questionnaire responses |
| TCO Model | High | Full cost data |
| Business Case | High | TCO Model |
| Risk Register | Medium | MRA findings |
| Wave Plan (formal) | High | Application analysis |
| Gap Remediation Plan | Medium | MRA gaps |
| Cutover Plan | Medium | Runbook |
| Rollback Plan | Medium | Cutover plan |
| Pilot Results | High | Pilot execution |

---

## Recommended Approach

1. **Start with Workspace Detection**
   - Point MAP framework at existing knowledge base
   - Detect and catalog existing artifacts

2. **Portfolio Discovery**
   - Use existing inventory as base
   - Enhance with application-level details
   - Run AWS inventory script for current data

3. **MRA**
   - Use existing questionnaire
   - Gather responses from customer team
   - Generate MRA report with traffic lights

4. **Skip Landing Zone Design**
   - Already complete in knowledge base
   - Reference existing spec

5. **Reference Existing Runbook**
   - Pilot runbook exists
   - Add MAP-format validation checklist

6. **Generate Remaining Artifacts**
   - TCO, business case, risk register
   - Wave plan, cutover plan
   - Pilot results (after execution)

---

## Evidence Linking

When generating MAP artifacts, link back to knowledge base sources:

```markdown
**Source**: [KB - Production Inventory](~/Code/{project}-knowledge-base/docs/inventory/production-inventory.md#pilot-clients)
```

This maintains the evidence chain required for MAP funding documentation.
