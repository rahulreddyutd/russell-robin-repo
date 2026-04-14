# PM Portfolio — Three End-to-End Product Management Projects

**Live demo:** Open `index.html` in your browser — no build step needed.

```bash
open index.html
# or serve locally
npx serve .
```

This portfolio demonstrates the full PM lifecycle across three projects: market sizing, PRD authorship, OKR definition, user research, UX collaboration, privacy & security standards, and working prototypes. Each project targets different user types from the PM III job description — advertisers, developers, partners, customers, and operators/admins.

---

## Navigation

The top nav has four destinations — Home and one tab per project. Inside each project tab, a secondary nav switches between internal pages with no page reload.

---

---

# Project 01 — Self-Serve Ad Campaign Manager (AdLaunch)

**User types covered:** Advertiser · Performance Marketer · Operator/Admin  
**JD skills demonstrated:** Market sizing · PRD + OKRs · Competitive analysis · UX collaboration · Safety & privacy standards · Go-to-market strategy

## Prototype Pages

| Tab | What it shows |
|---|---|
| Dashboard | KPIs, campaign table with real-time pacing bars, bar charts |
| Campaigns | Full campaign list with status filters (Active / Paused / In Review) |
| Analytics | Impressions, CTR, CPM, ROAS, channel and campaign breakdowns |
| Admin Review | Flagged campaign queue with approve/reject + SLA timer |
| Audiences | Saved audience segments with size and CTR data |
| + New Campaign | 4-step wizard: basics → budget → targeting → review & launch |

## Key Product Decisions

**4-step wizard over free-form setup** — Research showed 6/8 SMB interviewees abandoned flows when shown all fields at once. Progressive disclosure (≤4 choices per step) reduces cognitive load and mirrors proven patterns from Shopify and Stripe.

**Real-time pacing bar over raw spend numbers** — Advertisers don't think in dollars-per-minute. They think "am I on track?" A color-coded pacing bar (green/yellow/red) answered this without requiring financial literacy.

**Separate Admin Review panel with SLA indicator** — Operator workflows bolted onto advertiser UIs create friction and mistakes. A dedicated admin queue with explicit 2-hour SLA timers reduces review time and policy-violation escape rate.

---

## PRD — Self-Serve Ad Campaign Manager for SMB Advertisers

**Author:** [Your Name] · **Version:** 1.0 · **Status:** Final · **Date:** April 2026

### Executive Summary

Small and medium-sized businesses (SMBs) represent 44% of US GDP yet are systematically underserved by enterprise ad platforms that require dedicated account managers, minimum spends of $10K+, and weeks of onboarding. This product closes that gap: a self-serve ad campaign manager purpose-built for SMB advertisers, enabling end-to-end campaign creation, budget pacing, audience targeting, and performance analytics with zero account manager dependency.

### Problem Statement

**User problem:** SMB advertisers face three compounding barriers on existing platforms:
1. **Complexity** — Tools like DV360 and Xandr require media-buying expertise most SMBs don't have in-house.
2. **Cost floor** — Most DSPs require $10K–$50K minimum monthly spend, pricing out 80%+ of SMBs.
3. **Opacity** — Budget pacing and performance data are buried in exports, not surfaced in real-time.

**Business problem:** The SMB digital advertising market is a $47B TAM growing at 14% CAGR. Capturing 0.5% market share at an average $3K/month spend represents $235M ARR. No dominant self-serve platform currently owns this segment end-to-end.

### Goals & Non-Goals

**Goals:**
- Enable an SMB advertiser with no media-buying experience to launch a campaign in under 15 minutes
- Surface real-time budget pacing and performance metrics without CSV exports
- Support audience targeting by geography, interest, and demographic with plain-language controls
- Provide an operator/admin panel for campaign review, approval, and fraud flagging

**Non-Goals (v1):** Programmatic RTB integration · Multi-advertiser agency accounts · Video ad formats

### Market Sizing

| Segment | Size |
|---|---|
| Total Addressable Market (SMB digital ad spend, US) | $47B |
| Serviceable Addressable Market (self-serve segment) | $18B |
| Serviceable Obtainable Market (Year 3 target, 0.5% SAM) | $90M ARR |

