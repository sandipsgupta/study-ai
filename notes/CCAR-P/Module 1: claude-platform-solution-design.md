# CCAP — Platform and Solution Design
## Module One: Architecture, Patterns, and Platform Strategy

---

## 1. Course Overview & The Four Key Decisions

Designing solutions with Claude goes beyond just choosing a model. When designing solutions with Claude, there are four key decisions to make before you begin building:

1. **What part of the work should Claude own?**  
   Before you shape anything, decide what to hand to Claude, what to leave with existing systems, and what stays with a human.
2. **What shape is the work?**  
   Are you augmenting a live call, automating a workflow, or deploying an agent that acts on its own?
3. **Can you name the reference architecture you're committing to?**  
   Picking a reference architecture upfront can save you from expensive pivots later.
4. **Where does your work interact with Claude?**  
   Selecting the right entry point, model, and context strategy will keep your solution working and cost-conscious.

---

### Learning Objectives
By the end of this module, you will be able to:
* **Break down a partner’s request** into what Claude does, what existing systems do, and what humans do, using the four properties of generative AI as your decision lens.
* **Choose between an augmented call, a workflow, and an agent** by naming what each choice costs.
* **Pick a reference architecture pattern** for the problem shape in front of you and recognize when retrieval is doing a job that live-state should own.
* **Make defensible model, context-window, and context-strategy decisions**, and use evaluations as the gate before any model swap.
* **Know where each platform entry point fits** (Claude.ai, the API, an SDK, Claude Code, or an MCP server) and what customization belongs at each layer.
* **Distinguish between the Claude entry points a user sees, the build-time interfaces an engineer codes against, and the delivery routes an enterprise procures**, as well as identify which are ruled out by governance or regulated-industry constraints before any other tradeoff applies.

---

### Who This Module Is For
This module is for the **Architect** who turns a partner’s ambiguous request into a solution someone can build, fund, and defend. You are technical, decisive, and tradeoff-aware. You are not writing production code in this module, and it does not teach you to. It teaches the decisions that sit above the code: what work Claude should own, what shape that work takes, which reference architecture fits, and what model, context, and entry point choices keep the system accurate and affordable once it is real.

#### "The Work" in This Module
Everything here is built around one sample engagement: taking a business problem from a partner and arriving at a proposed architecture you can stand behind when a credible alternative is on the table. In this scenario, the partners are enterprise buyers in high-stakes, often regulated, settings where a design choice that looked clean in a demo becomes a misroute discovered in an audit three months later. This scenario is presented as a series of decisions, with each decision asking something different from you:

* **Decomposition:** Assign each part of the request to Claude, to an existing system, or to a human, using the four properties of generative AI as the lens. Getting this wrong by over-assigning to Claude is the most common and most expensive early mistake.
* **Pattern Selection:** Decide whether the work is an augmented call, a workflow, or an agent. Each choice provides and costs you something; naming the costs is the objective.
* **Reference Architectures:** A known, good blueprint either fits the problem shape or is misapplied. The failure to watch for is retrieval quietly doing a job that the live transactional state should own.
* **Model, Context, and Entry Point:** Choose a model tier, a context strategy, and a delivery route, where evaluations become a stage-gate before any model swap. Check if governance and regulated-industry constraints rule out a route before considering any cost or latency tradeoffs.

---

## Topic 1: The Four Properties Architects Design Around

Before deciding what Claude should do in a solution, you need a clear understanding of how Claude behaves. Four properties of the model shape every design decision. None of these properties are flaws to be fixed; each is an inherent force you design around, exactly as a structural engineer designs around the physical properties of building materials.

### Paired Capabilities, Limitations, and Mitigations

