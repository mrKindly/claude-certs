# Claude Certified Developer — Foundations Practice Questions

An unofficial practice guide for the **Claude Certified Developer — Foundations** exam.

> **53 scenario-based practice questions** aligned with the published exam scope.
>
> Each question includes its options, the likely intended answer, and an explanation.

## Exam Overview

- **Role:** Developer
- **Level:** Foundations
- **Length:** 120 minutes
- **Questions:** 53
- **Language:** English
- **Price:** $125 USD
- **Validity:** 12 months
- **Delivery:** Online proctored or Pearson test center
- **Question types:** Multiple choice and multiple response
- **Passing score:** 720 on a 100–1,000 scaled score

The exam validates hands-on work with Claude: API integration, agents and workflows, prompt and context engineering, evaluation and debugging, model selection and cost optimization, custom tools and MCP servers, and security and safety practices.

### Domains Covered

- **Applications and Integration:** 33.1%
- **Model Selection and Optimization:** 16.8%
- **Agents and Workflows:** 14.7%
- **Prompt and Context Engineering:** 11.0%
- **Tools and MCPs:** 10.6%
- **Security and Safety:** 8.1%
- **Claude Code:** 3.1%
- **Eval, Testing, and Debugging:** 2.6%

> **Note:** The percentages above describe the published exam blueprint. Individual practice questions can exercise more than one domain, so the question bank preserves its original order instead of forcing each question into a single category.

## How to Use It

