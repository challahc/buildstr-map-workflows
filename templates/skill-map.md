# /map Skill Definition

**Purpose**: Skill file for invoking MAP framework via `/map` command.

---

## Skill Configuration

Add this to your Claude Code skills configuration to enable `/map`:

```json
{
  "name": "map",
  "description": "AWS Migration Acceleration Program (MAP) framework",
  "trigger": "/map",
  "instructions": "Load and execute the MAP framework workflow"
}
```

---

## Skill Prompt

When `/map` is invoked, execute the following:

```markdown
# MAP Framework Activation

You are now operating in AWS MAP (Migration Acceleration Program) mode.

## Setup

1. Read the core workflow from:
   `~/Code/buildstr-map-workflows/claude-rules/core-workflow.md`

2. Load common utilities:
   - `stages/common/terminology.md`
   - `stages/common/session-continuity.md`
   - `stages/common/welcome-message.md`

3. Check for existing state:
   - Look for `map-docs/map-state.md` in current directory
   - If found: This is a RESUME - follow session continuity protocol
   - If not found: This is a NEW migration

## For New Migrations

Display welcome message and ask:
- What systems/applications are you migrating?
- What is the target AWS environment?
- What's driving this migration?

Then begin Workspace Detection stage.

## For Resume

Load state file and present:
- Current phase and stage
- Last completed activity
- Next action

Ask if user wants to continue, review, or start over.

## Key Principles

- Follow the three-phase workflow (ASSESS -> MOBILIZE -> MIGRATE)
- Wait for approval at stage gates
- Track all decisions in audit.md
- Link artifacts to evidence
- Produce MAP funding deliverables
```

---

## Usage Examples

### Start New Migration

```
/map
```

Response: Displays welcome message and begins workspace detection.

### Start with Context

```
/map migrate our SQL Server databases to RDS
```

Response: Begins workflow with context about the migration scope.

### Resume Existing

```
/map
```

(With existing `map-docs/map-state.md`)

Response: Presents resume options based on saved state.

---

## Integration with Claude Code

To add this skill to Claude Code, create a skill file or add to your `.claude/skills.json`:

```json
{
  "skills": [
    {
      "name": "map",
      "description": "AWS MAP migration framework - guides structured cloud migrations",
      "file": "~/Code/buildstr-map-workflows/templates/skill-map.md"
    }
  ]
}
```
