# SaaS Product Example: Freelancer Invoice Tracker

**Depth: Standard | Timeline: 2-3 weeks**

---

## The Idea

> "I want to build a SaaS that helps freelancers manage client invoices and follow up on late payments."

---

## Gate 0: Worth Building?

**Market Validator output (summary):**

- TAM: ~$2B (global freelancer invoicing software)
- SAM: ~$200M (English-speaking freelancers, <10 clients)
- SOM: ~$2M (realistic 3-year target for solo founder)
- Top pain: L4 — freelancers lose real money to late payments; current tools (Wave, FreshBooks) are overkill for small freelancers
- Competitive gap: incumbents target businesses, not individual freelancers; pricing is too high for someone with 3-5 clients
- PMF: **Go** — real pain, underserved segment, solo-deliverable MVP

**Kill Criteria:** If <5% of trial users send a second invoice within 30 days → pivot

---

## Gate 1: What to Build?

**Value proposition:** The simplest way for freelancers to send invoices and get paid — no accounting degree required.

**Business model:** Freemium — free up to 3 active clients, $9/month for unlimited. No transaction fees.

**Three-pressure test:**
- Closed-loop: free tier drives signups → paid tier drives revenue → revenue funds growth ✓
- Competition: if FreshBooks cuts price 50%, our simplicity advantage still holds ✓
- Scale: marginal cost per user is near-zero (SaaS) ✓

**Core PRD (P0):**
- Create and send invoice via email (PDF)
- Track payment status (unpaid / paid / overdue)
- Automated reminder email at 7 days overdue
- Client list (name, email, default rate)

**Not-to-do list:**
- No expense tracking
- No tax calculation
- No accounting integrations (V2)
- No mobile app (V2)

**Version roadmap:**
- V1 (Validation): above P0 features — acceptance signal: 100 users, 40% send 2+ invoices
- V2 (Polish): recurring invoices, payment portal, Stripe integration
- V3 (Expansion): accounting integrations, team accounts

---

## Gate 2: Good Enough?

**Aha moment:** User sends their first invoice in under 3 minutes and gets a "Invoice sent!" confirmation — they realize this is genuinely simpler than their current process (Word doc + email).

**Core flow (7 steps):**
1. Sign up → 2. Add first client → 3. Create invoice → 4. Preview → 5. Send → 6. See invoice in dashboard → 7. Receive payment notification

**UX contract highlights:**
- Invoice creation: max 5 fields required
- Send action: one click after preview
- Dashboard: payment status visible without scrolling

**Usability result:** 4/5 test users completed first invoice without help. No S-level issues.

---

## Gate 3: Ready to Ship?

- All P0 acceptance criteria: ✓
- Email delivery tested: ✓
- No hardcoded API keys: ✓
- Error handling on payment webhook: ✓
- Rollout plan: 10% → 50% → 100% over 3 days

**North Star Metric:** % of registered users who send at least 2 invoices within 30 days

**Launch: Go ✓**
