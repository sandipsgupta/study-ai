# AI Credentials Plan — 2026

**Owner:** Sandip
**Started:** 2026-08-08
**Anchor date:** AI-103 exam — **Sat 2026-09-19**

> **Why this plan exists:** the goal is not learning — it's a verifiable tag plus a
> portfolio artifact, on a deadline. Every task below should either produce a
> credential link or produce something showable. If a task does neither, cut it.

---

## Status board

| # | Credential | Cost | Format | Target | Status | Evidence |
|---|---|---|---|---|---|---|
| 0a | Microsoft Applied Skills: Secure AI solutions in the cloud (APL5009) | $0 | Interactive lab, unproctored, on-demand | 2026-08-09 | ⬜ Not started | All 3 module badges earned 2026-08-09/10; graded lab not yet attempted |
| 0b | NVIDIA-Certified Associate: Generative AI and LLMs (NCA-GENL) | ~$125 | 50–60 Q / 60 min, online proctored, closed book | 2026-08-09 | ⬜ Not started | _link when earned_ |
| 1 | Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103) | $165 | 40–60 Q / 120 min, Pearson VUE | 2026-09-19 | ⬜ Not started | _link when earned_ |
| 2a | Claude Certified Architect — Foundations (CCAR-F) | $125 | 120 min, Pearson VUE | TBD | 🔒 Blocked (external) | — |
| 2b | Claude Certified Architect — Professional (CCAR-P) | $175 | 120 min, Pearson VUE | TBD | 🔒 Blocked (external) | — |
| 3a | Databricks Certified Generative AI Engineer Associate | $200 | 45 Q / 90 min, online proctored | Deferred | ⏸ Parked | — |
| 3b | IAPP AIGP (AI Governance Professional) | $649–799 | 100 Q / 180 min | Deferred | ⏸ Parked — funded ask | — |

**Legend:** ⬜ not started · 🟨 in progress · ✅ earned · 🔒 blocked by external dependency · ⏸ deliberately parked

### Training — non-proctored, tracked separately

These are course-completion certificates, **not** certifications. No proctoring, no
standardized passing bar, no Credly badge. They do not go in the credentials block of a
resume. They are tracked here because they are real capability and because the Anthropic
Academy courses are the recommended free prep for CCAR-F — meaning this is the only part
of Phase 2 that isn't blocked.

| Course | Source | Status |
|---|---|---|
| Introduction to MCP | Anthropic Academy (Skilljar) | ✅ Complete |
| Advanced MCP | Anthropic Academy (Skilljar) | 🟨 In progress |
| Claude Code in Action | Anthropic Academy | ⬜ Not started |
| Building with the Claude API | Anthropic Academy | ⬜ Not started |

**How this gets used:** as a capability claim backed by a shipped artifact, not as a
credential line. See the supporting narrative line in *Resume lines* below.

---

## Phase 0 — This weekend (Aug 8–9) · budget 5–10 hrs

### ⚠️ Read this first

The APL5009 lab has a **72-hour relaunch cooldown**. One attempt, then a three-day
lockout. That is the single reason prep and attempt are on different days below.
**Do not open the lab on Saturday to "look around."** Opening it *is* the attempt.

### Saturday — prep only, lab stays closed (4–5 hrs)

**Official scope (from the APL-5009 study guide, updated 2026-02-18) — nine tasks, three
modules. Anything outside this list is out of scope. Notably *not* measured: managed
identity, private endpoints, network isolation. Those belong to the SC-5009
instructor-led course, which adds Entra coverage beyond the assessment.**

Read the three supporting modules (~2 hrs):

- [x] *Protect AI workloads with Microsoft Defender for Cloud*
- [x] *Configure and manage guardrails in Microsoft Foundry*
- [x] *Secure Microsoft Foundry environments*

Dry run each of the nine measured tasks (~2–3 hrs). This is the part that matters:

**Group 1 — Defender for Cloud**
- [ ] Configure Defender CSPM for AI services
- [ ] Configure cloud workload protection plans for an AI solution
- [ ] Implement security policies for AI services

**Group 2 — Foundry guardrails**
- [ ] Configure content filters
- [ ] Create blocklists to prevent specific items
- [ ] Validate content filters (test that a blocked term is actually blocked)

**Group 3 — Foundry environment**
- [x] Manage users and roles in Microsoft Foundry
- [x] Set up a connected resource in Microsoft Foundry
- [ ] Configure diagnostic settings for Microsoft Foundry