Key assumptions: 6.1M US SMBs spend on digital advertising · Average monthly spend per SMB: $2,900 · 8% platform take rate

### User Personas

**Persona 1 — Maya, SMB Owner (Primary)**
- Role: Owner of a 12-person e-commerce brand
- Goal: Drive online sales without hiring a marketing agency
- Pain points: Confused by CPM/CPC jargon, scared of overspending, can't tell if ads are working
- Success metric: Launches first campaign in <15 min, checks daily performance dashboard

**Persona 2 — Jordan, Performance Marketer (Secondary)**
- Role: In-house marketer at a 50-person SaaS company
- Goal: Run multiple campaigns concurrently, hit ROAS targets
- Pain points: No bulk editing, no API access, no A/B test tooling on existing platforms
- Success metric: Manages 10+ campaigns simultaneously, exports OKR-ready reports

**Persona 3 — Alex, Platform Admin (Operator)**
- Role: Trust & Safety operator at the ad platform
- Goal: Review flagged campaigns, prevent fraud, ensure brand safety compliance
- Pain points: No unified review queue, audit logs scattered across tools
- Success metric: Reviews and resolves flagged campaigns in <2 hours

### Product Requirements

**Core Features (P0)**

| Feature | User Story | Acceptance Criteria |
|---|---|---|
| Campaign creation wizard | As Maya, I can create a campaign in <15 min | ≤5 steps, plain-language copy, no jargon |
| Budget pacing | As Maya, I can see how fast my budget is spending | Real-time % spent, projected end date shown |
| Audience targeting | As Jordan, I can target by geo, interest, age | 3 targeting dimensions, plain-language labels |
| Performance dashboard | As Jordan, I can see CTR, CPM, ROAS in one view | Metrics update every 15 min, exportable |
| Admin review queue | As Alex, I can approve/reject flagged campaigns | SLA indicator, one-click approve/reject |

**Enhancement Features (P1):** A/B test variant builder · Automated budget alerts · Saved audience segments

### OKRs

**Objective 1: Make campaign creation effortless for SMB advertisers**
- KR1: 80% of new users complete campaign creation in <15 min
- KR2: Wizard step-completion rate >90%
- KR3: "How do I create a campaign" support tickets <5% of MAU

**Objective 2: Drive retention through performance transparency**
- KR1: DAU/MAU for dashboard views >40%
- KR2: 30-day campaign renewal rate >65%
- KR3: NPS from SMB advertisers >45

**Objective 3: Maintain platform safety and trust**
- KR1: Flagged campaign review SLA <2 hours for 95% of cases
- KR2: Policy-violating campaigns blocked before delivery >99.5%
- KR3: Fraud-related advertiser disputes <0.1% of total campaigns

### Technical Considerations

- **Privacy:** All targeting data handled per CCPA/GDPR. No PII stored in campaign payloads.
- **Security:** Role-based access control (advertiser vs admin). OAuth 2.0 authentication.
- **Safety:** AI-assisted creative review for prohibited content categories before campaign goes live.
- **Scalability:** Campaign data served via read-optimized cache layer; dashboard queries against pre-aggregated metrics store.

### Go-to-Market Strategy

- **Phase 1 (Months 1–2):** Closed beta with 50 SMB advertisers. Qualitative feedback interviews weekly.
- **Phase 2 (Months 3–4):** Open beta, self-serve sign-up, $500 ad credit onboarding offer.
- **Phase 3 (Months 5–6):** Paid launch, performance marketing, partner channel with SMB-focused agencies.

### Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| SMBs request account managers instead of self-serving | Medium | High | In-product onboarding, contextual tooltips |
| Ad fraud inflates performance metrics | Medium | High | IVT detection before v1 launch |
| Competitor feature parity (Meta, Google) | High | Medium | Focus on UX simplicity, not feature count |

---

## Market Sizing & Competitive Analysis

### Competitive Landscape

