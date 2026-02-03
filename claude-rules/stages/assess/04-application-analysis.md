# Application Analysis

**Purpose**: Classify each application using the 7 Rs migration strategy

**Execution**: CONDITIONAL

**Execute IF**: Multiple applications/workloads, complex portfolio
**Skip IF**: Single server migration, simple lift-and-shift already decided

**Phase**: ASSESS (AWS MAP Phase 1)

## Prerequisites

- Portfolio Discovery complete
- MRA complete
- Application list available in portfolio inventory

## The 7 Rs

| Strategy | Description | When to Use |
|----------|-------------|-------------|
| **Retire** | Decommission | Application no longer needed |
| **Retain** | Keep on-premises | Not ready, too risky, or not cost-effective to migrate |
| **Rehost** | Lift and shift | Quick migration, minimal changes, time-sensitive |
| **Relocate** | VMware Cloud on AWS | VMware workloads, preserve existing investment |
| **Repurchase** | Move to SaaS | Replace with commercial SaaS offering |
| **Replatform** | Lift, tinker, shift | Minor optimizations (e.g., SQL to RDS) |
| **Refactor** | Re-architect | Full cloud-native transformation needed |

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Application Analysis (IN PROGRESS)
```

### Step 2: Load Application List

Read applications from `map-docs/assess/portfolio-inventory.md`:

```markdown
Applications to analyze:
1. [App 1] - [description]
2. [App 2] - [description]
...
```

### Step 3: Assess Each Application

For each application, evaluate:

#### Technical Assessment

| Factor | Question | Impact on 7R |
|--------|----------|--------------|
| **Architecture** | Monolithic or distributed? | Monolithic -> Rehost/Replatform |
| **Dependencies** | Tightly coupled? | Tight -> Rehost together |
| **Technology Stack** | Supported on AWS? | Unsupported -> Replatform/Refactor |
| **Data Volume** | How much data? | Large -> Longer migration window |
| **State** | Stateful or stateless? | Stateful -> More complex migration |

#### Business Assessment

| Factor | Question | Impact on 7R |
|--------|----------|--------------|
| **Criticality** | Business-critical? | High -> Lower risk strategy |
| **Usage** | Actively used? | No -> Retire candidate |
| **SaaS Available** | Commercial alternative? | Yes -> Repurchase candidate |
| **Modernization Need** | Requires cloud-native? | Yes -> Refactor candidate |
| **Timeline** | Urgency? | Urgent -> Rehost |

#### Decision Matrix

```
                    Low Complexity -----> High Complexity

Quick Timeline      REHOST              RELOCATE
       |               |                    |
       |               v                    v
       |           REPLATFORM           REFACTOR
       |
       v
Long Timeline       RETAIN              REPURCHASE
                       |
                       v
                    RETIRE
```

### Step 4: Document Disposition

For each application, record:

```markdown
## [Application Name]

**Current State**:
- Technology: [stack]
- Architecture: [type]
- Dependencies: [list]
- Data Volume: [size]
- Criticality: [High/Med/Low]

**Assessment**:
- Business need: [description]
- Technical complexity: [High/Med/Low]
- Migration urgency: [High/Med/Low]

**Recommended Strategy**: [7R]

**Rationale**:
[Why this strategy was chosen]

**Target Architecture**:
[Brief description of target state]

**Risks**:
- [Risk 1]
- [Risk 2]

**Dependencies**:
- Must migrate after: [app]
- Must migrate before: [app]
```

### Step 5: Create Disposition Report

Generate `map-docs/assess/application-disposition.md`:

```markdown
# Application Disposition Report

**Project**: [name]
**Date**: [date]
**Applications Analyzed**: [count]

---

## Summary by Strategy

| Strategy | Count | % of Portfolio |
|----------|-------|----------------|
| Retire | [n] | [%] |
| Retain | [n] | [%] |
| Rehost | [n] | [%] |
| Relocate | [n] | [%] |
| Repurchase | [n] | [%] |
| Replatform | [n] | [%] |
| Refactor | [n] | [%] |

---

## Application Details

### Retire

| Application | Reason | Decommission Date |
|-------------|--------|-------------------|
| [app] | [reason] | [date] |

### Retain

| Application | Reason | Revisit Date |
|-------------|--------|--------------|
| [app] | [reason] | [date] |

### Rehost

| Application | Source | Target | Migration Tool |
|-------------|--------|--------|----------------|
| [app] | [source] | [EC2 type] | [tool] |

### Relocate

| Application | Source | Target |
|-------------|--------|--------|
| [app] | [VMware env] | VMware Cloud on AWS |

### Repurchase

| Application | Current | Target SaaS | Vendor |
|-------------|---------|-------------|--------|
| [app] | [current] | [SaaS] | [vendor] |

### Replatform

| Application | Current | Target | Changes |
|-------------|---------|--------|---------|
| [app] | [current] | [target] | [changes] |

### Refactor

| Application | Current | Target Architecture | Effort |
|-------------|---------|---------------------|--------|
| [app] | [current] | [target] | [estimate] |

---

## Dependency Map

```
[Visual or text representation of application dependencies]
```

---

## Migration Sequencing Recommendation

Based on dependencies and criticality:

1. **Wave 1 (Pilot)**: [apps - low risk, few dependencies]
2. **Wave 2**: [apps]
3. **Wave 3**: [apps]
4. **Wave N**: [apps - highest complexity]

---

## Evidence Sources

| Source | Location |
|--------|----------|
| Portfolio Inventory | map-docs/assess/portfolio-inventory.md |
| Stakeholder Input | [link] |
```

### Step 6: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Application Analysis - Complete
**Timestamp**: [ISO 8601]

**Applications Analyzed**: [count]

**Disposition Summary**:
- Retire: [count]
- Retain: [count]
- Rehost: [count]
- Relocate: [count]
- Repurchase: [count]
- Replatform: [count]
- Refactor: [count]

**Key Decisions**:
- [decision 1]
- [decision 2]

---
```

### Step 7: Update State

```markdown
- [x] Application Analysis
```

Add key disposition decisions to decisions log.

### Step 8: Present Completion Message

```markdown
## Application Analysis Complete

**Disposition Summary**:

| Strategy | Count |
|----------|-------|
| Retire | [n] |
| Retain | [n] |
| Rehost | [n] |
| Relocate | [n] |
| Repurchase | [n] |
| Replatform | [n] |
| Refactor | [n] |

**Key Findings**:
- [finding 1]
- [finding 2]

**REVIEW REQUIRED:**
Please examine: `map-docs/assess/application-disposition.md`

**MAP FUNDING NOTE:**
Application disposition informs migration scope and effort for TCO modeling.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust disposition for specific applications
- **Approve & Continue** - Proceed to TCO & Business Case
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Disposition Report | `map-docs/assess/application-disposition.md` |

---

## Notes

- Not all applications need deep analysis - focus on in-scope items
- Dependencies are critical for wave planning
- Disposition can be revised during MOBILIZE if new information emerges
