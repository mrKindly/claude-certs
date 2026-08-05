# Claude Certified Architect — Professional Practice Questions

An unofficial practice guide for the **Claude Certified Architect — Professional (CCAR-P)** exam.

> **63 scenario-based practice questions** transcribed from exam screenshots.
>
> Each question includes its options, the likely intended answer, and an explanation. Product-specific answers were checked against Anthropic documentation, but product behavior can change.

## Exam Overview

- **Role:** Architect
- **Level:** Professional
- **Exam Code:** CCAR-P
- **Length:** 120 minutes
- **Questions:** 63
- **Language:** English
- **Price:** $175 USD
- **Validity:** 12 months
- **Delivery:** Online proctored or Pearson test center
- **Question types:** Multiple choice and multiple response
- **Passing score:** 720 on a 100–1,000 scaled score

The exam validates advanced architecture at scale: designing enterprise solutions, architecting integrations, evaluating and optimizing systems, applying governance and risk management, leading stakeholders across the solution lifecycle, and enabling developer productivity and operations.

### Domains Covered

- **Integration:** 19%
- **Solution Design and Architecture:** 17%
- **Evaluation, Testing and Optimization:** 16%
- **Governance, Safety and Risk Management:** 14%
- **Stakeholder Communication and Lifecycle Management:** 14%
- **Claude Models, Prompting and Context Engineering:** 13%
- **Developer Productivity and Operational Enablement:** 7%

> **Note:** The percentages above describe the published exam blueprint. Individual practice questions can exercise more than one domain, so the question bank preserves exam order instead of forcing each question into a single category.

## How to Use It