| Platform | Min Spend | Self-Serve | SMB Focus | Key Gap |
|---|---|---|---|---|
| Google Ads | None | Yes | Partial | Complex UI, steep learning curve |
| Meta Ads Manager | None | Yes | Yes | Limited to Meta inventory |
| DV360 | $50K/month | No | No | Enterprise only |
| Xandr | $25K/month | No | No | Agency-dependent |
| AdRoll | $500/month | Yes | Yes | Limited targeting, dated UX |
| **This Product** | **$100/month** | **Yes** | **Yes** | Simplicity + cross-channel |

### Customer Pain Points (Synthesized Research)

Based on G2 reviews, SMB advertiser forums, and 8 qualitative interview transcripts:

| Pain Point | Frequency | Severity |
|---|---|---|
| "I don't know if my budget is being spent too fast or too slow" | 7/8 interviewees | Critical |
| "The targeting options feel like they require a media buyer" | 6/8 | High |
| "I can't tell which campaigns are actually driving sales vs just clicks" | 8/8 | Critical |
| "Onboarding took 2 weeks and required a call with a sales rep" | 5/8 | High |
| "I got hit with unexpected charges because pacing wasn't explained" | 4/8 | Critical |

---

---

# Project 02 — Partner API Onboarding Portal (PartnerHub)

**User types covered:** Developer · Partner · Operator/Admin  
**JD skills demonstrated:** Product vision narrative · Formative research synthesis · 6-month roadmap · OKR definition · Security & privacy standards · Go-to-market strategy

## Prototype Pages

| Tab | What it shows |
|---|---|
| Overview | Welcome dashboard, quickstart checklist, recent activity, live health summary |
| API Credentials | Instant key generation, scope management, rotate/revoke — no sales call required |
| API Explorer | Live authenticated sandbox calls with full request/response log and error mapping |
| Integration Health | Real-time success rate, latency, rate limit consumption, breaking/non-breaking changelog |
| Usage Analytics | API call volume, revenue attribution, ROI summary exportable for internal stakeholders |

## Key Product Decisions

**Self-serve credentialing with no sales contact** — 4/6 interviewed partners said the sales-call requirement was a conversion-killing signal. Automating credential generation removes friction at the highest-dropout moment in the funnel.

**Breaking vs. non-breaking changelog tags** — Partners don't read generic changelogs. Tagging changes as breaking/non-breaking and filtering to the partner's used endpoints turns a documentation artifact into an actionable product feature.

**Revenue attribution as a renewal driver** — Usage data alone doesn't renew contracts. By attributing API events to business outcomes (revenue, conversions), we give the technical contact at a partner company the data they need to justify the integration to non-technical stakeholders at renewal time.

---

## Product Vision Narrative

**Author:** [Your Name] · **Version:** 1.0 · **Audience:** Executive leadership, engineering leads · **Date:** April 2026

> *"A partner who can't get their first API call working in 30 minutes is a partner we've already lost."*

### The Problem We're Solving

Every platform company eventually reaches the same inflection point: organic growth plateaus, and the only path to scale is an ecosystem of partners — developers building integrations, ISVs extending the platform, agencies reselling the product.

But we are making partners fight for the privilege of building with us.

Today's partner onboarding is broken in three compounding ways:

**1. Time to first integration is measured in weeks, not minutes.** Partners receive a PDF with API credentials, a link to documentation that hasn't been updated since 2023, and a Calendly link to schedule an onboarding call. The median time from partner sign-up to first successful API call is **11 days**. For every day a partner spends not yet integrated, there is a meaningful probability they evaluate a competitor.

**2. Sandbox environments are opaque.** Partners test against a shared sandbox with no visibility into what's happening. When a call fails, there's no structured error message, no request history, no way to replay a failing payload. Partners open support tickets that cost $40–$80 each to resolve. We are paying to apologize for our own developer experience.

**3. Partners have no visibility into their integration health in production.** Once live, partners are flying blind. They don't know their API call success rate, their rate limit consumption, or whether a recent platform change broke something in their integration. They find out when their customers complain.

This is not a documentation problem. It is a product gap.

