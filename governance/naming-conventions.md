# Naming Conventions

Consistent naming is the foundation of a navigable file system. These conventions apply to every file and folder in the Life OS vault.

---

## Files

### General Files

```
lowercase-hyphens.md
```

- All lowercase
- Hyphens between words (no spaces, no underscores)
- `.md` extension for all text files
- Descriptive but concise: `project-plan.md`, not `p.md` or `my-detailed-project-plan-for-the-website-redesign-project.md`

**Examples:**
- `meeting-notes.md`
- `task-list.md`
- `quarterly-review.md`
- `reading-notes.md`

### Index Files

```
INDEX.md
```

- Uppercase `INDEX.md` is the standard
- Lowercase `index.md` is also acceptable
- Every folder must have one (see Rule 1)
- This is the only file that uses uppercase in its name

### Date-Stamped Files

```
YYYY-MM-DD-description.md
```

- ISO 8601 date format at the front
- Hyphen separating date from description
- Description follows the same lowercase-hyphens convention

**Examples:**
- `2026-01-15-quarterly-review.md`
- `2026-02-01-monthly-summary.md`
- `2025-12-31-year-end-review.md`

### Weekly Files

```
Week-MM-DD-YY-MM-DD-YY.md
```

- Starts with `Week-`
- First date: Monday of the week (MM-DD-YY)
- Second date: Sunday of the week (MM-DD-YY)
- This is the one exception to the "all lowercase" rule -- `Week` is capitalized for readability

**Examples:**
- `Week-01-06-26-01-12-26.md`
- `Week-01-13-26-01-19-26.md`
- `Week-12-29-25-01-04-26.md`

---

## Folders

### General Folders

```
lowercase-hyphens/
```

- Same rules as files: lowercase, hyphens, no spaces
- Short and categorical: `notes/`, `projects/`, `archive/`

**Examples:**
- `projects/`
- `meeting-notes/`
- `quarterly-reviews/`
- `reference-material/`

### Archive Folders

```
archive/YYYY/Q#/
```

- Year as four digits
- Quarter as `Q1`, `Q2`, `Q3`, `Q4`
- Original folder structure mirrored inside

**Example:**
```
archive/
  2025/
    Q4/
      projects/
        website-redesign/
  2026/
    Q1/
      projects/
        api-migration/
```

---

## What to Avoid

| Pattern | Problem | Correct Form |
|---------|---------|--------------|
| `My Project Plan.md` | Spaces and uppercase | `my-project-plan.md` |
| `project_plan.md` | Underscores | `project-plan.md` |
| `ProjectPlan.md` | CamelCase | `project-plan.md` |
| `plan (2).md` | Duplicate markers | Give it a unique descriptive name |
| `01-15-2026-review.md` | Wrong date format | `2026-01-15-review.md` |
| `temp.md`, `test.md` | Non-descriptive | Use a real name or delete it |

---

## Why This Matters

Consistent naming means:

1. **Predictability.** You know what a file is called before you look for it.
2. **Sorting.** Date-stamped files sort chronologically by default.
3. **Searchability.** Consistent patterns make grep/search reliable.
4. **Collaboration.** Anyone (human or AI) can navigate the system without a guide.

The 30 seconds spent naming a file correctly saves minutes (or hours) of searching later.
