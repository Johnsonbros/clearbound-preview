# ClearBound — Complete Business Analysis

**Prepared by ZEKE for Nate Johnson & Keith Kosierowski**
**Date: March 3, 2026**

---

## 1. EXECUTIVE SUMMARY

ClearBound is a subscription-based, AI-powered decision-support system for parents in high-conflict co-parenting situations. Unlike existing co-parenting apps (OurFamilyWizard, TalkingParents, AppClose) which are **communication platforms** that record messages after they're sent, ClearBound is an **intelligence layer** that intervenes before communication happens — analyzing, containing, restructuring, and documenting.

**Core insight:** The existing market is worth billions, the incumbents are universally hated (1.3 stars average), and none of them solve the actual problem: helping parents communicate BETTER, not just documenting how badly they communicate.

---

## 2. THE PROBLEM

### Market Size
- ~6 million high-conflict custody cases active in the US at any given time
- ~1.5 million new divorces per year, ~40% involving children
- ~25-30% of custody cases are classified as "high-conflict"
- Growing market: divorce rates stable but conflict intensity increasing (social media, documentation culture)

### The Pain
High-conflict co-parenting generates:
- **Reactive messaging** that gets screenshotted and weaponized
- **Unnecessary attorney involvement** ($250-$350/hr average family law rate)
- **Escalation spirals** that damage custody outcomes
- **Children caught in the middle** of adult communication failures
- **Pattern blindness** — parents can't see their own escalation cycles
- **Agreement ignorance** — parents argue about things the agreement doesn't even address

### What Exists Today (and Why It Fails)

| Platform | What It Does | Pricing | Rating | Fatal Flaw |
|----------|-------------|---------|--------|------------|
| OurFamilyWizard | Communication platform + calendar + expenses | $12.50-$25/mo | 1.3★ (SiteJabber) | Records bad messages AFTER they're sent; ToneMeter "laughably inaccurate" |
| TalkingParents | Documented messaging + calls + journal | Free-$25/mo | 1.3★ (PissedConsumer) | Just a pipe — doesn't help with WHAT to say |
| AppClose | Messaging + calendar + payments + calls | Recently went paid | Mixed | Requires both parents; going paid caused exodus |

**Key competitor pain points from user reviews:**
1. Apps make high-conflict WORSE by enabling more communication, not better communication
2. Tone Meter is inaccurate and gives false sense of security
3. Require both parents to use — one parent always refuses
4. Terrible customer service, billing issues, auto-renewal complaints
5. Buggy, crashes at critical moments, missed notifications
6. No guidance on WHAT to say, only WHERE to say it
7. Perceived as expensive for "just a texting app"
8. Data storage caps and expensive export fees

---

## 3. THE SOLUTION

### ClearBound's Positioning
**Not a communication platform. A decision-support and containment system.**

ClearBound sits UPSTREAM of every co-parenting app. Parent receives a message on OFW/text/email → pastes into ClearBound → gets structured analysis → sends contained response through whatever channel they use.

### Core Capabilities (V1)
1. **Communication Containment** — Evaluate whether to respond. Structure neutral, BIFF-aligned revisions.
2. **Agreement Alignment Assessment** — Compare communication against user-pasted agreement excerpts. Identify when the agreement is silent vs specific.
3. **Escalation Risk Classification** — Low / Moderate / High educational risk labeling with proportionate response guidance.
4. **Documentation Generation** — Clean, neutral, date-ready log entries that separate observation from interpretation.
5. **Pattern Recognition** — Session-based identification of recurring themes, escalation cycles, and behavioral patterns.
6. **Conflict Category Classification** — Schedule Not Followed, Unilateral Decision, Escalating Tone, etc.

