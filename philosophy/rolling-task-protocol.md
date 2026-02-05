# Rolling Task Protocol: Staleness Detection

> A task that sits untouched for too long isn't a task. It's a decision you haven't made.

---

## The Problem

Tasks accumulate. You add them to the list with good intentions, then life happens, priorities shift, and suddenly you have 40 items on a list that was supposed to be actionable.

The worst part: stale tasks become invisible. Your eyes learn to skip over them. They occupy space on the list without occupying space in your mind. They're not getting done, but they're not getting removed either. They're just... there. Quietly draining the credibility of your entire system.

If your task list contains items you haven't touched in two weeks, your task list is lying to you about what you're actually going to do.

---

## The Rule

**Any task that has not seen progress in 3 days gets flagged for review.**

Not "automatically deleted." Not "automatically deferred." Flagged. The flag forces a decision.

---

## The Four Decisions

When a task is flagged as stale, you must choose one of four options:

### 1. Do It

Maybe this task just needed a nudge. If it's still relevant and you can do it today or tomorrow, recommit. Set a time block. Make it a must-do.

But be honest: if you've been "going to do it tomorrow" for a week, picking "Do It" again without changing something is just lying to yourself.

### 2. Delegate It

Can someone else do this? Should someone else do this? Delegation isn't just for managers -- it includes asking for help, hiring someone, or assigning it to an AI assistant or collaborator who owns that domain.

### 3. Delete It

Some tasks lose relevance. The context changed. The deadline passed. The project pivoted. If a task no longer serves any active goal, remove it from the active list.

(If you're following the archive-never-delete principle, move it to archive with a note about why it was dropped. The decision to not do something is itself valuable data.)

### 4. Reschedule It

The task is still valid but the timing isn't right. Move it to a future date with a specific trigger: "After the project launches," "First week of March," "When the budget is approved."

Rescheduling is only valid if the new date is specific. "Later" is not a date. "Someday" is not a date. If you can't name a date, choose Delete instead.

---

## Implementation

### Daily Check (During Morning Planning)

Scan your active task list. Any item without a status update in 3+ days gets a `[STALE]` marker:

```markdown
- [ ] [P2/F1] [STALE] Update the onboarding documentation -- #operations
  - Last touched: 2026-01-29
  - Decision needed: Do / Delegate / Delete / Reschedule
```

### Weekly Review (Mandatory)

During the weekly review, every stale item must be resolved. No stale items carry over from one weekly review to the next without an explicit decision.

This is non-negotiable. If stale items accumulate, the entire system loses integrity.

---

## Why 3 Days?

- **1 day is too aggressive.** Not everything can or should be done in a day.
- **7 days is too lenient.** A week is long enough for a task to become completely invisible.
- **3 days strikes the balance.** It's long enough to account for busy days and shifting priorities, short enough that nothing truly disappears.

Adjust the threshold if needed, but be honest about why. Lengthening it to 5 or 7 days is often just giving yourself permission to avoid the decision.

---

## The Deeper Point

Staleness detection isn't about task management. It's about **honesty**.

A task list full of stale items is a list of promises you've broken to yourself. Each one erodes your trust in your own system. Eventually, you stop looking at the list at all because it's become a record of failure rather than a tool for action.

The rolling task protocol keeps the list honest. It forces regular confrontation with reality: What are you actually going to do? What are you not going to do? And can you make peace with the difference?

---

## Metrics to Track

If you want to get quantitative about it:

| Metric | What It Tells You |
|--------|-------------------|
| Number of stale items per week | How realistic your planning is |
| Most common decision (Do/Delegate/Delete/Reschedule) | Your default avoidance pattern |
| Average age of deleted tasks | How long you hold onto things you'll never do |
| Stale items by fear level | Whether fear is driving your staleness |

That last one is particularly revealing. If most of your stale items are F2 or F3, the problem isn't time management -- it's fear management. And that's a different conversation entirely.