| Property | Capability | Limitation | Mitigation |
| :--- | :--- | :--- | :--- |
| **Next-token prediction** | Tasks built on common patterns: summarizing, reformatting, and explaining well-established concepts. | Anything requiring precision on specifics. Claude can produce text that appears accurate but isn't. This risk concentrates around names, dates, citations, and statistics. | Use citations, uncertainty signaling, and generator-verifier loops. Route specific factual lookups through tool calls or authoritative sources rather than relying solely on model generation. |
| **Knowledge** | Fluent grasp of broad, publicly documented domains and concepts present across training data. | The model is reliable with topics that are common, recent, and consistent in training data, and unreliable with topics that are rare, private, or fast-changing. | Web search, retrieval, tools, and MCP can be used to make an external system the source of truth instead of the model. |
| **Working memory** | Active multi-turn context processing and synthesis within the active context window. | Context as a finite resource. A hard edge with a fixed token budget. Degradation can occur on very long contexts before limits are reached. | Budget for realistic size, prompt caching, staged/progressive context loading, and compaction policies. |
| **Steerability** | Follows system prompts, personas, output schemas, and formatted constraints. | Confidence is not validity. Claude can produce a wrong answer in the same fluent, assured tone it uses for a right one. | Human-in-the-loop placement, programmatic validation, and generator-evaluator guardrails. |

### From Property to Design Consequence
* **Non-determinism:** The same input can produce different outputs across runs. This is why evaluation frameworks exist: you cannot certify behavior you only observed once.
* **Context as a finite resource:** The context window is a hard edge with a fixed token budget. What you put in it, in what order, and what you leave out are design decisions that affect both what the model can work with and what it costs to run.
* **Confidence is not validity:** Claude can produce a wrong answer in the same fluent, assured tone it uses for a right one. This is why human-in-the-loop placement and verification are architectural choices, not afterthoughts.
* **Knowledge and capability boundaries:** The model is reliable with topics that are common, recent, and consistent in its training data, and unreliable with topics that are rare, private, or fast-changing. For unreliable topics, web search, retrieval, tools, and MCP can be used to make an external system the source of truth instead of the model.

### Scenario: A Failure That Began with a Misread Property
An architect saw a demo run cleanly five times in a row and concluded the behavior was deterministic. On that basis, the team shipped a financial reconciliation pipeline that treated each model output as a fixed, repeatable result and built no checks around it. In the second week of production, the outputs drifted: the same statement, re-processed, produced a different categorization. This discrepancy was discovered by chance only when an analyst happened to re-run a batch. Nothing had changed in the input, but different outputs were produced because the model is a non-deterministic system and the architecture had been built as though it was deterministic.

* **Cost:** Designing without considering these properties is the most expensive mistake an architect can make because the cost lands after launch, when rework is most expensive and rebuilding trust is hardest.
* **Complexity:** Naming the four properties upfront keeps later design conversations precise. You can acknowledge "this is a knowledge-boundary problem" instead of debating if the model is "good enough."
* **Risk:** The properties do not announce themselves. A system that does not design around these properties won't produce an error; it drifts quietly, and the gap results in variable outputs found in an audit or by an angry user, not by the system itself.

---

## Topic 2: Platform Map & Primitives

### Three Layers, Three Distinct Decisions
These three layers are not alternatives to one another. Every deployment involves all three, and confusing them is the most common source of muddled architecture conversations:

1. **Entry Points:** What a person or system directly interacts with. Entry points are the wrappers that decide who can talk to Claude and how.  
   *Examples:* Claude.ai (web, mobile, desktop), Claude Code, custom application built on the API.
2. **Build-Time Interfaces:** How an engineer programs against Claude, the layer the partner's code is written to.  
   *Examples:* Direct API, SDKs, MCP, Claude Agent SDK.
3. **Delivery Routes:** Where API traffic terminates. Delivery routes determine whose infrastructure the request runs on.  
   *Examples:* Anthropic directly, AWS Bedrock, GCP Vertex AI, Microsoft Foundry.

#### A Failure That Came from Collapsing the Layers
A proposal for a retail banking workflow solution put Claude Code, an engineering entry point, in front of a non-engineering audience because, in the author's words, "it's all Claude." It is all Claude, in the sense that the same model sits underneath every entry point. But the entry point is the wrapper, and Claude Code was built for developers running a terminal, not for bank branch staff following a workflow. Treating the three layers as one erased the distinction that should have ruled the choice out immediately.

---

### The Seven Primitives Solutions Are Assembled From