- [ ] Write down the click-path for all nine in `notes/apl5009-runbook.md`

> **Environment note:** Foundry resource landed in auto-generated resource group
> `rg-sandip.sengupta-0369` (quick-start flow) rather than the planned
> `rg-apl5009-prep` — functionally equivalent, name mismatch only, no action needed.

> 💸 **Cost warning:** Defender for Cloud workload protection plans are paid and bill per
> resource. If rehearsing in a personal subscription, note what you enable and **turn it
> off Sunday after the lab.** Set a budget alert first.
- [ ] **Decision gate (Sat evening):** if the dry run went clean and there's energy left → register for NCA-GENL and check Sunday slot availability on **NVIDIA Certiverse** (note: it is no longer on Pearson VUE — old registrations are void). If the dry run was rough → skip 0b, no guilt, it's a Phase 3 backup.

### Module quiz scores

| Module | Score | Date |
|---|---|---|
| Secure Microsoft Foundry environments | 100% (all correct) | 2026-08-09 |
| Configure and manage guardrails in Microsoft Foundry | Passed | 2026-08-09 |
| Protect AI workloads with Microsoft Defender for Cloud | Passed | 2026-08-10 |

> All three module badges earned — reading phase complete. Microsoft Learn XP/levels
> are cosmetic gamification and carry no weight toward the APL5009 credential; only
> the graded lab does.

### Sunday — attempt day (2–4 hrs)

- [ ] **Morning, rested, coffee, no distractions:** launch and complete APL5009
- [ ] Capture the credential link from Microsoft Learn profile → Credentials → Applied Skills
- [ ] Update the status board above
- [ ] *(Conditional)* Sit NCA-GENL if a slot was booked Saturday
- [ ] Open the AI-103 Microsoft Learn path — 30 min only, just to plant the flag
- [ ] Update the **Resume lines** section below

### Definition of done for Phase 0

At least one shareable credential URL pasted into the status board before Monday 08:00.

**Reading: complete. Hands-on dry run: see notes/apl5009-lab-explore.md — the
nine-task coverage map there is the actual readiness gate, not module completion.**

---

## Phase 1 — AI-103 · Aug 10 → Sep 19 · ~6 hrs/week

**Exam:** Microsoft Certified: Azure AI Apps and Agents Developer Associate
**Cost:** $165 · 120 minutes · ~40–60 questions · pass at 700/1000 scaled
**Renewal:** 12 months, free non-proctored assessment on Microsoft Learn
**Open-book note:** Microsoft Learn documentation is available during the exam. The
clock keeps running — treat it as a safety net for a parameter name, not a study strategy.

### Domain weights (per the official study guide)

| Domain | Weight | Attention |
|---|---|---|
| Implement generative AI and agentic solutions | 30–35% | 🔴 Primary |
| Plan and manage an Azure AI solution | 25–30% | 🔴 Primary |
| Implement computer vision solutions | 10–15% | 🟡 Weakest area — budget extra |
| Implement text analysis solutions | 10–15% | 🟢 |
| Implement information extraction solutions | 10–15% | 🟡 |

> **Reality check on the budget:** 6 weeks × 6 hrs = ~36 hrs. Typical prep for someone
> with practical Azure dev experience runs 40–60 hrs. This is at the *low* end.
> Either push two weeks to 8 hrs, or accept that weeks 5–6 get tight. Decide by Week 3,
> not Week 6.

### Week-by-week

- [ ] **Week 1 (Aug 10–16) — Foundry foundations.** Hubs, projects, model catalog, model selection (LLM vs SLM vs multimodal). Deploy one model, call it from the Python SDK on the Mac.
- [ ] **Week 2 (Aug 17–23) — Plan & manage.** RBAC, managed identity, Key Vault, private networking, keyless credentials, cost and quota. *Overlaps heavily with APL5009 — this week should feel like revision.*
- [ ] **Week 3 (Aug 24–30) — RAG & grounding.** Azure AI Search, vector stores, semantic ranking, chunking strategy. **→ Portfolio Lab A.** *Mid-point checkpoint: re-assess the hours budget.*
- [ ] **Week 4 (Aug 31–Sep 6) — Agents.** Foundry Agent Service, tool calling, memory, multi-agent orchestration. **→ Portfolio Lab B.**
- [ ] **Week 5 (Sep 7–13) — Evaluation, safety, observability.** Groundedness / relevance / safety evals, Content Safety filters, tracing in Application Insights. **→ Portfolio Lab C.** Then the CV + text + information-extraction domains in one sweep.
- [ ] **Week 6 (Sep 14–19) — Practice and consolidate.** Full-length practice sets, review every miss, re-drill the weakest domain. **Exam Sat Sep 19.**