### The Opportunity

Partners who successfully integrate are **3× more likely to renew** their partnership contract and generate **2.4× more downstream revenue** than partners who struggle through onboarding (internal cohort analysis, 2025).

Developer experience (DevEx) has become a product category. Stripe, Twilio, and Plaid built billion-dollar businesses largely on the strength of their API onboarding experience. We have the product depth they don't. We need the developer experience they pioneered.

### What "Solved" Looks Like

A partner who signs up at 9:00 AM should have:
- ✅ A sandbox API key in their inbox by 9:01 AM
- ✅ Made their first successful authenticated API call by 9:15 AM
- ✅ Seen their request logged, parsed, and returned with structured response
- ✅ Built and tested a complete integration workflow by end of day

In production, a partner should **never** learn about a degradation in their integration health from a customer complaint. They should see it on their dashboard, with context, before customers are affected.

### The Product Vision

**Build a self-serve partner onboarding portal that takes a developer from zero to production-ready integration in under one business day, with full visibility into integration health thereafter.**

**Pillar 1 — Instant Credentialing:** API key generation is automated, scoped to the partner's use case, and available immediately on sign-up. No sales call. No PDF. No wait.

**Pillar 2 — Interactive Sandbox:** Partners test live API calls against a realistic sandbox environment from within the portal. Every request is logged with full request/response payload, error codes mapped to plain-language explanations, and a one-click retry option.

**Pillar 3 — Integration Health Dashboard:** Post-launch, partners see their API success rate, p99 latency, rate limit consumption, and a changelog of platform updates that may affect their integration. Proactive alerts before limits are hit.

**Pillar 4 — Usage Analytics:** Partners track their downstream business metrics (API calls → events triggered → revenue attributed) in a single view, making the ROI of the integration visible and driving renewal.

### Why Now

1. **Partner pipeline has grown 40% YoY** but integration success rate has declined from 78% to 61%. We are generating more partnership agreements than our current onboarding can convert.
2. **A competitor launched a comparable DevEx portal in Q4 2025** and has begun recruiting our existing partners with it as a differentiator.
3. **The engineering investment is smaller than it looks.** We already have an OpenAPI spec, sandbox infrastructure, and usage logging. The gap is the product layer — not the underlying systems.

### Success Signals

| Signal | Target |
|---|---|
| Time to first successful API call | <30 minutes |
| Partner integration completion rate | >80% |
| Support tickets related to onboarding | ↓ 60% |
| Partner renewal rate (cohort: used portal) | >75% |
| Partner NPS | >55 |

---

## Partner Research Synthesis — 5 Key Pain Points

**Research method:** 6 partner interviews · 3 support ticket theme analyses · competitor portal teardowns (Stripe, Plaid, Twilio, Shopify Partners)

**Pain Point 1: "I don't know if my API call is even reaching your servers"**  
5/6 partners couldn't distinguish a misconfigured client from a server-side error. No request log existed to inspect. → Real-time request log with full request/response visibility eliminates this class of confusion.

**Pain Point 2: "Onboarding required a sales call before I could get credentials"**  
4/6 partners; 100% of teams under 10 people. Two had already evaluated a competitor by the time the call was scheduled. → Instant automated credentialing removes the conversion-killing friction point before a partner's motivation diminishes.

**Pain Point 3: "I found out my integration was broken when my customer complained"**  
4/6 partners who had been live in production 3+ months. Platform updates communicated via email changelog that partners didn't always read. → Integration health dashboard with proactive alerting shifts detection from reactive to proactive.

**Pain Point 4: "I can't show my leadership why this integration is worth maintaining"**  
3/6 partners, particularly relevant for renewal decisions. No data tying API usage to downstream business outcomes. → Usage analytics that translate API calls into business metrics create an internal champion at the partner company.

**Pain Point 5: "The sandbox doesn't behave like production"**  
3/6 partners. Sandbox responses were mocked and static — partners couldn't test edge cases until production, where mistakes are expensive. → Realistic sandbox with configurable error injection and rate limit simulation reduces production incidents.

---

## 6-Month Product Roadmap

