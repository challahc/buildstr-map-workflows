# Wave Plan Template

**Instructions**: Copy this template to `map-docs/mobilize/wave-plan.md` and fill in the sections.

---

# Migration Wave Plan

**Project**: [PROJECT NAME]
**Date**: [DATE]
**Migration Pattern**: [Phased / Big-Bang]

---

## Executive Summary

**Total Workloads**: [COUNT]
**Number of Waves**: [COUNT]
**Estimated Duration**: [WEEKS]
**Target Completion**: [DATE]

---

## Migration Pattern

**Selected Pattern**: [Phased / Big-Bang]

### Rationale

[Explain why this pattern was selected]

- [Reason 1]
- [Reason 2]
- [Reason 3]

### Constraints

| Constraint | Details |
|------------|---------|
| Change windows | [Available windows] |
| Blackout periods | [Dates to avoid] |
| Resource availability | [Constraints] |
| Dependencies | [Key dependencies] |

---

## Wave Overview

| Wave | Name | Applications | Strategy | Start Date | Duration | Status |
|------|------|--------------|----------|------------|----------|--------|
| 1 | Pilot | [List] | [7R] | [Date] | [Days] | Planned |
| 2 | [Name] | [List] | [7R] | [Date] | [Days] | Planned |
| 3 | [Name] | [List] | [7R] | [Date] | [Days] | Planned |
| N | Final | [List] | [7R] | [Date] | [Days] | Planned |

---

## Dependency Map

```
[ASCII diagram showing dependencies between applications/waves]

Wave 1 (Pilot)     Wave 2           Wave 3           Wave 4
+--------+
| App X  |
+--------+
| App Y  |
+--------+
                   +--------+       +--------+
                   | App A  |------>| App B  |
                   +--------+       +--------+
                       |                |
                       v                v
                   +--------+       +--------+
                   | DB A   |       | App C  |
                   +--------+       +--------+
```

---

## Wave 1: Pilot

### Purpose

Validate migration process, tools, and procedures with low-risk workloads.

### Applications

| Application | Type | Strategy | Source | Target | Owner |
|-------------|------|----------|--------|--------|-------|
| [App X] | [Type] | [7R] | [Source] | [Target] | [Owner] |
| [App Y] | [Type] | [7R] | [Source] | [Target] | [Owner] |

### Schedule

| Activity | Date | Duration |
|----------|------|----------|
| Preparation | [Date] | [Days] |
| Migration | [Date] | [Hours] |
| Validation | [Date] | [Days] |
| Stabilization | [Date-Date] | [Days] |

### Change Window

- **Date**: [Date]
- **Start Time**: [Time]
- **End Time**: [Time]
- **Duration**: [Hours]
- **Rollback Deadline**: [Time]

### Dependencies

| Dependency | Type | Status |
|------------|------|--------|
| [Dependency] | Hard/Soft | Ready/Pending |

### Success Criteria

- [ ] Application functional in target environment
- [ ] Performance within [%] of baseline
- [ ] No data loss
- [ ] Users can access application
- [ ] Monitoring operational

### Risk

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk] | H/M/L | H/M/L | [Mitigation] |

---

## Wave 2: [Name]

### Purpose

[Purpose of this wave]

### Applications

| Application | Type | Strategy | Source | Target | Owner |
|-------------|------|----------|--------|--------|-------|
| [App] | [Type] | [7R] | [Source] | [Target] | [Owner] |

### Schedule

| Activity | Date | Duration |
|----------|------|----------|
| Preparation | [Date] | [Days] |
| Migration | [Date] | [Hours] |
| Validation | [Date] | [Days] |
| Stabilization | [Date-Date] | [Days] |

### Change Window

- **Date**: [Date]
- **Start Time**: [Time]
- **End Time**: [Time]

### Dependencies

| Dependency | Type | Status |
|------------|------|--------|
| Wave 1 complete | Hard | Pending |
| [Other] | Hard/Soft | Ready/Pending |

### Success Criteria

- [ ] [Criteria 1]
- [ ] [Criteria 2]
- [ ] [Criteria 3]

### Risk

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk] | H/M/L | H/M/L | [Mitigation] |

---

## Wave N: [Name]

[Repeat structure for each wave]

---

## Critical Path

The following sequence defines the critical path:

1. Gap remediation complete -> Pilot can start
2. Pilot validated and stable -> Wave 2 can start
3. [Dependency] -> [Enables]
4. [Dependency] -> [Enables]

**Critical Path Duration**: [Weeks]

---

## Risk Summary

| Wave | Risk Level | Key Risks |
|------|------------|-----------|
| 1 (Pilot) | Low | Process untested |
| 2 | Medium | [Key risk] |
| 3 | Medium | [Key risk] |
| N | High | [Key risk] |

---

## Resource Plan

### By Wave

| Wave | Cloud Engineer | DBA | App SME | Change Manager |
|------|----------------|-----|---------|----------------|
| Pilot | [n] | [n] | [n] | [n] |
| Wave 2 | [n] | [n] | [n] | [n] |
| Wave 3 | [n] | [n] | [n] | [n] |
| Wave N | [n] | [n] | [n] | [n] |

### Named Resources

| Role | Name | Waves | Availability |
|------|------|-------|--------------|
| Migration Lead | [Name] | All | Confirmed |
| Cloud Engineer | [Name] | All | Confirmed |
| DBA | [Name] | 2, N | Confirmed |
| App SME | [Name] | All | Confirmed |

---

## Communication Plan

| Audience | Frequency | Method | Content |
|----------|-----------|--------|---------|
| Executives | Weekly | Email | Progress summary |
| IT Team | Daily (during wave) | Stand-up | Detailed status |
| Users | Pre/Post wave | Email | Service impact |
| Stakeholders | Per wave | Meeting | Review & approval |

---

## Timeline

```
[Visual timeline]

Month 1         Month 2         Month 3         Month 4
|---------------|---------------|---------------|--------->
[Gap Rem]
    [Pilot]
        [Stab]
              [Wave 2]
                   [Stab]
                         [Wave 3]
                               [Stab]
                                     [Wave N]
                                           [Stab]
                                                 [Close]
```

### Milestones

| Milestone | Target Date | Status |
|-----------|-------------|--------|
| Gap remediation complete | [Date] | Pending |
| Pilot complete | [Date] | Pending |
| Wave 2 complete | [Date] | Pending |
| All waves complete | [Date] | Pending |
| Project closure | [Date] | Pending |

---

## Assumptions

| Assumption | Impact if Wrong |
|------------|-----------------|
| [Assumption 1] | [Impact] |
| [Assumption 2] | [Impact] |
| [Assumption 3] | [Impact] |

---

## Approval

| Role | Name | Approval | Date |
|------|------|----------|------|
| Migration Lead | | [ ] | |
| Technical Lead | | [ ] | |
| Business Owner | | [ ] | |
| Change Manager | | [ ] | |