### Key Differentiators
| Feature | Competitors | ClearBound |
|---------|-----------|------------|
| When it helps | After message sent | Before message sent |
| Users required | Both parents | One parent only |
| Intelligence | Basic tone check | Full BIFF + agreement alignment + risk + documentation |
| Data storage | Permanent (liability) | Session-only V1 (zero liability) |
| Framework anchoring | None | AFCC, APA, SAMHSA, CDC, FRE |
| Court awareness | Records messages | Generates court-ready documentation |
| Built by | Tech companies | Licensed counselor, mediator, PC with 25+ years experience |

### What ClearBound Is NOT
- Not legal advice
- Not therapy
- Not a communication platform
- Not a replacement for attorneys, therapists, or court authority
- Not a diagnostic tool
- Not a two-party system

---

## 4. FOUNDER ADVANTAGE

Keith Kosierowski brings something no tech competitor can replicate:

- **M.Ed** — Master's in Counseling
- **25+ years** in family systems (since 1997)
- **Licensed School Counselor (LSC)**
- **DARTT Certified Trauma Therapist**
- **Trained Divorce and Family Mediator**
- **Certified MA Collaborative Law Divorce Coach**
- **In process: Certified MA Parent Coordinator**
- **AFCC member** — the organization whose guidelines anchor ClearBound
- **Private practice since 2008** — 17+ years directly serving high-conflict families
- **Speaker at national conferences**
- **Upcoming book** on co-parenting in high-conflict families

**Why this matters:** Attorneys and PCs will never recommend an AI tool built by a tech startup with no clinical background. They WILL recommend one built by a colleague they respect who shares their professional standards. Keith IS the credibility moat.

---

## 5. BUSINESS MODEL

### Revenue Streams

**Stream 1: Direct Consumer Subscriptions (V1)**
- $99/mo founding member (first 20 users, locked 6 months)
- $149/mo standard (after 20 users + 60% retention gate)
- 7-day free trial, credit card required, auto-convert

**Stream 2: Professional Referral/Affiliate (V2)**
- Attorneys and PCs get branded referral links
- 15-20% recurring commission per referred subscriber
- Professional earns $15-$20/mo passive per client they refer
- 10 referrals = $150-$200/mo passive income for the professional

**Stream 3: White-Label Professional Accounts (V3)**
- Attorney/PC brands ClearBound as their own tool
- $299-$499/mo per professional seat
- Unlimited client referrals under their brand
- Professional dashboard (anonymized usage metrics)

**Stream 4: Enterprise/Institutional (V3+)**
- Court systems, mediation centers, family law firms
- Volume licensing
- Custom deployment
- Annual contracts

### Unit Economics (V1)

| Metric | Value |
|--------|-------|
| Subscription price | $99/mo |
| OpenAI API cost per user | ~$1-3/mo (GPT-4o, ~2-3 sessions/day) |
| Stripe fees (2.9% + $0.30) | ~$3.17/mo |
| Hosting | ~$0.50/mo per user (Vercel/Railway) |
| **Gross margin per user** | **~$92-95/mo (93-96%)** |
| Break-even | 1 paying user covers infrastructure |
| 20 users (founding) | ~$1,840-1,900/mo gross |
| 100 users | ~$9,200-9,500/mo gross |
| 500 users | ~$46,000-47,500/mo gross |

### Revenue Projections

| Milestone | Users | Monthly Revenue | Annual Revenue | Timeline |
|-----------|-------|----------------|----------------|----------|
| Beta launch | 5-10 | $495-$990 | $5,940-$11,880 | Month 1-2 |
| Founding full | 20 | $1,980 | $23,760 | Month 2-3 |
| Price increase | 50 | $6,470* | $77,640 | Month 4-6 |
| Professional channel | 100 | $13,790* | $165,480 | Month 6-9 |
| White-label launch | 250 | $38,250* | $459,000 | Month 9-12 |
| Scale | 500 | $79,250* | $951,000 | Year 2 |

*Blended rate accounting for founding members at $99, standard at $149, professional seats at $299+

---

## 6. TECHNICAL ARCHITECTURE

### V1 Stack Decision: Build Path Options