### Milestone 1 — Instant Credentialing (Month 1–2)

| Epic | OKR |
|---|---|
| Self-serve sign-up + automatic scoped key generation | Time to credentials <2 min for 95% of sign-ups |
| Key management: rotate, revoke, test vs production key sets | 0 support tickets for "I lost my key" |
| Onboarding email sequence | Email open rate >45% |

### Milestone 2 — Interactive Sandbox (Month 2–3)

| Epic | OKR |
|---|---|
| OpenAPI spec-driven API explorer with authenticated execution | Time to first API call <30 min for 80% of new partners |
| Request log with error code → plain-language mapping + retry | "Why did my call fail" support tickets ↓ 60% |
| Error simulation: rate limits, 5xx errors, latency injection | 0 production incidents from untested edge cases |

### Milestone 3 — Integration Health Dashboard (Month 3–4)

| Epic | OKR |
|---|---|
| Real-time metrics: API success rate, p99 latency, error rate, rate limit % | Partners detect own issues before customers in >70% of incidents |
| Configurable alerts: error spike, rate limit approaching, latency degradation | Mean time to partner awareness of incident <15 min |
| Changelog feed tagged breaking/non-breaking, filtered to used endpoints | Partner-reported "surprise breakages" ↓ 80% |

### Milestone 4 — Usage Analytics (Month 4–5)

| Epic | OKR |
|---|---|
| API call volume dashboard with trend lines | DAU/MAU for usage dashboard >35% |
| Revenue attribution: API events → conversion outcomes | Partners who view attribution dashboard: renewal rate >80% |
| One-click PDF/CSV export for internal stakeholder sharing | Report export used by >50% of partners pre-renewal |

### Milestone 5 — Partner Tier Program (Month 5–6)

| Tier | Criteria | Benefits |
|---|---|---|
| Registered | Sign-up complete | Sandbox access, docs |
| Integrated | Production integration active | Priority support SLA, integration badge |
| Certified | Passed integration review | Co-marketing, partner directory listing |
| Strategic | >$100K GMV attributed | Dedicated partner manager, roadmap input |

---

---

# Project 03 — Consumer Privacy Control Center (TrustCenter)

**User types covered:** Customer · Operator/Admin  
**JD skills demonstrated:** Solving ambiguous problems · Hypothesis-driven research · UX collaboration · Privacy & security standards (GDPR, CCPA, COPPA) · PRD authorship · Sprint backlog planning

## Prototype Pages

Toggle between two views using the secondary nav:

| View | What it shows |
|---|---|
| My Privacy (Customer) | Live trust score that updates as toggles change · Real-time plain-language confirmation on every change · Data activity log (filterable) · Data export and account deletion flows |
| Admin View (Operator) | GDPR/CCPA/COPPA compliance status panel · Data deletion queue with SLA countdown · Append-only consent audit log (read-only by design) |

## Key Product Decisions

**Trust score instead of a toggle list** — 68% of users who visited the existing settings page made zero changes — not because they were satisfied, but because they had no feedback confirming changes worked. A live trust score (0–100) gives users a single legible indicator of their data posture that updates in real time.

**Plain-language confirmation on every toggle** — Every consent change surfaces a specific toast explaining what changed and what it means. This directly addresses the #1 support ticket theme: "I turned this off but I'm not sure it worked."

**Audit log is read-only by design, not just by policy** — GDPR requires a tamper-evident consent record. The audit log UI enforces this at the product level — no edit or delete controls exist anywhere in the admin interface, reflecting the database-level append-only constraint documented in the PRD.

---

## Problem Framing — From Ambiguity to Product Decision

**The brief received:** *"Users are unhappy with our privacy settings. Fix it."*

### Step 1: Decomposing the Ambiguity

"Users are unhappy with our privacy settings" could mean six different things:

