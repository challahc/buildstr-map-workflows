# buildstr-map-workflows

AWS Migration Acceleration Program (MAP) framework adapted for Claude Code.

A structured methodology for cloud migrations that aligns with AWS MAP funding phases while leveraging Claude Code's adaptive workflow capabilities.

## What is MAP?

AWS Migration Acceleration Program (MAP) provides funding, expertise, and tooling for enterprise cloud migrations. MAP has three phases:

1. **ASSESS** (75-100% funded) - Build business case, identify gaps, estimate costs
2. **MOBILIZE** (up to $400k cash) - Fix gaps, prove approach with pilot, build operational foundation
3. **MIGRATE & MODERNIZE** (15-25% ARR credits) - Execute migration waves, validate, optimize

This framework guides you through all three phases while generating the artifacts required for MAP funding approval.

## Quick Start

### Option 1: Reference Path (Recommended)

Add to your project's `CLAUDE.md`:

```markdown
## AWS MAP Framework

When I say "Using MAP framework", follow the methodology from:
~/Code/buildstr-map-workflows/claude-rules/

Read core-workflow.md and follow the three-phase MAP workflow.
```

Then in Claude Code:
```
Using MAP framework, migrate our SQL Server workloads to AWS
```

### Option 2: Full Integration

Copy the template to your project's CLAUDE.md:

```bash
cat ~/Code/buildstr-map-workflows/templates/CLAUDE-MAP.md >> CLAUDE.md
```

### Option 3: Minimal

Just say "Using MAP framework" and describe your migration. Claude will follow the methodology adaptively.

## The Three Phases

```
ASSESS              MOBILIZE             MIGRATE
(Business Case)     (Prove Approach)     (Execute)
    |                   |                    |
    v                   v                    v
+----------+       +----------+         +----------+
| Portfolio|       | Gap      |         | Wave     |
| Discovery|       | Remediate|         | Execution|
+----------+       +----------+         +----------+
    |                   |                    |
    v                   v                    v
+----------+       +----------+         +----------+
| Migration|       | Wave     |         | Validation|
| Readiness|       | Planning |         | Checkpoint|
| (MRA)    |       +----------+         +----------+
+----------+            |                    |
    |                   v                    v
    v              +----------+         +----------+
+----------+       | Runbook  |         | Cutover  |
| TCO &    |       | Generate |         | Execute  |
| Business |       +----------+         +----------+
| Case     |            |                    |
+----------+            v                    v
    |              +----------+         +----------+
    v              | Pilot    |         | Post-Mig |
+----------+       | Migration|         | Validate |
| Assess   |       +----------+         +----------+
| Summary  |            |                    |
+----------+            v                    v
                   +----------+         +----------+
                   | Mobilize |         | Project  |
                   | Summary  |         | Closure  |
                   +----------+         +----------+
```

## Key Features

- **MAP-Aligned Phases** - Structure mirrors AWS MAP funding phases
- **Funding-First Artifacts** - Every stage produces deliverables that support MAP funding applications
- **Adaptive Execution** - Stages can be conditional based on project complexity
- **Human-in-the-Loop** - Approval gates at critical decision points
- **Evidence-Based** - Artifacts link back to source data (inventory, assessments, meeting notes)
- **Session Continuity** - State tracking enables multi-session migrations

## Migration Patterns

The framework supports two common migration patterns:

**Phased (Wave-Based)**
- Applications grouped into waves by dependency, risk, or business priority
- Each wave: Plan -> Execute -> Validate -> Stabilize
- Best for: Large portfolios, risk-averse organizations

**Big-Bang**
- All applications migrate in single coordinated cutover
- Extensive rehearsal and dry-run required
- Best for: Tightly coupled systems, time-constrained projects

## Directory Structure

```
buildstr-map-workflows/
|
+-- README.md                    # This file
+-- claude-rules/                # Core methodology
|   +-- core-workflow.md         # Main workflow
|   +-- stages/
|       +-- common/              # Shared utilities
|       +-- assess/              # ASSESS phase stages
|       +-- mobilize/            # MOBILIZE phase stages
|       +-- migrate/             # MIGRATE phase stages
|
+-- templates/                   # Integration templates
|   +-- CLAUDE-MAP.md            # CLAUDE.md template
|   +-- skill-map.md             # /map skill definition
|   +-- artifacts/               # Document templates
|       +-- cost-calculators/    # AWS pricing helpers
|
+-- examples/                    # Usage examples
|   +-- sql-to-rds-migration/    # Reference implementation
|
+-- map-docs/                    # Meta: artifacts from building this framework
```

## Artifacts Generated

When you use MAP framework, it creates a `map-docs/` directory:

```
your-project/
+-- map-docs/
|   +-- assess/
|   |   +-- portfolio-inventory.md
|   |   +-- mra-report.md            # Traffic light format
|   |   +-- tco-model.md
|   |   +-- assess-analysis-report.md  # ** MAP FUNDING DELIVERABLE **
|   +-- mobilize/
|   |   +-- wave-plan.md
|   |   +-- runbooks/
|   |   +-- pilot-results.md
|   |   +-- mobilize-summary.md        # ** MAP FUNDING DELIVERABLE **
|   +-- migrate/
|   |   +-- waves/
|   |   +-- validation-report.md
|   |   +-- project-closure-report.md  # ** MAP FUNDING DELIVERABLE **
|   +-- map-state.md                   # Progress tracking
|   +-- audit.md                       # Complete history
+-- [your migration scripts, IaC, etc.]
```

## References

- [AWS Migration Acceleration Program](https://aws.amazon.com/migration-acceleration-program/)
- [AWS Migration Readiness Assessment](https://trackit.io/aws-map-assess-migration-acceleration-program/)
- [AWS Prescriptive Guidance - Migration Strategy](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-migration/)
- Based on patterns from [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)

## License

MIT License. Based on patterns from MIT-0 licensed [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows).