#### Option A: Lovable (AI App Builder) — RECOMMENDED FOR KEITH
- **What it is:** AI-powered app builder that generates React + Supabase code from natural language
- **Why:** Keith describes what he wants, Lovable builds it. He owns the code. No vendor lock-in.
- **Cost:** Free tier available, $20/mo for Pro
- **Pros:** Fastest path to MVP, generates real code (not proprietary), Supabase handles auth + database, can export and self-host later
- **Cons:** May need ZEKE/developer for complex GPT integration, AI-generated code needs review
- **Time to MVP:** 1-2 weeks
- **Tech debt:** Low-medium. Real code, but AI-generated quality varies

#### Option B: Bubble.io (No-Code Platform)
- **What it is:** Visual drag-and-drop app builder
- **Why considered:** Most beginner-friendly, huge plugin ecosystem
- **Cost:** $32/mo (Starter), $89/mo (Growth)
- **Pros:** Easiest for non-technical founder, Stripe plugin, API connector for OpenAI
- **Cons:** VENDOR LOCK-IN — you don't own the code, can't export, can't self-host. If Bubble raises prices or shuts down, your app dies. Performance can be slow.
- **Time to MVP:** 1-2 weeks
- **Tech debt:** HIGH. Proprietary platform dependency

#### Option C: Next.js SaaS Boilerplate + Custom (Developer Required)
- **What it is:** Open-source starter kit with auth, Stripe, database pre-built
- **Best candidates:**
  - `nextjs/saas-starter` (official Next.js team) — Next.js + Postgres + Stripe + shadcn/ui
  - `mickasmt/next-saas-stripe-starter` — Next.js 14 + Prisma + Auth.js + Stripe + admin panel
  - `ixartz/SaaS-Boilerplate` — Next.js 16 + multi-tenancy + roles + Stripe
- **Cost:** Free (open source) + hosting ($5-20/mo on Vercel/Railway)
- **Pros:** Full code ownership, best performance, most flexible, professional-grade, no vendor lock-in
- **Cons:** Requires developer (ZEKE can build, or hire). Keith can't maintain alone without learning.
- **Time to MVP:** 2-3 weeks with developer
- **Tech debt:** LOWEST. Industry-standard stack

#### Option D: Hybrid — Lovable for UI + ZEKE for GPT Engine
- **What it is:** Keith builds the portal in Lovable (visual), ZEKE writes the GPT system prompt and API integration
- **Why this might be ideal:** Keith stays involved and learns, but the critical AI logic is professionally built
- **Time to MVP:** 1-2 weeks
- **Tech debt:** Low-medium

### RECOMMENDED PATH: Option D (Hybrid) for V1, migrate to Option C for V2

**Rationale:**
1. Keith needs to see progress fast or he'll lose interest (his words)
2. Lovable generates real React + Supabase code — no lock-in
3. The GPT system prompt and guardrails are the core IP — ZEKE handles that
4. When V2 needs persistent storage, professional portals, and white-label — migrate to proper Next.js stack
5. The migration is possible because Lovable generates standard code

### Core Technical Components

```
┌─────────────────────────────────────────────┐
│                 CLEARBOUND V1               │
├─────────────────────────────────────────────┤
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  Auth     │  │  Stripe  │  │  OpenAI  │  │
│  │  (Supabase│  │  Billing │  │  GPT-4o  │  │
│  │  Auth)    │  │          │  │  API     │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  │
│       │              │              │        │
│  ┌────┴──────────────┴──────────────┴────┐  │
│  │         Application Layer             │  │
│  │  • Login / Signup                     │  │
│  │  • Disclaimer acceptance gate         │  │
│  │  • Text input interface               │  │
│  │  • Agreement excerpt input            │  │
│  │  • Analysis trigger                   │  │
│  │  • Fixed-format output display        │  │
│  │  • Copy/export per section            │  │
│  │  • Weekly/monthly KPI surveys         │  │
│  │  • Feedback submission                │  │
│  └────┬──────────────────────────────────┘  │
│       │                                      │
│  ┌────┴──────────────────────────────────┐  │
│  │         GPT System Prompt             │  │
│  │  (THE CORE IP)                        │  │
│  │  • Container 4: Output structure      │  │
│  │  • Container 16: AI protocol          │  │
│  │  • Container 17: Framework registry   │  │
│  │  • Drift prevention                   │  │
│  │  • Tone control                       │  │
│  │  • Evidentiary discipline             │  │
│  │  • Risk classification                │  │
│  │  • BIFF enforcement                   │  │
│  │  • Conditional language rules         │  │
│  └───────────────────────────────────────┘  │
│                                             │
│  DATA: Session-only. No persistent          │
│  parenting data. Only subscription/billing  │
│  data in Supabase.                          │
└─────────────────────────────────────────────┘
```

