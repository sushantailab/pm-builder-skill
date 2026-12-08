# Master 0-to-1 Product Management Blueprint (20-Year Principal PM Operating System)

**Owner:** Sushant Mahapatra  
**Purpose:** Universal source-of-truth playbook for designing, building, validating, monetizing, and presenting any product — **Enterprise B2B SaaS (Atlassian-style), AI-Native Products (Claude/ChatGPT-style), EdTech, HealthTech, or FinTech** — while simultaneously generating **Senior PM & Director/VP Interview + Portfolio Case Study files** at every step.  
**Paired Skill:** `./SKILL.md` (v1.0 — portable across Claude, ChatGPT, Gemini, Cursor & Antigravity; live validation companion: [ProofPM](https://proofpm.netlify.app)).  
**Evidence Standard:** Every fact is tagged `[VERIFIED]` (observed directly), `[INFERRED]` (reasoned from cited evidence), or `[ASSUMPTION]` (unvalidated hypothesis requiring a test). Never fabricate user research or metrics.

---

## Master Lifecycle Flowchart (Phases 0–8 + Parallel Interview/Portfolio Track)

```mermaid
flowchart TD
  P0["Phase 0: Opportunity Framing & Industry Lens<br/>(Enterprise / AI-Native / EdTech / HealthTech / FinTech)"] --> P1["Phase 1: Deep Discovery, User Psychology & Market Research<br/>(ICP vs Buyer vs User · Qual & Quant · VoC · AI Research Tools)"]
  P1 --> P2["Phase 2: Strategy, Positioning & Unit Economics<br/>(Playing to Win · Moat · North Star · CAC / LTV / AI Margin)"]
  P2 --> P3["Phase 3: Scope, Prioritization & 1-Page PRD<br/>(JTBD · RICE / GIST · Non-Goals · Data Contract)"]
  P3 --> P4["Phase 4: Design Thinking & UX/UI Architecture<br/>(User Journey · <15s Aha! Moment · Wireframes · Craft)"]
  P4 --> P5["Phase 5: AI Product Building, Prototyping & Evals<br/>(Build vs Prompt/RAG/MCP · Clickable Prototype · Error Analysis · Guardrails)"]
  P5 --> P6["Phase 6: Pricing, Packaging & Monetization<br/>(Value Metric · Free vs Usage/Seat/Outcome · Self-Serve vs Sales)"]
  P6 --> P7["Phase 7: GTM Launch, PLG Loops & Experimentation (A/B Testing)<br/>(Onboarding · Growth Loops · When/How to A/B Test · Rollout)"]
  P7 --> P8["Phase 8: Board & Executive Presentation<br/>(10-Slide Board Deck · SCQA Pyramid · Risk/Governance · The Ask)"]

  P0 -. "Parallel Track" .-> PT["Parallel Track: Interview & Portfolio Engine<br/>(Senior PM + Director/VP Q&As · Behavioral Stories · Case Study)"]
  P4 -. "Parallel Track" .-> PT
  P8 -. "Parallel Track" .-> PT
```

---

## Industry Lenses (How Billion-Dollar Companies Adapt This Blueprint)

Before starting Phase 1, pick your primary lens so every question, Debate Arena check, and Board slide reflects real industry physics:

| Industry / Model | Primary Winning Lever | Biggest Hidden Trap | Non-Negotiable Board Question |
|---|---|---|---|
| **Enterprise B2B SaaS** *(Atlassian, Linear, Slack)* | Bottoms-up adoption + org-level workflow lock-in & admin controls | Buyer (CIO/VP) != User (IC); ignoring procurement, SSO, permissions | *"How does team adoption expand into an enterprise contract?"* |
| **AI-Native Products** *(Claude, ChatGPT, Cursor)* | Output quality, eval velocity, workflow latency, trust under uncertainty | Demo-to-production cliff (hallucinations + token COGS crushing margin) | *"What is your offline eval pass rate and gross margin per active user?"* |
| **EdTech** *(Schools, Teachers, Students)* | Teacher workflow simplicity (Week-1 habit) + measurable learning outcomes | Selling to principals while teachers churn due to onboarding friction | *"Do teachers still use this in Week 4 without a training call?"* |
| **HealthTech** *(Clinical, Patient, Payer)* | Clinical safety, HIPAA/compliance trust, zero-friction clinician workflow | Shipping "80% MVP" that creates clinical/regulatory liability | *"What is our hallucination/safety guardrail and regulatory boundary?"* |
| **FinTech** *(Payments, Lending, Wealth)* | Fraud/risk controls, trust, unit economics, regulatory compliance | Optimizing growth conversion while blowing up loss/fraud rates | *"How do unit economics hold up under fraud, default, or CAC spikes?"* |

---

## Phase-by-Phase Execution Blueprint (Steps, Frameworks, Tools, Debates & Prompts)

### Phase 0: Opportunity Framing & Product Classification
- **Goal:** Define the problem worth solving, *why now*, and what type of product/company context you are operating in.
- **Core Questions AI Must Ask You:**
  1. What painful problem are we solving, and what triggered this idea?
  2. Which industry/model fits best (Enterprise B2B, AI-Native, EdTech, HealthTech, FinTech, B2C)?
  3. Are we a 0-to-1 startup, a new bet inside a billion-dollar company, or improving an existing core product?
  4. Why hasn't an incumbent already solved this — what changed *now* (AI capability, regulation, distribution)?
  5. What does failure look like in 6 months?
- **Debate Arena Checkpoint:** *Align Teams with Frameworks vs. Ditch Frameworks Early* (Stephanie Leue vs. Sam Kawsarani — ProofPM `#debate`).
- **Output Artifact:** `00-opportunity-brief.md`
- **Reusable Prompt:**
  > *"Act as a 20-year Principal PM. Before proposing any solution, interview me with 5 sharp questions to classify my product's industry lens, stage, 'why now' trigger, and riskiest assumption. Tag every fact `[VERIFIED]` vs `[ASSUMPTION]`."*

---

### Phase 1: Deep Discovery, User Psychology & Market Research
- **Goal:** Understand the **real human pain, psychology, alternatives, and willingness to pay** before designing a single screen.
- **How Real PMs Do Research (Multi-Method):**
  - **Qualitative:** Mom Test customer interviews (past behavior, never *"would you buy this?"*), contextual inquiry (watching users click through their current messy workaround), Continuous Discovery weekly habit (Teresa Torres), Win/Loss & Churn interviews.
  - **User Psychology:** Map **Habit Loops** (Trigger → Action → Variable Reward → Investment), **Friction & Anxiety** (why users abandon at Step 3), **Loss Aversion**, and **Switching Costs** (what they give up to leave their spreadsheet/incumbent).
  - **Quantitative:** Funnel drop-off cohorts, support ticket tagging, search/SEO demand, Van Westendorp / Gabor-Granger willingness-to-pay surveys.
  - **Market & Competitive Research:** Bottom-up TAM/SAM/SOM estimation (`pm-estimation-interview`), teardown of top 3 competitors (`SKM-Product-Teardown`), VoC mining across Reddit, G2, App Store 1-star/3-star reviews.
- **Best-in-Class PM & AI Tool Stack:**
  - *Market & Competitive Research:* **ChatGPT Deep Research**, **Perplexity Pro**, **Claude** (structured synthesis).
  - *Interview & VoC Synthesis:* **NotebookLM** (upload 20 interview transcripts → query with exact citations), **Dovetail**, **Grain / Gong** (recording & call clips).
  - *Quant & Surveys:* **Typeform / Tally**, **Amplitude / Mixpanel / PostHog**.
- **Frameworks:** ICP vs. Economic Buyer vs. End User, **JTBD** (*"When I am [situation], I want to [action], so I can [outcome]"*), **Opportunity Solution Tree (OST)**.
- **Debate Arena Checkpoints:**
  - *Continuous User Discovery vs. Ship & A/B Test First* (Teresa Torres vs. Maria Cuasay)
  - *Anchor on User Pain vs. Never Take Feature Requests* (Sam Kawsarani vs. Shobhit Chugh)
- **Output Artifact:** `01-discovery-icp-research.md`
- **Reusable Prompt:**
  > *"Act as a Principal PM leading Discovery. Ask me 4 questions to separate End User, Economic Buyer, and Champion, map the current messy workaround, and design both a 10-question Mom Test interview guide and a NotebookLM/Perplexity market research plan. Separate `[VERIFIED]` facts from `[ASSUMPTION]`."*

---

### Phase 2: Product Strategy, Positioning & Unit Economics
- **Goal:** Make sharp strategic choices (**where we play, how we win, and how the business actually makes money**).
- **Core Questions AI Must Ask You:**
  1. What is our winning aspiration, **Where to Play**, and **How to Win** (*Playing to Win* — Roger Martin)?
  2. What is our competitive positioning (who is it *not* for, what category do we own, and what is our 10x wedge)?
  3. What is our **North Star Metric**, 2–3 input levers, and 2 non-negotiable **Guardrail Metrics**?
  4. **Unit Economics Check:** What is our estimated **CAC**, **ARPU**, **Gross Margin** (including LLM token / API / cloud COGS per active user!), **LTV**, and **Payback Period**?
  5. What strategic moat compounds over 24 months (workflow data, distribution loop, eval dataset, switching cost)?
- **Best Tools:** Spreadsheets (Google Sheets/Excel) for unit economics sensitivity model, **ProofPM Strategy Playbooks** (Roger Martin, Ravi Mehta, Anthony Pierri, Melissa Perri).
- **Output Artifact:** `02-strategy-positioning-economics.md`
- **Reusable Prompt:**
  > *"Act as a VP of Product. Challenge my strategy using Roger Martin's Playing to Win cascade, April Dunford/Anthony Pierri positioning, a North Star + Guardrail tree, and a bottom-up Unit Economics table (CAC, LTV, AI token COGS, Gross Margin, Payback). Ask me 4 hard questions before drafting."*

---

### Phase 3: Scope, Prioritization & 1-Page PRD
- **Goal:** Ruthlessly cut scope to the highest-leverage MVP and align Engineering, Design, and Leadership on **what we are building — and what we are explicitly saying NO to**.
- **Core Questions AI Must Ask You:**
  1. Which 3–5 candidate features are competing for v1? Let's score them with **RICE** (Reach × Impact × Confidence / Effort) or **Cost of Delay** + Itamar Gilad's **Confidence Meter**.
  2. What is our **`< 15s` Aha! Moment** for a brand-new user?
  3. What are our **3 Explicit Non-Goals** (what we refuse to build in v1)?
  4. What is the **Data Contract & System Architecture** (client vs. backend, data sources, privacy/compliance boundaries)?
- **Debate Arena Checkpoints:**
  - *Problem & Spec First vs. Prototype & Evals First* (Teresa Torres vs. Marily Nika)
  - *Launch a Lean MVP Fast vs. Cut Scope, Never Quality* (Guillaume Moubeche vs. Benjamin Humphrey)
- **Output Artifact:** `03-prd-and-scope.md`
- **Reusable Prompt:**
  > *"Act as a Principal PM reviewing a v1 scope. First run a Debate Arena check on whether this feature needs a written PRD first or a prototype first. Then ask me 4 scoping questions, build a RICE comparison table, lock our Explicit Non-Goals, and write a crisp 1-page JTBD PRD."*

---

### Phase 4: Design Thinking & UX/UI Architecture
- **Goal:** Turn the PRD into a frictionless, high-craft user journey that eliminates cold-start paralysis ("Blank-Box Freeze") and delivers the Aha! Moment cleanly on desktop & mobile.
- **Core Steps:**
  1. End-to-end User Flow (Entry → First 15 Seconds → Core Action → Empty/Error/No-Match States → Return Trigger).
  2. Low-Fidelity Wireframes (plain-text ASCII or quick sketches) BEFORE high-fidelity pixels.
  3. Anti-Slop Craft Audit: readability (`>= 14px` body), tap targets (`>= 44px`), progressive disclosure (Hick's Law), honest error/no-match states, accessibility.
- **Best Tools:** **Figma / FigJam** (flows & design systems), **v0 / Lovable** (rapid UI exploration), **Maze / UsabilityHub** (5-second & click tests).
- **Output Artifact:** `04-ux-wireframe-and-flows.md`

---

### Phase 5: AI Product Building, Model/SWARM Cost Routing & Evals *(Dedicated AI-Native Phase)*
- **Goal:** Engineer reliable, margin-safe AI features that survive the **Demo-to-Production Cliff** — AND rigorously decide **where AI is NOT needed**, which model tier fits each task, and when a single agent beats a multi-agent SWARM.
- **Step 1 — "Do We Even Need AI?" & Model/SWARM Cost Routing (Mandatory Pricing/Margin Check):**
  Never default to an expensive frontier LLM when cheaper or deterministic paths protect gross margin and latency:
  | Tier | Approach | Best For | Cost & Latency |
  |---|---|---|---|
  | **Tier 0: No AI** | Deterministic rules, regex, SQL, caching | Exact routing, math, schema validation, curated search (e.g., ProofPM's `<10ms` matcher) | `$0`, `<20ms`, 100% predictable |
  | **Tier 1: Fast / Low-Cost Models** | Gemini Flash / Flash-Lite, Claude Haiku, GPT-mini | Classification, tagging, summarization, structured extraction, high-volume parallel workers | Low cost, fast |
  | **Tier 2: Frontier Reasoning Models** | Claude Opus/Sonnet, Gemini Pro, GPT Frontier/o-series | Ambiguous strategy synthesis, complex architecture, hard edge cases, Eval Judge | High cost, higher latency |
  | **Single Agent vs. SWARM** | 1 prompt/agent vs. parallel multi-agent SWARM | Use **1 agent** for linear, latency-sensitive UX; use **SWARM** (Tier-1 parallel workers + Tier-2 coordinator) when independent subtasks (research + teardown + pricing audit) fan out simultaneously | Benchmark quality vs. cost per 1K runs |
  - **How to Validate the AI Call:** Run `Tier 0 (Deterministic) vs. Tier 1 (Small Model) vs. Tier 2 (Frontier Model)` on the **exact same 50-case Golden Eval Dataset** comparing **Quality Pass Rate vs. Cost per 1,000 Requests vs. P95 Latency**. Only upgrade to a pricier model or SWARM when the eval lift justifies the gross-margin hit.
- **Step 2 — Architecture Escalation Ladder:** Start at the lowest complexity that passes evals: `Deterministic Rules -> Single Prompt + JSON Schema -> RAG with Source Citations -> Tool Use / MCP Agent (with read/write safety gates) -> Fine-Tuning`.
- **Step 3 — Rapid Clickable Prototype:** Build a working prototype in hours (`Cursor`, `Claude Code`, `Google AI Studio`, `Lovable`) and put it in front of 5 real users/engineers before scaling backend infrastructure.
- **Step 4 — Error Analysis & Open Coding** *(Hamel Husain & Shreya Shankar)*:
  - Run 50–100 real & adversarial inputs through the system and read traces **by hand**.
  - Label concrete failure modes (*hallucination, wrong routing, dirty data leakage, off-topic false positive, latency timeout, PII/compliance breach*).
- **Step 5 — Automated AI Evals, Guardrails & Safe Rollout** *(Ankur Goyal / Mahesh Yadav / Aparna Dhinakaran)*:
  - Lock a **Golden Eval Dataset** (deterministic code assertions + binary Pass/Fail LLM-as-Judge) as a hard release gate.
  - Rollout ladder: `Offline Golden Eval Gate -> Internal Dogfood -> Shadow Mode -> 5% Canary with HITL trace sampling -> Production`.
- **Best AI Product Tools:** **Cursor / Claude Code** (prototyping & build), **Promptfoo / Braintrust / Arize AX / Langfuse** (tracing, datasets, automated evals), **ProofPM Live Validation** (`https://proofpm.netlify.app/` & `https://proofpm.netlify.app/#debate`).
- **Debate Arena Checkpoint:** *Hands-On Prototyping PM vs. Taste & Strategy PM* (Abishek Viswanathan vs. Ravi Mehta — verify live at `https://proofpm.netlify.app/#debate`).
- **Output Artifact:** `05-ai-architecture-cost-evals.md`
- **Reusable Prompt:**
  > *"Act as a Staff AI PM (OpenAI/Anthropic standard). Ask me 4 questions about my AI workflow, audit which steps should be Tier 0 (No AI) vs. Tier 1 (Fast/Low-Cost Model) vs. Tier 2 (Frontier Reasoning) vs. Multi-Agent SWARM, design a 50-case Golden Eval Dataset (happy + adversarial), and set our cost/latency/quality release gates."*

---

### Phase 6: Pricing, Packaging & Monetization
- **Goal:** Align price with **perceived customer value** while protecting **gross margins** (especially AI compute costs).
- **Core Steps:**
  1. Choose the **Value Metric** (what scales as the customer gets more value: Seats, Usage/Credits, Active Contacts, Outcomes/Resolutions, or Hybrid Base + Credits).
  2. Design **Good / Better / Best** tiers (who belongs in Free/Starter vs. Pro vs. Enterprise).
  3. Decide **Entry Motion:** Free Forever (Freemium) vs. Time-Boxed Free Trial vs. Reverse Trial vs. Credit-Card-Required Trial vs. Sales-Led Pilot.
  4. Stress-test **Gross Margin** against power-user AI usage (cap runaway token costs with soft limits/credits).
- **Debate Arena Checkpoints:**
  - *Generous Free Plan vs. Tight Value-Metric Gating* (Jaryd Hermann vs. Wes Bush)
  - *Self-Serve PLG vs. Guided Enterprise Sales* (Wes Bush vs. Benjamin Humphrey)
- **Best Tools:** **Stripe Billing / Orb / Metronome** (hybrid/usage metering), **ProofPM Pricing Playbooks** (Kyle Poyar, Andrew Capland, Wes Bush).
- **Output Artifact:** `06-pricing-packaging-monetization.md`

---

### Phase 7: GTM Launch, PLG Loops & Experimentation (A/B Testing Playbook)
- **Goal:** Drive repeatable acquisition, Week-1 activation, retention loops, and **statistically honest experimentation**.
- **GTM & Onboarding:**
  - Map the **First-Mile Onboarding** (EUREKA / Bowling Alley: remove every unnecessary signup field, guide straight to the `<15s` Aha! moment).
  - Define **Growth Loops** (Content/SEO loop, Viral/Shareable artifact loop, Referral loop, Product-Led Sales PQL triggers) vs. **Outbound/Sales GTM**.
- **The Senior PM A/B Testing & Experimentation Guide:**
  - **Rule 1 — WHEN to A/B Test (and When NOT To!):**
    - **DO A/B Test** when you have sufficient traffic/conversions (typically **>= 1,000+ weekly users/events per variant** to detect a 5–10% lift at 95% confidence / 80% power within 1–2 weeks), reversible UI/pricing/onboarding changes, and a clear primary metric.
    - **DO NOT Fake A/B Tests** in 0-to-1 or low-traffic Enterprise B2B (< 300 users/variant): you'll wait 6 months for statistical significance or ship false positives! Instead use **Pre/Post Cohort Analysis, 5–10 Qualitative Usability Sessions, Painted-Door Tests, or Staged Feature Flags**.
  - **Rule 2 — How Many Experiments to Run:**
    - Avoid overlapping tests on the *same* funnel step unless using mutually exclusive traffic buckets.
    - Healthy cadence: **1–2 clean experiments per squad per 2-week sprint** (high-volume consumer growth teams run 5–15+ with automated guardrail dashboards).
  - **Rule 3 — Mandatory Experiment Spec:** `Hypothesis → Target Segment → Primary Metric → 2 Guardrail Metrics (e.g., latency, churn, support tickets) → Sample Size & Runtime (min 7–14 days to cover weekday/weekend cycles) → Pre-committed Ship / Iterate / Kill Threshold`.
- **Best Tools:** **Statsig**, **PostHog**, **GrowthBook**, **Optimizely**, **Amplitude Experiment**.
- **Output Artifact:** `07-gtm-growth-and-experimentation.md`

---

### Phase 8: Board & Executive Presentation (Billion-Dollar Corporate Standard)
- **Goal:** Communicate strategy, product proof, unit economics, risk governance, and your exact **Ask** to a CEO, VP Product, or Board of Directors in **10 crisp slides** (or an Amazon-style 6-Page Narrative / PRFAQ).
- **The Golden Rule — Minto Pyramid / SCQA (Answer First!):**
  - Never build suspense like a murder mystery. Slide 1 states the **Recommendation / Decision / Impact up front**, then slides 2–10 prove it with verified evidence.
- **The 10-Slide Board / Executive Deck Blueprint:**
  1. **Executive Summary (BLUF):** 1-sentence thesis, key metric/outcome, and the exact decision needed today.
  2. **The Customer Problem & Market Proof:** Verified customer pain, churn/funnel data, and *"Why now?"*
  3. **Strategic Bet & Positioning:** Where to Play / How to Win, competitive landscape, and why we win vs. incumbents.
  4. **Product Experience (Demo / Screenshots):** The `<15s` Aha! Moment — show, don't just tell.
  5. **AI Architecture, Eval Quality & Risk Governance:** Offline eval pass rates, hallucination/PII/compliance guardrails, and safety boundaries *(critical for AI, HealthTech, FinTech, EdTech boards)*.
  6. **Pricing, Monetization & GTM Motion:** Value metric, packaging tiers, PLG vs. Sales motion.
  7. **Unit Economics & Financial Impact:** 12–24 month model — CAC, LTV, AI token gross margin, Payback, sensitivity (base/upside/downside).
  8. **Experimentation, Rollout & Milestones:** Staged launch plan, A/B test or cohort gates, 30/60/90-day KPIs.
  9. **Key Trade-Offs, Risks & What We Said NO To:** Proves executive maturity — shows you anticipated counter-arguments (Debate Arena lens) and have mitigation plans.
  10. **The Ask & Next Steps:** Exact headcount, budget, timeline, and go/no-go approval requested today.
- **Best Corporate Presentation Tools:** **Google Slides / PowerPoint / Figma Slides** (enterprise standard), **Gamma / Beautiful.ai** (fast AI slide drafting), **Notion / Google Docs** (Amazon-style 6-pager / QBR pre-read).
- **Output Artifact:** `08-board-executive-presentation.md` (complete slide-by-slide headlines, speaker notes, visual layout specs, and tough Board Q&A prep!).

---

## Parallel Track A & B: Multi-Level Interview Bank + Big-Company Portfolio Case Study Engine
Runs automatically at the close of **every phase (0–8)** and saves into `interview/<product-slug>/` + `PORTFOLIO_CASE_STUDY.md`:

### Track A — Multi-Level PM Interview Bank
- **Grounded in classic PM interview frameworks:** `pm-product-interview` (Ch. 14), `pm-case-interview` (Ch. 15), `pm-behavioral-interview` (Ch. 12), `pm-estimation-interview`, `SKM-Product-Teardown`.
- **Two Interviewer Levels for Every Phase:**
  - **Senior PM Interviewer:** Probes user discovery depth, UX trade-offs, edge cases, AI cost/model routing & evals, A/B test rigor, and hands-on execution.
  - **Product Director / VP Interviewer:** Probes strategic *"Why now?"*, unit economics & AI gross margins, org/stakeholder alignment, what you ruthlessly said NO to, Board-level communication, and failure post-mortems.
- **Live Operator Validation:** Cross-check frameworks, verbatim quotes, and opposing trade-offs anytime at **ProofPM** (`https://proofpm.netlify.app/`) and **Debate Arena** (`https://proofpm.netlify.app/#debate`).

### Track B — Big-Company Portfolio Case Study, Storytelling & Publishing Kit
Hiring managers at **Atlassian, Google, Meta, OpenAI, Anthropic, Stripe, and top HealthTech/FinTech/EdTech companies** skim a PM portfolio in **90 seconds**. They don't want feature lists — they want **proof of judgment under constraints**.

1. **Per-Phase Case Study Structure (Appended Automatically After Every Phase):**
   - **The Hook (1 Sentence):** The exact business/user bottleneck and stakes.
   - **Context & Constraints:** Team, timeline, compliance/license/margin limits.
   - **Evidence Collected (`[VERIFIED]`):** Real research findings, dirty-data catches, or eval failure traces.
   - **Hard Trade-Offs & What I Said NO To:** Explicit options compared (Debate Arena lens) + why we cut tempting features or expensive AI models.
   - **Execution & Proof:** Wireframes, live link, Golden Eval pass rate, AI cost/latency metrics, or A/B test spec.
   - **Outcome & Honest Reflection:** Observed results + what I would do differently next.
2. **How to Present It (5-Minute Hiring-Manager Portfolio Walkthrough):**
   - *Minute 0:00–0:45:* Problem hook + live demo/screenshot (`<15s` Aha! Moment).
   - *Minute 0:45–2:00:* Discovery & the one surprising insight that changed direction.
   - *Minute 2:00–3:30:* The hardest trade-off (scope cut, AI vs. deterministic cost call, or Debate Arena fork).
   - *Minute 3:30–4:30:* Verification, AI Evals / QA guardrails, and Unit Economics.
   - *Minute 4:30–5:00:* Results, failure signals, and next iteration.
3. **Multi-Channel Publishing Playbook (Turn One Build Into 4 Public Proof Assets):**
   - **GitHub Portfolio Repo:** Clean `README.md` with problem statement, architecture/eval scripts, live demo link, and screenshots (private PRDs/interview notes kept local via `.gitignore`).
   - **LinkedIn Build-in-Public Post:** 1 contrarian insight + 3 numbered lessons + 20-second demo clip or 3 crisp screenshots + live link.
   - **Substack / Medium Deep-Dive:** Full narrative arc (`Audit -> Strategy -> Trade-Offs -> AI Cost/Evals -> Launch`).
   - **Live Interactive Link:** Always ship a zero-login live demo (Netlify/Vercel) so recruiters and VPs can click and experience your product craft in 10 seconds.