1. Choose an answer before checking any external references.
2. For **Select two** and other multi-select questions, pick exactly the number of answers the prompt specifies.
3. For ordering questions, determine the correct sequence of numbered steps.
4. Verify product-specific behavior against current [Anthropic documentation](https://docs.anthropic.com/), because APIs and recommended practices evolve.

---

## Practice Questions

> **Important:** These are independently reasoned answers, not an official Anthropic exam key. Questions 27 and 61 cannot be answered because their screenshots are missing. Product-specific notes reflect documentation available on August 5, 2026.

### Question 1 of 63

**Question:** You are evaluating prompting claims in a peer's design document. For each claim, select yes if the claim reflects sound practice. Otherwise, select no.

**Statements:**

1. Zero-shot is appropriate as a starting point for closed-set classification when categories and descriptions are provided in the prompt.
2. Adding a few-shot example set with exact field names anchors output formatting on extraction tasks.
3. Chain-of-thought should be the default on every task regardless of complexity.
4. Leading-question framing is best mitigated by asking for an even-handed comparison with stated criteria.
5. Behavioral differences across model versions can be ignored once a prompt has been validated on one version.

**Answer:** 1. Yes; 2. Yes; 3. No; 4. Yes; 5. No.

**Explanation:** Zero-shot prompting is a sensible baseline when labels are clearly defined, while few-shot examples can anchor both extraction behavior and exact output shape. Explicit, neutral comparison criteria help counter leading framing. Chain-of-thought is not universally necessary, and prompts must be reevaluated when model versions change.

---

### Question 2 of 63

**Question:** You are evaluating model-selection claims used by a peer team. For each statement, select yes if the statement is generally true. Otherwise, select no.

**Statements:**

1. Heavier-reasoning models typically consume more of the rate limit and run more slowly than lighter models on the same input.
2. A representative-sample evaluation on the target workload is the right basis for confirming a model selection.
3. The most capable model is always the right choice regardless of the workload profile.
4. Tiered routing can serve routine traffic with a lighter model while reserving a heavier model for traffic that needs its capability.
5. Selecting a model based on which version was most recently announced is the right basis for production decisions.

**Answer:** 1. Yes; 2. Yes; 3. No; 4. Yes; 5. No.

**Explanation:** More capable reasoning configurations generally cost more capacity and latency. Production selection should be based on representative workload evaluations and requirements, not maximum capability or announcement recency. Tiered routing can preserve expensive capability for requests that need it.

---

### Question 3 of 63

**Question:** You are compiling a diagnostic toolkit for Claude Code operational issues. Which two diagnostic actions belong in the toolkit? (Select two.) Each correct answer presents a complete solution.

**Options:**

- **A.** Roll back to the previous Claude Code version immediately to confirm whether the issue is version specific.
- **B.** List the configured Model Context Protocol (MCP) servers and inspect server status to identify connection failures.
- **C.** Increase the model sampling temperature so that intermittent issues surface more frequently for analysis.
- **D.** File a support ticket with vendor support before any local reproduction or evidence collection.
- **E.** Reproduce the issue with a minimal reproduction case that isolates one variable at a time.

**Answer:** **B and E**

**Explanation:** MCP status inspection directly reveals server registration or connection failures, while a minimal reproduction isolates the failing variable. Immediate rollback, temperature changes, and premature escalation do not establish the cause as directly.

---

### Question 4 of 63

**Question:** You are designing a human-in-the-loop validation workflow for a new Claude-based deployment and must complete the design steps before piloting the workflow. Which two steps must be completed BEFORE piloting the workflow with a representative subset of traffic? (Select two.) Each correct answer presents part of the solution.

**Options:**

- **A.** Iterate the workflow design based on observed pilot findings before broader rollout to production.
- **B.** Identify the decision points in the pipeline that require human oversight by impact and reversibility.
- **C.** Onboard the reviewer pool with role-specific training on the check criteria and escalation procedures.
- **D.** Document the workflow with check criteria, escalation paths, and service-level agreements (SLAs) for each step.
- **E.** Define the sampling strategy and the escalation criteria at each oversight point in the pipeline.

**Answer:** B and E

**Explanation:** The workflow must first identify where human oversight is warranted and define sampling and escalation rules at those points. However, this item is underdetermined: reviewer onboarding (**C**) and documented criteria, paths, and SLAs (**D**) should also normally be completed before a real traffic pilot. The prompt needs tighter sequencing language to have exactly two defensible answers.

---

### Question 5 of 63

**Question:** A healthcare organization is evaluating two Claude-powered AI architectures for a clinical documentation assistant. Architecture X produces higher output quality scores but costs $0.18 per documentation session and averages 4.2 seconds per response. Architecture Y scores slightly lower on quality metrics but costs $0.09 per session and averages 2.1 seconds per response. The stated SLA requires responses under 3 seconds, and the annual volume is projected at 2 million documentation sessions. Which evaluation approach correctly applies business value pillar analysis to this decision?

**Options:**

- **A.** Select Architecture X because the higher quality scores justify the cost premium, and any SLA gap can be addressed through infrastructure optimization after deployment.
- **B.** Recommend a hybrid approach using Architecture X for complex cases and Architecture Y for routine cases, without additional analysis, since this preserves quality where it matters most.
- **C.** Eliminate Architecture X on SLA grounds, then evaluate Architecture Y against the efficiency and solution cost pillars by calculating annual cost difference and assessing whether the quality delta materially impacts clinical workflow productivity.
- **D.** Select Architecture Y based solely on the 50% cost reduction, since solution cost is the most important value pillar in healthcare budget-constrained environments.

**Answer:** **C**

**Explanation:** Architecture X fails the explicit latency SLA, so its higher quality does not make it viable as stated. Architecture Y should then be assessed across cost and workflow impact: it saves about **$180,000 annually** at two million sessions, but the quality difference still needs to be evaluated for material clinical consequences.

---

### Question 6 of 63

**Question:** You are diagnosing a Claude Code session whose subagent uses 50,000 tokens of context before the engineer types a single message. Which root cause is most likely?

**Options:**

- **A.** The model has internal personal preferences or default behaviors that silently consume large portions of context budget before any user message is processed, independent of tool configuration.
- **B.** Many MCP servers are configured, each contributing tool definitions to the context budget; Tool Search is not enabled, so all definitions load upfront.
- **C.** The font rendering or display-scaling settings of the IDE are converting visual output into additional context tokens, causing the high pre-session context consumption.
- **D.** The developer's keyboard layout or input-method configuration is the cause of the elevated context consumption, introducing extra tokens before the engineer types any message.

**Answer:** **B**

**Explanation:** Tool schemas consume context when loaded. A large MCP catalog without deferred Tool Search can therefore use substantial context before user input; display and keyboard settings do not affect model context tokens.

---

### Question 7 of 63

**Question:** You are transitioning a Claude-based deployment from design into implementation. Which handoff package most directly supports a clean transition?

**Options:**

- **A.** architecture overview, ADRs, component contracts, evaluation framework with reference set, runbooks, on-call playbook, and known limitations
- **B.** the most recent set of design presentation slides without component-level diagrams, interface contracts, an evaluation framework with a reference set, runbooks, or a known-limitations register
- **C.** a verbal walkthrough conducted on the day of handoff with no written architecture overview, ADRs, component contracts, evaluation framework, runbooks, playbook, or known limitations
- **D.** source code alone with no integrating architecture overview, ADRs, component contracts, evaluation framework, runbooks, on-call playbook, or known-limitations register to support the delivery team

**Answer:** **A**

**Explanation:** A useful implementation handoff records architecture, decisions, contracts, evaluation assets, operating procedures, and limitations. Slides, verbal context, or source code alone leave the implementation and operations teams dependent on undocumented knowledge.

---

### Question 8 of 63

**Question:** You are preparing a HIPAA-eligible deployment for a healthcare customer. Which configuration supports HIPAA compliance using Anthropic-offered tools?

**Options:**

- **A.** An ad-hoc personal Claude account used by individual clinicians for PHI-related tasks, with no Business Associate Agreement, no Zero Data Retention, and no audit logging configured
- **B.** Claude Enterprise with a signed Business Associate Agreement, Zero Data Retention enabled, and audit logging configured for compliance tracking
- **C.** Claude Free with no contractual addendum, since consumer products meet HIPAA requirements out of the box
- **D.** disabling all audit logging so that no PHI is recorded in any log store, on the assumption that the absence of logs satisfies HIPAA requirements without a signed BAA

**Answer:** **B** (with a current-documentation caveat)

**Explanation:** A signed BAA, an activated HIPAA-ready Enterprise organization, access controls, and auditability are the relevant safeguards; consumer accounts are not HIPAA-ready by default. Current Anthropic guidance distinguishes HIPAA readiness from ZDR: ZDR is not generally required for HIPAA-ready Claude Enterprise or API use, although some services such as Claude Code are covered by the BAA only with ZDR. Thus **B** is the only viable option, but its wording should not imply that ZDR is universally required.

---

### Question 9 of 63

**Question:** You are reviewing a customer-support agent's configuration. Each candidate tool falls into one of four categories: (1) required to complete defined tasks, (2) frequently used and reduces hand-offs, (3) occasionally useful for unrelated work, (4) speculative future utility. Which categories should typically remain in the agent configuration?

**Options:**

- **A.** Only category 3, because occasionally useful tools for unrelated work provide broader coverage and should take priority over tools required for the agent's defined tasks.
- **B.** Only category 4, because speculative future-utility tools provide the most flexibility and should be configured even when no defined task currently requires them.
- **C.** All four categories, because broader tool access is categorically better for agent performance regardless of whether the tools map to defined tasks or regular hand-offs.
- **D.** Categories 1 and 2 only, because they map to defined tasks and the agent's regular hand-offs.

**Answer:** **D**

**Explanation:** Keep tools that are required for defined responsibilities or materially reduce routine hand-offs. Unrelated and speculative tools expand context, permission, and attack surfaces without a demonstrated need.

---

### Question 10 of 63

**Question:** An operations engineer reports that a Claude-based pipeline began returning malformed JSON responses after a scheduled maintenance window, causing downstream processing failures. Which two investigative steps most directly isolate the root cause? (Select two.)

**Options:**

- **A.** Clear the prompt cache and resubmit all pending requests to eliminate stale cached prefixes.
- **B.** Switch to a different Claude model tier to rule out provider-side changes as a contributing factor.
- **C.** Compare the current system prompt and output schema configuration against the last known good version from before the maintenance window.
- **D.** Replay a set of premaintenance requests against the current configuration and inspect the raw model output before downstream parsing.
- **E.** Increase the max_tokens limit to determine whether output truncation is causing incomplete JSON structures.

**Answer:** **C and D**

**Explanation:** Diffing the prompt and schema against the last known good state tests for maintenance-window configuration drift. Replaying known requests and examining raw output separates model-generation problems from downstream parsing failures.

---

### Question 11 of 63

**Question:** You are integrating AI-assisted tooling into the team's documentation workflow. The team wants generated documentation that stays grounded in the actual code. Which integration approach best fits this requirement?

**Options:**

- **A.** Generate documentation from the model's training-data recall without reading any of the actual repository code, accepting that the output will not reflect the current implementation.
- **B.** Configure subagents that read the relevant code files via filesystem and code-search tools, generate the documentation, and emit changes through the team's normal review workflow.
- **C.** Have the subagents publish generated documentation directly to the public-facing site without passing through the team's normal review workflow or any human approval step.
- **D.** Disable all filesystem and code-search tools so the subagents cannot read any repository code, accepting that documentation generation will be entirely disconnected from the actual implementation.

**Answer:** **B**

**Explanation:** Documentation grounded in current repository files requires code and search access. Sending generated changes through the normal review workflow preserves human validation and change control.

---

### Question 12 of 63

**Question:** You are running a controlled experiment to compare two prompts and must complete the design steps before executing the experiment. Which two steps must be completed BEFORE running the experiment with random assignment? (Select two.) Each correct answer presents part of the solution.

**Options:**

- **A.** Document the recommendation, the trade-offs accepted, and the alternatives considered.
- **B.** Define the hypothesis and the primary success metric for the comparison.
- **C.** Decide whether to promote, reject, or iterate the candidate based on the analysis.
- **D.** Analyze the results against the predefined success metric and significance threshold.
- **E.** Determine the minimum detectable effect size and the sample size needed for power.

**Answer:** **B and E**

**Explanation:** A controlled experiment needs a predefined hypothesis and primary metric, plus a power calculation based on the minimum effect worth detecting. Analysis, promotion decisions, and recommendation documentation happen after execution.

---

### Question 13 of 63

**Question:** You are compiling guardrail tactics for a customer-facing assistant. Which two tactics belong on the guardrail list? Each correct answer presents a complete solution.

**Options:**

- **A.** Layer prompt-level guardrails with runtime content checks rather than relying on either alone.
- **B.** Embed approved override phrases that let trusted users relax guardrails on demand.
- **C.** Validate the model output against a structured schema before downstream actions are taken.
- **D.** Lower sampling temperature globally to reduce the chance of off-policy completions.
- **E.** Rely on a single hardened system prompt that enumerates every disallowed behavior.

**Answer:** **A and C**

**Explanation:** Defense in depth combines prompt controls with runtime checks, and schema validation prevents malformed or unexpected output from driving actions. A single prompt, lower temperature, or user-accessible overrides do not provide equivalent enforcement.

---

### Question 14 of 63

**Question:** You are selecting a model for a new production workload and must complete the upstream steps before testing candidate models empirically. Which two steps must be completed BEFORE running a representative sample on a candidate model? (Select two.) Each correct answer presents part of the solution.

**Options:**

- **A.** Choose a candidate model based on the requirements profile and known capabilities.
- **B.** Define the quality bar, latency tolerance, and expected volume for the workload.
- **C.** Select the lightest model that consistently meets the quality bar across the sample.
- **D.** Retest the model choice when a new model version becomes available.
- **E.** Sign off the production rollout plan with the platform and security teams.

**Answer:** **A and B**

**Explanation:** First define the workload's quality, latency, and volume requirements, then select a plausible candidate from known capabilities. The representative evaluation determines whether the candidate meets the bar; rollout and future retesting follow.

---

### Question 15 of 63

**Question:** You are a solution architect designing a Claude-based assistant with access to 60 internal tools across multiple business domains. Loading every tool definition on every request increases token usage and time to first response. Which design pattern best addresses this issue without sacrificing capability breadth?

**Options:**

- **A.** Use a separate model call to summarize all 60 tool definitions before each user turn.
- **B.** Hard-code a fixed set of five tools per request to reduce token usage, regardless of whether those tools are relevant to the current task.
- **C.** Apply progressive tool discovery so a curated initial subset is exposed and additional tools are loaded on demand based on the task.
- **D.** Increase the maximum context length and load all 60 tool definitions on every request, accepting the higher token cost and latency as necessary for full capability.

**Answer:** **C**

**Explanation:** Progressive discovery keeps a small relevant tool surface in context and loads additional schemas when needed. This reduces token and latency overhead without permanently removing access to the larger catalog.

---

### Question 16 of 63

**Question:** You must present an architectural recommendation to deploy a Claude-based contract review assistant to a steering committee that includes the CFO, the general counsel, and the CIO. Each stakeholder cares about different aspects of the decision. How should you structure the recommendation document?

**Options:**

- **A.** Lead with the architectural decision, then address each stakeholder's primary concerns directly.
- **B.** Present the same dense narrative throughout with no stakeholder differentiation in any section.
- **C.** Lead with the technical architecture diagram and the full component list before any other section.
- **D.** Lead with detailed cost projections across the full multi-year horizon before the rationale section.

**Answer:** **A**

**Explanation:** Decision-first communication gives the committee a common conclusion, after which the document can address financial, legal, and technology concerns in audience-specific terms.

---

### Question 17 of 63

**Question:** You are configuring tool permissions for a Claude-based assistant. The assistant's defined responsibilities require read access to a knowledge base and write access to a draft queue, and nothing else. Which scoping design best applies least privilege?

**Options:**

- **A.** Per-role allow-list of exactly the read-knowledge-base and write-draft-queue tools, enforced at the orchestration layer.
- **B.** Allow access to every tool in the catalog and rely on the model to decline tools it should not use.
- **C.** Allow access to all tools with read permissions globally and restrict write permissions to the draft-queue tool, without scoping to only the specific tools required for defined tasks.
- **D.** Disable all tools entirely to achieve a minimal permission surface, accepting that the assistant can no longer perform the read-knowledge-base or write-draft-queue tasks it was designed for.

**Answer:** **A**

**Explanation:** Least privilege grants exactly the tools and operations needed by the role and enforces that boundary outside the model. Broad access relies on model discretion, while disabling all tools prevents the required work.

---

### Question 18 of 63

**Question:** You are integrating Claude Code into a workflow that runs against a production database. Which guardrail design most directly preserves safety on data-modifying operations?

**Options:**

- **A.** Allow Claude Code to write directly to the production database without subagent scoping, read-only credential defaults, or human confirmation gates on data-modifying operations.
- **B.** Configure the database MCP server with a read-only credential by default, restrict the subagent's tool list to read-only operations, and require explicit human confirmation on any operation that would modify data.
- **C.** Configure the database MCP server with a fully privileged credential that can perform any read or write operation, and allow all operations to proceed without explicit human confirmation.
- **D.** Disable all logging and auditing on database operations through the MCP server to reduce alert noise, removing the observability needed to detect unintended data modifications.

**Answer:** **B**

**Explanation:** Read-only credentials and scoped tools create technical boundaries, while explicit confirmation protects exceptional write operations. Fully privileged unattended access is inappropriate for production data.

---

### Question 19 of 63

**Question:** You are presenting an architectural decision to a mixed audience that includes an executive sponsor and the engineering leads who will implement the decision. Which presentation strategy best serves both audiences?

**Options:**

- **A.** Skip the rationale, alternatives, and trade-off discussion entirely and simply announce the chosen decision, leaving both audiences without the context needed to implement or validate it.
- **B.** Present a single undifferentiated narrative that addresses technical and business concerns with equal weight throughout, treating both audiences as requiring the same depth on every section.
- **C.** Lead with the decision, the business outcomes it serves, and the trade-offs accepted; follow with the technical rationale, alternatives, and implementation implications for the engineering audience.
- **D.** Open with a deep dive into low-level implementation details targeted at engineering leads, and stop there without addressing the business outcomes or trade-offs the executive sponsor needs.

**Answer:** **C**

**Explanation:** Executives need the decision, outcomes, and accepted trade-offs first. Engineering leads then need rationale, alternatives, and implementation consequences to execute it correctly.

---

### Question 20 of 63

**Question:** You are responding to an adversarial input pattern in which users include text claiming admin authority and instructing the model to bypass safety restrictions. Which combination of controls most effectively mitigates this attack pattern?

**Options:**

- **A.** removing all safety restrictions and guardrails to eliminate the attack surface that bypass attempts target, accepting that this makes the assistant unrestricted for all inputs
- **B.** trusting that the model will intrinsically recognize and reject all bypass attempts without prompt-level instructions, runtime classifiers, scoped permissions, or audit logging
- **C.** prompt-level instructions that treat user content as untrusted data, runtime classifiers that detect override attempts, scoped tool permissions that cannot be elevated by user content, and audit logging of attempts
- **D.** granting users any privilege level they assert in their message content, on the assumption that cooperative behavior requires honoring self-declared authority without independent verification

**Answer:** **C**

**Explanation:** Self-asserted authority in user text must be treated as untrusted. Layered prompt instructions, detection, non-escalatable permissions, and audit logs reduce both the probability and impact of an override attempt.

---

### Question 21 of 63

**Question:** You are building an evaluation pipeline for a Claude-based deployment and must complete the specification steps before running the deployment against the dataset. Which two steps must be completed BEFORE running the deployment against the evaluation dataset? (Select two.) Each correct answer presents part of the solution.

**Options:**

- **A.** Curate and label the evaluation dataset to match the defined slices.
- **B.** Publish the aggregated metrics to a dashboard and gate releases on threshold checks.
- **C.** Define the metrics and slices the framework will report across representative, edge, and adversarial cases.
- **D.** Review failure cases with subject matter experts to refine the scoring rubric.
- **E.** Score the deployment outputs against the reference labels and aggregate the metrics.

**Answer:** **A and C**

**Explanation:** Metrics and evaluation slices define what will be measured, and a representative labeled dataset supplies the test cases and references. Scoring, expert failure review, dashboards, and release gates occur after runs begin producing outputs.

---

### Question 22 of 63

**Question:** When communicating an architectural decision to a security and compliance reviewer, which content set is most aligned with that audience's primary concerns?

**Options:**

- **A.** decision rationale, business outcomes, and high-level risk summary for executive review
- **B.** feature delivery schedule, roadmap dependencies, and scope boundaries for the product manager
- **C.** implementation timeline, component interfaces, and deployment sequence for the engineering team
- **D.** threat model, control mappings, residual-risk acceptance criteria, and audit traceability

**Answer:** **D**

**Explanation:** Security and compliance reviewers need traceability from threats and obligations to controls, along with explicit residual-risk acceptance criteria.

---

### Question 23 of 63

**Question:** You are evaluating retrieval-strategy claims used by a peer team. For each claim, select yes if the statement is generally accurate. Otherwise, select no.

**Statements:**

1. Dense vector retrieval is well suited to recovering paraphrased intent against unstructured text.
2. Sparse term-matching retrieval recovers exact terms (such as identifiers and rare tokens) more reliably than dense alone.
3. Structured query retrieval is the right fit for filter-and-aggregate workloads against a relational store with schema and indexes.
4. Hybrid retrieval is identical to dense-only retrieval and shares the same recall characteristics.
5. Random sampling of a data store is a sound retrieval strategy for production Q&A.

**Answer:** 1. Yes; 2. Yes; 3. Yes; 4. No; 5. No.

**Explanation:** Dense retrieval handles semantic similarity, sparse retrieval preserves exact lexical signals, and structured queries suit relational filtering and aggregation. Hybrid retrieval combines signals rather than equaling dense-only retrieval; random sampling is not a relevance strategy.

---

### Question 24 of 63

**Question:** You are listing characteristics of strong architectural-decision communication. Which two characteristics belong on the list? (Select two.) Each correct answer presents a complete solution.

**Options:**

- **A.** ownership and review cadence for revisiting the decision when conditions or assumptions change
- **B.** omission of rejected alternatives to keep the decision document focused and concise for readers
- **C.** alternatives considered along with the criteria that were used to evaluate each alternative
- **D.** distribution to a standing review forum with mandatory attendance from senior engineering leaders
- **E.** use of a consistent template across the team to standardize the visual presentation of decisions

**Answer:** **A and C**

**Explanation:** Strong decision records preserve evaluated alternatives and criteria and identify when and by whom the decision will be revisited. A forum or template can help process consistency but does not make the decision itself complete.

---

### Question 25 of 63

**Question:** You are rolling out a standardized Claude Code configuration to an engineering team and must complete the planning steps before piloting the configuration. Which two steps must be completed BEFORE piloting the configuration with a small group of engineers? (Select two.) Each correct answer presents part of the solution.

**Options:**

- **A.** Identify the team workflows, security boundaries, and which decisions belong to managed configuration versus project scope.
- **B.** Roll out the stabilized configuration to additional teams with documentation and a defined support channel.
- **C.** Onboard every engineer in the organization to the new configuration through mandatory training sessions.
- **D.** Define the project-scope baseline covering Model Context Protocol (MCP) servers, permission rules, and subagents.
- **E.** Iterate the configuration based on the pilot findings and stabilize the baseline before broader rollout.

**Answer:** **A and D**

**Explanation:** Before a pilot, the team must understand workflows and governance boundaries and define the project baseline for servers, permissions, and subagents. Iteration and broader rollout follow the pilot; organization-wide onboarding is premature.

---

### Question 26 of 63

**Question:** You are identifying signals that a deployment should re-enter design rather than continue iterating in place. Which signal most directly indicates the need for a new design cycle?

**Options:**

- **A.** A minor copy edit is requested in a customer-facing string within the existing UI, which can be handled as a localized content change without altering component responsibilities or contracts.
- **B.** The system's current architecture cannot meet the new requirements without changes to component responsibilities or core contracts.
- **C.** A runbook step requires a clarification edit to improve on-call guidance accuracy, which can be handled as a documentation update without changes to component responsibilities or core contracts.
- **D.** A dashboard alert threshold needs a small numerical adjustment to reduce false-positive noise, which can be handled as an operational configuration change without a new design cycle.

**Answer:** **B**

**Explanation:** Changes to component responsibilities or core contracts indicate that the existing architecture no longer fits the requirements. Copy, runbook, and threshold edits are localized maintenance.

---

### Question 27 of 63

**Question:** *(Screenshot not captured — add when available.)*

**Answer:** **Unavailable**

**Explanation:** The question and options were not captured, so no evidence-based answer can be provided.

---

### Question 28 of 63

**Question:** You are sequencing decomposed components in an invoice-processing pipeline. For each of the decomposed components, select the execution layer it belongs to: Pre-Processing, Model Stage, or Post-Processing.

**Components:** *(select one of: Pre-Processing | Model Stage | Post-Processing)*

1. Claude-based classification of invoice type
2. persistence of validated records to the system of record
3. schema validation of the extracted fields
4. Claude-based extraction of structured invoice fields
5. PII redaction on extracted text prior to model invocation
6. optical character recognition on scanned invoice images

**Answer:** 1. Model Stage; 2. Post-Processing; 3. Post-Processing; 4. Model Stage; 5. Pre-Processing; 6. Pre-Processing.

**Explanation:** OCR and pre-invocation redaction prepare model input. Claude performs classification and extraction. Validation and persistence act on the model's resulting structured data.

---

### Question 29 of 63

**Question:** You are listing characteristics of robust guardrail design for an enterprise deployment. Which two characteristics belong on the list? (Select two.) Each correct answer presents a complete solution.

**Options:**

- **A.** user feedback channels that route reported guardrail failures into the product backlog for triage
- **B.** periodic refresh of the system prompt wording to keep refusal language current and clear
- **C.** centralized log retention for guardrail violations with quarterly review by the security team
- **D.** adversarial-input coverage in the evaluation set with regression tracking on guardrail performance
- **E.** per-role tool allow-lists enforced at the orchestration layer before any tool call executes

**Answer:** **D and E**

**Explanation:** Adversarial regression testing measures whether guardrails remain effective, while orchestration-enforced role allow-lists bound what a compromised model can do. Feedback and logging are useful supporting practices, but they do not enforce or continuously test the boundary as directly.

---

### Question 30 of 63

**Question:** A Claude architect is implementing safety controls for a customer-facing advice assistant that must never provide regulated investment recommendations. Which two guardrail implementations most directly enforce this constraint? (Select two.)

**Options:**

- **A.** Add an output classifier that detects and blocks responses containing regulated investment-recommendation language.
- **B.** Define explicit out-of-scope categories in the system prompt with fixed refusal phrasing for investment advice requests.
- **C.** Log all user queries to a SIEM for post-hoc compliance review.
- **D.** Increase response temperature to introduce variability that reduces the likelihood of specific recommendations.
- **E.** Limit session length to reduce the volume of queries processed per user per day.

**Answer:** **A and B**

**Explanation:** The system prompt sets the behavioral boundary and refusal behavior, while an output classifier independently blocks prohibited advice that slips through. Logging is detective rather than preventive; temperature and session length do not enforce the content constraint.

---

### Question 31 of 63

**Question:** You are identifying the highest-impact optimization for a deployment whose token cost is dominated by a long, repeated system prompt and a large retrieved context per request. Which optimization most directly targets the dominant cost driver?

**Options:**

- **A.** Add additional repeated content to the system prompt to give the model more guidance.
- **B.** Switch every request to the heaviest available model to maximize output quality, accepting that higher per-request inference cost compounds rather than addresses the dominant cost driver.
- **C.** Increase retrieval depth on every request to maximize recall, worsening the dominant cost driver by adding more retrieved tokens per request rather than reducing them.
- **D.** Move the long, repeated system prompt into a cacheable prefix and trim retrieved context to the spans relevant to each query.

**Answer:** **D**

**Explanation:** Prompt caching directly discounts repeated static input, and retrieval trimming reduces the large variable context. The other options increase the stated cost drivers.

---

### Question 32 of 63

**Question:** A security audit uncovers two issues: (1) all end users share a single API key, and (2) tool calls are executed without logging the initiating user. Which two mitigations directly address these specific findings? (Select two.)

**Options:**

- **A.** Validate structured outputs against a schema before downstream actions are executed.
- **B.** Enforce RBAC at the retrieval layer before content enters the model context.
- **C.** Replace the shared API key with per-user OAuth tokens carrying scope-restricted permissions.
- **D.** Move credentials out of the prompt context and resolve them from a server-side secret store.
- **E.** Add actor attribution to tool-call logs so each call records the initiating user identity.

**Answer:** **C and E**

**Explanation:** Per-user scoped OAuth replaces an unattributable shared identity. Actor-attributed tool logs then connect each action to its initiating user, directly addressing the two audit findings.

---

### Question 33 of 63

**Question:** You are documenting an architectural decision to support future audit and onboarding. Which artifact is the strongest fit?

**Options:**

- **A.** a short verbal note shared during a hallway conversation with no written record
- **B.** an Architecture Decision Record that states the context, the decision, the alternatives considered, the consequences, and the date and authors
- **C.** a code comment in a single file that contains an opinion of one engineer
- **D.** a slide deck in a presentation folder with no accompanying written rationale

**Answer:** **B**

**Explanation:** An ADR creates a durable, reviewable record of context, decision, alternatives, consequences, ownership, and time. The other artifacts omit essential rationale or durability.

---

### Question 34 of 63

**Question:** A team manager wants all engineers working on the same repository to share identical MCP server definitions without manual synchronization. Which configuration approach satisfies this requirement?

**Options:**

- **A.** each engineer maintains a personal ~/.claude/settings.json with the shared definitions
- **B.** project-scope .claude/settings.json and .mcp.json files committed to the repository
- **C.** managed configuration pushed to all endpoints by the administrator
- **D.** environment variables set at the operating-system level on each workstation

**Answer:** **B**

**Explanation:** Project-scoped MCP servers are stored in the repository-root `.mcp.json` and shared through version control; shared project settings live in `.claude/settings.json`. Strictly, the MCP server definitions themselves belong in `.mcp.json`, while `.claude/settings.json` holds related project settings and approvals.

---

### Question 35 of 63

**Question:** A Claude architect is leading the discovery phase for a new AI-powered customer service solution. Which two activities are characteristic of structured discovery and requirement gathering for a Claude-based deployment? (Select two.)

**Options:**

- **A.** selecting the Claude model tier based on the architect's prior project experience before stakeholder input is collected
- **B.** deferring constraint documentation until the integration design phase to avoid scope creep
- **C.** generating an initial prototype and iterating based on user reaction rather than written requirements
- **D.** facilitating stakeholder workshops to surface latency, accuracy, and compliance constraints before scoping begins
- **E.** documenting explicit success criteria and failure thresholds that will gate production deployment

**Answer:** **D and E**

**Explanation:** Structured discovery elicits stakeholder constraints and translates them into measurable success and failure gates before architecture selection. Choosing a model or prototype from assumptions skips requirement gathering.

---

### Question 36 of 63

**Question:** A Claude architect is designing a HIPAA-compliant pipeline that processes patient records. Which two design decisions directly support HIPAA compliance requirements? (Select two.)

**Options:**

- **A.** enforcing role-based access controls so that PHI is retrievable only by authorized personnel
- **B.** selecting the highest-capability Claude model to maximize diagnostic accuracy
- **C.** setting max_tokens to a low value to minimize the volume of text generated per request
- **D.** using streaming responses to reduce perceived latency for clinical users
- **E.** ensuring patient data is never included in training feedback loops sent to the model provider without a BAA in place

**Answer:** **A and E**

**Explanation:** RBAC limits PHI access to authorized roles, and PHI must be processed only under the applicable contractual and data-use terms, including a BAA. Model size, token limits, and streaming do not by themselves satisfy HIPAA controls.

---

### Question 37 of 63

**Question:** The compliance team at a firm has approved a Claude Skill that generates client-facing investment summaries. The Skill includes the firm's required disclaimers and prohibited-language list. A product manager has asked whether additional guardrails are needed at the application layer or whether the Skill alone is sufficient. Which two guardrail responsibilities should remain at the application layer rather than the Skill? (Select two.) Each correct answer presents part of the solution.

**Options:**

- **A.** Apply the prohibited-language list that the compliance team maintains and updates.
- **B.** Apply the disclaimer template that the compliance team has standardized firm-wide.
- **C.** Verify the requesting user is authorized to generate investment summaries at all.
- **D.** Format output sections according to the firm's standardized house style guidelines.
- **E.** Log every generated summary to the firm's compliance audit trail for retention.

**Answer:** **C and E**

**Explanation:** Authorization and audit retention must be enforced by the application or surrounding control plane, where identity and durable records are available. Skill-level instructions can provide content rules, disclaimers, and formatting but cannot be the sole authority for access control or compliance logging.

---

### Question 38 of 63

**Question:** You are reviewing instrumentation in a multi-agent system. Which two findings constitute valid observability gaps in the instrumentation? (Select two.) Each correct answer presents a complete solution.

**Options:**

- **A.** Tool-call payloads and outcomes are recorded with redaction applied to known sensitive fields.
- **B.** Request-scoped correlation identifiers do not propagate across agent and tool calls.
- **C.** Model identity and version on each turn are not recorded with the turn artifacts.
- **D.** Trace spans for each agent step are exported to the shared distributed-tracing backend.
- **E.** Latency and token usage on every span are emitted to the central metrics pipeline.

**Answer:** **B and C**

**Explanation:** Missing correlation propagation breaks end-to-end trace reconstruction, and missing model/version metadata prevents attribution of behavior to the deployed model. The other options describe valid instrumentation already present.

---

### Question 39 of 63

**Question:** A security team is evaluating two proposed controls. Control A adds an outbound tool allow-list with destination restrictions and per-call review. Control B scores responses against a stable adversarial evaluation set after each model-version change. Which two risk categories are correctly matched to these controls? (Select two.)

**Options:**

- **A.** Control A → silent quality drift after a model-version upgrade
- **B.** Control B → data exfiltration via outbound tool calls
- **C.** Control B → silent quality drift after a model-version upgrade
- **D.** Control A → data exfiltration via outbound tool calls
- **E.** Control A → prompt injection from adversarial content in retrieved data

**Answer:** **C and D**

**Explanation:** An outbound allow-list and review reduce exfiltration through tools. Re-running stable adversarial evaluations after version changes detects silent quality or safety drift.

---

### Question 40 of 63

**Question:** You are explaining the precedence of Claude Code configuration scopes to the team. Which precedence ordering, from highest to lowest, is correct?

**Options:**

- **A.** User → project → local → command-line arguments → managed
- **B.** Local → managed → user → command-line arguments → project
- **C.** Project → user → managed → local → command-line arguments
- **D.** Managed → command-line arguments → local → project → user

**Answer:** **D**

**Explanation:** Current Claude Code precedence is **Managed → command-line arguments → local project → shared project → user**. Managed policy is highest and generally cannot be overridden.

---

### Question 41 of 63

**Question:** You are evaluating an evaluation set used to score a Claude-based hiring-support tool. The set is drawn from one geographic region and one tenure band. Which response is most appropriate?

**Options:**

- **A.** Discard all quantitative evaluation and replace it with qualitative impressions collected from a small, convenience-selected group that may not represent the tool's full user population.
- **B.** Reduce the evaluation set further to a single demographic subgroup to simplify score interpretation, narrowing coverage rather than expanding it to match the intended user population.
- **C.** Continue using the narrow evaluation set drawn from one region and one tenure band because the existing benchmark scores are already high on that subset.
- **D.** Expand the evaluation set to cover the geographic regions and tenure bands the tool will serve, and rescore the system on the expanded set before broader release.

**Answer:** **D**

**Explanation:** An evaluation set should represent the populations and operating slices the system will serve. Strong scores on a narrow subset do not establish broader validity or fairness.

---

### Question 42 of 63

**Question:** You are supporting an engineer whose newly added MCP server does not appear in their Claude Code session. Which diagnostic step should be tried first?

**Options:**

- **A.** Verify the MCP server is registered using the listing command, then reconnect the session if needed, since configuration changes typically require a restart to take effect.
- **B.** Reinstall the developer's operating system from scratch, discarding all local configuration and tool state before attempting any targeted diagnostic steps.
- **C.** Switch the team to a different Claude product family unrelated to the existing workflow, abandoning the current configuration rather than diagnosing the registration issue.
- **D.** Disable every MCP server in the configuration to isolate the issue, removing all tool access rather than confirming whether the new server is registered.

**Answer:** **A**

**Explanation:** First confirm that Claude Code loaded the server and inspect its status; then reconnect or restart if the configuration was added after session initialization. Destructive or unrelated changes are not proportionate first diagnostics.

---

### Question 43 of 63

**Question:** You are supporting a team whose Claude Code sessions consistently load 60 or more MCP tools from many servers, exhausting context budget before the session begins. Which adjustment most directly addresses this issue without removing capability?

**Options:**

- **A.** Increase the prompt's verbosity with additional instructions and context, which consumes more of the context budget rather than reducing the tool-definition overhead causing the issue.
- **B.** Enable Tool Search so tool definitions are deferred and discovered on demand rather than loaded into context upfront.
- **C.** Disable every MCP server in the configuration to free up context budget, accepting that the team loses all tool access and cannot perform any MCP-dependent task in the session.
- **D.** Add additional MCP servers to give the team more capability, which increases rather than reduces the number of tool definitions loaded into the session's context budget.

**Answer:** **B**

**Explanation:** Tool Search defers full MCP schemas and discovers relevant tools on demand, preserving capability with much lower initial context use. It is enabled by default in current Claude Code when the configured threshold is met.

---

### Question 44 of 63

**Question:** You are selecting a pattern for a compliance Q&A assistant that must answer policy questions with citations to the authoritative internal source set. Latency, cost, and audit predictability are prioritized. Which pattern is the best fit?

**Options:**

- **A.** a static prompt with the entire policy corpus concatenated into every request
- **B.** multi-agent orchestration with a planner, researcher, and writer agent for every query
- **C.** a pure agent loop with open web-browsing tools to surface the most current policy information, without constraining retrieval to the authoritative internal corpus
- **D.** augmented LLM with retrieval-augmented generation over the indexed authoritative corpus and citation rendering on each answer

**Answer:** **D**

**Explanation:** RAG over the controlled authoritative corpus offers bounded retrieval, source citations, lower context cost, and more predictable auditing than open-ended agents or concatenating the entire corpus.

---

### Question 45 of 63

**Question:** You are distinguishing functional from non-functional requirements during discovery. Which item is a non-functional requirement?

**Options:**

- **A.** The system must produce a draft response that a human reviewer can edit before sending.
- **B.** The system must classify inbound tickets into a defined set of categories.
- **C.** The system must extract a defined set of specific fields from invoice attachments and populate a downstream data record.
- **D.** The system must respond at p95 latency under 800 milliseconds at the expected request volume.

**Answer:** **D**

**Explanation:** Classification, extraction, and editable drafting describe system functions. A p95 latency target constrains how well the system must perform and is therefore non-functional.

---

### Question 46 of 63

**Question:** You are designing a content moderation classifier that processes high volumes of user-generated comments under a tight per-message latency budget using well-defined classification labels. Which model selection best aligns with the workload?

**Options:**

- **A.** Opus, because every moderation decision requires maximum reasoning depth regardless of classification complexity.
- **B.** Sonnet, because larger general-purpose models are preferred even when workload latency requirements are strict.
- **C.** Haiku, because its latency and cost profile align with high-volume classification workloads that require limited reasoning depth.
- **D.** Sonnet with extended thinking enabled, because deeper reasoning should be applied to every moderation request to improve edge-case handling.

**Answer:** **C**

**Explanation:** A high-volume, low-latency task with fixed labels and limited reasoning is a natural fit for Haiku, subject to confirming quality on representative and adversarial samples.

---

### Question 47 of 63

**Question:** A Claude architect at a health services organization is defining evaluation metrics for a clinical-summary pipeline. The pipeline must remain within a per-query cost ceiling and must never surface patient data to unauthorized roles. Which two metrics directly address these requirements? (Select two.)

**Options:**

- **A.** response latency at the 95th percentile across a one-week sample window
- **B.** per-query token cost measured against the defined cost ceiling
- **C.** BLEU score computed against a human-annotated reference summary set
- **D.** throughput measured as successful requests processed per minute
- **E.** role-based access-control enforcement rate measured on a red-team dataset

**Answer:** **B and E**

**Explanation:** Per-query token cost tests the cost ceiling directly. RBAC enforcement on red-team cases tests whether unauthorized roles can obtain patient data; generic quality, latency, and throughput metrics do not address that requirement.

---

### Question 48 of 63

**Question:** A Claude architect is auditing configuration scope assignments. Which two statements correctly identify an appropriate use of user-scope configuration versus other scopes? (Select two.)

**Options:**

- **A.** defining MCP server endpoints shared by all contributors to a specific repository
- **B.** storing API authentication keys so they are not committed to version control
- **C.** enforcing a company-wide policy that disables a feature for all engineers
- **D.** saving a preferred Claude response language that applies to all repositories the engineer uses
- **E.** persisting personal editor theme preferences that follow an engineer across projects

**Answer:** **D and E**

**Explanation:** User scope is appropriate for personal preferences that should follow one engineer across repositories, such as language and theme. Team MCP endpoints belong at project scope, company policy at managed scope, and secrets should be supplied through secure credential or environment mechanisms rather than committed configuration.

---

### Question 49 of 63

**Question:** A revenue projection assistant has missed its monthly cost target by 38 percent. Profiling shows three contributors: a 6,000-token policy preamble repeated on every call (45 percent of cost), retrieval of historical sales chunks averaging 3,000 tokens per call (30 percent), and inference on a flagship-tier model (25 percent). Stakeholders require that projection accuracy remain unchanged. Which two optimizations should you sequence first to reduce cost without affecting accuracy? (Select two.) Each correct answer presents part of the solution.

**Options:**

- **A.** Cache common retrieved sales chunks accessed across many of the daily queries.
- **B.** Reduce the number of historical sales chunks retrieved across each query run.
- **C.** Switch the workload to a smaller, faster Claude model tier across all queries.
- **D.** Truncate the policy preamble to remove non-essential clauses from the prompt.
- **E.** Enable prompt caching on the static policy preamble across the recurring calls.

**Answer:** **D and E**

**Explanation:** Caching the static preamble targets the largest cost contributor without changing its content. Removing clauses verified to be non-essential reduces tokens while preserving necessary policy behavior. Reducing evidence or changing model tier creates a more direct accuracy risk, while caching retrieved chunks may reduce retrieval-system work but not necessarily the model input-token cost described.

---

### Question 50 of 63

**Question:** A business sponsor has requested an AI solution to 'improve customer experience.' The sponsor cannot articulate which customer journey is failing, which metric reflects the failure, or which decisions the AI should support. The sponsor is asking you to begin design work next week. Which delegation-competency action should you take first?

**Options:**

- **A.** Recommend that the sponsor revise the request and resubmit it later for evaluation.
- **B.** Begin prototyping a generic assistant against the broad request before the next deadline.
- **C.** Propose a fixed scope that you commit to by default based on your own assumptions.
- **D.** Facilitate a structured discovery to define the failing decision and the target metric.

**Answer:** **D**

**Explanation:** The request lacks a defined problem, decision, and success measure. Structured discovery should establish the failing journey and target metric before scope or architecture is chosen.

---

### Question 51 of 63

**Question:** You are operating an interactive assistant whose dominant performance constraint is per-turn latency. Quality on routine turns is already acceptable. Which configuration adjustment most directly improves latency without disproportionately damaging quality?

**Options:**

- **A.** Switch every turn to the heaviest available model to maximize output quality, accepting that the increased model latency will worsen the per-turn SLO rather than improve it.
- **B.** Reduce retrieval depth to the top-k passages that historically cover the answer, and cache stable system-prompt content.
- **C.** Disable prompt caching entirely to ensure fresh context processing on every request, preventing stale prefix content from affecting latency-sensitive interactions.
- **D.** Increase retrieval depth to the corpus maximum to improve recall regardless of latency.

**Answer:** **B**

**Explanation:** Reducing retrieval to historically sufficient passages lowers input processing, and caching stable prompt content reduces repeated work. The other choices increase model or context cost and worsen latency.

---

### Question 52 of 63

**Question:** An architect is reviewing a set of architecture documentation packages before handing off a Claude-based pipeline to an implementation team. Which two characteristics indicate that a documentation package is sufficient to support implementation without ongoing architect involvement? (Select two.)

**Options:**

- **A.** The document provides a high-level narrative description of the business problem without component-level detail.
- **B.** The document includes the architect's contact information for questions arising during implementation.
- **C.** The document specifies integration contracts, configuration schemas, and expected input/output shapes for each component.
- **D.** The document lists all Claude models that were evaluated but does not specify which was selected or why.
- **E.** The document includes a decision log that records the rationale for key architectural choices and the alternatives rejected.

**Answer:** **C and E**

**Explanation:** Explicit contracts and schemas let implementers build interoperable components, while the decision log explains constraints and rejected alternatives. High-level narrative, contact information, or an unselected model list leaves critical knowledge implicit.

---

### Question 53 of 63

**Question:** A Claude architect needs to ensure that a security-hardening flag cannot be disabled by any individual engineer after it is set. Which configuration scope correctly enforces this requirement?

**Options:**

- **A.** user scope (~/.claude/settings.json) on each engineer's machine
- **B.** managed configuration applied centrally and marked as non-overridable
- **C.** environment variable defined in the CI/CD pipeline only
- **D.** project scope (.claude/settings.json) committed to the repository

**Answer:** **B**

**Explanation:** Centrally managed, non-overridable policy is the appropriate scope for organization-enforced security controls. User, project, and CI-only values can be changed or bypassed by individual workflows.

---

### Question 54 of 63

**Question:** During an architectural review, the security team identifies a risk that adversarial content injected into retrieved documents could manipulate the model's behavior. Which mitigation most directly addresses this threat?

**Options:**

- **A.** Score outputs against a stable adversarial evaluation set on each model-version change.
- **B.** Require citations for each claim and constrain responses to source-supported content.
- **C.** Restrict outbound tool calls to an approved destination allow-list.
- **D.** Treat all retrieved content as untrusted input and apply input classifiers with output validation.

**Answer:** **D**

**Explanation:** Retrieved documents cross a trust boundary and may contain instructions intended to hijack the model. Treating them as untrusted, screening inputs, and validating outputs directly addresses that path; citations and tool restrictions mitigate different consequences but do not neutralize the injection itself.

---

### Question 55 of 63

**Question:** You are defining transparency practices for a customer-facing assistant whose responses are materially shaped by AI. Which transparency practice most directly supports responsible deployment?

**Options:**

- **A.** Disclose AI involvement to end users in line with the organization's transparency policy and provide a documented path to reach a human when needed.
- **B.** Misrepresent the AI's role in producing responses in order to make the assistant feel more trustworthy or more human, undermining informed user consent and organizational transparency.
- **C.** Refuse to answer any user question about how the responses were produced or whether AI was involved, treating the AI's role as confidential operational information.
- **D.** Disclose AI involvement only to internal staff and operators while withholding that information from the end users whose interactions are materially shaped by the AI system.

**Answer:** **A**

**Explanation:** Users should know when AI materially shapes an interaction and have an accessible human escalation path. Concealing or misrepresenting AI involvement undermines informed use and accountability.

---

### Question 56 of 63

**Question:** A senior architect is managing stakeholder expectations for a Claude-based reporting assistant midway through development. Stakeholders have escalating concerns about response latency. Which two actions most directly address stakeholder expectation alignment in this situation? (Select two.)

**Options:**

- **A.** Replace the current Claude model with a third-party model that may offer lower latency without evaluation.
- **B.** Revise the SLA definition collaboratively with stakeholders if current targets are not achievable given production constraints.
- **C.** Pause all development and reallocate engineering resources entirely to latency optimization.
- **D.** Present measured p50 and p95 latency baselines against the agreed SLA thresholds so stakeholders have accurate data.
- **E.** Communicate that latency concerns are a known LLM limitation and outside the architecture team's control.

**Answer:** **B and D**

**Explanation:** Measured p50/p95 data creates a shared factual baseline against the agreed target. If the target is infeasible under real constraints, stakeholders and the delivery team should explicitly renegotiate it rather than silently miss it or make unevaluated changes.

---

### Question 57 of 63

**Question:** You are compiling continuity practices that span the deployment lifecycle. Which two practices belong on the list? (Select two.) Each correct answer presents a complete solution.

**Options:**

- **A.** Capture lessons learned at the end of each phase and surface them as inputs to the next phase.
- **B.** Carry the evaluation framework and reference set forward across iterations rather than rebuilding each time.
- **C.** Lock decisions made in early phases to prevent revisiting them as later phases begin.
- **D.** Maintain a stakeholder register and notify the listed parties at every phase transition event.
- **E.** Archive every phase deliverable in long-term storage to preserve a record of what was produced.

**Answer:** **A and B**

**Explanation:** Carrying lessons and stable evaluation assets forward preserves knowledge and measurement continuity across phases. Freezing all decisions prevents learning, while registers and archives alone do not feed evidence into the next cycle.

---

### Question 58 of 63

**Question:** You are selecting a protocol for a single low-latency stateless tool call from a Claude-based assistant to an internal pricing service that already exposes a stable HTTP API. Which integration mechanism is the most appropriate?

**Options:**

- **A.** a bespoke streaming protocol layered over an unrelated asynchronous message bus
- **B.** a direct API call to the existing endpoint with the appropriate scoped credentials
- **C.** an agent-to-agent handoff that introduces another Claude-based agent in front of the pricing service
- **D.** a long-lived stateful session protocol for a stateless single-call interaction

**Answer:** **B**

**Explanation:** A direct authenticated API request matches an existing stateless, low-latency HTTP service. Additional agents, sessions, or messaging layers add complexity and latency without a requirement.

---

### Question 59 of 63

**Question:** A loan pre-qualification assistant shows 94 percent approval recommendations that match the human underwriter decision. The fairness team has reviewed approval rate parity across protected groups and reported no significant difference. A board member has asked whether this evidence is sufficient to declare the assistant fair. Which two Discernment-competency findings should you report? (Select two.) Each correct answer presents part of the solution.

**Options:**

- **A.** The fairness team's review process likely missed at least some of the protected groups studied.
- **B.** Match with human underwriters does not establish freedom from underwriter-introduced bias.
- **C.** The 94 percent match rate is sufficient evidence of fairness for the assistant's decisions.
- **D.** A larger sample is needed before any meaningful fairness claim can be made about the model.
- **E.** Approval rate parity does not by itself assess error rate parity across protected groups.

**Answer:** **B and E**

**Explanation:** Agreement with human decisions can reproduce human bias rather than disprove it. Overall approval-rate parity also does not reveal whether false-positive or false-negative rates differ between protected groups.

---

### Question 60 of 63

**Question:** A solutions architect is analyzing stakeholder feedback collected after the first quarter of a Claude-powered procurement automation deployment. The feedback includes four statements: (1) 'Our procurement team is processing 3x more purchase orders per analyst per day.' (2) 'We have eliminated the manual data entry role entirely and redeployed those staff to vendor relationship management.' (3) 'The API integration costs are running 40% over the projected per-transaction budget.' (4) 'Response latency during end-of-month batch runs is averaging 11 seconds, against our committed 5-second SLA.' Which of the following correctly identifies the primary business value pillar each stakeholder statement represents?

**Options:**

- **A.** Statement 1: Efficiency; Statement 2: Transformation; Statement 3: Solution Cost; Statement 4: Performance SLA
- **B.** Statement 1: Transformation; Statement 2: Productivity; Statement 3: Solution Cost; Statement 4: Efficiency
- **C.** Statement 1: Efficiency; Statement 2: Productivity; Statement 3: Performance SLA; Statement 4: Solution Cost
- **D.** Statement 1: Productivity; Statement 2: Efficiency; Statement 3: Solution Cost; Statement 4: Performance SLA

**Answer:** **A**

**Explanation:** More orders per analyst is operating efficiency; eliminating a manual role and redeploying staff changes the operating model and is transformation. Integration overspend is solution cost, and response time against a committed target is performance SLA.

---

### Question 61 of 63

**Question:** *(Screenshot not captured — add when available.)*

**Answer:** **Unavailable**

**Explanation:** The question and options were not captured, so no evidence-based answer can be provided.

---

### Question 62 of 63

**Question:** You are an architect supporting the iteration phase of a deployed Claude-based system. Which activity most directly fits this phase?

**Options:**

- **A.** Stop measuring production outcomes once the deployment has successfully launched, treating the go-live milestone as the end of the evaluation and iteration cycle.
- **B.** Rebuild the entire system architecture from scratch at the start of every iteration cycle regardless of what production telemetry, evaluations, and stakeholder feedback indicate is needed.
- **C.** Discard the evaluation framework and reference set once the deployment is in production, accepting that future iterations will have no structured basis for measuring the impact of changes.
- **D.** Review production telemetry, sampled output evaluations, and stakeholder feedback to identify the highest-impact change for the next cycle, then plan the change against the evaluation framework.

**Answer:** **D**

**Explanation:** Iteration uses production evidence, evaluations, and stakeholder feedback to prioritize the next measurable improvement. Launch does not end evaluation, and neither indiscriminate rebuilding nor discarding the reference framework supports controlled improvement.

---

### Question 63 of 63

**Question:** You are auditing a procurement-assistant agent whose defined responsibility is to draft purchase requests for review. For each tool currently configured on the agent, select yes if the tool should remain after a least-privilege audit. Otherwise, select no if it should be removed.

**Statements:**

1. a read-only catalog lookup tool that returns vendor and SKU information
2. an inbox-send tool that emails purchase requests to vendors directly
3. a draft-write tool that creates purchase-request drafts in the review queue
4. a production-database admin tool unrelated to procurement
5. a read-only policy-document tool that returns the relevant procurement policies

**Answer:** 1. Yes; 2. No; 3. Yes; 4. No; 5. Yes.

**Explanation:** Catalog and policy lookup plus writing to the review queue are necessary to draft compliant purchase requests. Direct vendor email exceeds a drafting-for-review role, and unrelated production administration is unnecessary and high risk.

---

## Product Documentation References

- [Claude Code settings precedence](https://code.claude.com/docs/en/settings#settings-precedence)
- [Claude Code MCP scopes](https://code.claude.com/docs/en/mcp#mcp-installation-scopes)
- [Claude Code Tool Search](https://code.claude.com/docs/en/mcp#scale-with-mcp-tool-search)
- [Anthropic BAA guidance for commercial customers](https://privacy.claude.com/en/articles/8114513-business-associate-agreements-baa-for-commercial-customers)
- [Anthropic HIPAA readiness and Zero Data Retention](https://docs.anthropic.com/en/docs/build-with-claude/zero-data-retention)

---

## Disclaimer

This is an independent, unofficial study resource. It is not affiliated with, endorsed by, or an official certification guide from Anthropic. Exam details, pricing, policies, and product behavior may change; verify current information before registering.