### Portfolio labs — map exam prep onto real work

These are the artifacts that matter more than the badge in a Principal interview.

- [ ] **Lab A — Triage router.** Reimplement the VR Agent three-way triage (auto-fix / guidance-only / external dependency) as a Foundry-hosted classifier with a documented eval set. *Exercises: RAG, grounding, structured output.*
- [ ] **Lab B — Guardrails advisor.** Rebuild the AI Guardrails & Governance Copilot as a Foundry agent with retrieval over design-standard docs. *Exercises: agent service, tool calling, knowledge integration.*
- [ ] **Lab C — Eval harness.** Groundedness and safety scoring over Lab A + B outputs, traced in Application Insights, with a written failure-mode analysis. *Exercises: evaluation, observability, responsible AI.*

### Admin

- [ ] Book the exam in week 1 — a booked date beats good intentions
- [ ] Check Microsoft Learn events page for voucher campaigns before paying full price
- [ ] Re-read the official study guide the week of the exam (objectives do change)

---

## Phase 2 — Claude Certified Architect · 🔒 blocked by external dependency

**This is not a task list you can force.** Registration requires a company email on a
domain recognized in the Claude Partner Network — personal email will not work. Track
it as a dependency, check it weekly, and do not let it make you feel behind.

- [ ] **Mon Aug 10:** email vendor management — is the bank in the Claude Partner Network, and can the email domain be added to the partner record? (Joining starts free at the Registered level; certifications belong to the individual, not the firm.)
- [ ] Weekly: re-check partner status (append result + date below)
- [ ] Once unblocked: download the CCAR-F exam guide v1.0, sit within 4 weeks
- [ ] CCAR-P only after CCAR-F, and only with current hands-on depth

**Framing for the vendor-management ask:** Claude Code is rolling out here soon. Being
certified *before* the tooling lands is the whole point — it makes the internal Claude
enablement story have a named owner.

**Exam mechanics (both tiers):** 120 min, multiple-choice/multiple-response, pass at 720
on a 100–1000 scale, Pearson VUE, Credly badge, 12-month validity with free on-time
renewal. Retakes after 14 / 30 / 90-day waits, up to four attempts per rolling 12 months.
Best prep is free — the exam guide blueprint plus the public Anthropic Academy courses.

### Partner status log

| Date | Checked with | Result |
|---|---|---|
| | | |

---

## Phase 3 — Parked on purpose

Not "someday" — parked with a named trigger.

- **Databricks Certified Generative AI Engineer Associate** ($200) — **trigger:** the bank's Databricks work reaches a real production workload. Covers design, data prep, app development, deployment, governance, evaluation/monitoring. Renew every 2 years.
- **IAPP AIGP** ($799, or $649 with membership) — **trigger:** a training-budget cycle. This is the genuine regulated-finance differentiator (EU AI Act, NIST AI RMF, model governance) but it's policy-heavy, not hands-on, and too expensive as a personal spend. The Body of Knowledge is a free download — read it regardless.
- **AWS** (AI Practitioner ~$100 / ML Engineer Associate $150 / GenAI Developer Professional $300) — **trigger:** Bedrock work becomes a primary responsibility rather than a parallel track.
- **NCA-GENL** — falls here if it doesn't happen in Phase 0.

---

## Resume lines

Paste-ready. Update as each phase completes. Precision matters — a sharp reviewer will
notice "certification" used for a credential that isn't one.

**After Phase 0:**
> Microsoft Applied Skills: Secure AI solutions in the cloud — Microsoft Learn credential, Aug 2026
> Microsoft AI-103 (Azure AI Apps and Agents Developer Associate) — in progress, exam booked 19 Sep 2026

**After Phase 1:**
> Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103), Sep 2026

**Supporting line — use this one in the application narrative, not the credential list:**
> Designed and shipped an LLM-orchestrated SAST remediation platform and a RAG-based AI
> governance pre-review advisor; formalized the underlying Azure AI Foundry, agentic
> orchestration, and responsible-AI competencies through AI-103 certification.

**Emerging-tech differentiator line:**
> Built a working CLI-based MCP integration prototype and completed Anthropic's MCP
> course track; positioned to lead MCP transport design as Claude Code rolls out.