1. Choose an answer before checking any external references.
2. For **Select two** and other multi-select questions, pick exactly the number of answers the prompt specifies.
3. For ordering questions, determine the correct sequence of numbered steps.
4. Verify product-specific behavior against current [Anthropic documentation](https://docs.anthropic.com/), because APIs and recommended practices evolve.

---

## Practice Questions

### Question 1 of 53

**Question:** A teammate has asked you to explain when a Skill would be the right choice over an MCP server. The teammate is unsure how the two differ in practice when both can be reused across teams. How would you explain the distinction?

**Options:**
- **A.** A Skill bundles prompts, scripts, and data into a package the model loads as a unit while a MCP server exposes resources, tools, and prompts through a standard client interface.
- **B.** A Skill and an MCP server are equivalent extension mechanisms that the team can use interchangeably for any reusable capability that needs to be accessible across teams.
- **C.** A Skill is the older mechanism and an MCP server is the newer one, so the team should prefer an MCP server for any reusable capability that the team builds going forward.
- **D.** A Skill is preferable for cross-team reuse because it loads more efficiently than an MCP server during normal operation in the team's typical multi-team workloads.

**Answer:** A

**Explanation:** A Skill packages reusable instructions and supporting files that Claude can progressively load for a task. An MCP server is a running integration that exposes tools, resources, and prompts through the standardized MCP protocol; “loads as a unit” is the closest option, but Skills use progressive disclosure in practice.

---

### Question 2 of 53

**Question:** Your Claude application's content policy specifies categories of content it should not produce under any circumstance. The application currently has no mechanism to enforce this policy, and content matching these categories is appearing in the application's output. How would you enforce the content policy?

**Options:**
- **A.** Remove the content policy entirely and let any output reach users during normal operation, accepting whatever content the application produces in response to incoming traffic.
- **B.** Add deterministic output filtering that checks responses against the content policy before they reach users.
- **C.** Move enforcement to users by asking them to report content policy violations after the violating content has already reached them in the application's responses.
- **D.** Enhance the system prompt to contain explicit instructions for the categories to avoid, complete with examples of each category. Treat the strengthened prompt as the primary enforcement mechanism for the application's content policy across all responses.

**Answer:** B

**Explanation:** A prompt can reduce policy violations but cannot guarantee enforcement. Deterministic filtering before delivery creates an application-controlled enforcement boundary.

---

### Question 3 of 53

**Question:** You are designing an agent that handles a multi-step research task. You want the agent to break the task into smaller pieces, hand each piece to a focused subagent, and consolidate the results. The agent pattern you would apply is...

**Options:**
- **A.** a memory pattern that stores the entire research history in advance, before any subtask begins execution.
- **B.** a context-window pruning pattern that drops each subtask's content after the agent moves on.
- **C.** an orchestrator and subagent pattern with specialized subagents assigned to each subtask.
- **D.** a single tool-use loop that includes every tool the agent might need across all subtasks.

**Answer:** C

**Explanation:** An orchestrator can decompose the work, assign bounded tasks to specialized subagents, and synthesize their results. The other choices neither provide specialization nor coordination.

---

### Question 4 of 53

**Question:** You are building an agent that needs to call several internal APIs and a database in a structured, repeatable way. Your team has decided to use the Claude Agent SDK rather than build a custom loop. You are setting up the agent's tool definitions and execution loop. How would you set up the tools and execution loop?

**Options:**
- **A.** Call the Messages API directly and let the model format its tool calls in plain text.
- **B.** Use the SDK's tool interface and loop, with conversation history stored in a separate team database.
- **C.** Use the SDK's tool interface and write the loop and history layer in the team's own code.
- **D.** Use the SDK's tool interface and let the SDK handle the loop, dispatch, and history.

**Answer:** D

**Explanation:** The Claude Agent SDK supplies the agentic loop and tool-dispatch machinery, including support for custom tools and sessions. Reimplementing those layers would discard a primary benefit of choosing the SDK.

---

### Question 5 of 53

**Question:** You are setting up the configuration management approach for a new Claude Code project. Your team will use CLAUDE.md files and settings.json files to control behavior, and you want to make sure changes are tracked and reviewable. The configuration management approach would...

**Options:**
- **A.** duplicate CLAUDE.md and settings.json files in multiple repositories to provide redundancy, on the grounds that a single source of truth is risky for project configuration.
- **B.** version-control CLAUDE.md and settings.json files alongside the project's source code, with changes reviewed through standard pull request workflows the team applies.
- **C.** version-control CLAUDE.md alongside the project's source code and settings.json files in a separate repository from the project's source code.
- **D.** version-control CLAUDE.md and settings.json files in a separate repository from the project's source code, so configuration evolves independently from the application code over time.

**Answer:** B

**Explanation:** Project configuration should evolve with the code it governs. Version control and pull-request review make configuration changes traceable, reproducible, and reviewable.

---

### Question 6 of 53

**Question:** Your Claude agent has access to a tool that retrieves customer records. A teammate has noticed that the agent occasionally calls the tool with arguments the schema does not declare, and the tool's downstream service returns an error each time. The teammate proposes loosening the schema so the tool accepts whatever arguments the model produces. How would you respond?

**Options:**
- **A.** Loosen the schema as the teammate proposed so the downstream service receives every call the agent makes during normal operation.
- **B.** Keep the schema strict, validate arguments before dispatching, and return a structured error so the agent can retry.
- **C.** Add a system prompt instruction telling the model to produce schema-conforming arguments, treating the prompt instruction as the primary mechanism for keeping the agent's tool calls valid.
- **D.** Remove the schema entirely and rely on the downstream service to reject invalid calls, treating the downstream service as the team's primary enforcement layer.

**Answer:** B

**Explanation:** Accepting undeclared arguments merely moves predictable failures downstream. Strict validation—using strict tool use where supported—plus a structured tool error lets the agent correct the call without weakening the contract.

---

### Question 7 of 53

**Question:** You are starting a new Claude application and have a small set of well-labeled examples that demonstrate the desired output format. You want to use these examples to guide Claude's behavior. How would you guide the application's behavior?

**Options:**
- **A.** Train a custom model on the labeled examples before deployment so that the application does not need to include the examples in any prompt during operation.
- **B.** Use multi-shot prompting by including the labeled examples in the prompt so Claude can match the desired output format on each request.
- **C.** Use zero-shot prompting and rely on the model's general capability to produce the desired output format consistently across all incoming requests.
- **D.** Embed the examples in a database and retrieve them at runtime as reference material for the team.

**Answer:** B

**Explanation:** A small set of labeled demonstrations is a direct fit for multi-shot prompting. It teaches the expected format in context without requiring custom model training.

---

### Question 8 of 53

**Question:** You are choosing between using STDIO-based communication and HTTP-based communication for an MCP server. The server will be invoked by a Claude Code session running locally. Which communication pattern would you use?

**Options:**
- **A.** STDIO and HTTP simultaneously for redundancy, with the team running two communication patterns at the same time across Claude Code sessions.
- **B.** HTTP polling against the MCP server, treating HTTP as a substitute for the standard MCP communication patterns.
- **C.** STDIO because STDIO is well-suited to local process communication and avoids unnecessary network setup.
- **D.** HTTP on the grounds that HTTP is preferable to STDIO in any context the application might encounter during normal operation.

**Answer:** C

**Explanation:** STDIO is the usual fit when Claude Code launches and communicates with a local MCP subprocess. It avoids deployment, networking, and authentication overhead that a remote HTTP transport may require.

---

### Question 9 of 53

**Question:** A teammate has asked you to explain why your Claude agent's tools include detailed descriptions in the tool definition, even when the tool name is already descriptive. The teammate suggests removing the descriptions to simplify the tool definitions. How would you respond?

**Options:**
- **A.** Agree with the teammate because tool names are sufficient for the model to choose the right tool on every request the agent handles.
- **B.** Suggest replacing the descriptions with example calls embedded in the tool definition, treating example calls as a complete substitute for the prose description.
- **C.** Explain that the model uses the tool description to decide when to call the tool, and descriptions disambiguate cases where the tool name is not enough.
- **D.** Suggest moving the descriptions out of the tool definition and into a separate documentation file the team maintains so the tool definitions stay short and the descriptions remain available.

**Answer:** C

**Explanation:** Claude uses both a tool's name and description to decide whether and how it applies. A precise description communicates intent, constraints, and distinctions that a short name often cannot.

---

### Question 10 of 53

**Question:** A Claude application is producing outputs that drift away from the expected JSON format after several conversation turns. The first few turns produce correctly formatted output, but later turns gradually lose structure. How would you address the drift?

**Options:**
- **A.** Truncate every response to the first few characters, validate that the truncated output matches the expected JSON structure, and log any mismatches for review.
- **B.** Identify the failure mode as format drift, examine how the conversation context evolves over turns, and address the drift through context management or output validation.
- **C.** Switch to a smaller Claude model and re-test the application to determine whether the drift persists across conversation turns.
- **D.** Restart the application after every turn and monitor whether the format remains consistent across subsequent interactions.

**Answer:** B

**Explanation:** The symptom is format drift over an expanding conversation. Inspecting the changing context addresses the cause; for supported schemas, Structured Outputs is stronger than ordinary prompt-only formatting, while validation still protects the downstream boundary.

---

### Question 11 of 53

**Question:** The team is debating whether to integrate with the Claude API directly or through a third-party abstraction layer that supports multiple LLM providers. The team has identified that all current and projected use cases run on Claude, no internal customer has requested LLM portability, and the team's product roadmap does not mention multi-provider support over the next two years. The third-party abstraction would add roughly 15 percent overhead in code complexity and introduce one additional dependency. Which integration approach would you recommend?

**Options:**
- **A.** Both integration paths in parallel, where the application uses each path on different runs to compare which performs better in production over time.
- **B.** A custom multi-provider abstraction layer the team builds in-house so that the team controls every part of the abstraction the application uses for its API calls.
- **C.** Direct integration with Claude through its SDK, because no multi-provider need exists and abstraction would add complexity that does not pay off.
- **D.** The third-party abstraction layer, on the grounds that multi-provider support is valuable for any application as a matter of long-term flexibility across vendors.

**Answer:** C

**Explanation:** A provider abstraction has a real complexity and dependency cost. With no credible portability requirement, direct SDK integration is the simpler design that meets the stated roadmap.

---

### Question 12 of 53

**Question:** Your Claude application validates structured output but has been treating validation failures as terminal errors. Each validation failure causes the entire user request to fail. The team wants to handle validation failures more gracefully. How would you handle the validation failures?

**Options:**
- **A.** Treat validation failures as a recognized error path that triggers retry, repair, or fallback logic before failing the user request.
- **B.** Tell users that validation failures are unavoidable and instruct them to perform manual accuracy checks before relying on outputs.
- **C.** Pass validation failures directly to downstream systems and let each downstream system decide how to handle the malformed output.
- **D.** Disable output validation until the underlying cause of validation failures has been identified and addressed in a future release.

**Answer:** A

**Explanation:** Validation failure should be an explicit recoverable path. A bounded retry, repair request, or safe fallback can often recover before the application returns an error to the user.

---

### Question 13 of 53

**Question:** A teammate has asked you to explain the difference between context engineering and prompt engineering. They have heard the terms used interchangeably and are unsure how each applies to a Claude application that processes long-running multi-step tasks. How would you describe the distinction?

**Options:**
- **A.** Prompt engineering and context engineering each address content the team gives Claude, but the team can group them under a single workflow because the practices use overlapping techniques.
- **B.** Prompt engineering is the older term for prompt design, while context engineering is the newer term that has replaced it in modern Claude applications across the industry.
- **C.** Prompt engineering shapes individual prompts for specific outputs, while context engineering manages how content flows across turns and steps and takes steps to keep relevant state visible.
- **D.** Prompt engineering focuses on the model's response, while context engineering focuses on the user's input across many sessions in a long-running multi-step Claude application.

**Answer:** C

**Explanation:** Prompt engineering focuses on instructions and examples for a particular model interaction. Context engineering controls what information remains available, isolated, summarized, or removed throughout a longer workflow.

---

### Question 14 of 53

**Question:** A teammate has asked you to explain why the team's Claude application is billed for output tokens at a different rate than input tokens. They had assumed the rate was the same for both. How would you explain the difference?

**Options:**
- **A.** Output tokens are not billed at all, because cost is determined entirely by the input tokens sent to the model on each request.
- **B.** Output tokens are typically billed at a lower rate than input tokens, because output tokens are cheaper to produce than input tokens are to process.
- **C.** Output tokens are typically billed at the same rate as input tokens, and the apparent rate difference is a billing error to report to Anthropic.
- **D.** Output tokens are typically billed at a higher rate than input tokens, and cost models for the application should reflect both rates separately.

**Answer:** D

**Explanation:** Claude pricing normally specifies separate input and output token rates, with generated output tokens priced higher. Cost estimates therefore need to calculate the two token categories separately.

---


### Question 15 of 53

**Question:** The Claude application your team built has grown over six months, and the prompt-handling code has accumulated duplication and tangled control flow. The functionality is working, but new features are getting harder to add. How would you address this?

**Options:**
- **A.** Plan a refactoring pass to consolidate duplicated logic, separate concerns, and simplify control flow before adding new features.
- **B.** Refactor the prompt-handling code in small increments as part of each new feature ticket, treating the cleanup as a side effect of feature work.
- **C.** Continue adding features and plan a refactoring pass after the next two release cycles when the team has more bandwidth for internal work.
- **D.** Move all the prompt-handling code into a single large function to reduce the number of files developers have to navigate when reading the code.

**Answer:** A

**Explanation:** The described technical debt is already slowing feature work, so a planned refactor should establish clear boundaries and remove duplication. Continuing to attach incidental cleanup to features risks preserving the tangled design.

---

### Question 16 of 53

**Question:** Your Claude application makes high-volume API calls during business hours and very few calls overnight. The team is concerned about staying within rate limits during peak hours and wants to understand how the Claude API enforces those limits. How would you proceed?

**Options:**
- **A.** Examine the peak-hour request patterns in your application logs and smooth traffic by distributing requests more evenly across the business-hours window.
- **B.** Assess the average payload size of current API calls and consolidate requests where possible to reduce the total number of calls made during peak hours.
- **C.** Identify the rate limits, design the application to stay within them during peak hours, and use exponential backoff when limits are reached.
- **D.** Review the API documentation for streaming endpoints and evaluate whether migrating peak-hour calls to streaming reduces exposure to rate limit enforcement.

**Answer:** C

**Explanation:** The application must account for its applicable request and token rate limits under peak load. Exponential backoff with jitter is the standard response to rate-limit errors, alongside proactive capacity control.

---

### Question 17 of 53

**Question:** You are deciding between Claude models for a task. The team has identified three relevant tradeoff dimensions: quality, latency, and cost. The right model is the one that...

**Options:**
- **A.** meets the task's cost target within a defined latency budget, with quality validated against a representative sample of inputs after the model is selected.
- **B.** fits the task's quality, latency, and cost requirements together, recognizing that improving one dimension typically affects the others.
- **C.** satisfies the task's latency requirement first, then evaluated against quality and cost thresholds to confirm the selection is acceptable across all three dimensions.
- **D.** meets the task's quality requirements at an acceptable latency, with cost reviewed separately once the quality and latency bar has been established.

**Answer:** B

**Explanation:** Model selection is a multi-objective decision: sufficient quality must be achieved within acceptable latency and cost. Optimizing one dimension in isolation can make the result unsuitable overall.

---

### Question 18 of 53

**Question:** You are building a Claude application that needs to deliver model output to end users as it is generated, instead of waiting for the full response to complete. The Claude API mechanism you would use is...

**Options:**
- **A.** structured JSON output, which delivers responses only after the model has finalized the JSON shape across the entire response.
- **B.** streaming responses, which deliver tokens incrementally as the model generates them so users see output progressively.
- **C.** prompt caching, which speeds up the cost profile of future requests and does not affect the delivery timing of the first response.
- **D.** the batch API, which delivers full responses after a delay suitable for non-interactive workloads.

**Answer:** B

**Explanation:** Streaming emits response events incrementally while Claude generates the answer. This lets the interface display partial output instead of waiting for completion.

---

### Question 19 of 53

**Question:** Your Claude application is producing inconsistent outputs for similar inputs, even when using the same model and prompt. You want to debug the issue systematically. Your debugging approach would...

**Options:**
- **A.** capture full traces of input, system prompt, user messages, model output, and parameters, then analyze the differences between consistent and inconsistent runs.
- **B.** retry every request that produces an unexpected output and log the results to identify whether repeated calls converge on a consistent response pattern.
- **C.** lower the model's temperature and re-run the inconsistent inputs to determine whether the parameter change reduces output variability across runs.
- **D.** assume inconsistent outputs reflect normal LLM non-determinism and document the variability as an accepted characteristic of the application's behavior.

**Answer:** A

**Explanation:** Complete traces make controlled comparison possible by preserving prompts, messages, parameters, tool activity, and outputs. Changing temperature or retrying may mask the cause before it is understood.

---

### Question 20 of 53

**Question:** A Claude application is occasionally refusing to answer questions that should be in scope, including questions the application has answered correctly in the past. You want to investigate. What is the first step of your investigation?

**Options:**
- **A.** Assess whether the refusals cluster around specific input patterns, question types, or time periods by analyzing the distribution of refused requests in the logs.
- **B.** Examine traces of the refused requests to identify what triggers the refusal, whether input patterns, system prompt content, or other context.
- **C.** Test whether removing or adjusting those instructions resolves the behavior.
- **D.** Identify which questions have been refused and compare them against previously answered questions to determine what changed between the successful and refused interactions.

**Answer:** B

**Explanation:** The first diagnostic step is to inspect representative refused-request traces and identify the actual trigger in the input, system instructions, or surrounding context. Remediation should follow evidence about that trigger.

---

### Question 21 of 53

**Question:** Your Claude agent's hooks are currently triggered for every action, which slows down the agent significantly—even when actions pose no risk. The team wants to scope hooks more carefully. How would you scope the hooks?

**Options:**
- **A.** Disable the agent during peak hours so the hook overhead does not slow the application down during the busiest periods of the day across the application's operation.
- **B.** Scope hooks to only the high-risk actions, such as destructive operations or sensitive data access, and remove hooks from low-risk actions to balance safety with performance.
- **C.** Replace hooks with system prompt instructions on the grounds that prompt instructions can produce the same enforcement effect that hooks produce on the agent's actions.
- **D.** Disable all hooks while the team re-scopes them, treating the period of no hook enforcement as a temporary state during the re-scoping work.

**Answer:** B

**Explanation:** Hooks are most valuable at boundaries where an action has meaningful risk. Narrow matchers preserve deterministic protection for dangerous operations without imposing the same overhead on harmless actions.

---

### Question 22 of 53

**Question:** You are setting up a Claude application that will run a mix of multi-turn conversations and one-off requests. You want to use caching techniques to reduce token costs where they apply. A teammate suggests caching the model's output as well, so the application does not have to make duplicate Claude calls when similar queries arrive. You would apply prompt caching to...

**Options:**
- **A.** nothing, because prompt caching does not affect cost in any application that mixes multi-turn conversations and one-off requests in a single deployment.
- **B.** the model's output, treating the response from each request as cacheable content the application can return on similar future queries.
- **C.** the static portions of prompts that are repeated across requests, such as system prompts, instructions, or shared context.
- **D.** only the user's input portion of each request because user input is the part of the prompt that varies the most across the application's normal operation.

**Answer:** C

**Explanation:** Prompt caching applies to repeated input prefixes such as stable system instructions, tool definitions, examples, or shared context. Reusing model responses is application-level response caching, not prompt caching.

---

### Question 23 of 53

**Question:** Your enterprise has a contract with AWS that requires Claude API calls to flow through Amazon Bedrock rather than the direct Anthropic API. Your team is building a new Claude application and is unfamiliar with this constraint. How would you build the application?

**Options:**
- **A.** Build the application against the direct Anthropic API and ignore the contractual requirement to route Claude calls through Amazon Bedrock.
- **B.** Configure the application to invoke Claude through the Bedrock-compatible API path while keeping the application's logic provider-agnostic.
- **C.** Build the application against the direct Anthropic API now and migrate to Bedrock in a follow-up release once the team has more experience with the Bedrock API.
- **D.** Build two parallel implementations of every call, one for the direct Anthropic API and one for Bedrock, and pick the faster one at runtime.

**Answer:** B

**Explanation:** The contractual routing requirement makes Amazon Bedrock the required inference path. Keeping business logic separated from provider-specific invocation details also limits unnecessary coupling.

---

### Question 24 of 53

**Question:** Your Claude application has multi-step workflows where each step's output is needed only briefly before the agent moves on. The cumulative tool output is filling the context window with content that is no longer relevant. How would you handle the accumulating tool output?

**Options:**
- **A.** Switch to a smaller Claude model that processes context more efficiently and treat any quality loss as a tradeoff for the cost reduction.
- **B.** Apply prompt caching to the accumulated tool outputs so the application does not re-pay for the older content on each subsequent step.
- **C.** Apply tool output pruning to remove tool outputs that are no longer needed by later steps in the workflow.
- **D.** Keep every tool output in the context indefinitely so the agent has the full record of every step it has executed during the workflow.

**Answer:** C

**Explanation:** Tool output pruning removes transient results once later steps no longer need them. Caching old output may reduce some cost but does not recover context-window capacity.

---

### Question 25 of 53

**Question:** You are designing a Claude application that will process customer support tickets in two stages: a triage stage that classifies tickets and a response stage that drafts replies. The team is debating whether to use a single Claude call that handles both stages or separate Claude calls for each stage. How would you structure the application?

**Options:**
- **A.** Use separate Claude calls for triage and response, because each stage has distinct inputs, outputs, and success criteria that benefit from focused prompts.
- **B.** Use a single Claude call for both stages, on the grounds that a single call is cheaper than multiple calls in any production Claude application setup.
- **C.** Use a single Claude call for triage and then use a non-Claude rule-based system for response generation, on the grounds that rule-based systems are more reliable for drafting replies.
- **D.** Use multiple Claude calls in parallel that each draft a complete ticket reply, then have a fourth Claude call select the best one to send to the customer.

**Answer:** A

**Explanation:** Triage and response drafting have different contracts and evaluation criteria. Separate calls make each prompt, output schema, model choice, retry policy, and evaluation independently controllable.

---

### Question 26 of 53

**Question:** Your team's Claude application has been in production for a year, and the team has decided to formalize its testing strategy. Currently, the team writes ad-hoc tests for individual features but has no overall testing approach. What testing approach would you formalize?

**Options:**
- **A.** Adopt a test-driven development practice where unit tests are written before each feature is implemented and must pass before code is merged.
- **B.** Define unit tests for individual functions, integration tests for the Claude integration, and end-to-end tests for critical user flows, applied consistently across the codebase.
- **C.** Define a single testing approach that uses end-to-end tests and apply it consistently across all new features as they are added to the codebase.
- **D.** Continue writing ad-hoc tests as features ship and introduce a peer review step to ensure each test adequately covers the feature being released.

**Answer:** B

**Explanation:** A balanced test pyramid covers deterministic units, integration boundaries such as Claude calls and tool handling, and a smaller set of critical end-to-end flows. One test level alone leaves important failure classes uncovered.

---

### Question 27 of 53

**Question:** Your Claude application's API keys are stored in a secrets manager. The team is debating whether the same key should be used in development, staging, and production environments. How would you handle the keys across environments?

**Options:**
- **A.** Use the same key across all environments for simplicity and treat the propagation of any compromise as a known operational tradeoff for the team's key management approach.
- **B.** Rotate the same key across environments at random intervals on the grounds that random rotation provides isolation between environments without requiring distinct keys.
- **C.** Use a single development key everywhere on the grounds that production keys are too risky to deploy across the application's three environments during normal operation.
- **D.** Use distinct keys for each environment so a compromise in one environment does not affect the others during normal operation across the application's lifecycle.

**Answer:** D

**Explanation:** Environment-specific keys limit the blast radius of compromise and support independent revocation, rotation, permissions, quotas, and auditing. A shared key destroys that isolation.

---


### Question 28 of 53

**Question:** A teammate is reviewing the team's threat model for a Claude application and has asked you to identify the categories of AI-specific threats that the model should cover. The teammate has already listed traditional web application threats and wants to know what additional categories apply to a Claude application. Which AI-specific threat categories would you add?

**Options:**
- **A.** Supply chain attacks on the Claude SDK because the SDK itself is the only point of vulnerability that a Claude application introduces beyond traditional web application threats.
- **B.** Prompt injection, data leakage from prompts or context, jailbreak attempts, and unsafe model output that bypasses application controls.
- **C.** Network-level denial of service and physical infrastructure attacks, because these categories cover the threats most likely to affect any Claude application in production.
- **D.** Cross-site scripting and SQL injection, because these traditional web application threats apply with equal weight to any application that uses Claude in any way.

**Answer:** B

**Explanation:** Claude applications add threats at the model boundary, including prompt injection, jailbreaks, sensitive-context disclosure, and unsafe output. These supplement rather than replace traditional application-security threats.

---

### Question 29 of 53

**Question:** You have just shipped a new Claude-powered application to production. The development phase is complete, and the system is now in active use by internal teams. The next phase of work for this system is...

**Options:**
- **A.** operating and maintaining the system, including monitoring, responding to issues, and planning evolution.
- **B.** running a formal post-deployment review that assesses the development phase before the team does any further work on the system.
- **C.** handing the system over to a separate operations team that will manage it independently of the development team going forward.
- **D.** retiring the system, since shipping is the final lifecycle stage for any application that reaches production.

**Answer:** A

**Explanation:** Production deployment begins the operations and maintenance stage rather than ending the lifecycle. Monitoring, incident response, evaluation, security updates, and planned evolution remain ongoing work.

---

### Question 30 of 53

**Question:** A teammate has asked why your Claude application sometimes produces a response that includes the prompt text repeated back, and other times produces a response with the prompt text rephrased. They suspect a bug in the application's request construction. How would you respond?

**Options:**
- **A.** Tell the teammate that the variation depends on which Claude model serves the request, and recommend pinning the application to a single model version to make the output behavior consistent.
- **B.** Confirm that the variation is a bug in the application's request construction and start investigating which part of the application is producing the inconsistent prompt text.
- **C.** Explain that LLMs generate output token by token, and variation in how prompt content appears in output is a property of generation, not a bug in request construction.
- **D.** Tell the teammate that the variation is caused by the application sending two different prompts on different runs and propose a code change that pins the system prompt to a single version.

**Answer:** C

**Explanation:** Autoregressive generation can quote, paraphrase, or omit prompt language depending on the sampled continuation. That variation alone is not evidence that request construction changed, though unexpected behavior should still be checked against request traces.

---

### Question 31 of 53

**Question:** You are explaining to a stakeholder why running the same Claude prompt twice can produce slightly different results. The stakeholder is concerned this means the application is broken. How would you address the stakeholder's concern?

**Options:**
- **A.** Explain that LLMs are non-deterministic by default due to sampling, and describe how the application handles this through validation, retries, or temperature adjustment.
- **B.** Tell the stakeholder the variation is caused by Claude being updated continuously by Anthropic, and that switching to a fixed model snapshot will eliminate the variation entirely.
- **C.** Tell the stakeholder the variation comes from network latency and that switching to a faster network connection will produce more consistent results across runs.
- **D.** Tell the stakeholder the variation is a bug that the team will fix in the next release of the application, then create a work ticket to fix the bug.

**Answer:** A

**Explanation:** Model generation is not fully deterministic, so identical inputs can yield different valid continuations. Validation, eval-driven prompting, retries, and constrained output are general ways to manage—not necessarily eliminate—that variability; sampling controls are model-dependent.

---

### Question 32 of 53

**Question:** The team is debating whether to build a new capability as a custom tool or to use an existing built-in tool that nearly covers the use case but lacks one specific feature. How would you decide?

**Options:**
- **A.** Identify whether the team has previously built similar custom tools and use those precedents to determine which approach is more consistent with the existing codebase.
- **B.** Examine the custom tool option by scoping the implementation effort and determining whether the additional flexibility justifies the development and maintenance cost.
- **C.** Review the built-in tool's documentation and assess whether its existing capabilities are sufficient to cover the use case without any modification or extension.
- **D.** Evaluate whether the missing feature can be addressed by extending the built-in tool or warrants a custom tool, then choose accordingly.

**Answer:** D

**Explanation:** First determine whether the built-in capability can be extended safely to cover the gap. Build a custom tool only when the missing behavior and resulting control justify its implementation and maintenance cost.

---

### Question 33 of 53

**Question:** You are writing a system prompt for a Claude application that needs to produce output in a specific JSON shape. The downstream system will reject any output that does not match the schema. Your prompt would need to...

**Options:**
- **A.** include explicit constraints describing the required JSON schema and an instruction to produce only output matching that schema.
- **B.** instruct Claude to use whichever output format it considers most appropriate for each request the application handles.
- **C.** omit any reference to the format and rely on a post-processing step in the application to reshape Claude's output.
- **D.** instruct Claude to return JSON sometimes and free text other times so the application's output captures both formats.

**Answer:** A

**Explanation:** This is the best prompt-writing option because explicit constraints give Claude a clear output contract. Prompting alone cannot guarantee compliance: use Structured Outputs through `output_config.format` where supported and validate before downstream use.

---

### Question 34 of 53

**Question:** Your team is preparing to roll out a configuration change that updates several prompt versions across a Claude application used by multiple downstream systems. The change has already been tested in staging, but the team has not assessed how the prompt change will affect each downstream system that depends on the application's output. What would you do before rolling out the change?

**Options:**
- **A.** Assess the configuration impact on each downstream system before rolling out, and coordinate with downstream system owners as needed.
- **B.** Document the prompt version changes in the application changelog and proceed with the rollout, treating the staging test results as sufficient evidence of impact across all downstream systems.
- **C.** Limit the rollout to systems that were explicitly included in staging testing, and defer all other downstream systems until a later release cycle.
- **D.** Notify downstream system owners that a change is coming and schedule the rollout for the following week, without conducting a formal impact assessment.

**Answer:** A

**Explanation:** Staging success does not establish compatibility for systems that were not assessed. A dependency impact review and owner coordination should precede rollout.

---

### Question 35 of 53

**Question:** Your Claude application's prompt was written months ago and has not been updated. The team has discovered through evals that the prompt produces good results on common cases but underperforms on a specific category of inputs that has grown in volume. How would you respond?

**Options:**
- **A.** Tell users to avoid the underperforming category by adding warnings in the application's user interface about handled inputs.
- **B.** Iterate on the prompt to address the underperforming category, validate the change with evals, and continue refining as needed.
- **C.** Replace the prompt with a new one aligned to the underperforming category, treating any common-case performance change as a known tradeoff.
- **D.** Add the underperforming category to a separate Claude application with its own prompt so the original prompt does not change.

**Answer:** B

**Explanation:** Evals have identified a concrete regression segment, so the prompt should be iterated against that segment and the common cases. Re-running representative evals guards against fixing the new category by degrading existing behavior.

---

### Question 36 of 53

**Question:** Your Claude application uses structured output that is consumed by downstream code. The team wants to handle malformed or unexpected output gracefully so it does not crash downstream systems. The best choice for handling this issue would be to...

**Options:**
- **A.** apply defensive parsing to handle unexpected fields, missing values, and type mismatches that the downstream code might otherwise crash on.
- **B.** crash on any unexpected output and require manual recovery on affected requests the application handles during normal operation.
- **C.** use the output the model produces and leave schema enforcement to a later phase of production after the application is more complete.
- **D.** silently drop any output that does not match expectations so downstream systems do not see the malformed output the application receives from the model.

**Answer:** A

**Explanation:** Defensive parsing turns missing fields, unexpected fields, and type mismatches into controlled error paths instead of crashes. It should be paired with schema validation and explicit retry or fallback behavior where appropriate.

---

### Question 37 of 53

**Question:** The Anthropic API deprecated a request parameter that your Claude application uses in approximately 40 places across the codebase. The deprecation notice gives a six-month window before the parameter is removed and recommends a replacement parameter with slightly different semantics. You would respond to the deprecation by...

**Options:**
- **A.** keeping the deprecated parameter in place while writing a wrapper function around it to insulate the rest of the codebase from the eventual change.
- **B.** swapping all 40 call sites in a single change right away to prevent drawn-out migration work that will delay ongoing functioning.
- **C.** adding regression tests to cover the parameter's behavior, then migrating call sites in batches that you validate against regression tests.
- **D.** migrating all 40 call sites in a single change near the removal date to ensure the deprecated parameter continues to work as long as possible.

**Answer:** C

**Explanation:** Regression tests first capture the current behavior and expose the replacement parameter's semantic differences. A staged migration reduces blast radius and leaves time to correct each batch before removal.

---

### Question 38 of 53

**Question:** Your Claude application produces good responses for typical inputs but struggles with edge cases. You have several labeled examples of edge-case inputs and the desired response for each. You want to use these examples to improve the model's handling of edge cases. What is the best way to use these examples?

**Options:**
- **A.** Add the labeled edge-case examples to the prompt as few-shot examples so the model can learn the pattern.
- **B.** Tell users to avoid submitting the edge-case inputs to the application by adding warnings in the application's user interface.
- **C.** Train a custom model on the edge-case examples and deploy that custom model in place of the team's current Claude integration.
- **D.** Embed the examples in a database for the model to find during inference.

**Answer:** A

**Explanation:** Labeled input-output examples can be added as few-shot demonstrations of the desired edge-case behavior. The examples should then be validated on a separate representative eval set.

---

### Question 39 of 53

**Question:** A new Claude model release includes performance improvements for several reasoning tasks but has changed the format of its responses to system prompts that use multi-section instructions. Your application uses multi-section system prompts heavily. Initial evaluation on the application's actual workload shows the new model performs 8 percent better on reasoning tasks but produces malformed output on roughly 3 percent of requests because of the format change. The team is debating whether to upgrade. How would you decide?

**Options:**
- **A.** Adapt the application's system prompt to the new model's format expectations and re-evaluate, then upgrade only if the adapted prompt eliminates the malformed output while preserving the reasoning improvements.
- **B.** Upgrade and add a downstream validation step that catches the 3 percent malformed output before it reaches users, treating the validation step as the team's mitigation for the format change.
- **C.** Stay on the previous model permanently to avoid the malformed output rate and any future format changes that subsequent model releases might introduce in the application.
- **D.** Upgrade immediately, because the 8 percent reasoning improvement outweighs the 3 percent malformed output rate across the application's typical request distribution.

**Answer:** A

**Explanation:** The measured reasoning gain is useful only if the output contract remains reliable. Adapting the prompt and re-evaluating both format validity and task quality tests whether the upgrade can deliver both requirements.

---

### Question 40 of 53

**Question:** You are running Claude Code as part of an automated continuous integration pipeline. The pipeline needs Claude Code to execute a set of well-defined tasks without prompting for confirmation, and the output needs to be captured for downstream processing. How would you configure the pipeline?

**Options:**
- **A.** Replace Claude Code with a different tool that does not require any configuration to operate without confirmation prompts in the pipeline.
- **B.** Run Claude Code in interactive mode and have a developer manually approve every confirmation prompt while the pipeline executes its tasks.
- **C.** Run Claude Code in headless mode with the required permissions configured in settings.json and capture its output for downstream processing.
- **D.** Disable Claude Code's confirmation prompts globally across all environments so the pipeline runs without interruption from any prompt.

**Answer:** C

**Explanation:** Claude Code supports non-interactive execution with `claude -p` and machine-readable captured output. CI should grant only the permissions required for the defined tasks through controlled project or managed settings.

---


### Question 41 of 53

**Question:** A team has deployed a multi-agent system in which a primary agent decomposes user requests and delegates subtasks to three specialized subagents: one for data retrieval, one for analysis, and one for report generation. In production, the team observes that subagents are making redundant tool calls, occasionally exceeding token budgets, and sometimes producing outputs that contradict each other — all of which the primary agent passes along without catching. What is the most appropriate way to address these failures?

**Options:**
- **A.** Give each subagent read access to the other subagents' outputs so they can identify and resolve contradictions without routing back through the primary agent.
- **B.** Add retry logic to each subagent so that when a tool call fails, the subagent retries automatically before escalating — and configure each subagent to log its tool calls and outputs to a shared trace so the team can audit redundancy and contradictions after the fact.
- **C.** Strengthen the primary agent's management layer to enforce per-subagent tool budgets, validate outputs against a defined schema before passing them forward, and establish explicit handoff contracts between stages.
- **D.** Collapse the three subagents into a single large-context model call that handles retrieval, analysis, and generation in one pass.

**Answer:** C

**Explanation:** The primary agent is failing to govern delegation and synthesis. Per-agent budgets, validated schemas, explicit handoff contracts, and semantic reconciliation directly address redundant work, budget overruns, structural defects, and contradictions.

---

### Question 42 of 53

**Question:** The product team has described a new Claude feature in business terms: "agents should help our analysts produce client memos faster." You need to convert this into actionable technical requirements for the engineering team. Your first step would be to...

**Options:**
- **A.** interpret the functional and infrastructure requirements implied by the business goal.
- **B.** ask the analysts about the current memo production process to see where they think Claude could be introduced as a prompt-driven drafting step.
- **C.** assess what similar agent-based features have been built internally or in the industry and use those precedents to scope the technical approach.
- **D.** examine what model capabilities and tier options are available and determine which best supports the memo drafting workflow described by the product team.

**Answer:** A

**Explanation:** The business outcome must first be translated into functional behavior and operational constraints that engineering can verify. Process interviews and model selection are useful follow-up discovery activities, but they do not replace defining requirements.

---

### Question 43 of 53

**Question:** You are reviewing an architectural diagram for a Claude-powered travel-booking system. The diagram shows a top-level component that interprets user requests and three subordinate components that handle flights, hotels, and ground transportation. The top-level component is responsible for routing each request, sequencing the subordinate components, and reconciling their outputs into a final itinerary. The diagram also shows that each subordinate component has its own tool list and own short conversation history that is not shared with the others. Which architectural pattern does this diagram most closely describe?

**Options:**
- **A.** A manager and supervisor pattern with shared context, where the top-level agent and the subagents all share a single conversation history that grows as the request flows through the system.
- **B.** A pipeline pattern, where each component processes the user request in sequence and passes the full conversation history along with the request to the next component in the pipeline.
- **C.** A manager and supervisor pattern with isolated context per subagent, where the top-level agent coordinates specialized subagents that each maintain their own conversation history and tool list.
- **D.** A retrieval-augmented pattern, where the top-level component retrieves relevant context from the subordinate components' indexed data stores before generating each response.

**Answer:** C

**Explanation:** A coordinating top-level agent plus specialized agents is a manager/supervisor architecture. Separate histories and tool lists make the subordinate contexts isolated rather than shared.

---

### Question 44 of 53

**Question:** Your Claude application processes 50-page legal contracts and produces summaries with citation references back to the source. The team is debating whether to send each contract whole or split into smaller pieces. The contracts fit within Claude's context window. Initial testing shows that whole-document processing produces summaries with stronger cross-section reasoning but occasionally drifts on citation accuracy in later sections. Chunked processing produces stronger citation accuracy per chunk but loses cross-section reasoning. The team has not decided which property matters more. How would you guide the team's decision?

**Options:**
- **A.** Review the citation accuracy results from chunked processing and determine whether the loss of cross-section reasoning produces summaries that still meet the application's quality bar.
- **B.** Examine the use cases where cross-section reasoning failures occur and assess whether whole-document processing meets the application's accuracy requirements across a representative sample of contracts.
- **C.** Identify which property matters more for the application's actual use case and let that decision drive the chunking approach, then validate the choice against representative contracts.
- **D.** Assess the cost and latency implications of both approaches against the application's performance requirements before recommending which processing strategy to adopt.

**Answer:** C

**Explanation:** Neither strategy is universally superior: the decision depends on whether citation precision or cross-section reasoning is the dominant product requirement. Representative contract evals should then verify that the chosen strategy clears the required quality bar.

---

### Question 45 of 53

**Question:** A teammate has submitted a pull request that adds a Claude-powered feature to your service. The code works, but the prompt and model selection are hard-coded inline, error handling is missing, and there are no tests for the integration. What would you request during code review?

**Options:**
- **A.** Request changes that move prompt and model configuration to a configurable location and add tests, treating the missing error handling as a follow-up release item.
- **B.** Request changes that move prompt and model configuration to a configurable location, add error handling for Claude API failures, and add tests for the integration.
- **C.** Approve the pull request and add the missing pieces yourself in a follow-up commit so the teammate can move on to other work immediately.
- **D.** Approve the pull request as-is, on the grounds that the feature works in the happy path and the missing pieces can be added in follow-up commits.

**Answer:** B

**Explanation:** Configurable prompts and model IDs support controlled changes, while API error handling and integration tests are baseline production-readiness requirements. Deferring either reliability measure would merge known operational risk.

---

### Question 46 of 53

**Question:** You are designing an agent that handles a complex claim-processing workflow. Each claim moves through fact extraction, eligibility evaluation, and a decision step. The three subtasks have distinct success criteria, and some claims require iteration between fact extraction and eligibility evaluation before a decision can be reached. Which agent pattern would you apply?

**Options:**
- **A.** A linear chain pattern that processes every claim through fact extraction, then eligibility evaluation, then decision, with no return paths between subtasks.
- **B.** A graph-based pattern that lets the agent move between subtasks based on the state of each claim, with each subtask evaluated against its own criteria.
- **C.** A single tool-use loop pattern that gives one agent access to all the tools needed for fact extraction, eligibility evaluation, and decision-making.
- **D.** A streaming pattern that emits partial decisions as the agent processes each claim, refining the output until a final decision emerges from the stream.

**Answer:** B

**Explanation:** A graph represents conditional transitions and return paths between extraction, eligibility, and decision nodes. It also allows each node to retain its own success and exit criteria.

---

### Question 47 of 53

**Question:** Your team's Claude agent has accumulated several customizations that bypass the SDK's defaults, including custom history management, retry logic, and error handling. A new team member has proposed reverting all the customizations to maintain the codebase more easily. The tech lead disagrees and says each customization was added for a reason. How would you advise the team?

**Options:**
- **A.** Keep all customizations, trusting that the tech lead's original reasoning is still valid.
- **B.** Decide on each customization individually based on its original reason and the SDK's current capabilities.
- **C.** Migrate the agent off the SDK and rebuild it with a custom loop.
- **D.** Revert all customizations to the SDK's defaults to standardize the codebase.

**Answer:** B

**Explanation:** Each customization should be re-evaluated against the need that introduced it and the SDK's current behavior. Some may now be redundant, while reverting still-needed behavior wholesale could reintroduce failures.

---

### Question 48 of 53

**Question:** You are configuring Claude Code for a new project. The team needs to set permissions, default model selections, and environment-specific behavior at the project level so the configuration is consistent across all developers working on the repository. The Claude Code mechanism you would use is...

**Options:**
- **A.** environment variables that each developer sets on their own machine when working with Claude Code on the project.
- **B.** a shared spreadsheet that lists configuration values for team members to reference and update by hand as the project evolves.
- **C.** the settings.json file, scoped at the project level so the configuration applies consistently across all developers and persists with the repository.
- **D.** a system prompt embedded in every Claude Code conversation by each developer at the start of every session in the project.

**Answer:** C

**Explanation:** Repository-level `.claude/settings.json` provides shared project configuration that can be version-controlled. Machine-specific overrides belong in local settings rather than in the shared file.

---

### Question 49 of 53

**Question:** You are designing a Claude application that will require structured JSON output for downstream processing. The output schema is well-defined, and downstream systems will reject malformed JSON. Your application design would...

**Options:**
- **A.** define a clear schema, structure the prompt to request output in that schema, and validate Claude's output against the schema before passing it downstream.
- **B.** avoid structured output and use free-form text everywhere instead, on the grounds that free-form text is more flexible and handles edge cases better than structured schemas.
- **C.** structure the prompt to request output in a schema that is described in plain English, with downstream systems parsing whatever shape Claude produces.
- **D.** define a clear schema and structure the prompt to request output in that schema, with downstream systems handling any validation needed.

**Answer:** A

**Explanation:** Reliable structured output requires a precise schema, Structured Outputs through `output_config.format` where supported, and validation before downstream use. A is the closest option because it includes producer-side validation; delegating validation to every consumer weakens the contract.

---

### Question 50 of 53

**Question:** Your team uses Claude Code across multiple repositories. You want the team's rules and general coding standards to apply to all repositories, and other rules to apply only to specific repositories. The team is currently duplicating instructions across every repository's CLAUDE.md file. How would you address this?

**Options:**
- **A.** Use a CLAUDE.md hierarchy that scopes general standards broadly and project-specific context within each repository's local CLAUDE.md.
- **B.** Stop using CLAUDE.md altogether and ask each developer to configure Claude Code manually for each project they work on.
- **C.** Use a single repository's CLAUDE.md as the central source of truth and link to it from every other repository's CLAUDE.md file.
- **D.** Move all instructions to a separate documentation site that developers consult during Claude Code sessions across all repositories.

**Answer:** A

**Explanation:** Claude Code's memory hierarchy supports broad user-level standards and repository-level project instructions. Scoping instructions at the appropriate level removes duplication while preserving project-specific guidance.

---

### Question 51 of 53

**Question:** You are designing a multi-step Claude workflow where some steps must reason without seeing the full prior conversation history. The team wants to keep specific context isolated to specific steps. The context engineering technique you would use is...

**Options:**
- **A.** augmenting the context with all available content at every step so each step has access to the entire prior history of the workflow during its reasoning.
- **B.** context isolation through subagents or multi-step agentic workflows that scope each step's context to only what the step needs.
- **C.** embedding the full prior history in each step regardless of whether the step needs the prior history for its reasoning.
- **D.** using a single global prompt that applies to every step in the workflow no matter what each step is reasoning about during its run.

**Answer:** B

**Explanation:** Isolated subagent or workflow-step contexts reveal only the inputs a step needs. This limits distraction, token growth, and unintended leakage of unrelated history.

---

### Question 52 of 53

**Question:** You are designing a Claude application that maintains user sessions across multi-turn conversations. The product team has asked how the application will handle session lifecycle: when sessions should expire, how state is reset, and how the application avoids carrying stale context into new conversations. How would you design session lifecycle?

**Options:**
- **A.** Define explicit session expiration rules but rely on users to start new conversations when they want fresh context, with no automatic reset triggers in the application.
- **B.** Define explicit session expiration rules, state reset triggers, and rules for starting fresh sessions so stale context does not leak into new conversations.
- **C.** Define a single short session timeout that applies across all conversations and treat the timeout as the application's complete session lifecycle mechanism.
- **D.** Define state reset triggers tied to specific application events but apply them across all sessions globally, with no per-session expiration rules.

**Answer:** B

**Explanation:** A complete lifecycle needs explicit expiration, reset conditions, and fresh-session rules. A timeout alone does not cover event-driven resets or prevent stale state from crossing conversation boundaries.

---

### Question 53 of 53

**Question:** You are building a Claude application that needs to maintain a persistent connection to a service that streams real-time updates. The team is unsure what communication pattern to use. Which communication pattern would you use?

**Options:**
- **A.** A websocket, because websockets are designed for bidirectional, persistent, real-time communication between the client and the streaming service.
- **B.** Repeated short-lived HTTP polling requests, where the application opens a new HTTP connection each time it checks for updates.
- **C.** A single long HTTP request the server holds open indefinitely, with no standard websocket framing on the connection.
- **D.** File-based communication where the service writes new updates to disk and the application polls the file system for changes.

**Answer:** A

**Explanation:** WebSockets are designed for long-lived, bidirectional, low-latency messaging. They are the best listed choice; if updates are strictly server-to-client, Server-Sent Events could be simpler, but that option is absent.

---

## Disclaimer

This is an independent, unofficial study resource. It is not affiliated with, endorsed by, or an official certification guide from Anthropic. Exam details, pricing, policies, and product behavior may change; verify current information before registering.