| Primitive | One-Word Job | One-Line Definition |
| :--- | :--- | :--- |
| **Tools** | ACT | What lets the model take an action or fetch a result from your code; a function the model can call. |
| **MCP** | CONNECT | A protocol for exposing a set of tools so multiple Claude clients can reach the same entry points. |
| **Subagents** | ISOLATE / PARALLELIZE | Hand a scoped sub-task to a separate context so work runs in isolation or in parallel. |
| **Hooks** | GUARANTEE | Deterministic code that fires on defined events to enforce a rule the model cannot skip. |
| **Skills** | PACKAGE A PROCEDURE | A versioned, reusable unit (instructions plus optional scripts) that packages a repeatable procedure. |
| **Agent Teams** | COORDINATE PEERS | Multiple agents working as coordinated peers, each owning part of a larger goal. |
| **Dynamic Workflows** | COMPOSE AT RUNTIME | Assemble the steps of a workflow at runtime rather than fixing them in advance. |

#### Scenario: Missing Shared Vocabulary
In an architecture review, someone said "we'll use an agent." Five people in the room heard five different things: one heard a single tool-using model, one heard a multi-step workflow, one heard a team of subagents, one heard Claude Code, and one heard a chatbot. The design conversation stalled for twenty minutes before anyone realized they were describing different architectures with the same word.

* **Cost:** Reaching for a heavier primitive than the job requires is paid for in latency, tokens, and operational surface area on every request.
* **Complexity:** Each primitive added to a design is a part to build, observe, and govern. Use the fewest primitives necessary to meet the requirement.
* **Risk:** Without a shared vocabulary, teams cannot effectively communicate because they do not agree on what the constituent parts are.

---

## Topic 3: Decomposition — Where Claude Fits (Claude / Systems / Humans)

### The Three Owners of Every Solution

| Owner | What Belongs Here |
| :--- | :--- |
| **What Claude does** | The work that benefits from language understanding, summarization, planning, drafting, or tool-mediated action. |
| **What existing systems do** | Anything your partner has already paid to make reliable: the order-status service, the policy engine, the rules table, the database of record. |
| **What humans do** | The judgment calls, the exception paths, approvals, and moments where being right matters more than being fast. |

### Delegation Framework: Reversibility, Stakes, Accountability
* **Reversibility:** Can a wrong call be undone?
* **Stakes:** What does a wrong call cost?
* **Accountability:** Who must answer for it?

### Scenario: Claims Triage Assistant Decomposition
A partner asks for a *"claims triage assistant that reads a claim, decides priority, looks up policy coverage, and emails the adjuster."*
* **"Read the claim."** $\rightarrow$ **Claude:** Pattern-rich language work. With a constrained output schema, next-token prediction and steerability work in your favor.
* **"Decide priority."** $\rightarrow$ **Existing Systems:** Priority is a deterministic rule already maintained in a rule engine. Claude calls the rule engine; the existing system determines priority.
* **"Look up policy coverage."** $\rightarrow$ **Existing Systems via Tools/MCP:** Policies change and coverage tables update. Live coverage data must be retrieved from the database of record.
* **"Email the adjuster."** $\rightarrow$ **Shared (Claude, System, Human):** Claude drafts the message. The email system sends it. A human reviews and approves messages above a given value threshold.

---

### Case Study: When the Deterministic Check Quietly Drifted
* **The Scoping Pitch:** Partner had a rule requiring claims over £5,000 to be assigned to a senior adjuster via an SQL query. The team moved the threshold evaluation into the Claude extraction prompt to simplify the architecture into a single step.
* **In Production (90 Days Later):** Out of 14,000 claims processed, 41 routed incorrectly.
* **Root Cause:** In all 41 cases, amounts appeared conversationally (e.g., *"damages estimated around five thousand pounds"*). The model treated this as an estimate rather than a strict trigger.
* **Takeaway:** A deterministic rule that must be right 100% of the time was delegated to a probabilistic system that is right most of the time. The discrepancy was caught in an audit, not by system telemetry.

---

## Topic 4: Pattern Selection — Augmented Call, Workflow, Agent

### The Three Core Patterns
1. **Augmented LLM (High Predictability, Low Autonomy):** A single model invocation: you send the request, the model completes the task, and your code handles the wiring around it. Control flow never branches based on model output.
2. **Workflow (Medium Predictability, Medium Autonomy):** Workflows occupy the middle band. The overall shape is predictable, but individual steps involve model judgment. Code orchestrates the steps and controls branching.
3. **Agent (Low Predictability, High Autonomy):** High-autonomy, low-predictability. Reached for when enumerating steps in advance is impossible or expensive (e.g., open-ended research, multi-step debugging). The model's trajectory is the control flow.

---

### The Four Workflow Sub-Patterns

