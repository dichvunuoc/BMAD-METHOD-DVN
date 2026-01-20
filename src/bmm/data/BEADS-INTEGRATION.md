# Beads Integration with BMAD-METHOD

## Overview

**Beads** is a lightweight, git-based issue tracker designed for AI coding agents. When integrated with BMAD-METHOD, it provides:

- **Fast context queries** - `bd ready --json` instead of reading entire files
- **Progress tracking** - Notes that survive context compaction
- **Dependency management** - Auto-blocks tasks waiting on dependencies
- **Context recovery** - Recover state after compact or new session

## How BMAD + Beads Work Together

```
┌─────────────────────────────────────────────────────────┐
│                  HYBRID MODE                             │
│                                                          │
│   BMAD (Source of Truth)      Beads (Fast Queries)      │
│   ─────────────────────       ─────────────────         │
│   • Epic .md files        ←→  • Epic issues             │
│   • Story .md files       ←→  • Story issues            │
│   • Task checkboxes       ←→  • Task issues + notes     │
│   • sprint-status.yaml    ←→  • bd ready/bd show        │
│                                                          │
│   Human reads: BMAD files (full context)                │
│   Agent queries: Beads (fast, filtered)                 │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## Quick Start

### 1. Install Beads CLI

```bash
curl -fsSL https://raw.githubusercontent.com/steveyegge/beads/main/scripts/install.sh | bash
```

### 2. Initialize in Project

```bash
cd your-project
bd init --prefix bmad
```

**Important:** Use a short prefix (2-5 chars) for readable IDs like `bmad-a1b2`.

### 3. Sync BMAD to Beads

Run the Beads Sync workflow or manually:

```bash
# Create epic
bd create "Epic 1: User Authentication" -t epic -p 1
# → bmad-e1a2

# Create stories under epic
bd create "Story 1.1: Login API" -t feature -p 1 --parent bmad-e1a2
# → bmad-e1a2.1

# Set dependencies
bd dep add bmad-e1a2.2 bmad-e1a2.1  # Story 2 depends on Story 1
```

## Agent Workflow with Beads

### Starting Work

```bash
# Query ready tasks (much faster than reading files)
bd ready --json
# Output: [{"id":"bmad-e1a2.1","title":"Login API","priority":1}]

# Claim task
bd update bmad-e1a2.1 --status in_progress
```

### During Implementation

```bash
# Update progress notes (critical for context recovery!)
bd update bmad-e1a2.1 --notes "
BMAD_FILE: _bmad-output/implementation-artifacts/1-1-login-api.md
COMPLETED:
- OAuth config done
- Login endpoint created

IN_PROGRESS:
- Writing unit tests

NEXT:
- Error handling
- GitHub OAuth

FILES_CHANGED:
- src/auth/login.ts (new)
- src/auth/oauth.ts (new)

KEY_DECISIONS:
- Using PKCE flow for security
"
```

### Completing Task

```bash
# Close in Beads
bd close bmad-e1a2.1 --reason "All tests passing, ready for review"

# ALSO mark [x] in BMAD story file!
```

## Context Recovery (After Compact)

When context is lost:

```bash
# 1. Find in-progress work
bd list --status in_progress --json
# → [{"id":"bmad-e1a2.1","status":"in_progress"}]

# 2. Get full context
bd show bmad-e1a2.1
# → Shows title, status, notes (with COMPLETED, IN_PROGRESS, etc.)

# 3. Load BMAD file from notes
# Read BMAD_FILE path from notes
# Continue from IN_PROGRESS items
```

## Writing Effective Notes

Notes are **letters to your future self (or another agent)**. Include:

| Section | Purpose | Example |
|---------|---------|---------|
| `BMAD_FILE` | Link to BMAD story | `_bmad-output/impl/1-1-login.md` |
| `COMPLETED` | What's done | `- OAuth configured` |
| `IN_PROGRESS` | Current work | `- Writing login tests` |
| `NEXT` | What comes after | `- Add GitHub OAuth` |
| `FILES_CHANGED` | Modified files | `- src/auth/login.ts (new)` |
| `KEY_DECISIONS` | Important choices | `- Using PKCE flow` |
| `BLOCKERS` | What's blocking | `- Need API keys` |

## BMAD Menu Commands

| Command | Trigger | Description |
|---------|---------|-------------|
| Beads Sync | `BS` or `beads-sync` | Sync BMAD artifacts to Beads |
| Beads Context | `BC` or `beads-context` | Recover context from Beads |

## Mapping: BMAD Status ↔ Beads Status

| BMAD Status | Beads Status | Notes |
|-------------|--------------|-------|
| backlog | open | P3-P4 priority |
| ready-for-dev | open | P1-P2 priority |
| in-progress | in_progress | Agent claimed |
| review | in_progress | Notes: "Under review" |
| done | closed | With completion reason |

## Dependency Examples

### Epic → Story → Task Hierarchy

```bash
# Epic
bd create "Auth System" -t epic -p 1
# → bmad-auth

# Stories (auto-suffix .1, .2)
bd create "Login API" --parent bmad-auth
# → bmad-auth.1

bd create "JWT Middleware" --parent bmad-auth
# → bmad-auth.2

# Story dependency
bd dep add bmad-auth.2 bmad-auth.1  # JWT needs Login first
```

### Task Dependencies

```bash
# Tasks under story
bd create "Setup OAuth" --parent bmad-auth.1
# → bmad-auth.1.1

bd create "Create endpoint" --parent bmad-auth.1
# → bmad-auth.1.2

bd dep add bmad-auth.1.2 bmad-auth.1.1  # endpoint needs OAuth first
```

### Query Ready Work

```bash
bd ready --json
# Only returns tasks with ALL dependencies satisfied
# Won't show bmad-auth.1.2 until bmad-auth.1.1 is closed
```

## Best Practices

### DO

- Use Beads for quick queries, BMAD files for full requirements
- Write detailed notes BEFORE context might compact
- Update BOTH Beads AND BMAD story when completing tasks
- Use short prefix when initializing (`bmad`, not `my-long-project-name`)

### DON'T

- Don't rely on Beads alone - BMAD files have full acceptance criteria
- Don't skip writing notes - they're critical for context recovery
- Don't use long prefixes - IDs become unreadable

## Troubleshooting

### "bd: command not found"

```bash
curl -fsSL https://raw.githubusercontent.com/steveyegge/beads/main/scripts/install.sh | bash
```

### "No .beads directory"

```bash
bd init --prefix bmad
```

### "Prefix too long"

```bash
bd rename-prefix bmad --dry-run  # Preview
bd rename-prefix bmad            # Apply
```

### "Beads and BMAD out of sync"

Run Beads Sync workflow (`BS` command) to reconcile.

## Resources

- [Beads GitHub](https://github.com/steveyegge/beads)
- [Beads UI](https://github.com/mantoni/beads-ui) - Visual board view
- [Beads FAQ](https://github.com/steveyegge/beads/blob/main/docs/FAQ.md)
