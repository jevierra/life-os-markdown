# Task Entry Format

This template defines the standard format for task entries in the Life OS system. Every task is tagged with both a **priority level** and a **fear level**.

---

## Format

```markdown
- [ ] [P#/F#] Task description -- #goal-connection
  - Next action or context
  - Due: YYYY-MM-DD (if applicable)
```

---

## Priority Levels

| Level | Name         | Meaning                                                    |
|-------|--------------|------------------------------------------------------------|
| **P1** | Critical    | Must be done today or this week. Blocking other work.       |
| **P2** | Important   | Should be done this week. Moves key goals forward.          |
| **P3** | Nice to have| Would be good to do. Not time-sensitive.                    |
| **P4** | Someday     | Captured for later. No current commitment.                  |

### Priority Guidelines

- **P1 should be rare.** If everything is critical, nothing is. Aim for 1-3 P1 items at a time.
- **P2 is where most real work lives.** Important but not on fire.
- **P3 items are candidates for delegation or batching.** Do them in low-energy windows.
- **P4 is the parking lot.** Review monthly. Promote or remove.

---

## Fear Levels

| Level | Name               | Meaning                                               |
|-------|--------------------|-------------------------------------------------------|
| **F0** | No fear           | Routine task. No emotional resistance.                 |
| **F1** | Mild discomfort   | Slightly outside comfort zone. Minor friction.         |
| **F2** | Real avoidance    | You keep skipping this one. There's a reason.          |
| **F3** | Terror / paralysis| The task you can't even look at directly.              |

### Why Track Fear?

Most productivity systems ignore the emotional dimension of tasks. They assume that if you know something is important, you'll do it. Experience says otherwise.

**High-fear tasks get avoided precisely because they matter.** The phone call you've been putting off. The difficult conversation. The project that could fail publicly. These tasks carry emotional weight that makes them invisible to urgency-based systems.

By tagging fear explicitly:

- **F2/F3 items get extra visibility** instead of hiding at the bottom of the list.
- **High-fear tasks get broken into smaller steps** to reduce the activation energy.
- **Patterns become visible.** If your F3 items are all in one domain, that tells you something important.
- **Accountability increases.** A tagged fear is harder to ignore than an untagged one.

The gap between where you are and where you want to be is often guarded by things you're afraid to do. Make the fear visible, and you can work with it instead of around it.

---

## Examples

```markdown
- [ ] [P1/F0] Deploy hotfix for login bug -- #product-stability
  - PR is ready, needs final review
  - Due: 2026-02-05

- [ ] [P2/F2] Have the scope conversation with the project lead -- #project-x
  - They're expecting a larger deliverable than is realistic
  - Prepare talking points first
  - Due: 2026-02-07

- [ ] [P2/F3] Submit the proposal draft for review -- #career-growth
  - Fear: public judgment, imposter syndrome
  - Break into: outline first, then first section, then full draft
  - Due: 2026-02-14

- [ ] [P3/F0] Update project documentation -- #maintenance
  - Batch with other admin tasks on Friday afternoon

- [ ] [P4/F1] Research certification program -- #career-growth
  - No deadline, review next month
```

---

## Status Markers

| Marker | Meaning              |
|--------|----------------------|
| `[ ]`  | Not started          |
| `[/]`  | In progress          |
| `[x]`  | Done                 |
| `[-]`  | Skipped / cancelled  |

---

## The P/F Matrix

The combination reveals task character:

| Combination | What It Means | What To Do |
|-------------|---------------|------------|
| P1/F0 | Critical and easy | Just do it. Now. |
| P1/F3 | Critical and terrifying | **Highest priority to surface.** Break into tiny steps. Get support. |
| P2/F2 | Important and avoided | Schedule it explicitly. Don't let it drift. |
| P3/F0 | Nice to have, no resistance | Good for low-energy time slots. |
| P4/F3 | Someday and terrifying | Park it, but review monthly. The fear may be a signal. |