| Sub-pattern | Shape | When It Earns Its Place | Examples |
| :--- | :--- | :--- | :--- |
| **Chaining** | Step 2 takes Step 1's output as input, working sequentially and linearly. | When the task decomposes into clear stages with explicit handoffs (extract $\rightarrow$ classify $\rightarrow$ summarize). | Contract review pipeline: Step 1 extracts obligations/deadlines; Step 2 classifies risk; Step 3 drafts legal memo. |
| **Parallelization** | Multiple model calls run concurrently; results are aggregated or voted on. | When sub-tasks are independent and can run simultaneously without output dependencies. | Due diligence across 12 supplier contracts: All 12 are sent concurrently and aggregated into a single risk report. |
| **Routing** | A classifier, often Claude, decides downstream pathing. | When inputs vary in kind and require distinct processing pipelines. | Support ticket triage: Billing queries routed to account index, technical issues to product docs, escalations to human queues. |
| **Evaluator-Optimizer** | One call drafts; a second evaluates against rubrics and requests revisions in a loop. | When output quality is programmatically verifiable or rubric-gradeable, but a single pass is insufficient. | Drafting customer responses: Evaluator checks brand tone, ownership, and concrete next steps; generator iterates until passing. |

---

### Five Sequential Factors for Pattern Selection

| Factor | Question to Answer | Augmented LLM | Workflow | Agent |
| :--- | :--- | :--- | :--- | :--- |
| **Predictability** | Can you enumerate the steps in advance? | **High:** single bounded task. | **Medium:** you wrote the path. | **Low:** trajectory is unpredictable by design. |
| **Error Cost** | What does a wrong answer cost (retry, audit, lawsuit)? | **Low:** deterministic guards sit between steps. | **Medium:** exposes to model output distribution without step guards. | **High:** exposes to full multi-turn output distribution. |
| **Observability** | Can operations inspect and reconstruct execution? | **Low:** steps log as code does via standard tooling. | **Medium:** single call easy to log, opaque inside. | **High:** trajectory reads like a transcript; standard tools fail to alert. |
| **Latency Budget** | What is the user-visible deadline? | **Low:** fastest in standard configs. | **Medium:** predictable, additive duration. | **High:** open-ended runtime; must budget for worst case. |
| **Cost** | What is per-request token cost at volume? | **Low:** fewest tokens per request. | **Medium:** scales linearly with step count. | **High:** multi-turn tool loops, retries, and context accumulation drive costs up. |

---

### Progression Before Fine-Tuning
1. Optimize the prompt.
2. Add tool use or retrieval.
3. Move to an Evaluator-Optimizer or multi-step workflow.
4. Consider fine-tuning only when volume is extreme, latency is strictly constrained, or rigid formatting cannot be achieved through prompting.

---

### Case Study: Flexibility Leading to Non-Determinism
* **Setup:** A financial disbursement system was built as an agent to keep execution flexible.
* **Outcome:** The team spent months building guardrail tools inside the agent loop, effectively re-implementing a workflow without code-level logging.
* **Audit Failure:** When compliance asked which step approved a disbursement, the team pointed to a model turn where the unpinned model version had rolled forward two weeks prior.
* **Retrospective:** Mining traces showed 100% of valid executions followed four static shapes that could have been implemented as a deterministic router and four chains.

---

## Topic 5: Multi-Agent Systems & Orchestration

### Roles: Orchestrator vs. Subagents
* **The Orchestrator:** Owns the goal: decomposes work, delegates sub-tasks, and synthesizes results. It does not do the extraction or processing work itself.
* **The Subagents:** Own scoped sub-tasks: run in isolated contexts, execute their task, and return structured output.

### Error Recovery & Asymmetry Matrix

| Failure | Where It Lands | Design Response |
| :--- | :--- | :--- |
| **Subagent returns malformed or empty result** | Subagent boundary (recoverable) | Validate each result; retry or re-route; record gaps rather than failing the run. |
| **Two subagents return conflicting results** | Synthesis step (recoverable) | Define explicit conflict-resolution rules; escalate unresolvable conflicts to humans. |
| **Orchestrator loses goal or synthesis state** | Orchestrator (often unrecoverable) | Checkpoint state so failed runs can resume rather than restart. |
| **Traces fragment across agents** | Observability (cross-cutting) | Propagate a shared trace identifier across all parent and child contexts. |