---

## Decision log

Why the plan looks like this, so it doesn't get re-litigated in week 4.

| Decision | Rationale |
|---|---|
| **AI-103, not AI-102** | AI-102 and the Azure AI Engineer Associate certification retired 30 Jun 2026. Anyone still listing AI-102 is holding a credential that can no longer be earned. AI-103 is its successor and is Foundry/agent-centric. |
| **APL5009 as the weekend target** | Only credible option that is free, unproctored, on-demand, lab-based, and non-expiring — the only one that can be *earned* in a weekend without scheduling risk. Also maps directly to existing guardrails work. |
| **NCA-GENL included but gated** | Closed-book, same-day sit, real fail risk. Included at explicit request, but behind a Saturday-evening decision gate so a bad dry run doesn't cost Sunday. |
| **Azure first, not AWS/Databricks** | The bank is an Azure shop; Bedrock, Snowflake, and Databricks work is progressing but slower. Credentials convert to internal credibility fastest where the platform actually is. |
| **AIGP deferred** | Strongest regulated-finance differentiator, but $649–799 and policy-heavy. Correct as a funded ask in a budget cycle, wrong as a personal spend competing with AI-103. |
| **Anthropic track not on the critical path** | Partner-gated registration means the timeline isn't controllable. Making it a dated task would create false failure. |
| **Portfolio labs mapped to real work** | For a Principal role the badge is the ticket, not the argument. The artifacts are the argument. |

---

## Resources

### Phase 0a — APL5009 (all free)

- Credential page — https://learn.microsoft.com/en-us/credentials/applied-skills/secure-ai-solutions-in-the-cloud/
- **Official study guide (start here)** — https://learn.microsoft.com/en-us/credentials/applied-skills/resources/study-guides/apl-5009
- Prep learning path — search Microsoft Learn for *"Protect Microsoft Foundry solutions by using Microsoft Defender for Cloud"*
- Instructor-led course outline SC-5009 (useful as a topic checklist even if not taking it) — https://learn.microsoft.com/en-us/training/courses/sc-5009

### Phase 0b — NCA-GENL

- Exam page + free blueprint — https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-associate/
- Proctoring: **NVIDIA Certiverse** (account required). Legacy Pearson VUE registrations are void.
- NVIDIA does not sell official practice tests — the blueprint, course quizzes, and labs are the prep. Self-paced DLI courses aligned to the exam are listed on the exam page itself (roughly $30–90; the cloud GPU lab is included in the course price).

### Phase 1 — AI-103 (all free)

- **Official study guide** — https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103
- Certification page — https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-apps-and-agents-developer-associate/
- Exam page / booking — https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-103
- Official course outline AI-103T00 — https://learn.microsoft.com/en-us/training/courses/ai-103t00
- Learning paths:
  - Agents — https://learn.microsoft.com/en-us/training/paths/develop-ai-agents-azure/
  - NLP / text — https://learn.microsoft.com/en-us/training/paths/develop-natural-language-solutions-azure/
  - Computer vision — https://learn.microsoft.com/en-us/training/paths/extract-insights-visual-data-azure/
- Scoring — https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports
- Retake policy — https://learn.microsoft.com/en-us/credentials/support/retake-policy
- **Voucher hunting:** check the Microsoft Learn events page and Virtual Training Days before paying $165. Free/discounted vouchers are common after a new exam goes GA.

> ⚠️ **Practice-test gap.** Microsoft's official practice assessment for AI-103 was not
> yet published as of mid-2026 (they typically appear within ~8 weeks of an exam leaving
> beta). Re-check the practice assessments page in Week 5. If it's still missing, buy one
> third-party question bank for Week 6 — this is the one paid item worth breaking the
> minimal-subscription rule for, and only on sale.

### Phase 2 — Anthropic

- Program overview — https://www.pearsonvue.com/us/en/anthropic.html
- Certification FAQ (eligibility, pricing, retakes) — https://anthropic-partners.skilljar.com/page/faq-certifications
- **Free Anthropic Academy courses** — https://www.anthropic.com/learn — 20+ courses (Claude Code in Action, Intro to MCP, Building with the Claude API). Free completion certificates. These are the best prep for CCAR-F *and* usable now while Phase 2 is blocked. Not the same thing as the proctored credential — don't conflate them on a resume.

### Phase 3

- IAPP AIGP — https://iapp.org/certify/aigp — the Body of Knowledge is a free download, worth reading regardless of whether the exam ever happens
- Databricks + AWS — official certification pages

