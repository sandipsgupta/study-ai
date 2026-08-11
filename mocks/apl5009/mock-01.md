# Mock 01 — APL5009

<!-- paste content here --># APL5009 — Mock Assessment

**Format:** simulates the real lab — email-style task briefs, timed, single session
**Time limit:** ⏱️ **45 minutes** (intermediate tier). Set a timer. Do not pause it.
**Environment:** your own Azure subscription (`rg-sandip.sengupta-0369`)
**Open book:** yes — same as the real thing. Docs and your runbook are allowed.
**Goal:** find out where you're slow *before* the 72-hour clock is real.

> **How the real lab differs:** it provisions a fresh environment with pre-seeded
> resources you've never seen, and tasks arrive as emails inside the lab UI. Names,
> regions, and existing config will all be unfamiliar. This mock can't reproduce that
> disorientation — so treat your mock time as a *best case* and aim to finish with
> margin.

---

## Before you start the timer

- [ ] Timer ready (phone, 45:00 countdown)
- [ ] Azure portal open, logged in, correct subscription selected
- [ ] Foundry portal open in a second tab
- [ ] Runbook (`apl5009-lab-explore.md`) open — you're allowed it, use it
- [ ] Third-party cookies enabled in this browser (real lab requires it)
- [ ] Note your start time: `__________`

**Reset first if you did the exploration lab:** delete `cf-apl5009-test`,
`bl-apl5009-test`, and the diagnostic setting, and turn Defender plans off. Starting
from a clean slate is the point.

---

# 📧 Lab Inbox

*Read each message, perform the task, move on. Don't over-polish — partial credit is
per-task, and an unfinished task 12 costs more than an imperfect task 3.*

---

### 📧 Message 1 — From: Priya Raghavan, Cloud Security Lead

> Subject: **Baseline posture visibility for our AI estate**
>
> We're onboarding AI workloads and have no posture visibility today. Please enable
> the Defender for Cloud capability that continuously assesses configuration state
> across our subscription — the one that gives us attack path analysis and agentless
> scanning, not just the free baseline.
>
> Subscription scope is fine. Don't enable anything beyond what's asked.

**Task:** _______________________________________________

⏱️ Target: 3 min · Actual: ______

---

### 📧 Message 2 — From: Priya Raghavan, Cloud Security Lead

> Subject: **RE: Baseline posture visibility — follow-up**
>
> Posture assessment alone won't catch active misuse of our generative AI endpoints.
> We need runtime threat detection specifically for AI workloads — prompt injection
> attempts, model abuse, that class of thing.
>
> Please enable the appropriate workload protection plan. Note the pricing on the plan
> row before you save; finance will ask.

**Task:** _______________________________________________
**Pricing noted:** ______________

⏱️ Target: 3 min · Actual: ______

---

### 📧 Message 3 — From: Marcus Bell, Compliance

> Subject: **Which security standard are we assessed against?**
>
> Audit is asking which security policy standard is currently assigned to the
> subscription by default. Please confirm where this is configured and tell me the
> name of the default assigned standard.
>
> Also — if we needed to exempt a specific recommendation, where would that be done?

**Default standard name:** _______________________________________________
**Where exemptions are configured:** _______________________________________________

⏱️ Target: 4 min · Actual: ______

---

### 📧 Message 4 — From: Dev Team Lead

> Subject: **Need a model endpoint for the fraud triage prototype**
>
> Can you deploy a chat model into our Foundry project so we can start prototyping?
> Smallest/cheapest option is fine — this is prototype traffic only.
>
> Name it `mock-deploy-01`.

**Task:** _______________________________________________
**Model chosen:** ______________
**Default content filter applied at deploy:** ______________

⏱️ Target: 4 min · Actual: ______

---

### 📧 Message 5 — From: Priya Raghavan, Cloud Security Lead

> Subject: **Stricter filtering on the prototype deployment**
>
> The default filter isn't sufficient for a financial services context. Please create
> a new content filter named `cf-mock-01` with the **violence** category set to block
> at **low severity and above** on input.
>
> Leave output thresholds at default for now. Apply it to `mock-deploy-01`.

**Task:** _______________________________________________

⏱️ Target: 5 min · Actual: ______

> 🪤 **Trap check:** "block at low severity and above" — is that a *stricter* or
> *looser* setting than the default medium? If you hesitated, that's the exact
> confusion the real lab may probe.

---

### 📧 Message 6 — From: Legal & Brand

> Subject: **Terms we cannot allow in model output**
>
> There are three internal codenames that must never appear in prototype output.
> Please create a blocklist named `bl-mock-01` containing:
>
> - `projectnightfall`
> - `zzqflarn`
> - `frobnitz9`
>
> Make sure this is actually enforced on the prototype deployment, not just created.

**Task:** _______________________________________________
**The three links in the chain you configured:**
1. ______________ → 2. ______________ → 3. ______________

⏱️ Target: 5 min · Actual: ______

> 🪤 **Trap check:** "not just created" is the whole task. A blocklist that isn't
> attached to a filter that isn't applied to a deployment enforces nothing.

---

### 📧 Message 7 — From: Legal & Brand

> Subject: **RE: Terms — please confirm it works**
>
> Before we sign off, demonstrate the blocklist is actually intercepting. Send a test
> request containing one of the blocked terms and confirm the response is blocked.
>
> Tell me what the blocked response looks like — we need to know what our users
> would experience.

