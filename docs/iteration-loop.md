# Iteration Loop

After launch, new features and improvements use a compact 4-step cycle — not the full 7-stage pipeline.

## The Loop

```
Signal detected
      │
      ▼
Quick validation (5 min)
      │
      ▼
Define scope
      │
      ▼
Build + verify
      │
      ▼
Ship + observe
      │
      ▼
(back to Signal detected)
```

## When to Use the Loop vs. Full Pipeline

**Use the loop when:**
- Improving an existing feature
- Fixing a usability issue
- Adding a small capability to an existing module
- Responding to user feedback
- Shipping a planned V2 item from the roadmap

**Return to the full pipeline (Gate 0) when:**
- Targeting a new user segment
- Changing the business model
- Building a new product line
- Making an architectural change that affects core flows

**Rule of thumb:** If the change involves new users or new money, go back to Gate 0.

## Step-by-Step

### Step 1: Quick Validation (5 minutes)
Answer four questions:
- How many users does this affect?
- What pain level is this? (L1-L4)
- What happens if we don't do it?
- What hypothesis does this validate?

**Output:** Do it / Defer / Skip

### Step 2: Define Scope
- One user story + acceptance criteria (Given-When-Then)
- Explicit not-to-do for this iteration
- Does this touch any existing features? If yes, what's the risk?

### Step 3: Build + Verify
- Dev self-check against acceptance criteria
- Walk the core path yourself once
- Any S-level issues? → Fix before shipping

### Step 4: Ship + Observe
- Simplified release check (5 items, not 7)
- Observe for 1-3 days
- Metrics normal → close the loop
- Metrics anomalous → rollback or open a new loop

## Triggering the Loop

The loop starts automatically when `solo-launch-ops` detects:
- Same issue mentioned by 3+ users
- Core metric declining for 3+ consecutive days
- Competitor shipped a directly threatening feature
- Users doing something unexpected with the product
- A V2/V3 roadmap item reaches its planned window

You can also trigger it manually by describing what you want to improve.