### Technical Debt Assessment

| Area | V1 Debt | V2 Fix | Risk |
|------|---------|--------|------|
| No persistent user data | Users re-paste every session (friction) | Encrypted agreement storage, session history | HIGH — #1 churn risk |
| No PDF export | Copy-only | PDF generation library (jsPDF or server-side) | LOW |
| Session-based pattern analysis only | Can't track patterns over time | Cross-session pattern engine with opt-in storage | MEDIUM |
| No professional portal | Attorneys can't monitor clients | Role-based access, professional dashboard | MEDIUM |
| No white-label | One brand only | Multi-tenant architecture | LOW (V3) |
| No mobile app | Web-only | React Native or PWA | LOW (web works fine on mobile) |
| GPT model dependency | Tied to OpenAI | Abstract LLM layer, support Anthropic/Gemini | LOW |
| No rate limiting | User could hammer API | Token bucket + usage tracking | MEDIUM |
| No abuse detection | Users could submit harmful content | Input validation + content moderation | MEDIUM |

### Security Requirements (V1)
- HTTPS everywhere (Vercel/Supabase handle this)
- Supabase RLS (Row-Level Security) on all tables
- No parenting data stored in database — only in-memory during session
- Stripe handles all payment data (PCI compliant)
- User passwords hashed via Supabase Auth (bcrypt)
- Rate limiting on API calls (prevent abuse)
- Input sanitization (prevent prompt injection)
- Educational disclaimer acceptance required before access
- No PII beyond email + billing info

### Hosting Costs (V1)

| Service | Cost | Notes |
|---------|------|-------|
| Supabase (free tier) | $0 | Up to 50K MAU, 500MB storage |
| Vercel (free tier) | $0 | Up to 100GB bandwidth |
| OpenAI API | ~$1-3/user/mo | GPT-4o, pay-as-you-go |
| Stripe | 2.9% + $0.30/txn | ~$3.17/mo per $99 charge |
| Domain | ~$12/year | .com or .ai |
| **Total fixed costs** | **~$1/mo** | Until scale requires paid tiers |
| **Total per-user variable** | **~$4-6/mo** | API + Stripe |

---

## 7. GO-TO-MARKET STRATEGY

### Phase 1: Validate (Weeks 1-3)
1. **Keith's professional network** — direct outreach to 10-20 attorneys, PCs, therapists he already knows
2. **Psychology Today profile update** — mention ClearBound
3. **VESTA network** — Keith is already listed, update profile
4. **MediatorSelect profile** — update with ClearBound reference
5. **Personal referral** — Keith recommends to his own clients
6. **Target: 5-10 founding members in 2 weeks**

### Phase 2: Grow (Months 2-4)
1. **Professional referral program** — attorneys/PCs earn recurring commission
2. **Content marketing** — blog posts on co-parenting communication (SEO)
3. **Case studies** — anonymized KPI results from beta users
4. **Conference circuit** — Keith speaks at AFCC, state bar events
5. **Reddit/Facebook groups** — r/Custody, r/FamilyLaw, co-parenting Facebook groups (organic, not spammy)
6. **Target: 50-100 users**

