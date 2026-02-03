# Example Migration Project - Claude Code Instructions

## Project Context

This is an example SQL Server to RDS migration project demonstrating how to use the MAP framework with an existing knowledge base.

## AWS MAP Framework

When I say "Using MAP framework", follow the methodology from:
`~/Code/buildstr-map-workflows/claude-rules/`

Read `core-workflow.md` and follow the three-phase MAP workflow.

## Knowledge Base Integration

This project demonstrates using a separate knowledge base for internal documentation:

| Repository | Location | Purpose |
|------------|----------|---------|
| `{project}-knowledge-base` | `~/Code/{project}-knowledge-base/` | Internal docs, specs, questionnaires |
| `{project}-migration` | `~/Code/{project}-migration/` | Customer GitHub - scripts, IaC, migration code |

### Using the Knowledge Base

When executing MAP stages:
1. Check the knowledge base for existing artifacts
2. Reference existing inventory at `docs/inventory/`
3. Use architecture specs from `docs/architecture/`
4. Cross-reference with MAP framework evidence linking

### Artifact Mapping

See `mapping.md` in this directory for how knowledge base artifacts map to MAP framework stages.

## Project-Specific Context

### Example Pilot Clients

1. **Client-Sandbox** - 60 GB, t2.large - FIRST PILOT (low risk)
2. **Client-Production-A** - 977 GB, m5a.xlarge
3. **Client-Production-B** - 147 GB, m5a.xlarge
4. **Client-Demo** - Status TBD
5. **Client-Utility** - Utility server (non-production)

### Key References

- Production inventory: `~/Code/{project}-knowledge-base/docs/inventory/production-inventory.md`
- Architecture spec: `~/Code/{project}-knowledge-base/docs/architecture/infrastructure-spec.md`
- Migration runbook: `~/Code/{project}-knowledge-base/docs/runbooks/pilot-migration-runbook.md`

## Workflow Notes

- MAP artifacts go in `map-docs/` (this repo)
- Migration scripts go in `{project}-migration` (customer GitHub)
- Internal notes and specs go in `{project}-knowledge-base` (internal)

## Task Tracking

Tasks can be tracked in your preferred project management tool (Asana, Jira, GitHub Issues, etc.).

If using Asana MCP, reference parent task IDs for subtask organization.
