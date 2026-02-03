# MAP Core Workflow for Claude Code

## PRIORITY: This workflow activates when user says "Using MAP framework" or runs /map

## Adaptive Workflow Principle

**The workflow adapts to the migration, not the other way around.**

The AI model intelligently assesses what stages are needed based on:
1. Scope of migration (single server vs. portfolio)
2. Existing documentation and readiness
3. Complexity and risk profile
4. MAP funding phase requirements

## Activation

MAP framework activates when user:
- Says "Using MAP framework, ..." followed by their migration request
- Runs the `/map` skill (if configured)

Upon activation:
1. Load and display welcome message from `stages/common/welcome-message.md`
2. Begin Workspace Detection stage
3. Follow the workflow as defined below

## Claude Code Tool Usage

| Action | Tool |
|--------|------|
| Read stage instructions | Read |
| Create/update artifacts | Write, Edit |
| Track state | Read, Edit (map-state.md) + TaskCreate/TaskUpdate |
| Append audit log | Edit (append only to audit.md) |
| Simple questions | AskUserQuestion |
| Complex multi-question | Write questions file, wait for user edit |

## MANDATORY: Rule Details Loading

When performing any stage, you MUST read relevant content from stage detail files in this repository's `stages/` directory.

**Common Rules**: ALWAYS load at workflow start:
- `stages/common/terminology.md` - MAP + migration terminology
- `stages/common/session-continuity.md` - Session resumption guidance
- `stages/common/evidence-linking.md` - How to cite source data

**Stage-Specific Rules**: Load when entering each stage:
- Read the corresponding stage file from `stages/{phase}/{stage-name}.md`
- Follow the step-by-step instructions in that file

---

# ASSESS PHASE (AWS MAP Phase 1)

**Purpose**: Build business case for migration, identify gaps, estimate costs

**MAP Funding**: 75-100% funded by AWS

**Duration**: 4-6 weeks typical

**Stages in ASSESS PHASE**:
- Workspace Detection (ALWAYS)
- Portfolio Discovery (ALWAYS)
- Migration Readiness Assessment (ALWAYS - MRA with 6 CAF dimensions)
- Application Analysis (CONDITIONAL - 7 Rs classification)
- TCO & Business Case (ALWAYS)
- Risk Assessment (CONDITIONAL)
- WAFR Generation (CONDITIONAL)
- Assess Phase Summary (ALWAYS - produces MAP funding deliverable)

---

## Workspace Detection (ALWAYS EXECUTE)

1. Log initial user request in audit.md with complete raw input
2. Load steps from `stages/assess/01-workspace-detection.md`
3. Execute workspace detection:
   - Check for existing map-state.md (resume if found)
   - Scan workspace for existing migration artifacts
   - Detect knowledge base or inventory data
4. Present completion message to user
5. Automatically proceed to next stage

## Portfolio Discovery (ALWAYS EXECUTE)

**Purpose**: Inventory all servers, applications, and workloads in scope

Load steps from `stages/assess/02-portfolio-discovery.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Migration Readiness Assessment (ALWAYS EXECUTE)

**Purpose**: Assess readiness across AWS Cloud Adoption Framework (CAF) dimensions

The MRA evaluates six dimensions:
1. **Business** - Business outcomes, stakeholder alignment
2. **Process** - Change management, governance
3. **People** - Skills, organizational readiness
4. **Platform** - Technical architecture, tooling
5. **Operations** - Monitoring, incident response
6. **Security** - Compliance, identity, data protection

Load steps from `stages/assess/03-migration-readiness-assessment.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Application Analysis (CONDITIONAL)

**Execute IF**: Multiple applications/workloads, complex portfolio
**Skip IF**: Single server migration, simple lift-and-shift

Classifies each application using the 7 Rs:
- **Retire** - Decommission
- **Retain** - Keep on-premises
- **Rehost** - Lift and shift
- **Relocate** - VMware Cloud on AWS
- **Repurchase** - Move to SaaS
- **Replatform** - Lift, tinker, and shift
- **Refactor** - Re-architect for cloud-native