### Phase 3: Scale (Months 5-12)
1. **White-label launch** — professionals brand ClearBound as their own
2. **SEO domination** — "co-parenting communication tool," "high-conflict co-parenting help"
3. **Keith's book launch** — ClearBound as companion tool
4. **Strategic partnerships** — complementary to OFW/TalkingParents (not competitive)
5. **Paid advertising** — Google Ads on family law keywords
6. **Target: 250-500 users**

### Customer Acquisition Cost (CAC) Estimate
- Phase 1: $0 (personal network)
- Phase 2: $50-100/customer (content + referral commissions)
- Phase 3: $100-200/customer (paid ads + conference costs)
- **LTV:CAC ratio target: 10:1+** ($99/mo × 8-month average retention = $792 LTV)

---

## 8. LEGAL CONSIDERATIONS

### Entity Formation
- **Recommended:** Massachusetts LLC
- **Cost:** ~$500 filing fee + ~$150/year annual report
- **Why LLC:** Liability protection critical in this space (custody, court, high-conflict)
- **Do BEFORE first dollar**

### Terms of Service Must Include
- Educational-only positioning (not legal advice, not therapy)
- No guarantee of outcomes
- User responsible for verifying agreement language and applicable law
- No professional relationship created
- Limitation of liability
- Arbitration clause
- Data handling disclosure (session-only, no persistent parenting data)

### Privacy Policy Must Include
- What data IS collected (email, billing info, usage analytics)
- What data IS NOT collected (parenting agreements, court orders, co-parent messages — processed in-session only, not stored)
- Stripe handles payment data
- GDPR considerations if expanding internationally
- COPPA — ClearBound is for adults only

### Insurance
- **Professional liability / E&O insurance** — recommended ($500-1,500/year)
- Keith's existing malpractice insurance may cover, needs to verify with carrier
- ClearBound's educational positioning reduces but doesn't eliminate exposure

---

## 9. COMPETITIVE MOAT (Long-Term)

### What's Hard to Copy
1. **Keith's clinical credibility** — 25 years, AFCC member, licensed, published. Tech companies can't fake this.
2. **The system prompt / guardrails** — Containers 4, 16, 17 represent months of domain expertise codified. A competitor would need equivalent clinical knowledge to build comparable guardrails.
3. **Professional referral network** — once attorneys and PCs refer clients (and earn commission), switching costs are high
4. **KPI data** — after 6 months of beta, Keith will have behavioral validation data no competitor has. "X% of users reduced escalation" is a defensible claim.
5. **Book + speaking + thought leadership** — Keith becomes synonymous with AI-assisted co-parenting containment

### What's Easy to Copy
1. The tech itself — GPT + subscription is commodity
2. The concept — "AI for co-parenting communication" will attract imitators
3. The pricing model — standard SaaS

### Defense Strategy
- **Speed to market** — be first with clinical credibility behind it
- **Data moat** — accumulate KPI data that proves effectiveness
- **Network effects** — professional referral network creates lock-in
- **Brand authority** — Keith's name = ClearBound = category definition
- **White-label** — once professionals brand it, they won't switch

---

## 10. RISKS AND MITIGATIONS

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| User sends harmful message based on ClearBound advice | Medium | Critical | Disclaimers, educational framing, drift prevention, liability insurance |
| OFW/TalkingParents adds similar AI features | High | Medium | They've had 20 years and haven't. Their ToneMeter is terrible. Keith's clinical depth is the moat. |
| Low initial adoption | Medium | Medium | Keith's professional network provides warm leads. Not cold-starting. |
| ChatGPT DIY threat (parents build their own) | Low | Low | Custom GPTs lack guardrails, citation discipline, and professional credibility. Courts won't trust DIY. |
| Keith loses interest / burns out | Medium | Critical | ZEKE provides ongoing technical support. Hybrid build approach keeps Keith involved but not overwhelmed. |
| Churn from session-only model | High | High | V2 persistent memory is the fix. Must ship within 90 days of launch. |
| Regulatory / legal challenge | Low | High | Educational positioning, strong disclaimers, E&O insurance, no legal advice |
| API cost spike from heavy users | Low | Low | Rate limiting, usage tracking, potential per-session caps |

