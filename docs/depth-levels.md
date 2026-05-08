# Adaptive Depth

Solo Product Agent adjusts its thoroughness based on your project's risk level. Three depth levels are available.

## The Three Levels

### Lightweight
**When:** Weekend project, internal tool, personal experiment, pure tech spike

**Characteristics:**
- Gate 0: 10-minute qualitative check — is there obvious demand? Any blockers?
- Gate 1: Lean PRD (max 2 pages, core scenarios + acceptance criteria only)
- Gate 2: Self-walkthrough of core flow, no formal user testing
- Gate 3: Direct full launch, 3 key metrics to watch

**Time investment:** Hours to 1-2 days total

---

### Standard
**When:** Serious side project, small SaaS, feature module for an existing product

**Characteristics:**
- Gate 0: Full market sizing + pain point map + competitive analysis + PMF judgment (1-2 days)
- Gate 1: Complete PRD + version roadmap (V1/V2/V3)
- Gate 2: Full UX design (flows, Aha moment, UX contract) + simplified usability walkthrough
- Gate 3: Staged rollout (2-3 phases) + complete instrumentation

**Time investment:** Days to 2-3 weeks total

---

### Full
**When:** Funded venture, high-stakes product, significant resource commitment

**Characteristics:**
- Gate 0: Multi-source cross-validation at every step + user interview design + solo feasibility deep-check (3-5 days)
- Gate 1: Full PRD + roadmap + continuous scope guardianship throughout development
- Gate 2: Three user persona walkthroughs + formal user testing (5-8 people) + UX contract clause-by-clause verification
- Gate 3: Complete gradual rollout (5 stages) + data dashboard + continuous feedback loop

**Time investment:** Weeks to months total

---

## Auto-Detection Rules

The router detects depth automatically based on these signals:

| Signal | Minimum depth |
|--------|--------------|
| Real money being invested (hiring, paid ads, infrastructure) | Standard |
| External users (not just you) | Standard |
| Fundraising or investor commitments | Full |
| Compliance or regulatory requirements | Full |
| Pure internal use / personal experiment | Lightweight |

**You can always override.** Tell the router "use lightweight" or "use full" and it will apply that depth regardless of signals.

## Mixing Depths

You can use different depths for different gates. For example:
- Gate 0 at Standard (validate the market properly)
- Gate 1 at Lightweight (you already know what to build)
- Gate 2 at Standard (UX matters for this product)

Tell the router your preference at each gate if you want to mix.
