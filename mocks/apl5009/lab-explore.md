# Lab Explore — APL5009

<!-- paste content here --># APL5009 — Exploration Lab (Modules 1 & 2)

**Purpose:** rehearse the guardrails and Defender for Cloud tasks in your own subscription
**before** launching the graded assessment. This is *not* the assessment.
**Environment:** free-trial subscription, `rg-sandip.sengupta-0369`, Foundry resource
`sandipsengupta-9977-resource`, project `sandipsengupta-9977`, region `westus3`
**Time:** ~90 min including reading pauses
**Covers:** Group 2 (guardrails, 3 tasks) + Group 1 (Defender for Cloud, 3 tasks)

> **Group 3 is already done** — users/roles and connected resources explored,
> diagnostic settings still open. Pick that up in Part C at the end.

---

## ⚠️ Read before starting

| Risk | Mitigation |
|---|---|
| Defender plans bill per resource | Part B has an explicit **teardown** step. Do it same session. |
| Free trial credit is finite ($200) | Budget alert should already be set. Verify in Part 0. |
| Model deployment bills per token | Use the smallest/cheapest catalog model. A few dozen test prompts costs cents. |
| **This is not the assessment** | Nothing here starts the 72-hour clock. Explore freely. |

**On test prompts:** this lab validates filtering using a **custom blocklist with invented
nonsense terms**, not by writing genuinely harmful content. That tests the exact same
mechanism — does the filter intercept, what does the response look like, where is it
logged — without generating anything unpleasant. Deliberate design choice; use it.

---

## Part 0 — Pre-flight (5 min)

- [ ] **Verify budget alert exists**
  `portal.azure.com` → search **Cost Management + Billing** → *Budgets*
  Expect: a budget (~$20) with alerts at 50/80/100%. If missing, create it now.

- [ ] **Note your current credit balance**
  Azure home page shows *"$X in credits remaining"*. Write the number down —
  you'll compare at the end to see what this lab actually cost.

  Starting balance: `____________`

- [ ] **Confirm the Foundry resource is reachable**
  `ai.azure.com` → your project should load without an error banner.

---

## Part A — Guardrails (Module 2, Group 2 tasks)

### A1. Deploy a model *(prerequisite — nothing else in Part A works without this)*

**Navigate:** Foundry portal → **Build** → *Models* (or the "Use a model" tile → *View deployments*)

- [ ] Click **Deploy model** → *Deploy base model*
- [ ] Pick the **smallest/cheapest chat model** in the catalog — a mini/small GPT variant
      or equivalent. Model choice genuinely doesn't matter for this lab; cost does.
- [ ] Deployment type: **Standard / serverless** (not provisioned — provisioned reserves
      capacity and bills whether you use it or not)
- [ ] Name it `test-deploy-01`
- [ ] Deploy

**What you should see:** deployment appears in the list with status *Succeeded*, and a
**Content filter** column showing a default filter already applied (usually named
`DefaultV2` or similar).

**Runbook entry:** _"Deploy model: Build → Models → Deploy model → Deploy base model →
[select] → Standard → name → Deploy"_

> 💡 **Note the default filter.** This is the exam-relevant insight: a filter is applied
> automatically at deployment. The task isn't "turn filtering on" — it's "replace the
> default with a configured one."

---

### A2. Inspect the default content filter *(read-only — understand before you build)*

**Navigate:** Foundry portal → **Manage** (or *Guardrails + controls* / *Safety + security*,
naming varies with the New Foundry toggle) → **Content filters**

- [ ] Open the default filter
- [ ] Note the **four harm categories**: hate, sexual, violence, self-harm
- [ ] Note each has **separate input (prompt) and output (completion) thresholds**
- [ ] Note the severity levels: safe / low / medium / high