---

## Corporate Pluralsight — how to actually use it

Pluralsight lists an **AI-103: Developing AI Apps and Agents on Azure** course, but it
sits under *Professional Services* (instructor-led delivery), which is usually a separate
paid engagement rather than part of a standard corporate skills-library seat:
https://www.pluralsight.com/professional-services/data-machine-learning/ai-103--developing-ai-apps-and-agents-on-azure

**Check the on-demand library first, but expect staleness.** AI-103 only went GA
2026-06-30. Most Azure AI content in on-demand catalogs is still AI-102-era — heavy on
classic Cognitive Services, light on Foundry, agents, and Content Understanding. That
older material is *not useless*: the computer vision, text analysis, and information
extraction domains are 30–45% of AI-103 combined and haven't changed much. Use
Pluralsight for those three. Use Microsoft Learn for Foundry, agents, and planning —
the two domains that are 55–65% of the exam and where old content will actively mislead.

**The genuinely valuable part:** if Pluralsight/A Cloud Guru **cloud sandboxes** are in
the corporate seat, use them for lab work instead of a personal Azure subscription.
Caveat — verify the sandbox can provision Foundry and enable Defender for Cloud plans
before relying on it for APL5009 prep; sandbox environments often restrict exactly those
resource types. Test this Saturday morning, not Sunday.

---

## YouTube

Low expectations here, deliberately. AI-103 is ~5 weeks past GA, so most videos tagged
"AI-103" are re-labelled AI-102 content — which is the stale half. Rather than chase
channels:

- **Microsoft's own channels** (Microsoft Developer, Microsoft Azure) — Build 2026
  Foundry and agent-service sessions are the closest thing to authoritative video
- **Microsoft Virtual Training Days** — free, live, occasionally bundled with exam
  discount vouchers; check the Microsoft Learn events page
- For NCA-GENL, transformer/attention explainer videos are genuinely good and evergreen —
  the underlying material hasn't moved in years

Rule of thumb: if a video doesn't say **Foundry**, it's teaching the retired exam.

---

## Verify before acting

Certification programs are in an unusually active transition through 2026 — exams
retire, prices move, and proctoring platforms change (NCA-GENL moved off Pearson VUE
mid-year; AI-102 retired outright). **Re-check the official page the week you act, not
the week you plan.** Everything above was accurate as of 2026-08-08.

---

## Repo ground rules

**1. This repo is PRIVATE.** Not a preference — a requirement. This file names internal
initiatives (the SAST remediation platform, the governance advisor agent), an internal
role opening, and an employer's platform roadmap. On a public repo that is internal
information on the open internet, indexed and permanent. Set visibility at creation;
flipping it later doesn't unpublish anything already crawled.

**2. Synthetic data only in `labs/`.** No production data, no customer records, no real
scan findings, no ticket exports — not even redacted. Generate representative fixtures
instead. Same rule already applied to the cohort labs; it applies here too.

**3. No secrets, ever.** Azure endpoints, API keys, connection strings, subscription IDs,
tenant IDs, resource names that reveal internal topology. Use `.env` (gitignored) and
commit a `.env.example` with empty values. Enable GitHub secret scanning and push
protection on the repo — it's free on private repos and catches the one time you forget.

**4. If this ever needs to be shown externally,** don't retro-scrub — fork a public
version with generic aliases ("Platform A", "Agent B") and keep this one as the working
copy. Scrubbing git history is far harder than starting clean.

---

## Suggested repo layout

```
ai-credentials-2026/                 # PRIVATE
├── README.md                        # this file — the plan and the status board
├── .gitignore
├── .env.example                     # empty placeholders only
├── notes/
│   ├── .gitkeep
│   ├── apl5009-runbook.md           # click-paths from the Saturday dry run
│   ├── ai-103-weak-areas.md         # running list of missed practice questions
│   └── partner-status.md            # Phase 2 dependency log, if it outgrows the table
└── labs/
    ├── .gitkeep
    ├── lab-a-triage-router/         # synthetic fixtures only
    ├── lab-b-guardrails-advisor/
    └── lab-c-eval-harness/
```

> Git doesn't track empty directories — the `.gitkeep` files are what make `notes/` and
> `labs/` survive the first push.

**Tracking tip:** one GitHub Issue per phase, with milestones dated to the anchor dates
above. The checkboxes here give the at-a-glance view; the Issues give the history of
*why* something slipped.