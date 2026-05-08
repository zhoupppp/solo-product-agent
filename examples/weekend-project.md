# Weekend Project Example: Chrome Extension

**Depth: Lightweight | Timeline: 2-3 days**

---

## The Idea

> "I want to build a Chrome extension that blocks distracting websites during work hours."

---

## Gate 0: Worth Building? (10 minutes)

**Quick check:**
- Market: Millions of remote workers struggle with focus. Existing tools (Cold Turkey, Freedom) exist but are paid/desktop-only.
- Pain level: L3 — users actively search for solutions, install/uninstall multiple tools
- Solo feasibility: Chrome extension = one person can build and ship in a weekend
- **Verdict: Go ✓**

---

## Gate 1: What to Build?

**Value proposition:** Help remote workers stay focused by blocking distracting sites during self-defined work sessions — free, lightweight, no account required.

**Lean PRD (P0 only):**
- User can add/remove sites to block list
- User can start/stop a work session
- Blocked sites show a simple "you're working" page during active session
- Session persists across browser restarts

**Not-to-do list:**
- No accounts, no sync, no cloud
- No scheduling (V2)
- No analytics/tracking
- No mobile

---

## Gate 2: Good Enough?

**Basic flow walkthrough:**
1. Install extension → icon appears in toolbar ✓
2. Click icon → popup shows block list + start button ✓
3. Start session → visit blocked site → redirect page appears ✓
4. Stop session → sites accessible again ✓

No S-level issues found.

---

## Gate 3: Ready to Ship?

- Functional: all P0 criteria pass ✓
- No hardcoded secrets ✓
- Error handling: graceful fallback if storage fails ✓
- **Verdict: Ship ✓**

**3 metrics to watch:**
1. Weekly active users
2. Average session length
3. 7-day retention rate