---

## 11. OPEN SOURCE ASSETS TO LEVERAGE

### SaaS Foundation (pick one)
1. **`nextjs/saas-starter`** — Official Next.js SaaS starter. Auth + Stripe + Postgres + shadcn/ui. Minimal, clean, battle-tested. Best for V2 migration.
2. **`mickasmt/next-saas-stripe-starter`** — More features out of the box: admin panel, user roles, email integration. Good if Keith wants to skip Lovable and go straight to custom.

### Auth & Database
- **Supabase** (open source) — Auth, Postgres database, Row-Level Security, real-time subscriptions. Free tier generous.

### AI Integration
- **OpenAI API** (GPT-4o) — Primary. Best balance of quality and cost for structured output.
- **Anthropic Claude** (backup) — If OpenAI has outages or price increases. Claude excels at following structured instructions.
- **Vercel AI SDK** (open source) — Streaming AI responses, provider-agnostic. Makes it easy to switch between OpenAI/Anthropic.

### Payment
- **Stripe** — Industry standard. Subscription billing, trials, invoicing, affiliate tracking all built-in.

### UI
- **shadcn/ui** (open source) — Beautiful, accessible React components. Used by every SaaS starter listed above.
- **Tailwind CSS** (open source) — Utility-first CSS framework.

### Export
- **jsPDF** (open source) — Client-side PDF generation for V2 export feature.

### Analytics
- **Plausible** or **PostHog** (open source) — Privacy-friendly analytics. No cookie banners needed.

---

## 12. IMMEDIATE NEXT STEPS (When Keith Returns)

### For Keith:
1. ☐ Open script.google.com → Gmail triage setup (ZEKE walks through)
2. ☐ Choose domain name
3. ☐ File Massachusetts LLC ($500)
4. ☐ Create OpenAI API account (platform.openai.com)
5. ☐ Create Stripe account
6. ☐ Create Lovable account (lovable.dev) or approve custom build path
7. ☐ Send Containers 5, 8, 21 to ZEKE for review
8. ☐ Review market analysis and competitive breakdown
9. ☐ Review landing page and approve or request changes

### For ZEKE:
1. ☐ Convert Containers 4, 16, 17 into production GPT system prompt
2. ☐ Build Gmail triage script for Keith
3. ☐ Set up Lovable project OR Next.js boilerplate (based on Keith's choice)
4. ☐ Write Terms of Service draft
5. ☐ Write Privacy Policy draft
6. ☐ Configure Stripe product + pricing
7. ☐ Build core analysis interface
8. ☐ Test GPT output quality and guardrail compliance

---

## 13. THE BOTTOM LINE

ClearBound is a real product solving a real problem in a massive market with hated incumbents. Keith has the clinical credibility that no tech startup can replicate. The tech is commodity — GPT + subscription portal — but the domain expertise codified in the guardrails is genuine IP.

**V1 can be built in 2-3 weeks for under $100 in costs.**
**At 20 users, it generates ~$2K/month.**
**At 100 users, it generates ~$14K/month.**
**At 500 users with white-label, it approaches $1M/year.**

The path from here to revenue is short, the margins are enormous, and the moat deepens with every professional referral and every month of KPI data.

Keith doesn't need to beat OurFamilyWizard. He needs to serve the millions of parents that OurFamilyWizard is failing.

---

*This analysis is based on publicly available market data, competitor reviews, Keith's documentation (Containers 1-4, 9, 16-17), and professional background research. Revenue projections are estimates based on stated pricing and standard SaaS metrics. Actual results will vary based on execution, market conditions, and adoption rates.*
