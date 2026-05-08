# Mid-Entry Protocol

Solo Product Agent doesn't require starting from scratch. If your project already exists at any stage, use the mid-entry protocol to join at the right point.

## The Template

```
[MID-ENTRY]
Project: [name]
Current state: [one paragraph describing where things stand]
Existing assets: [list docs, code, data you already have]
Goal: [what you want to accomplish]
Time constraint: [any deadline, or "none"]
```

Paste this to the router and it handles the rest.

## What the Router Does

**Step 1 — Asset inventory**
Scans what you provided and classifies each item:
- Ready to use (complete, standard format)
- Needs translation (has content, non-standard format)
- Needs confirmation (exists in your head, not documented)
- Missing (needs to be created)

**Step 2 — Gate location**
Determines which gate your project is currently at.

**Step 3 — Gap analysis**
Identifies what the current gate needs that's missing.

**Step 4 — Fill mode selection**
For each gap, picks the fastest fill approach:
- **Mode A** — translate existing assets into standard format
- **Mode B** — extract via 5-10 quick questions
- **Mode C** — lightweight redo, output tagged `[LEAN VERSION]`

**Step 5 — Confirm with you**
Shows: detected stage + gap list + fill plan + estimated time. You confirm before anything starts.

**Step 6 — Enter target stage**
Gaps filled → correct agent dispatched.

## Common Scenarios

| Your situation | Detected gate | What gets filled |
|----------------|---------------|-----------------|
| Just an idea | Before Gate 0 | Nothing — straight to Market Validator |
| Have market research, no PMF decision | At Gate 0 | Translate research → PMF judgment |
| Have a PRD, ready to build | After Gate 1 | Confirm UX requirements (Mode B) |
| Dev complete, preparing launch | After Gate 2 | Confirm test status (Mode B) |
| Live product, adding a feature | After Gate 3 | Nothing — enter iteration loop |
| Tech stack decided, requirements clear | After Gate 1 | Confirm value prop + scope (Mode B) |

## What Mid-Entry Does NOT Do

- Does not redo work you've already completed
- Does not require your existing docs to be in any particular format
- Does not force you to answer questions about things you've already decided

The goal is to get you to the right agent as fast as possible, with just enough context for it to be useful.
