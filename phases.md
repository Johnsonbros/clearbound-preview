# ClearBound — 3-Phase Development Plan

## PHASE 1: Prove It (Weeks 1-3) — MVP Launch
**Goal:** Working subscription product, 5-10 beta users, validate the concept

### Business Setup
- [ ] Form LLC (Massachusetts)
- [ ] Register domain (clearbound.ai / getclearbound.com)
- [ ] Set up business email (keith@clearbound.__)
- [ ] Create Stripe account + subscription product ($99/mo, 7-day trial)
- [ ] Terms of Service draft (educational-only positioning)
- [ ] Privacy Policy draft (no stored parenting data)
- [ ] Educational Disclaimer (user agreement before access)

### Tech Stack
- [ ] Choose platform: Bubble.io (recommended for non-coder, visual builder)
  - OR: Lovable / Cursor + Next.js (faster but needs more technical comfort)
- [ ] OpenAI API account + billing
- [ ] GPT-4o API integration via platform

### Core Build
- [ ] User auth (email + password login)
- [ ] Stripe subscription integration (7-day trial → $99/mo auto-convert)
- [ ] User agreement / disclaimer acceptance gate
- [ ] Main analysis interface:
  - Text input area (paste co-parent message / scenario)
  - Optional agreement excerpt input
  - "Analyze" button
- [ ] GPT system prompt (convert Containers 4, 16, 17 into production prompt)
  - Tone control enforcement
  - Fixed output structure (8 mandatory sections)
  - Citation anchoring to Container 17 frameworks
  - Drift prevention rules
  - Conditional language enforcement
  - Risk level classification (Low/Moderate/High)
  - BIFF alignment check
  - Conflict category classification
  - Evidentiary discipline rules
- [ ] Fixed output display:
  1. Educational Framing
  2. Agreement Anchor (if provided)
  3. Neutral Factual Observation
  4. Conflict Category
  5. Escalation Risk Level
  6. Respond or Not Guidance
  7. BIFF Script (if applicable)
  8. Documentation Entry (date-ready log format)
  9. Escalation Education
  10. Child Communication Guidance
  11. Pause/Reset Suggestion
  12. Scope Reminder footer
- [ ] Copy-to-clipboard export for each output section
- [ ] Session-based only (no persistent storage of user parenting data)
- [ ] Static footer on all outputs: "Structured using principles consistent with nationally recognized parenting coordination and structured communication standards."

### Landing Page
- [ ] Deploy public landing page (already built — needs hosting)
- [ ] Connect domain
- [ ] CTA → Stripe checkout / signup flow
- [ ] Mobile responsive (already done)

### KPI Collection
- [ ] Weekly survey (Yes/No format, 6 questions)
- [ ] Monthly survey (scaled + open text)
- [ ] Churn survey on cancellation (3 questions)
- [ ] Anonymous logging of survey responses

### Launch
- [ ] Beta invite list (target: 20 founding members)
- [ ] Outreach to Keith's professional network (attorneys, PCs, therapists)
- [ ] Psychology Today profile update mentioning ClearBound
- [ ] Personal email to 10-20 trusted professionals for referrals

---

## PHASE 2: Scale It (Months 2-4) — Growth + Professional Channel
**Goal:** 50-100 users, professional referral channel, price increase to $149

### Features
- [ ] Persistent session history (opt-in, encrypted)
- [ ] Agreement storage (user uploads once, referenced across sessions)
- [ ] Cross-session pattern tracking
- [ ] Longitudinal reports (30/60/90 day summaries)
- [ ] PDF export
- [ ] Professional referral portal (attorneys/PCs get branded referral link)
- [ ] Affiliate tracking + commission system (15-20% recurring)
- [ ] Tiered pricing:
  - Individual: $149/mo
  - Professional Referral: $129/mo (volume discount via affiliate)
  - Founding Members: locked at $99/mo for 6 months

### Growth
- [ ] Attorney/PC outreach campaign
- [ ] Case study from beta data (anonymized KPI results)
- [ ] Professional endorsement collection
- [ ] SEO content strategy (blog posts on co-parenting communication)
- [ ] Price increase to $149 (triggered by 20 active + 60% 90-day retention)

---

## PHASE 3: Dominate It (Months 5-12) — Platform + White Label
**Goal:** 250-500+ users, white-label for professionals, jurisdiction features

### Features
- [ ] White-label branded accounts for attorneys/PCs
- [ ] Professional dashboard (see client usage metrics, anonymized)
- [ ] Jurisdiction-specific content modules (state-by-state)
- [ ] Multi-language support (Canadian French, Spanish)
- [ ] Advanced pattern analytics + visual reports
- [ ] API for integration with practice management software
- [ ] Mobile app (iOS/Android)

### Revenue
- [ ] Enterprise tier: $299-$499/mo (white-label, unlimited client referrals)
- [ ] Professional tier: $199/mo (branded portal, 10 client slots)
- [ ] Individual tier: $149/mo
- [ ] Potential licensing to court systems / mediation centers

### Positioning
- [ ] Conference speaking (AFCC, state bar associations)
- [ ] Professional publication submissions
- [ ] Keith's book launch tie-in ("Navigating Healthy Co-Parenting")
- [ ] Strategic partnerships with OurFamilyWizard / TalkingParents (complementary, not competitive)