| Hypothesis | What it would look like in data |
|---|---|
| A — Users can't find privacy settings | High drop-off at navigation, search queries for "privacy" |
| B — Users don't understand what settings mean | High re-open rate, "undo" after changing a setting |
| C — Users don't trust that settings actually work | Support tickets: "I turned this off but still seeing it" |
| D — Users feel the defaults are set against them | High rate of changing defaults immediately after onboarding |
| E — Users feel overwhelmed by too many options | Low engagement with settings despite awareness |
| F — Users feel coerced into data sharing | Regulatory complaints, negative press, CSAT scores |

Each hypothesis implies a different product intervention. A navigation fix won't solve a trust problem. A simplified UI won't address default-setting concerns.

### Step 2: Research to Narrow the Field

**Quantitative signals:**
- Privacy settings page visit rate vs. change rate: 68% of visitors make zero changes → supports Hypothesis E (overwhelm) or C (distrust)
- Support ticket themes: 34% of privacy-related tickets include "but I already turned that off" → strongly supports Hypothesis C
- Default opt-in rate for data sharing: 91% of users are on default settings → ambiguous
- Post-onboarding settings changes within 48 hours: 8% → low, weakening Hypothesis D

**Qualitative signals (9 user interviews):**
- 7/9 users tried to change a privacy setting "but weren't sure it saved"
- 6/9 users said privacy controls "feel like they're designed to confuse me"
- 5/9 users said they would trust the product more if they could see a log of "what data you've used and when"
- Only 2/9 users said they couldn't find the settings

### Step 3: The Root Cause Hypothesis

The data eliminates Hypotheses A (findability) and D (defaults manipulation) as primary drivers. The strongest signal cluster points to:

**Primary:** Users do not trust that their privacy settings have any effect (Hypothesis C)  
**Secondary:** The settings UX generates anxiety without providing confidence (Hypothesis E)

> *Users experience privacy settings as a form-filling exercise with no feedback loop. They change a setting, see no confirmation, and have no way to verify it worked. This creates "privacy theater" — the appearance of control without the experience of it.*

### Step 4: The Product Decision

Ship a **Privacy Control Center** — not a settings page refresh. From a list of toggles with no feedback → to a dashboard where users see their current data posture, recent data activity, and have one-click controls with real-time confirmation.

---

## PRD — Privacy Control Center

**Product:** Privacy Control Center · **Replaces:** Existing privacy settings page  
**Users:** Consumer (primary) · Platform Admin/Operator (secondary)  
**Compliance scope:** GDPR · CCPA · COPPA

### Feature Requirements

**P0 — Core consent controls (Consumer)**

| Feature | User Story | Acceptance Criteria |
|---|---|---|
| Consent dashboard | I can see all my current privacy settings in one view | Single page, all categories visible, no pagination |
| Real-time confirmation | When I change a setting I see immediate plain-language feedback | Confirmation appears within 500ms, states what changed |
| Data activity log | I can see a log of what data was used and when | Shows last 90 days, filterable by data type |
| Data export | I can download all my data | Machine-readable JSON/CSV, delivered within 24 hours |
| Data deletion | I can request permanent deletion of my account data | Deletion confirmed within 30 days per GDPR |

**P0 — Admin/operator controls**

| Feature | User Story | Acceptance Criteria |
|---|---|---|
| Consent audit log | I can view a tamper-evident log of all consent changes | Append-only, includes timestamp, source, change detail |
| Deletion request queue | I can see and process data deletion requests | SLA indicator, one-click processing, confirmation email to user |
| Compliance status panel | I can see GDPR/CCPA compliance status | Flags for missing consent, expired consent, pending requests |

**P1 — Enhanced transparency:** Third-party data sharing disclosure by named partner · Consent expiry reminders (annual)

### OKRs

**Objective: Build user trust through transparent, effective privacy controls**
- KR1: "Settings confirmation" support tickets ↓ 50% within 60 days of launch
- KR2: Data activity log viewed by >30% of MAU within 90 days
- KR3: Privacy CSAT ↑ from 3.1 → 4.2 out of 5
- KR4: Zero GDPR/CCPA enforcement actions in 12 months post-launch

### Privacy & Compliance Requirements