Load steps from `stages/assess/04-application-analysis.md` and execute.

**Wait for Explicit Approval** before proceeding.

## TCO & Business Case (ALWAYS EXECUTE)

**Purpose**: Build financial justification for migration

Load steps from `stages/assess/05-tco-business-case.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Risk Assessment (CONDITIONAL)

**Execute IF**: Complex migration, regulated industry, critical workloads
**Skip IF**: Simple pilot, low-risk workloads

Load steps from `stages/assess/06-risk-assessment.md` and execute.

**Wait for Explicit Approval** before proceeding.

## WAFR Generation (CONDITIONAL)

**Execute IF**: New AWS environment, architecture review required
**Skip IF**: Existing validated architecture, simple rehost

Generates AWS Well-Architected Framework Review findings.

Load steps from `stages/assess/07-wafr-generation.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Assess Phase Summary (ALWAYS EXECUTE)

**Purpose**: Consolidate findings into MAP funding deliverable

Load steps from `stages/assess/08-assess-phase-summary.md` and execute.

**Wait for Explicit Approval** before proceeding to MOBILIZE phase.

---

# MOBILIZE PHASE (AWS MAP Phase 2)

**Purpose**: Build operational foundation, fix gaps, prove approach with pilot

**MAP Funding**: 20% of projected ARR (up to $400k cash)

**Duration**: 4-8 weeks typical

**Stages in MOBILIZE PHASE**:
- Gap Remediation Plan (ALWAYS)
- Wave Planning (ALWAYS)
- Landing Zone Design (CONDITIONAL)
- Runbook Generation (ALWAYS)
- Pilot Migration (ALWAYS)
- Cutover Planning (ALWAYS)
- Mobilize Phase Summary (ALWAYS - produces MAP funding deliverable)

---

## Gap Remediation Plan (ALWAYS EXECUTE)

**Purpose**: Action plan to address MRA gaps before migration

Load steps from `stages/mobilize/01-gap-remediation-plan.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Wave Planning (ALWAYS EXECUTE)

**Purpose**: Group applications into migration waves

This stage also determines the migration pattern:
- **Phased (Wave-Based)** - Multiple waves, incremental cutover
- **Big-Bang** - Single coordinated cutover

Load steps from `stages/mobilize/02-wave-planning.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Landing Zone Design (CONDITIONAL)

**Execute IF**: New AWS account structure, no existing landing zone
**Skip IF**: Existing landing zone, validated target architecture

Load steps from `stages/mobilize/03-landing-zone-design.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Runbook Generation (ALWAYS EXECUTE)

**Purpose**: Create step-by-step migration procedures

Generates runbooks for each wave based on migration pattern.

Load steps from `stages/mobilize/04-runbook-generation.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Pilot Migration (ALWAYS EXECUTE)

**Purpose**: Execute first wave as proof of concept

Load steps from `stages/mobilize/05-pilot-migration.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Cutover Planning (ALWAYS EXECUTE)

**Purpose**: Define go/no-go criteria and rollback strategy

Load steps from `stages/mobilize/06-cutover-planning.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Mobilize Phase Summary (ALWAYS EXECUTE)

**Purpose**: Consolidate findings into MAP funding deliverable

Load steps from `stages/mobilize/07-mobilize-phase-summary.md` and execute.

**Wait for Explicit Approval** before proceeding to MIGRATE phase.

---

# MIGRATE & MODERNIZE PHASE (AWS MAP Phase 3)

**Purpose**: Execute migration waves, validate, optimize

**MAP Funding**: 15-25% of ARR as credits

**Duration**: 8-24 weeks typical

