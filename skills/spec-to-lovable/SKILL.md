---
name: spec-to-lovable
description: >
  Converts a design spec markdown file into ready-to-paste Lovable implementation prompts
  and appends them to docs/superpowers/lovable-prompts.md. Use this skill whenever the user
  wants to take a spec or design doc and turn it into Lovable prompts, says something like
  "format for Lovable", "make this Lovable-ready", "convert the spec", "add to Lovable prompts",
  or asks how to implement a spec in Lovable. Also trigger when the user finishes a brainstorming
  session and asks what to do next with the spec — this skill is the natural handoff.
---

# Spec to Lovable Prompts

Convert a design spec markdown file into a set of focused, sequential prompts that can be
pasted one at a time into Lovable to implement the feature.

## What you're producing

Lovable works best with focused, scoped prompts — one logical concern per paste. Your job is
to read a spec and break it into the smallest set of steps that each stand alone. Each step
should be something Lovable can act on in a single pass without needing context from the others.

The output goes into `docs/superpowers/lovable-prompts.md` as a new section. If the file
doesn't exist, create it with a header.

## How to break a spec into steps

Read the spec end-to-end first, then group the work into logical layers:

1. **Data / schema changes first** — new tables, columns, DB functions. Lovable needs the
   data layer before it can wire up UI.
2. **Backend logic second** — edge functions, hooks, server logic that depends on the schema.
3. **UI components third** — new components or updates to existing ones.
4. **Admin / management surfaces last** — admin panel additions, settings screens.

Not every spec needs all four layers — use your judgment. A purely visual change might be
one step. A full feature might be four or five.

Each step prompt should:
- Open with a clear imperative ("Add...", "Update...", "Create...")
- Name specific files, components, tables, and hooks from the existing codebase (don't invent names)
- Include just enough detail to act on — not the whole spec
- Reference existing patterns where relevant ("using the existing `useAppVisuals` hook")
- Stay under ~150 words — if it's longer, split it

## Output format

Append to `docs/superpowers/lovable-prompts.md` using this structure:

```markdown
---

## 🏷️ [Feature Name from spec]

### Step 1 — [Short label for what this step does]

```
[The prompt text — imperative, concrete, codebase-aware]
```

### Step 2 — [Short label]

```
[The prompt text]
```
```

Use a relevant emoji for the section header (🔥 for streaks, 🔐 for auth, 💳 for billing, etc.).
Keep step labels short: "Data model", "UI component", "Admin panel", not "Step to update the
database schema for the new feature".

At the bottom of the new section, add a one-line note:
```
*Source: `docs/superpowers/specs/<filename>`*
```

## Handling missing information

If the spec has a section that's vague or marked TBD, skip it rather than writing a vague
prompt. A vague Lovable prompt produces worse results than no prompt at all. Note the skipped
section briefly in a comment:
```markdown
<!-- Step N skipped — [section name] not yet fully specced -->
```

**Stay faithful to the spec.** Only include what is explicitly stated. Do not invent fields,
columns, flags, or behaviors that aren't in the spec — even if they seem like natural
completions. If the spec says "redirect to Home on completion", don't add an
`onboarding_completed` boolean unless the spec says to. Lovable will make its own decisions
about implementation details; your job is to faithfully translate the spec, not extend it.

## Finding the spec file

If the user doesn't specify a path, check `docs/superpowers/specs/` for the most recently
modified `.md` file and use that. Confirm with the user before converting: "I'll convert
`[filename]` — is that the right one?"

## Example

Given the streaks design spec, the output would be sections like:
- **Step 1 — Data model**: adds `best_streak`, `streak_freezes`, `milestones_earned` to `profiles`
- **Step 2 — Streak banner UI**: updates `StreakBanner` with count, milestone track, freeze counter
- **Step 3 — Milestone celebrations**: full-screen animation, badge award, Profile badges section
- **Step 4 — Freeze mechanic**: missed-day detection, auto-consume logic, banner notice

Each is concrete enough for Lovable to act on independently. None requires reading the others first.
