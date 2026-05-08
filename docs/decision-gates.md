# Decision Gates

The Decision Gate model is the core scheduling mechanism of Solo Product Agent. Instead of a linear pipeline, the system is driven by four decision points where **you** make a real call. The AI works autonomously between gates.

## The Four Gates

### Gate 0: Worth Building? (Go / Pivot / No-Go)

**Question:** Is this idea worth investing time and money in?

**Inputs required:**
- Market sizing (TAM/SAM/SOM)
- User pain point map (L1-L4 classification)
- Competitive landscape
- PMF four-factor check

**Pass condition:** You say "Go"

**Block condition:** PMF red signal → automatically blocks Gate 1

**Agent:** `solo-market-validator`

---

### Gate 1: What to Build? (Scope Lock)

**Question:** What exactly are we building, and what are we NOT building?

**Inputs required:**
- Core value proposition (one-sentence test)
- Business model (three-pressure test passed)
- Frozen PRD (P0 requirements, max 15)
- Not-to-do list confirmed

**Pass condition:** You sign off on the PRD

**Block condition:** Value proposition fails one-sentence test → return to Product Definer

**Agents:** `solo-product-definer` + `solo-scope-guardian`

---

### Gate 2: Good Enough? (Ship / Iterate)

**Question:** Is the experience good enough to put in front of real users?

**Inputs required:**
- All P0 functional acceptance criteria: pass
- S-level usability issues: zero
- A-level usability issues: zero (or explicitly accepted)
- Aha reach rate target confirmed

**Pass condition:** You say "Ship"

**Block condition:** Any S-level usability issue → blocks Gate 3, even if it appears only once

**Agents:** `solo-experience-architect` + `solo-dev-officer`

---

### Gate 3: Ready to Ship? (Ship / Hold)

**Question:** Is everything in place to launch safely?

**Inputs required:**
- Release checklist pass rate ≥ 90%
- Rollout plan ready
- Rollback scripts verified
- North Star metric defined

**Pass condition:** You say "Ship"

**Block condition:** Checklist pass rate < 90% → default hold

**Agent:** `solo-launch-ops`

---

## How Gates Interact with Depth

| Gate | Lightweight | Standard | Full |
|------|-------------|----------|------|
| Gate 0 | 10-min quick check | 1-2 day validation | 3-5 day deep validation |
| Gate 1 | Lean PRD (2 pages) | Full PRD + roadmap | Full PRD + roadmap + continuous scope guard |
| Gate 2 | Basic walkthrough | Full UX design | Full + formal user testing |
| Gate 3 | Direct launch | Staged rollout | Complete gradual rollout + data framework |

## Overriding a Gate

Gates are recommendations, not locks. You can override any gate decision — the agents will note the override and continue. Use this when:
- You have strong prior knowledge that makes a gate redundant
- Time constraints require skipping validation
- You're iterating on an existing product with known market fit

When overriding, the agent will ask you to confirm and log the override in `.ai-workflow/state.json`.