---

### Case Study: Fan-Out That Dropped Units
* **The Failure:** An orchestrator dispatched 50 contract sections to 50 subagents. One timed out; another failed to parse a scanned page.
* **The Output:** The orchestrator received 48 results and generated a clean memo: *"48 sections reviewed, 3 flagged."*
* **The Flaw:** Synthesis assumed completeness because returned results were valid. No reconciliation check (`results_returned == units_dispatched`) existed.

---

## Topic 6: Reference Architectures

The seven core reference architectures:
1. **Agent:** Open-ended execution where next actions depend on prior step outputs.
2. **Retrieval-Augmented Generation (RAG):** Dynamic retrieval of external unstructured knowledge at query time.
3. **Document Processing Pipeline:** Multi-stage extraction, structuring, and validation.
4. **Evaluator-Optimizer:** Generator output verified and iteratively revised against strict grading criteria.
5. **Customer-Service / Ticket Triage:** Routing combined with account data lookup and human queues.
6. **Routing:** Intent classification directing inputs across specialized paths.
7. **Coding Agent:** Agentic exploration paired with deterministic edit/test/review steps.

### The Most Common Mistake: Retrieval Applied to Live State
* **Stable Knowledge (Use RAG):** Policies, documentation, product manuals, FAQs. Things true yesterday and true tomorrow.
* **Live State (Use Tools/Direct API):** Account balances, inventory status, order tracking, real-time ticket queues. Things that change independently of an index.

---

## Topic 7: RAG Pipeline Design — Chunking & Indexing

### Chunking Approaches

| Chunking Approach | How It Works | When It Earns Its Place |
| :--- | :--- | :--- |
| **Fixed-size** | Uniform character/token spans with overlap. | Homogeneous, unstructured text where natural boundaries are weak. |
| **Hierarchical** | Preserves document hierarchy (sections, subsections). | Structured documents (contracts, manuals) where section context carries meaning. |
| **Semantic** | Splits on semantic topic shifts or sentence clusters. | Prose where retrieved chunks must be self-contained to avoid mid-idea cuts. |

### Indexing Strategies

| Indexing Strategy | What It Matches | When It Earns Its Place |
| :--- | :--- | :--- |
| **Dense (embeddings)** | Semantic similarity and intent. | Paraphrased queries, conceptual questions, non-exact wording. |
| **Sparse (keyword, BM25)** | Exact terms, numbers, tokens. | Part numbers, legal citations, error codes, unique identifiers. |
| **Hybrid** | Both dense and sparse merged via RRF. | Production standard; captures semantic meaning while retaining token precision. |

---

## Topic 8: Model and Context Strategy

### Key Distinctions
* **Context Window:** The active attention memory of the model for that specific call.
* **Retrieval:** External text fetched at query time to supplement context.
* **Persistent State:** System database data fetched via tools.
* **Compacted Memory:** Application-managed summaries passed across turns.

### Model Tier Selection
* **Claude Sonnet:** Default starting point. Optimal balance of intelligence, speed, and cost.
* **Claude Opus:** Premium tier. Reached only when an evaluation demonstrates Sonnet fails complex reasoning, deep research, or intricate code generation.
* **Claude Haiku:** Fast, cost-efficient tier. Reached when latency and volume demand it, and evaluations verify accuracy holds.

---

### The Four Context Strategies

| Strategy | Description | Where It Earns Its Place | Where It Breaks Down |
| :--- | :--- | :--- | :--- |
| **Monolithic** | Load complete context in a single prompt. | Predictable input sizes; stable prefixes that maximize prompt caching. | Multi-turn loops; linear cost growth; degradation on long contexts. |
| **Progressive** | Carry forward only what the next step needs. | Multi-turn dialogue; workflows with narrow, discrete handoffs. | Tasks requiring long-range coherence across full historical turns. |
| **Retrieval (RAG)** | Pull relevant chunks dynamically at query time. | Very large corpora; information changing faster than prompts. | Multi-hop reasoning requiring holistic synthesis across many documents. |
| **Compaction** | Periodically summarize accumulated context. | Long-running agent transcripts; checkpoint transitions. | One-way information loss; dropping numeric specifics or IDs. |

---