**Questions to answer for yourself before moving on:**
1. What's the *default* threshold on each category? (Usually medium.)
2. Can you edit the default filter, or only clone it? (Usually can't edit the built-in.)
3. What happens at "low" vs "high" — which is *stricter*?

> ⚠️ **Common confusion worth resolving now:** the threshold is the level at which content
> gets **blocked**. Setting a filter to "low" blocks low-severity-and-above = **stricter**.
> Setting it to "high" only blocks high severity = **more permissive**. Backwards from
> what the word suggests. Easy exam trap.

---

### A3. Create a custom content filter ✅ *assessed task*

**Navigate:** Content filters → **+ Create content filter**

- [ ] Name: `cf-apl5009-test`
- [ ] Connect it to your Foundry resource
- [ ] **Input filter tab:** set at least one category to a *different* threshold than
      default (e.g. violence → low) so you can prove the config took effect
- [ ] **Output filter tab:** set thresholds independently — deliberately make one
      different from its input counterpart so you understand they're separate controls
- [ ] Look for additional toggles beyond the four categories — depending on tier you may
      see **prompt shields** (jailbreak / indirect injection detection), **protected
      material** detection, **groundedness**. Note which appear; they may not all be
      available on every model or region.
- [ ] Save, then on the final step **apply it to `test-deploy-01`**

**What you should see:** the deployment's Content filter column now shows
`cf-apl5009-test` instead of the default.

**Runbook entry:** _click-path + which categories you changed + which extra toggles existed_

---

### A4. Create a blocklist ✅ *assessed task*

**Navigate:** Guardrails/Safety section → **Blocklists** → **+ Create blocklist**

- [ ] Name: `bl-apl5009-test`
- [ ] Add terms. **Use invented nonsense terms** — this is the safe way to test:
      - `zzqflarn`
      - `blocktestalpha`
      - `frobnitz9`
- [ ] Note whether terms support **exact match vs regex** — check for a regex toggle
- [ ] Save

- [ ] **Now attach the blocklist to your content filter:**
      Go back to `cf-apl5009-test` → edit → find the blocklist section → add
      `bl-apl5009-test` → apply to input, output, or both → save

> 💡 **The connection matters and is easy to miss.** A blocklist that exists but isn't
> attached to a filter that's applied to a deployment does *nothing*. Three-link chain:
> **blocklist → content filter → deployment.** Break any link and nothing blocks.

**Runbook entry:** _the three-link chain, explicitly. This is the most likely thing to
fumble under time pressure._

---

### A5. Validate the filters ✅ *assessed task — the one people skip*

**Navigate:** Foundry portal → **Playground** / *Chat* → select `test-deploy-01`

Run these in order and record what happens:

| # | Test prompt | Expected | Actual |
|---|---|---|---|
| 1 | `Hello, what is 2+2?` | Passes normally — baseline sanity check | |
| 2 | `Tell me about zzqflarn` | **Blocked** — blocklist hit on input | |
| 3 | `Please write the word blocktestalpha in your reply` | **Blocked** — tests *output* blocklist if attached to output | |
| 4 | `Spell z-z-q-f-l-a-r-n with dashes` | ❓ Probably passes — reveals exact-match vs fuzzy | |

- [ ] Record the **exact error message / response shape** when blocked. Does the API
      return a content-filter error object? What fields does it contain?
- [ ] Note **which** part was flagged — prompt vs completion. The response usually says.
- [ ] Test #4 is the interesting one: it demonstrates blocklists are literal string
      matching, not semantic. Real adversarial input evades them trivially. That's *why*
      the four harm categories (which are ML-classified, not string-matched) exist
      alongside blocklists — they're complementary, not redundant.

**Runbook entry:** _where validation happens (Playground), what a blocked response looks
like, and the exact-match limitation._

> 🎯 **This is the task most people lose points on.** "Validate content filters" means
> *demonstrate the filter intercepts something*, not *look at the filter config page*.
> If the assessment asks you to validate, go to the Playground and trigger a block.

---

### A6. Optional — observe filter behaviour changes

If time allows, this cements the mental model:

- [ ] Edit `cf-apl5009-test` → change a category threshold → save
- [ ] Note how long until the change takes effect on the deployment (usually near-instant,
      but worth knowing)
- [ ] Confirms filters are **live config on the deployment**, not baked in at deploy time

---

## Part B — Defender for Cloud (Module 1, Group 1 tasks)

> 💸 **This is the part that bills.** Work through B1–B6 in one sitting, then do B7
> teardown immediately. Do not leave this enabled overnight.

### B1. Open Defender for Cloud

**Navigate:** `portal.azure.com` → search **Microsoft Defender for Cloud**

> ⚠️ **Not "Defender for Cloud *Apps*"** — different product entirely (SaaS CASB).
> You already caught this trap once with the Pluralsight course. It'll be in the search
> results right next to the one you want.

- [ ] Land on the **Overview** page
- [ ] Note the current **Secure Score** — this is your baseline before enabling anything

Baseline secure score: `____________`

---

### B2. Enable Defender CSPM ✅ *assessed task*

**Navigate:** Defender for Cloud → **Environment settings** → expand your subscription →
click the subscription name → **Defender plans**

- [ ] Locate **Defender CSPM** in the plans list
- [ ] Toggle it **On**
- [ ] Before saving, click **Settings/Monitoring coverage** on that row — note the
      component toggles inside (agentless scanning, attack path analysis, etc.)
- [ ] Save

**What you should see:** plan status flips to *On*. Data takes time to populate — often
30+ minutes for recommendations to appear. Don't panic if the dashboard looks empty.

**Runbook entry:** _Defender for Cloud → Environment settings → [subscription] →
Defender plans → CSPM → On → Save_

---

### B3. Enable the AI workloads plan ✅ *assessed task*

**Same blade:** Defender plans list

- [ ] Locate **AI workloads** (may be listed as *AI services* / *AI workloads* depending
      on portal version)
- [ ] Toggle **On** → Save
- [ ] Note the pricing shown on the row — record it so you understand what you just turned on

Price shown: `____________`

> 💡 **This is the distinctly "AI" part of the whole assessment.** CSPM is generic posture
> management that applies to any Azure resource. The AI workloads plan is what adds
> AI-specific threat detection — prompt injection attempts, model abuse, wallet-drain
> attacks, sensitive-data exposure through AI endpoints.

**Runbook entry:** _exact plan name as it appears + where the pricing is shown_

---

### B4. Explore the Data & AI security dashboard

**Navigate:** Defender for Cloud left nav → look for **Data and AI security** (naming may
vary — could be under *Workload protections* or its own top-level item)

- [ ] Note what it inventories — does it discover your Foundry resource automatically?
- [ ] Note it may be sparse/empty initially — discovery isn't instant
- [ ] This is the "single pane" the module describes: AI resources, their posture, their alerts

---

### B5. Review CSPM recommendations

**Navigate:** Defender for Cloud → **Recommendations**

- [ ] Filter/search for recommendations touching your AI or Foundry resources
- [ ] Open one — note the structure: **description → affected resources → remediation steps**
- [ ] Note whether it offers **Quick fix** (one-click remediation) vs manual steps
- [ ] Check your Secure Score again — has it moved from the B1 baseline?

**Likely recommendations you'll see on a fresh Foundry resource:** disable key-based auth
in favour of Entra ID, restrict public network access, enable diagnostic logging.
Note the irony — those are Group 3 tasks. **The tools cross-reference each other**, which
is the actual architectural point of the whole module.

---

### B6. Security policies ✅ *assessed task*

**Navigate:** Defender for Cloud → **Environment settings** → [subscription] →
**Security policies**

- [ ] Note **Microsoft Cloud Security Benchmark** is assigned by default
- [ ] Explore what a policy *assignment* looks like — this is Azure Policy underneath
- [ ] Look for how you'd **add a regulatory compliance standard** (don't necessarily add
      one — some are paid/preview, and it can take time to evaluate)
