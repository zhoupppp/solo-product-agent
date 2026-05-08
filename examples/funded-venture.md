# Funded Venture Example: B2B Expense Management

**Depth: Full | Timeline: 4-6 weeks**

---

## The Idea

> "We raised pre-seed. We think there's an opportunity in B2B expense management for SMBs (10-50 employees)."

---

## Gate 0: Worth Building? (3-5 days deep validation)

**Market Validator output (summary):**

- TAM: ~$8B (global SMB expense management)
- SAM: ~$800M (US SMBs, 10-50 employees, not yet using dedicated software)
- SOM: ~$8M (3-year realistic target)
- Pain level: L4 — finance managers spend 8-12 hours/month on manual reconciliation; existing tools (Expensify, Concur) are priced for enterprises
- Competitive gap: Expensify targets 50+ employees; nothing purpose-built for 10-50 range with simple approval workflows
- PMF four-factor check:
  - Real segment: ✓ (10-50 employee SMBs with a finance manager)
  - Real pain: ✓ (L4, quantifiable time loss)
  - Deliverable solution: ✓ (receipt capture + approval workflow + export to QuickBooks)
  - Scalable channel: ✓ (LinkedIn outreach to finance managers, accounting firm partnerships)
- Solo feasibility: ✓ with AI assistance; first 50 customers can be managed manually
- **PMF: Go ✓**

**Kill Criteria:**
- If <30% of trial companies complete their first expense report → pivot UX
- If CAC > $500 after 20 customers → pivot channel
- If average contract value < $50/month → pivot pricing

---

## Gate 1: What to Build?

**Value proposition:** The expense management tool built for 10-50 person companies — simple enough that employees actually use it, powerful enough that finance managers trust it.

**Business model:** $49/month flat for up to 20 employees, $2/employee/month above that. Annual discount 20%.

**Three-pressure test + solo tests:** All pass.

**Core PRD (P0, 12 requirements):**
- Employee submits expense with receipt photo + category + amount
- Manager approves/rejects with one tap
- Finance manager sees monthly summary by category
- Export to CSV (QuickBooks-compatible)
- Email notifications for pending approvals

**Not-to-do list:**
- No corporate card integration (V2)
- No multi-currency (V2)
- No mobile app (V2 — web-responsive only for V1)
- No SSO/SAML (V3)

**Version roadmap:**
- V1 (Validation): above P0 — acceptance signal: 10 paying companies, NPS > 40
- V2 (Polish): corporate card sync, mobile app, recurring expenses
- V3 (Expansion): SSO, accounting integrations, multi-entity

---

## Gate 2: Good Enough?

**Aha moment (employee):** Submit a receipt in 45 seconds from phone camera — they realize they'll never lose a receipt again.

**Aha moment (finance manager):** See all pending approvals in one dashboard — they realize month-end reconciliation just got cut from 8 hours to 1 hour.

**Three user persona walkthroughs:**
- Impatient employee: submits receipt in 3 taps ✓
- Cautious finance manager: finds audit trail for any expense ✓
- Distracted manager: approval reminder email brings them back ✓

**Formal usability test (6 participants):**
- Task completion rate: 5/6 employees submitted expense without help
- Finance manager dashboard: all 3 testers found monthly summary in <30 seconds
- S-level issues: 0
- A-level issues: 1 (approval email link didn't work on mobile — fixed before launch)

---

## Gate 3: Ready to Ship?

All 7 checklist categories: ✓

**Gradual rollout:**
- Week 1: 3 beta companies (known contacts)
- Week 2: 10% of waitlist
- Week 3: 50% of waitlist
- Week 4: full launch

**North Star Metric:** % of companies that submit at least 10 expenses in their first month

**Rollback trigger:** Error rate > 2% on receipt upload → auto-rollback

**Launch: Go ✓**
