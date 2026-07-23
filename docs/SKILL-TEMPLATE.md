# SKILL.md house style

Copy the skeleton below to `skills/<skill-name>/SKILL.md` and edit. This file
lives in `docs/` so it is **not** picked up by the installer or validator —
real skills live only under `skills/`.

## House rules (validator-enforced ⚠ and conventions)

- ⚠ `name` must be lowercase alphanumeric + hyphens, and should match the
  directory name.
- ⚠ `description` must be **under 350 characters**. Write it as a trigger:
  "Use when …, or when the user mentions …". The agent matches tasks against
  it — front-load the words a user would actually say.
- ⚠ No `curl … | bash` / `wget … | sh` in shell blocks (validator bans piping
  remote downloads into a shell — use package managers or download-then-run).
  Also banned: `rm -rf /`-style destructive commands, 777 chmods, touching
  `/etc/passwd`-class paths.
- One skill = one task. Under ~200 lines; hard warning at 500.
- Structure: short intro (what + why) → numbered steps with concrete,
  copy-paste commands → a **Verify** section with the expected output → a
  **Troubleshooting** section of real failure → fix pairs.
- Name the pack's setup skill as a prerequisite where relevant ("do
  `<vendor>-project-setup` first") instead of repeating auth steps.
- Prefer commands whose output the agent can check over prose instructions.

## Skeleton

```markdown
---
name: <vendor>-<task>
description: Use when <doing the task>, or when the user mentions "<trigger>", "<trigger>", or wants <outcome>. Covers <scope summary>.
---

# <Imperative Title>

One or two sentences: what this accomplishes and when it is the right choice.

Requires <prerequisite> — do `<vendor>-project-setup` first.

## 1. <First step>

    ```sh
    <command>
    ```

Why/what to expect, briefly.

## 2. <Next step>

…

## Verify

    ```sh
    <verification command>
    ```

Expected: <what success looks like, concretely>.

## Troubleshooting

- **<Symptom>** — <cause and fix>.
- **<Symptom>** — <cause and fix>.
```