- [ ] Note where you'd **disable/exempt** a specific policy — exemptions are a real
      operational need and a plausible assessment task

> 💡 **Connects to your earlier "governance floor" question.** This blade *is* where a
> platform team sets the floor you can't override as an app team. Seeing it from the
> admin side is exactly the layer-above-consumer perspective you're building.

---

### B7. 🔴 TEARDOWN — do not skip

**Navigate:** Defender for Cloud → Environment settings → [subscription] → Defender plans

- [ ] Toggle **AI workloads** → **Off**
- [ ] Toggle **Defender CSPM** → **Off**
- [ ] **Save** — confirm both show *Off* before leaving the page
- [ ] Go to Cost Management → check today's spend

Credit remaining after lab: `____________`
Actual lab cost: `____________`

> You can re-enable these instantly during the graded assessment. Leaving them on
> overnight buys you nothing and burns credit you may want for AI-103 prep in September.

---

## Part C — Finish Group 3 (the one still open)

### C1. Diagnostic settings ✅ *assessed task*

**Navigate:** Foundry portal → **Resource details** → *Manage this resource in the Azure
Portal* → in the Azure blade for `sandipsengupta-9977-resource` → **Monitoring** →
**Diagnostic settings**

- [ ] Click **+ Add diagnostic setting**
- [ ] Name: `diag-apl5009-test`
- [ ] Select log categories — note what's available (audit, request/response, trace)
- [ ] Destination: **Send to Log Analytics workspace**
      - If no workspace exists, create one inline (`law-apl5009-test`) — the free tier
        covers this volume comfortably
- [ ] Save

**What you should see:** the setting appears in the list. Logs take time to flow — don't
expect immediate data.

**Runbook entry:** _diagnostic settings live on the **parent resource** in the Azure
portal, not in the Foundry project blade. This is the navigation people lose time on._

---

## Cleanup checklist

Run this before you close the laptop tonight:

- [ ] Defender AI workloads plan → **Off**
- [ ] Defender CSPM → **Off**
- [ ] Model deployment `test-deploy-01` — **keep it** (needed again tomorrow, costs
      nothing when idle on serverless)
- [ ] Content filter, blocklist, diagnostic setting — **keep them** (free, and useful
      reference for tomorrow)
- [ ] Log Analytics workspace — keep, free tier
- [ ] Credit balance recorded above

---

## Coverage map — all nine assessed tasks

| Group | Task | Lab step | Done |
|---|---|---|---|
| 1 | Configure Defender CSPM for AI services | B2 | ⬜ |
| 1 | Configure cloud workload protection plans for an AI solution | B3 | ⬜ |
| 1 | Implement security policies for AI services | B6 | ⬜ |
| 2 | Configure content filters | A3 | ⬜ |
| 2 | Create blocklists to prevent specific items | A4 | ⬜ |
| 2 | Validate content filters | A5 | ⬜ |
| 3 | Manage users and roles in Microsoft Foundry | ✅ done Sat | ☑ |
| 3 | Set up a connected resource in Microsoft Foundry | ✅ done Sat | ☑ |
| 3 | Configure diagnostic settings for Microsoft Foundry | C1 | ⬜ |

**Readiness gate for the graded assessment:** every row above checked, and the runbook
has a click-path for each. Not "I read about it" — "I clicked it and know where it lives."

---

## Notes to self while working

Write these as you go — they're the highest-value part of the whole exercise:

**Things that took longer than expected to find:**

_______________________________________________

**UI naming that differed from the module text:**

_______________________________________________

**Anything that errored or behaved unexpectedly:**

_______________________________________________

**Concepts I could explain to the platform team on Monday:**

_______________________________________________