| Regulation | Requirement | How it's addressed |
|---|---|---|
| GDPR Art. 7 | Consent must be documented | Audit log captures all changes with timestamp |
| GDPR Art. 17 | Right to erasure within 30 days | Deletion queue with SLA countdown |
| GDPR Art. 20 | Data portability | One-click export (JSON/CSV) |
| CCPA | Right to opt-out of data sale | Third-party sharing toggles, named partners |
| COPPA | No data from under-13 users | Compliance flag in admin panel |

### Security Requirements

- Audit log must be append-only (no edit/delete capability, even for admins)
- Data export files must be encrypted at rest
- Admin access to user data subject to role-based access control + logged
- All consent changes transmitted over TLS 1.3 minimum

### Sprint Backlog (Jira-style)

**Epic 1: Consent Dashboard**

| ID | Story | Type | Points | Sprint |
|---|---|---|---|---|
| PRIV-001 | Design consent dashboard wireframes | Design | 3 | 1 |
| PRIV-002 | Build consent category components | Engineering | 5 | 1 |
| PRIV-003 | Implement real-time confirmation toast | Engineering | 2 | 1 |
| PRIV-004 | API: consent state read/write with audit logging | Engineering | 5 | 1 |

**Epic 2: Data Activity Log**

| ID | Story | Type | Points | Sprint |
|---|---|---|---|---|
| PRIV-005 | Data activity log schema (append-only constraint at DB level) | Engineering | 3 | 2 |
| PRIV-006 | Build activity log UI — 90-day history, filterable | Engineering | 5 | 2 |
| PRIV-007 | Plain-language data type labels (no internal jargon) | Content | 2 | 2 |

**Epic 3: Data Export & Deletion**

| ID | Story | Type | Points | Sprint |
|---|---|---|---|---|
| PRIV-008 | Data export pipeline — JSON + CSV, encrypted at rest, <24hr | Engineering | 8 | 2–3 |
| PRIV-009 | Deletion request flow (user-facing) | Engineering | 5 | 3 |
| PRIV-010 | Deletion request queue (admin-facing) with SLA indicator | Engineering | 5 | 3 |

**Epic 4: Admin Compliance Panel**

| ID | Story | Type | Points | Sprint |
|---|---|---|---|---|
| PRIV-011 | Compliance status dashboard — GDPR/CCPA/COPPA flag states | Design | 3 | 3 |
| PRIV-012 | Compliance flag logic — missing consent, expired >13 months, pending deletion >25 days | Engineering | 8 | 4 |
| PRIV-013 | Audit log UI — filterable, CSV export, read-only for all admin roles | Engineering | 5 | 4 |

---

---

# Skills Demonstrated Across All Three Projects

| JD Requirement | Project 1 | Project 2 | Project 3 |
|---|---|---|---|
| Validate market size and opportunity | ✓ TAM/SAM/SOM model | — | — |
| Identify opportunities in market landscape | ✓ Competitive teardown | ✓ DevEx gap analysis | — |
| Solve ambiguous problems | — | — | ✓ 6-hypothesis framework |
| Create product requirements documents | ✓ Full PRD | ✓ Vision + roadmap | ✓ PRD + backlog |
| Define OKRs for one or more teams | ✓ 3 objectives, 9 KRs | ✓ 5 milestones, OKRs each | ✓ 4 KRs |
| Develop product vision narrative | — | ✓ 6-page exec narrative | — |
| Drive identification of user needs from research | ✓ 8 interviews, 5 pain points | ✓ 6 interviews, 5 pain points | ✓ 9 interviews, quantitative signals |
| Advertiser user type | ✓ | — | — |
| Developer user type | — | ✓ | — |
| Partner user type | — | ✓ | — |
| Customer user type | — | — | ✓ |
| Operator/admin user type | ✓ | ✓ | ✓ |
| Best-in-class security, privacy, safety | ✓ RBAC, OAuth, IVT | ✓ Scoped keys, TLS | ✓ GDPR, CCPA, COPPA |
| UX collaboration (wireframes → PRD → iteration) | ✓ | ✓ | ✓ |
| Go-to-market strategy | ✓ 3-phase GTM | ✓ Tier program | — |
