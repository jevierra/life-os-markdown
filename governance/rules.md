# Life OS Governance Rules

These are the 15 rules that keep the system coherent. They are the single source of truth for how the file system operates. If a practice contradicts these rules, the rules win.

---

## Rule 1: Every Folder Has an Index

Every folder in the system must contain an `INDEX.md` file. The index serves as the table of contents for that folder. If a folder has no index, it is ungoverned and will decay.

No exceptions.

## Rule 2: Index File Format

Every index file follows this structure:

```markdown
# [Folder Name]

## Purpose
[One sentence describing what this folder contains and why it exists.]

## Contents
- [filename.md](filename.md) -- Brief description
- [another-file.md](another-file.md) -- Brief description

## Subfolders
- [subfolder/](subfolder/) -- Brief description

## Last Updated
YYYY-MM-DD
```

The `Last Updated` field must be accurate. Stale indexes are worse than no indexes because they create false confidence.

## Rule 3: File Naming Conventions

All files follow these rules:

- **Lowercase with hyphens:** `my-project-plan.md`, not `My Project Plan.md`
- **Date-stamped files:** `YYYY-MM-DD-description.md` (e.g., `2026-01-15-quarterly-review.md`)
- **Weekly files:** `Week-MM-DD-YY-MM-DD-YY.md` (e.g., `Week-01-06-26-01-12-26.md`)
- **No spaces.** Ever.
- **No uppercase** except in `INDEX.md` and acronyms within content.

See [naming-conventions.md](naming-conventions.md) for the full specification.

## Rule 4: Core Context Files

Every major working area should have a context file that enables rapid onboarding -- whether for yourself after time away or for an AI assistant joining a session.

Context files contain:

- Current state and status
- Active priorities
- Key decisions made and why
- What to load or read first
- Known blockers or open questions

Context files are living documents. They get updated at the end of every working session.

## Rule 5: Update Discipline

Whenever you create, move, rename, or delete a file, you must update the relevant index file in the same session. This is non-negotiable.

The cost of updating an index is 30 seconds. The cost of a stale index is hours of confusion later.

**Do it now. Not later. Now.**

## Rule 6: Archive, Never Delete

Nothing gets deleted from the system. Everything gets archived.

Archives follow this structure:

```
archive/
  2025/
    Q1/
      [mirrored folder structure]
    Q2/
      [mirrored folder structure]
  2026/
    Q1/
      [mirrored folder structure]
```

The original folder structure is preserved inside the archive. A file archived from `projects/website-redesign/plan.md` goes to `archive/2026/Q1/projects/website-redesign/plan.md`.

See [archive-philosophy.md](archive-philosophy.md) for why this matters.

## Rule 7: Project Structure

Every project folder follows this standard layout:

```
projects/
  project-name/
    INDEX.md          # Project overview, status, links
    tasks.md          # Active task list for this project
    notes/            # Working notes, research, drafts
    archive/          # Completed or superseded items
```

Projects may add subfolders as needed, but the four items above are the minimum. A project without an index and task list is not a project -- it's a pile of files.

## Rule 8: Weekly Planning Files

Weekly plans follow this naming format:

```
Week-MM-DD-YY-MM-DD-YY.md
```

Where the first date is Monday and the second date is Sunday of that week.

Weekly files contain:

- Day-by-day time blocks
- Must-do items (maximum 3 per day)
- Status markers for task tracking
- End-of-week review section

See `templates/weekly-plan.md` for the full template.

## Rule 9: Session Handoffs

At the end of every working session, capture:

- **What was accomplished** -- Bullet list of completed items
- **What's in progress** -- Anything started but not finished
- **Where to resume** -- The exact next action to take
- **Blockers** -- Anything preventing progress
- **Decisions made** -- Any choices that affect future work

This serves two purposes: it lets you resume quickly after a break, and it gives AI assistants the context they need to be useful immediately.

## Rule 10: Single Source of Truth

- There is **one** rules file (this one).
- There is **one** master task list per domain.
- There is **one** weekly plan per week.

If information exists in two places, one of them is wrong. Consolidate aggressively. Link rather than duplicate.

## Rule 11: Master Task List Format

The master task list uses this format for every entry:

```markdown
- [ ] [P2/F1] Task description -- #goal-connection
  - Context or next action
  - Due: YYYY-MM-DD (if applicable)
```

