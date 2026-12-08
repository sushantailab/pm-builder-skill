# PM Builder Skill (v1.0)

**Universal 20-Year Principal PM Skill for Claude, ChatGPT, Gemini, Cursor & Antigravity**  
Created by **[Sushant Mahapatra](https://www.linkedin.com/in/sushant-mahapatra-53953258/)** · Live Operator Proof & Debate Companion: **[ProofPM](https://proofpm.netlify.app)** · **[Debate Arena](https://proofpm.netlify.app/#debate)**

> **Suggested GitHub Repo Description (for GitHub About box):**  
> `Universal 0-to-1 AI Product Management Skill (v1.0) for Claude, ChatGPT, Gemini & Cursor — walks strictly phase-by-phase from Discovery, AI Model/SWARM Cost Routing & Evals to A/B Testing & 10-Slide Board Decks while parallelly building Senior PM/Director interview prep & big-company portfolio case studies.`
>
> **Suggested GitHub Topics:** `product-management`, `ai-pm`, `agent-skills`, `claude-skills`, `chatgpt-prompts`, `gemini-gems`, `ai-evals`, `pm-interview`, `product-portfolio`, `prd`

---

## Why PM Builder Skill Exists

Most AI prompts dump a generic 20-page PRD in one shot — full of buzzwords, zero user psychology, zero unit economics, and zero cost discipline on whether AI is even needed.

**PM Builder Skill (v1.0)** turns **Claude, ChatGPT, Gemini, Cursor, or Antigravity** into a **20-Year Principal / VP Product Manager** who:
1. **Asks before building** (3–5 sharp questions per turn, strictly one phase at a time across multi-day builds).
2. **Validates frameworks & trade-offs live** using **[ProofPM Playbooks](https://proofpm.netlify.app/)** (148 operator playbooks) and **[ProofPM Debate Arena](https://proofpm.netlify.app/#debate)** (opposing operator clashes).
3. **Applies real AI Cost, Model Tier & SWARM discipline** — deciding *where AI is NOT required*, when to use fast/cheap models vs. frontier reasoning models, and when to run single-agent vs. multi-agent SWARM, validated via Golden Evals.
4. **Parallelly builds TWO career assets after every phase:**
   - **Multi-Level PM Interview Bank** (Senior PM + Product Director/VP Q&As + Behavioral Stories)
   - **Big-Company Portfolio Case Study & Publishing Kit** (storytelling arc, 5-minute hiring-manager deck, LinkedIn/Substack/GitHub narrative).

---

## The 9-Phase Architecture (v1.0)

```mermaid
flowchart TD
  P0["Phase 0: Opportunity & Industry Lens<br/>(Enterprise B2B · AI-Native · EdTech · HealthTech · FinTech)"] --> P1["Phase 1: Discovery, User Psychology & Market Research<br/>(ICP vs Buyer vs User · Qual & Quant · VoC · AI Research Tools)"]
  P1 --> P2["Phase 2: Strategy, Positioning & Unit Economics<br/>(Playing to Win · Moat · North Star · CAC / LTV / AI Margin)"]
  P2 --> P3["Phase 3: Scope, Prioritization & 1-Page PRD<br/>(JTBD · RICE / GIST · Non-Goals · Data Contract)"]
  P3 --> P4["Phase 4: Design Thinking & UX/UI Architecture<br/>(<15s Aha! Moment · Wireframes · Cold-Start UX)"]
  P4 --> P5["Phase 5: AI Build, Model/SWARM Cost Routing & Evals<br/>(No-AI vs Small vs Frontier · Single vs SWARM · Open Coding · Guardrails)"]
  P5 --> P6["Phase 6: Pricing, Packaging & Monetization<br/>(Value Metric · Free vs Usage/Seat · Gross Margin Guardrails)"]
  P6 --> P7["Phase 7: GTM Launch, PLG Loops & Honest A/B Testing<br/>(Onboarding · Growth Loops · Statistical Power Rules)"]
  P7 --> P8["Phase 8: 10-Slide Board & Executive Presentation<br/>(SCQA Pyramid · AI Risk Governance · The Ask)"]

  P0 -. "Parallel Track A" .-> INT["Senior PM + Director/VP Interview Bank<br/>(Product Design · Case · Behavioral · Mock Mode)"]
  P5 -. "Parallel Track B" .-> PORT["Big-Company Portfolio Case Study & Publishing Kit<br/>(Story Arc · 5-Min Deck · LinkedIn · Substack · GitHub)"]
  P8 -. "Parallel Track A & B" .-> INT
  P8 -. "Parallel Track A & B" .-> PORT
```

---

## Deep AI Decision Highlight: "Do We Even Need AI?" & Model/SWARM Routing

A core principle of **v1.0 (Phase 5)** is never using an expensive frontier LLM when cheaper, faster, or deterministic approaches win on unit economics:

| Tier | Approach | Best For | Cost & Latency |
|---|---|---|---|
| **Tier 0: No AI** | Deterministic code, rules, SQL, caching | Exact routing, math, schema checks, search over small curated sets | `$0`, `<20ms`, 100% predictable |
| **Tier 1: Fast / Low-Cost Models** | Gemini Flash / Flash-Lite, Claude Haiku, GPT-mini | Classification, tagging, summarization, high-volume extraction, SWARM workers | Low cost, fast |
| **Tier 2: Frontier Reasoning Models** | Claude Opus/Sonnet, Gemini Pro, GPT Frontier/o-series | Ambiguous strategy synthesis, complex architecture, hard edge cases, Eval Judge | High cost, higher latency |
| **Single Agent vs. SWARM** | 1 prompt vs. parallel multi-agent workers | Use **1 agent** for linear/low-latency flows; use **SWARM** (cheap Tier-1 workers + Tier-2 coordinator) when independent subtasks fan out in parallel | Benchmark quality vs. cost per 1K runs |

**Validation Rule:** Benchmark `Tier 0 vs. Tier 1 vs. Tier 2` on the *same* 50-case Golden Eval Dataset and only upgrade model tier when eval quality gain justifies the gross-margin impact.

---

## Quick Setup (Claude, ChatGPT, Gemini, Cursor & Antigravity)

| Platform | 30-Second Setup | File |
|---|---|---|
| **Claude Code / Antigravity / Cursor / Codex** | Copy `SKILL.md` into `.agents/skills/pm-builder-skill/SKILL.md` or `.claude/skills/pm-builder-skill/SKILL.md` | [`SKILL.md`](./SKILL.md) |
| **Claude.ai (Projects)** | New Project → paste instructions + upload `MASTER_PM_BLUEPRINT.md` | [`platforms/claude-project-instructions.md`](./platforms/claude-project-instructions.md) |
| **ChatGPT (Custom GPT / Projects)** | Create Custom GPT/Project → paste instructions + upload `MASTER_PM_BLUEPRINT.md` | [`platforms/chatgpt-custom-gpt-instructions.md`](./platforms/chatgpt-custom-gpt-instructions.md) |
| **Google Gemini (Gems / AI Studio)** | Create Gem → paste instructions + attach `MASTER_PM_BLUEPRINT.md` | [`platforms/gemini-gem-instructions.md`](./platforms/gemini-gem-instructions.md) |

**First Message to Kick Off:**
```text
Start PM Builder Skill v1.0 for [describe your rough product idea in 1-2 sentences].
```

---

## Product Roadmap (Living Open-Source Skill)

This skill is actively maintained and evolves alongside **[ProofPM](https://proofpm.netlify.app)**:

- **v1.0 (Current Release):**
  - Full 9-phase interactive PM lifecycle (Phases 0–8), 5 billion-dollar industry lenses, AI Cost/Model/SWARM routing & Evals, honest A/B testing guide, 10-slide Board Deck blueprint, live ProofPM validation links, and parallel Senior PM/Director Interview + Big-Company Portfolio Case Study engine.
  - Ready-to-use files for Claude, ChatGPT, Gemini, Cursor, and Antigravity.
- **v1.1 (Next — ProofPM Resource Sync & Expanded Debates):**
  - Sync expanded ProofPM Debate Arena clashes (16+ operator clashes including Career & Leadership) and new operator playbooks directly into Phase 0–8 checkpoints.
- **v1.2 (Industry Starter Packs):**
  - Dedicated vertical add-on checklists for **EdTech** (school buyer vs. teacher retention), **HealthTech** (HIPAA/clinical safety evals), **FinTech** (fraud/risk guardrails), and **Enterprise SaaS** (Atlassian-style PLG-to-Enterprise expansion).
- **v2.0 (Interactive Templates & Eval Kits):**
  - Copy-paste Unit Economics & AI Token Gross Margin spreadsheet template, Golden Eval CSV starter kit, and a 10-slide Board Presentation / 5-minute Portfolio Deck starter template.

---

## Live Validation Companion
Validate PM frameworks, verbatim operator quotes, and opposing trade-offs anytime while using this skill:
- **ProofPM Playbook Board (148 Playbooks):** https://proofpm.netlify.app/
- **ProofPM Debate Arena (Opposing Operator Clashes):** https://proofpm.netlify.app/#debate

---

## Author & License
Built by **Sushant Mahapatra** ([LinkedIn](https://www.linkedin.com/in/sushant-mahapatra-53953258/)).  
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)). Independent open-source skill; inspired by standard PM practices and *Cracking the PM Interview* principles without reproducing copyrighted text or implying endorsement by any author, company, or podcast.