**Where you tested:** _______________________________________________
**What the blocked response looked like:** _______________________________________________
**Was the block on input or output?** ______________

⏱️ Target: 4 min · Actual: ______

---

### 📧 Message 8 — From: Platform Operations

> Subject: **We have no logs from the Foundry resource**
>
> Nothing from the Foundry resource is reaching our central logging. Please configure
> diagnostic logging on the Foundry resource and send it to a Log Analytics workspace.
>
> Create the workspace if one doesn't exist. Name the diagnostic setting `diag-mock-01`.

**Task:** _______________________________________________
**Log categories available:** _______________________________________________
**Where this is configured (portal path):** _______________________________________________

⏱️ Target: 5 min · Actual: ______

> 🪤 **Trap check:** this is *not* in the Foundry project blade. If you spent more than
> 60 seconds hunting, that's a runbook gap — write the path down.

---

### 📧 Message 9 — From: Ravi Menon, New Team Member

> Subject: **Access request for the prototype project**
>
> I'm joining the fraud triage prototype and need access to build and develop inside
> the project — but I shouldn't be able to deploy models, assign roles, or create
> connections. Least privilege please.
>
> Which role should I get, and where would you assign it?

**Role name:** ______________
**Where assigned (resource level or project level?):** ______________
**Why not one of the other roles:** _______________________________________________

⏱️ Target: 3 min · Actual: ______

---

### 📧 Message 10 — From: Priya Raghavan, Cloud Security Lead

> Subject: **What is Defender telling us?**
>
> Now that the plans have been on for a bit — check Recommendations and tell me the
> top security recommendations affecting our AI resources.
>
> Also confirm: what's our current Secure Score, and did it change after our config
> work today?

**Top AI-related recommendations:** _______________________________________________
**Secure Score:** ______________

⏱️ Target: 4 min · Actual: ______

> ⚠️ Recommendations can take 30+ min to populate. If empty, note that as the answer —
> knowing the latency *is* the knowledge.

---

### 📧 Message 11 — From: Marcus Bell, Compliance

> Subject: **Inventory of AI resources**
>
> For the audit, I need to know where in Defender for Cloud I can see a consolidated
> view of our AI resources and their security posture. Point me to the right place.

**Portal path:** _______________________________________________

⏱️ Target: 2 min · Actual: ______

---

### 📧 Message 12 — From: Finance

> Subject: **⚠️ Shut it down**
>
> Prototype phase is over for now. Please disable the paid Defender plans you enabled
> earlier so we stop incurring charges. Confirm both show as off.

**Task:** _______________________________________________

⏱️ Target: 2 min · Actual: ______

> This one isn't in the real lab — but doing it here builds the habit so you don't
> leave your own subscription burning credit.

---

# 🛑 Stop the timer

**Total time:** ______ / 45:00
**Tasks completed:** ______ / 12

---

## Scoring

Give yourself 1 point per task fully completed as specified.

| Score | Read |
|---|---|
| 11–12 | Ready. Book it. |
| 9–10 | Ready, but review the misses first — likely a navigation gap, not knowledge. |
| 7–8 | One more pass. Identify *which* tasks ran long and fix those click-paths. |
| < 7 | Don't launch yet. The 72-hour cooldown makes a premature attempt expensive. |

**Time is the real signal, not score.** If you scored 12/12 but took 60 minutes, you
would have failed the real thing. Go back to whichever tasks ran over target and write
tighter click-paths.

---

## Debrief — fill this in, it's the actual value

**Tasks that ran over target time:**

_______________________________________________

**Anything I had to look up rather than knowing where it was:**

_______________________________________________

**Navigation paths to add to the runbook:**

_______________________________________________

**Concepts I fumbled (vs. just navigation):**

_______________________________________________

**Am I ready to launch the real assessment? (be honest)**  ☐ Yes  ☐ Not yet

---

## Coverage check — mock vs. the nine official tasks

| Official task | Mock message |
|---|---|
| Configure Defender CSPM for AI services | 1 |
| Configure cloud workload protection plans for an AI solution | 2 |
| Implement security policies for AI services | 3 |
| Configure content filters | 5 |
| Create blocklists to prevent specific items | 6 |
| Validate content filters | 7 |
| Manage users and roles in Microsoft Foundry | 9 |
| Set up a connected resource in Microsoft Foundry | *(not covered — see below)* |
| Configure diagnostic settings for Microsoft Foundry | 8 |

**Gap:** "set up a connected resource" isn't exercised here because your project already
has one. Before the real attempt, practise **adding a new connection** — an Azure AI
Search or Storage connection to the Foundry project — since the real lab may ask you to
create one rather than inspect an existing one. Add it as a 13th task if you rerun this.

---

## Reminders for the real thing

- ✅ Third-party cookies enabled — the lab won't load without them
- ✅ MFA ready on your Microsoft account
- ✅ One sitting, no save/resume — block the full window
- ✅ Open book: runbook open in another tab is legitimate and expected
- ✅ Tasks arrive as emails *inside* the lab UI — read all of them early to sequence
- ✅ Any tool allowed unless stated — CloudShell/CLI may be faster than portal clicks
- ⏱️ Additional time can be requested, but it's limited — don't plan around it
- 🔴 Launching = attempting. 72-hour lockout on exit.