### Extended Thinking Controls
* **Adaptive Thinking:** Claude Opus 4.6+, Claude Sonnet 4.6+, and Claude Sonnet 5 recommend adaptive thinking controlled via the `effort` parameter rather than hard token counts.
* **Budget Tokens Deprecation:** `budget_tokens` is deprecated on 4.6 and removed on Sonnet 5 (returns HTTP 400).
* **Billing:** Thinking tokens are billed as output tokens. Enable extended thinking only where evaluations demonstrate measurable quality improvements.

---

## Topic 9: Prompt Architecture, Caching, and Skills

### Enterprise System Prompts
* **Scope:** Explicit boundaries defining what the model must and must not do.
* **Format:** Strict output schema (JSON, markdown, XML).
* **Constraints:** Non-negotiable negative constraints.
* *Rule:* Underspecification is a defect. Silent prompt sections produce non-deterministic improvisation.

### Prompt Caching Architecture
* Place static, unchanging content (system prompts, tool definitions, reference manuals) at the very top of the call.
* Place dynamic, per-request content (user query, live state, tool responses) after the cache breakpoint.
* *Anti-Pattern:* Placing dynamic timestamps or user tokens before reference documents prevents cache hits.

---

### Prompt Libraries vs. Skills

| Consideration | Lean Toward a Prompt Library | Lean Toward a Skill |
| :--- | :--- | :--- |
| **Repeatability** | Assembled, frequently tweaked prompt per use. | A stable procedure run the exact same way every time. |
| **Governance** | Lightweight; engineers own the prompt fragments. | Needs version control, enterprise approval, and rollback support. |
| **Distribution** | Shared within one codebase or team. | Distributed across teams or products that need the same procedure. |

---

## Topic 10: Entry Points, Build Interfaces, Routes, and Governance

### End-User Entry Points

| Entry Point | Description | Audience & Use Case | Tradeoff |
| :--- | :--- | :--- | :--- |
| **Claude.ai** | Hosted end-user interface (web, mobile, desktop). Supports Projects, Artifacts, and connectors. | Knowledge workers using Claude for drafting, synthesis, research. | Zero build cost vs. zero customization/embedding capability. |
| **Claude Code** | Agentic engineering tool in terminal CLI, IDE plugins, desktop. | Developers exploring codebases, debugging, refactoring. | Built for software engineering; poorly shaped for administrative workflows. |
| **Claude Cowork** | Desktop agent for automating local file and application actions. | Operations and admin staff needing local computer task execution. | Local automation power vs. permission/supervision overhead. |
| **Claude in Chrome** | Browsing agent navigating web pages and forms directly. | Knowledge workers whose workflows live inside web apps. | In-browser automation vs. DOM volatility. |
| **Claude for Excel** | Spreadsheet agent interacting directly with cells, formulas, sheets. | Financial analysts and accounting teams working in spreadsheets. | Direct tabular editing vs. macro/script encapsulation. |

---

### Build-Time Interfaces

| Interface | Definition | Audience & Purpose | Tradeoff |
| :--- | :--- | :--- | :--- |
| **Direct API** | Direct HTTP calls to `api.anthropic.com`. | Custom products requiring maximum protocol control. | Maximum control vs. building your own retries, streaming, and logging. |
| **SDKs** | Language-native wrappers (Python, TypeScript, Go, Java, etc.). | Standard embedding inside product codebases. | Language ergonomics vs. dependency on Anthropic SDK release cadence. |
| **MCP** | Protocol exposing tools and prompts across multiple clients. | Reusing the same tools across Claude.ai, Claude Code, and internal apps. | Multi-client reuse vs. operational complexity of maintaining MCP servers. |
| **Claude Agent SDK** | Managed agent runtime for running agent loops in-app. | Embedding autonomous multi-turn loops inside custom software. | Managed agent mechanics vs. maintaining custom tool execution loops. |

---

### Delivery Routes & Regulated-Industry Constraints

| Delivery Route | Description | Compliance & Governance Fit |
| :--- | :--- | :--- |
| **Anthropic Direct API** | Direct billing and keys via Anthropic. | General commercial use, day-one feature availability. |
| **AWS Bedrock** | Messages API via AWS IAM, drawing down AWS spend. | HIPAA (with BAA), FedRAMP High, DoD IL4/5 (GovCloud), data residency. |
| **GCP Vertex AI** | Google Cloud Vertex Model Garden via GCP IAM. | Unified GCP billing, FedRAMP High (Assured Workloads), EU residency. |
| **Microsoft Foundry** | Hosted on Azure or Anthropic via Azure subscription. | Enterprise Entra ID integration, drawing down Azure commitments. |