**Priority levels:**

| Level | Name        | Meaning                                         |
|-------|-------------|--------------------------------------------------|
| P1    | Critical    | Must be done today or this week. Blocking other work. |
| P2    | Important   | Should be done this week. Moves key goals forward.    |
| P3    | Nice to have| Would be good to do. Not time-sensitive.              |
| P4    | Someday     | Captured for later. No current commitment.            |

**Fear levels:**

| Level | Name              | Meaning                                      |
|-------|-------------------|----------------------------------------------|
| F0    | No fear           | Routine task. No emotional resistance.        |
| F1    | Mild discomfort   | Slightly outside comfort zone.                |
| F2    | Real avoidance    | You keep skipping this one. There's a reason. |
| F3    | Terror / paralysis| The task you can't even look at directly.     |

The combination of priority and fear level reveals the true landscape of your task list. A P1/F3 task is the most important kind to surface -- critical and terrifying, which means it's probably been invisible for too long.

## Rule 12: Domain-Based Task Ownership

When working with AI assistants or delegating to collaborators, each domain owner maintains their own task list.

```
domains/
  domain-a/
    tasks.md          # Owned by domain-a operator
    context.md        # Domain-specific context
  domain-b/
    tasks.md          # Owned by domain-b operator
    context.md        # Domain-specific context
```

The master task list references domain task lists but does not duplicate them. Domain owners are responsible for keeping their own lists current.

## Rule 13: Weekly File Structure

Every weekly plan file contains these sections:

```markdown
# Week MM-DD-YY to MM-DD-YY

## Monday
### Time Blocks
- [ ] 9:00-10:00 -- Deep work block
- [ ] 10:00-11:00 -- Meetings/communication

### Must-Dos (3 max)
1. [ ] First must-do
2. [ ] Second must-do
3. [ ] Third must-do

[Repeat for each day]

## Feedback
- [Capture observations, friction points, energy patterns throughout the week]

## Week Review
### Wins
### What Worked
### What Didn't Work
### Patterns Noticed
### 80/20 Analysis
[What 20% of effort produced 80% of results this week?]
```

Status markers:
- `[ ]` -- Not started
- `[/]` -- In progress
- `[x]` -- Done
- `[-]` -- Skipped / cancelled

## Rule 14: Planning Cadence

The system operates on five nested time horizons:

| Cadence     | When                  | What Happens                                  |
|-------------|----------------------|-----------------------------------------------|
| **Daily**   | Morning (5-10 min)   | Pull tasks from master list, set 3 must-dos, create time blocks |
| **Weekly**  | Sunday or Monday (30 min) | Review past week, write weekly plan, archive completed items |
| **Monthly** | First of month (1 hr)| Review 4 weekly summaries, identify patterns, write monthly review |
| **Quarterly**| Start of quarter (2 hrs) | Big picture review, goal assessment, system health check |
| **Yearly**  | End of year (half day)| Full year review, goal reset, archive rotation |

Each cadence feeds into the next. Daily reviews inform weekly reviews. Weekly reviews inform monthly reviews. The chain must not break.

See [planning-cadence.md](planning-cadence.md) for the full breakdown.

## Rule 15: The Flow

Tasks flow through the system in a defined path:

```
CAPTURE --> TRIAGE --> PLAN --> EXECUTE --> REVIEW --> ARCHIVE
```

**Capture:** Write it down immediately. Inbox file, quick note, whatever. Just capture it.

**Triage:** Assign priority (P1-P4), fear level (F0-F3), and goal connection. Put it on the master task list or the appropriate domain task list.

**Plan:** During daily/weekly planning, pull tasks into time blocks. Respect the 3 must-dos limit.

**Execute:** Do the work. Update status markers as you go.

**Review:** During weekly/monthly review, assess what got done, what didn't, and why. Look for patterns.

**Archive:** Completed items move to archive with their context preserved. Nothing disappears -- it just moves to where it won't clutter the active workspace.

The flow is a cycle, not a line. Reviews generate new captures. Archives inform future planning. The system breathes.

---

## Meta

These rules are the single source of truth for how the Life OS file system operates. They should be reviewed quarterly and updated only with deliberation.

If you find yourself working around a rule, that's a signal -- either the rule needs updating or your workflow needs correcting. Surface it, don't ignore it.