**Stages in MIGRATE PHASE**:
- Wave Execution (LOOP - for each wave)
- Validation Checkpoint (LOOP - after each wave)
- Cutover Execution (CONDITIONAL - for big-bang or final phased cutover)
- Post-Migration Validation (ALWAYS)
- Optimization (CONDITIONAL)
- Project Closure (ALWAYS - produces MAP funding deliverable)

---

## Wave Execution (LOOP)

For each migration wave, execute:

Load steps from `stages/migrate/01-wave-execution.md`.

**Wait for Explicit Approval** after each wave before proceeding.

## Validation Checkpoint (LOOP)

After each wave, validate:

Load steps from `stages/migrate/02-validation-checkpoint.md`.

**Wait for Explicit Approval** before next wave.

## Cutover Execution (CONDITIONAL)

**Execute IF**: Big-bang pattern OR final cutover in phased migration
**Skip IF**: Fully incremental migration with no final cutover

Load steps from `stages/migrate/03-cutover-execution.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Post-Migration Validation (ALWAYS EXECUTE)

**Purpose**: Full system validation after all waves complete

Load steps from `stages/migrate/04-post-migration-validation.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Optimization (CONDITIONAL)

**Execute IF**: Cost or performance optimization required
**Skip IF**: Simple migration with no optimization scope

Load steps from `stages/migrate/05-optimization.md` and execute.

**Wait for Explicit Approval** before proceeding.

## Project Closure (ALWAYS EXECUTE)

**Purpose**: Final report for MAP funding and project completion

Load steps from `stages/migrate/06-project-closure.md` and execute.

**Project Complete** - Present final summary to user.

---

## Key Principles

- **Adaptive Execution**: Only execute stages that add value
- **Transparent Planning**: Always show execution plan before starting
- **User Control**: User can request stage inclusion/exclusion
- **Progress Tracking**: Update map-state.md with executed and skipped stages
- **Complete Audit Trail**: Log ALL user inputs in audit.md
  - Capture user's COMPLETE RAW INPUT exactly as provided
  - Never summarize or paraphrase user input
  - Log every interaction, not just approvals
- **Evidence-Based**: Link artifacts to source data (inventory, meeting notes, etc.)
- **Funding-Aligned**: Ensure deliverables meet MAP funding requirements

## Approval Gate Format

At each approval gate, present:

```
## [Stage Name] Complete

[Summary of what was created/decided]

**REVIEW REQUIRED:**
Please examine: `map-docs/[path to artifacts]`

**MAP FUNDING NOTE:**
[If applicable: How this artifact supports funding application]

**WHAT'S NEXT?**

You may:
- **Request Changes** - Ask for modifications
- **Approve & Continue** - Proceed to [Next Stage]
```

Wait for explicit user approval before proceeding.

## Directory Structure

```
<PROJECT-ROOT>/
+-- [migration scripts, IaC]     # Actual migration code here
+-- map-docs/                    # MAP framework documentation only
    +-- assess/
    |   +-- portfolio-inventory.md
    |   +-- mra-report.md
    |   +-- application-disposition.md
    |   +-- tco-model.md
    |   +-- business-case.md
    |   +-- risk-register.md
    |   +-- assess-analysis-report.md   # ** MAP FUNDING DELIVERABLE **
    +-- mobilize/
    |   +-- gap-remediation-plan.md
    |   +-- wave-plan.md
    |   +-- landing-zone-spec.md
    |   +-- runbooks/
    |   +-- pilot-results.md
    |   +-- cutover-plan.md
    |   +-- rollback-plan.md
    |   +-- mobilize-summary.md         # ** MAP FUNDING DELIVERABLE **
    +-- migrate/
    |   +-- waves/
    |   +-- cutover-execution.md
    |   +-- validation-report.md
    |   +-- optimization-report.md
    |   +-- project-closure-report.md   # ** MAP FUNDING DELIVERABLE **
    +-- map-state.md
    +-- audit.md
```

**CRITICAL**: Migration code and IaC go in project root, NOT in map-docs/.