#### Compliance Gates:
* **Attorney-Client Privilege:** Rule out consumer Claude.ai; require private API/SDK behind corporate SSO with comprehensive request logging.
* **HIPAA (PHI):** Require an executed Business Associate Agreement (BAA) specifically covering the endpoint and model used.
* **Government (FedRAMP):** Require Claude for Government (C4G), Bedrock GovCloud, or Vertex Assured Workloads at the appropriate Impact Level.
* **GDPR & Data Residency:** Require CSP routes with region pinning and binding Data Processing Agreements (DPA).

---

## Topic 11: Module Glossary

* **Adaptive Thinking:** Extended thinking where the model itself decides whether to think and how much, steered with an `effort` level. Mandatory on Claude Fable 5.
* **API (Application Programming Interface):** The direct HTTP interface to send requests to Claude with full control over prompts, parameters, and responses.
* **Authoritative:** The agreed-upon ground truth (the partner's system of record, live database, or policy table) rather than model parametric memory.
* **Claude Agent SDK:** A managed agent runtime (`@anthropic-ai/claude-agent-sdk`) for TypeScript and Python providing access to the loop powering Claude Code.
* **Claude Code:** An agentic coding tool that reads files, edits code, and executes multi-step engineering tasks under configurable permission boundaries.
* **Claude.ai:** Anthropic's hosted end-user chat product (web, mobile, desktop, Projects, connectors).
* **Corpus:** The static body of documents indexed ahead of time for a retrieval system to search over.
* **CSP Delivery Route:** The cloud provider pathway (Anthropic, AWS Bedrock, GCP Vertex AI, Azure Foundry) where API traffic terminates.
* **Deterministic Rule:** A rule that always produces the exact same output for the same input with zero variation.
* **Eval:** A structured test set pairing inputs with expected outputs or rubrics to measure quality and prevent regressions.
* **Extended Thinking:** A per-request capability where the model outputs reasoning tokens prior to delivering the final response.
* **IDE:** Integrated Development Environment (e.g., VS Code, JetBrains).
* **Live State:** Dynamic, fast-changing transactional data (order status, account balance) that requires direct API/tool querying rather than vector retrieval.
* **MCP (Model Context Protocol):** An open standard for connecting Claude to external tools, prompts, and resources across multiple clients.
* **Monolithic Context:** An approach where all background material and context are loaded into the prompt upfront in a single block.
* **Observability:** The ability to trace, inspect, and reconstruct model executions and tool trajectories end to end.
* **Parametric Knowledge:** Facts learned and stored within model weights during training.
* **Progressive Context:** Staging context dynamically across turns, carrying forward only what the immediate step requires.
* **Prompt Caching:** Storing static prompt prefixes in memory to eliminate re-computation costs on repeated calls.
* **Retrieval:** Fetching relevant external text chunks at query time to augment model context.
* **SDK (Software Development Kit):** Language-native library wrapping the API in idiomatic code.
* **Shippable:** Production-ready code and configurations verified against evals, budgets, latencies, and security standards.
* **Terminal:** Command-line text interface used for running shell commands.
* **Tool Use:** Model capability to format calls to external functions, APIs, or databases during execution.
* **Wrapper:** Code encapsulating another library or API to translate interfaces and eliminate boilerplate.

---

## Topic 12: Key Takeaways & Architectural Checklist

1. **Decomposition precedes architecture:** Break down the partner ask into Claude, Existing Systems, and Humans using the four properties lens.
2. **Autonomy matches error tolerance:** Pick Augmented LLM, Workflow, or Agent by evaluating Predictability, Error Cost, Observability, Latency Budget, and Token Cost in sequence.
3. **Retrieval is not Live State:** Stable documents belong in RAG; dynamic transactional data belongs behind tool calls.
4. **Model selection requires eval stage-gates:** Default to Sonnet. Move to Opus or Haiku only with quantified eval deltas and predefined rollback thresholds.
5. **Differentiate Entry Point, Build Interface, and Delivery Route:** Rule out non-compliant routes first, match build interfaces to engineering needs, and align entry points with end-user personas.
