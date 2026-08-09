# GitHub Issues — Draft (paste manually)

`gh` isn't set up in this environment, so these are drafts to paste into GitHub by hand
(Issues → New issue). One per phase, milestone dated to the phase's anchor date, per the
README tracking tip: checkboxes give the at-a-glance view, issues give the history of
*why* something slipped.

---

## Issue: Phase 0 — APL5009 + NCA-GENL (weekend push)

**Milestone:** Phase 0 — due 2026-08-09
**Labels:** phase-0, credential

Anchor: at least one shareable credential URL pasted into the README status board
before Monday 2026-08-10 08:00.

### Tasks
- [ ] Work the Microsoft Learn path: *Protect Microsoft Foundry solutions by using Microsoft Defender for Cloud*
- [ ] Read the official APL-5009 study guide end to end, list every task verb it names
- [ ] Dry run in own Azure subscription (hub+project, Defender AI Workloads, CSPM, content-safety guardrail, managed identity, network restriction)
- [ ] Fill in `notes/apl5009-runbook.md` with the six click-paths
- [ ] Decision gate (Sat evening): register for NCA-GENL only if dry run was clean
- [ ] Sunday: launch and complete APL5009 (one attempt — 72h cooldown on relaunch)
- [ ] Capture credential link, update README status board
- [ ] *(Conditional)* Sit NCA-GENL if booked
- [ ] Open AI-103 Learn path for 30 min to plant the flag
- [ ] Update Resume lines section in README

**Why this matters:** APL5009 is the only Phase 0 item that's free, unproctored,
on-demand, and non-expiring — the one item in this phase that can actually be earned
in a weekend without scheduling risk.

---

## Issue: Phase 1 — AI-103 (Aug 10 → Sep 19)

**Milestone:** Phase 1 — due 2026-09-19
**Labels:** phase-1, credential, exam

Exam: Microsoft Certified: Azure AI Apps and Agents Developer Associate. $165, 120 min,
~40–60 questions, pass at 700/1000.

### Weeks
- [ ] Week 1 (Aug 10–16) — Foundry foundations
- [ ] Week 2 (Aug 17–23) — Plan & manage (RBAC, managed identity, Key Vault, networking)
- [ ] Week 3 (Aug 24–30) — RAG & grounding → **Lab A**
- [ ] Week 4 (Aug 31–Sep 6) — Agents → **Lab B**
- [ ] Week 5 (Sep 7–13) — Evaluation, safety, observability → **Lab C**; CV/text/info-extraction sweep
- [ ] Week 6 (Sep 14–19) — Practice and consolidate; re-drill weakest domain (see `notes/ai-103-weak-areas.md`)

### Admin
- [ ] Book the exam in Week 1
- [ ] Check Microsoft Learn events page for voucher campaigns
- [ ] Re-read the official study guide exam week

**Mid-point checkpoint:** Week 3 — re-assess the ~36hr budget vs. the realistic 40–60hr
prep window; decide whether to push two weeks to 8hrs/week.

---

## Issue: Phase 2 — Claude Certified Architect (blocked, tracked weekly)

**Milestone:** none — external dependency, no forced date
**Labels:** phase-2, blocked, credential

Not a task list that can be forced. Registration needs a company email on a domain
recognized in the Claude Partner Network.

### Tasks
- [ ] Mon Aug 10: email vendor management re: Claude Partner Network domain status
- [ ] Weekly: re-check partner status, log in `notes/partner-status.md`
- [ ] Once unblocked: download CCAR-F exam guide v1.0, sit within 4 weeks
- [ ] CCAR-P only after CCAR-F

**Note:** keep this issue open indefinitely and re-triage weekly rather than dating it —
per README, forcing a date here creates false failure since the blocker isn't in your
control.
