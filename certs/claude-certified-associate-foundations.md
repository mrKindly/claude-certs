# Claude Certified Associate — Foundations Practice Questions

An unofficial practice guide for the **Claude Certified Associate — Foundations** exam.

> **60 scenario-based practice questions** extracted from exam screenshots.
>
> Each question includes its options, the likely intended answer, and an explanation.

## Exam Overview

- **Role:** Associate
- **Level:** Foundations
- **Length:** 120 minutes
- **Questions:** 60
- **Language:** English
- **Price:** $99 USD
- **Validity:** 12 months
- **Delivery:** Online proctored or Pearson test center
- **Question types:** Multiple choice and multiple response
- **Passing score:** 720 on a 100–1,000 scaled score

The exam validates practical, everyday use of Claude: prompting and task execution, evaluating and refining output, selecting products and models, integrating Claude into workflows, configuring Projects and knowledge sources, applying responsible AI principles, and troubleshooting.

### Domains Covered

- **Output Evaluation and Validation:** 21%
- **Workflow Integration and Solution Design:** 16%
- **Governance, Risk, and Responsible Use:** 15%
- **Prompting and Task Execution:** 14%
- **Product and Model Selection:** 12%
- **Configuration and Knowledge Management:** 12%
- **Troubleshooting and Optimization:** 10%

> **Note:** According to the certification page, this certification does not count toward Claude Partner Network tier eligibility.

## How to Use It

1. Choose an answer before checking any external references.
2. For **Select two** and other multi-select questions, pick exactly the number of answers the prompt specifies.
3. For ordering questions, determine the correct sequence of numbered steps.
4. Verify product-specific behavior against current [Anthropic documentation](https://docs.anthropic.com/), because APIs and recommended practices evolve.

---

## Practice Questions

### Question 1 of 60

**Question:** A business analyst is converting a sticky-note request from a stakeholder into a structured prompt for Claude. Which is the correct order of conversion steps?

1. Confirm the audience and the decision the response must support.
2. Submit the structured prompt to Claude.
3. Identify the underlying task hidden in the sticky-note language.
4. Specify the desired length, tone, and output format.
5. Add the supporting facts and constraints relevant to the task.

**Options:**
- **A.** 1, 3, 5, 4, 2
- **B.** 3, 1, 5, 4, 2
- **C.** 2, 3, 1, 5, 4
- **D.** 3, 5, 1, 4, 2

**Answer:** B — 3, 1, 5, 4, 2

**Explanation:** First identify the actual task, then clarify the audience and decision, add the relevant facts and constraints, specify the output requirements, and finally submit the prompt.

---

### Question 2 of 60

**Question:** You are reviewing claims about prompt iteration that colleagues have made in a recent training. Which two claims about prompt iteration are accurate? (Select two.) Each correct answer presents a complete solution.

**Options:**
- **A.** Output comparison against original criteria validates whether iteration helped.
- **B.** More iterations always produce a better output regardless of what was changed.
- **C.** Iteration is most productive when each change targets a specific diagnosed weakness.
- **D.** Repeated resubmission of the same prompt is the most reliable way to improve output.
- **E.** Iteration should stop only after every possible alternative phrasing has been tried.

**Answer:** A and C

**Explanation:** Effective iteration changes a prompt in response to a diagnosed problem and compares the new output with the original success criteria. Repetition or additional iterations do not guarantee improvement.

---

### Question 3 of 60

**Question:** You are running an optimization pass on a recurring workflow. Which is the correct order of optimization steps?

1. Apply targeted optimization to the bottleneck step.
2. Roll out the optimized workflow to the broader team and document the change.
3. Identify the bottleneck step using measured time per step and queue length.
4. Map the current workflow steps, owners, and decision points.
5. Pilot the change with a small group and measure the effect against the prior baseline.

**Options:**
- **A.** 4, 3, 1, 5, 2
- **B.** 4, 1, 3, 5, 2
- **C.** 3, 4, 1, 5, 2
- **D.** 1, 4, 3, 5, 2

**Answer:** A — 4, 3, 1, 5, 2

**Explanation:** Map and measure the current workflow before locating its bottleneck. Optimize that step, validate the change in a pilot against the baseline, and only then document and roll it out.

---

### Question 4 of 60

**Question:** A learning specialist is configuring a Project for course-design work. Their organization has an internal instructional-design standard and a preferred output structure for lesson outlines. Which custom-instruction set best supports this use case?

**Options:**
- **A.** Specify only the preferred output structure for lesson outlines, since the structure carries the standards implicitly and naming the role adds no value.
- **B.** Name Claude's role as a course designer and require alignment to the organization's instructional-design standards; leave output structure to Claude based on the topic of each lesson.
- **C.** Name Claude's role as a course designer, require alignment to the organization's instructional-design standards, and specify the preferred output structure for lesson outlines.
- **D.** Name Claude's role as a course designer; let each chat's prompt specify the standards and output structure for that lesson, since lessons vary widely.

**Answer:** C

**Explanation:** Recurring Project instructions should capture the role, persistent organizational standards, and required output structure so all chats begin with the same expectations.

---

### Question 5 of 60

**Question:** A project lead is evaluating a Claude-generated status report against the project charter. The report will be delivered to a steering committee, which expects accurate status against committed milestones. Which set of criteria provides the strongest evaluation frame?

**Options:**
- **A.** match to the prior status report's structure, since the steering committee expects consistent reporting from period to period
- **B.** accuracy of facts against the charter, completeness against required reporting fields, and relevance to the audience receiving the report
- **C.** readability, narrative flow, and whether the report tells a coherent story about the project's progress
- **D.** length, formatting consistency, and tone appropriateness for a steering committee audience

**Answer:** B

**Explanation:** The strongest evaluation checks factual grounding, coverage of required information, and usefulness to the intended audience. The charter confirms committed milestones, while claims about current progress still need current evidence; style cannot compensate for inaccurate or incomplete status reporting.

---

### Question 6 of 60

**Question:** You are a product designer using Claude in a solution design exercise. Which solution-design step should be performed first when using Claude?

**Options:**
- **A.** Generate candidate solution concepts using Claude across diverse styles.
- **B.** Compare the candidate concepts against the constraints and select a finalist.
- **C.** Articulate the problem the solution must address and the constraints in play.
- **D.** Produce detailed mock-ups of the chosen solution for stakeholder review.

**Answer:** C

**Explanation:** A solution exercise must begin with a clear problem and constraints. Concepts, selection, and detailed mock-ups are meaningful only after that frame exists.

---

### Question 7 of 60

**Question:** You are decomposing a "build a customer journey map" request. Which is the correct order of decomposed steps?

1. Identify the touchpoints the customer encounters during each stage.
2. Define the persona and the journey scope to be mapped.
3. Capture pain points and opportunities at each touchpoint.
4. Synthesize the findings into the final journey-map artifact.
5. Identify the major stages the persona moves through.

**Options:**
- **A.** 1, 2, 5, 3, 4
- **B.** 5, 2, 1, 3, 4
- **C.** 2, 1, 5, 3, 4
- **D.** 2, 5, 1, 3, 4

**Answer:** D — 2, 5, 1, 3, 4

**Explanation:** Define whose journey is being mapped and its scope, identify the major stages, then map touchpoints, pain points, and opportunities before producing the final artifact.

---

### Question 8 of 60

**Question:** Preparing a stakeholder communication about a proposed Claude use case, a senior manager is applying the AI Fluency Framework Description competency. Which framing best reflects Description principles for stakeholder communication?

**Options:**
- **A.** Overstate Claude's capabilities to secure stakeholder support, even though Description principles require accurate framing of what Claude can and cannot reliably produce for the proposed use case.
- **B.** Omit the human oversight that will remain in place from the communication, even though Description principles require setting expectations that reflect the actual capability boundaries of the use case.
- **C.** Understate Claude's capabilities to lower stakeholder expectations, even though Description principles require accuracy in both directions rather than systematic minimization of what Claude can produce.
- **D.** Describe what Claude can reliably produce for the use case, the known limitations, and the human oversight that will remain in place, calibrated to the audience's familiarity with AI.

**Answer:** D

**Explanation:** Description requires an accurate, audience-appropriate account of the system's capabilities, limits, and the human role. Neither exaggeration nor systematic understatement sets sound expectations.

---

### Question 9 of 60

**Question:** A strategy manager is reviewing a Claude-generated recommendation to consolidate the company's two regional warehouses into one. The recommendation cites three sources that estimate cost savings and one source confirming that consolidation is operationally feasible. Two of the source documents also contain estimates of one-time transition costs and a stakeholder concern about regional service levels, neither of which appears in the recommendation. Which concern is most warranted?

**Options:**
- **A.** The recommendation should be rejected because it relies on only four sources, which is insufficient for a decision of this size.
- **B.** The recommendation is sound because every source it cites supports the consolidation conclusion.
- **C.** The recommendation reflects selective use of the source documents and should be re-prompted to address the transition costs and the service-level concern before it is used.
- **D.** The recommendation is acceptable for an initial round, but the missing material should be added in a separate appendix rather than re-prompting the original output.

**Answer:** C

**Explanation:** The output omits material evidence that could change the decision. It should be revised to address both supporting and contrary information rather than presenting a selectively favorable case.

---

### Question 10 of 60

**Question:** You are a project lead reviewing a teammate's habit of using the same prompt template for every task regardless of type. Which feedback is most warranted?

**Options:**
- **A.** Task type has no effect on the appropriate prompting strategy.
- **B.** The prompting strategy should be adapted to each task type because one template does not produce equally strong outputs across all tasks.
- **C.** The habit is ideal because a single template guarantees consistent quality across all task types.
- **D.** The prompting strategy should not change between tasks because adapting it wastes time and adds no value.

**Answer:** B

**Explanation:** Different tasks require different context, constraints, examples, reasoning depth, and output formats. A reusable template can be a starting point, but it should be adapted to the task.

---

### Question 11 of 60

**Question:** You are an operations team member preparing inputs to summarize customer feedback. The feedback file mixes public quotations with personal contact details. Which preparation approach is most appropriate?

**Options:**
- **A.** Replace the feedback content with the personal contact details and ask Claude to invent the missing feedback.
- **B.** Extract only the feedback content needed for the summary, redact or anonymize personal contact details, and submit the trimmed input.
- **C.** Submit the entire file unchanged so Claude has complete context.
- **D.** Strip out the feedback content and submit only the personal contact details.

**Answer:** B

**Explanation:** Data minimization means providing only information necessary for the task and removing unnecessary personal data. This also keeps the context focused.

---

### Question 12 of 60

**Question:** You are a senior analyst using Claude to analyze requirements from several stakeholder sources. Which is the correct order of steps?

1. Group related requirements and flag conflicts or ambiguities for stakeholder review.
2. Validate the structured output against the original sources for accuracy and completeness.
3. Submit the consolidated inputs to Claude with a structured extraction prompt.
4. Gather and label the source materials so each requirement can be traced.
5. Document the final requirements set with source traceability and status.

**Options:**
- **A.** 4, 1, 3, 2, 5
- **B.** 1, 4, 3, 2, 5
- **C.** 4, 3, 1, 2, 5
- **D.** 3, 4, 1, 2, 5

**Answer:** C — 4, 3, 1, 2, 5

**Explanation:** Label the source material first to preserve traceability, extract requirements, organize and flag conflicts, validate against the originals, and then document the finalized set.

---

### Question 13 of 60

**Question:** A manager is deciding what changes to make while conducting a memory maintenance review for a long-running workflow. Which two actions best support memory quality over time? (Select two.)

**Options:**
- **A.** Export the current memories as a backup before making changes, so prior context can be restored if a maintenance edit unintentionally removes information the workflow still depends on.
- **B.** Identify and edit or delete entries that are stale, inaccurate, or no longer relevant, and add context Claude has not automatically captured but the workflow continues to need.
- **C.** Delete all memories as the maintenance action to ensure a clean slate, then allow Claude to rebuild context organically through subsequent workflow runs.
- **D.** Leave all memories untouched on the basis that the workflow has been running consistently and no output quality issues have been reported.
- **E.** Disable Memory entirely to eliminate the risk of stale entries surfacing in future workflow runs.

**Answer:** A and B

**Explanation:** Backing up before editing makes maintenance reversible, while removing stale entries and adding missing persistent context improves memory quality. Deleting or disabling everything discards useful context unnecessarily.

---

### Question 14 of 60

**Question:** You are organizing connected data sources for a team and must complete the planning steps before authorizing any connection. Which two planning steps must be completed BEFORE authorizing a new Connector? (Select two.) Each correct answer presents part of the solution.

**Options:**
- **A.** Migrate every existing report off the prior data source onto the new Connector.
- **B.** Decommission any unused legacy connectors that may still be authorized.
- **C.** Confirm the data classification of the source and the team's permission to use it.
- **D.** Confirm the Connector is on the approved-vendor list maintained by IT.
- **E.** Train every team member on the new Connector through formal training sessions.

**Answer:** C and D

**Explanation:** Before authorization, the team must confirm both that it may use the data and that the Connector itself is approved. Migration, decommissioning, and training are later implementation activities.

---

### Question 15 of 60

**Question:** You are a Claude associate assessing a proposed Claude use case before approving it for your team. Which is the correct order of assessment steps?

1. Compare the use case against the organization's policies and the relevant regulatory considerations.
2. Document the assessment outcome and the rationale for traceability.
3. Identify the audience, decision impact, and reversibility of the outputs.
4. Decide whether the use case proceeds, requires modification, or is declined.
5. Identify the data types involved and whether sensitive data is implicated.

**Options:**
- **A.** 1, 3, 5, 4, 2
- **B.** 3, 1, 5, 4, 2
- **C.** 5, 3, 1, 4, 2
- **D.** 3, 5, 1, 4, 2

**Answer:** D — 3, 5, 1, 4, 2

**Explanation:** Establish the output's audience and impact, identify the data involved, assess policy and regulatory fit, make the decision, and record the result and rationale.

---

### Question 16 of 60

**Question:** The first output from Claude is partially useful but has tone and detail issues. Which two refinement actions are most likely to produce a meaningfully better output? (Select two.) Each correct answer presents a complete solution.

**Options:**
- **A.** Append the phrase "please do better" to the end of the original prompt.
- **B.** Resubmit the same prompt several times and select the best response.
- **C.** Increase the temperature setting and resubmit the unchanged prompt.
- **D.** Provide an example of an output that meets the desired standard.
- **E.** Add a specific tone descriptor and a concrete audience to the prompt.

**Answer:** D and E

**Explanation:** A representative example makes the quality target concrete, while explicit tone and audience instructions directly address the reported weaknesses. Vague requests or unchanged retries do not diagnose the problem.

---

### Question 17 of 60

**Question:** A senior manager is reviewing a colleague's habit of never updating their team's Project configurations because "if it works once, it works forever." Which feedback is most warranted?

**Options:**
- **A.** Configurations should be left alone if the team is satisfied with current outputs, and any required updates should be handled at the chat level rather than the Project level.
- **B.** Configurations should be reviewed and updated periodically because policies, terminology, and source documents change over time, even when output quality has not visibly degraded.
- **C.** Configurations should be updated only when output quality visibly degrades, since proactive updates risk introducing regressions in working configurations.
- **D.** Configurations should be updated on a fixed schedule regardless of whether the underlying policies and source documents have changed, since regular maintenance prevents drift.

**Answer:** B

**Explanation:** Project configuration is persistent, so outdated policies, terminology, or references can silently degrade future outputs. Reviews should be periodic and change-driven, not delayed until visible failure or performed mechanically.

---

### Question 18 of 60

**Question:** Preparing an AI-assisted work product for external delivery, a senior manager is applying the AI Fluency Framework Diligence competency. Which step best reflects Diligence principles?

**Options:**
- **A.** Skip verification of any element on the assumption that fluent output implies accuracy, even though Diligence requires the human to verify and correct AI-assisted outputs before they are acted upon.
- **B.** Delegate accountability for the AI-assisted work product to Claude itself rather than retaining it as a human obligation, contrary to the Diligence principle that humans remain accountable for AI-assisted outputs.
- **C.** Identify the elements of the work product that must be independently verified or corrected before delivery, and take ownership of those verifications as a professional accountability obligation.
- **D.** Deliver the work product without independent verification on the basis that AI assistance shifts accountability away from the human, even though Diligence holds the human fully accountable for the output.

**Answer:** C

**Explanation:** Diligence requires proportionate verification and human accountability for the final work product. Fluent output is not evidence that its claims are correct.

---

### Question 19 of 60

**Question:** An account manager has used Claude to extract requirements from stakeholder notes. Three requirements appear to conflict: two stakeholders specified mutually exclusive workflow steps, and a third requirement assumes an outcome the first two would prevent. Which step is most appropriate?

**Options:**
- **A.** Apply Claude to propose a compromise wording for each conflict and submit the compromise to stakeholders as the proposed resolution.
- **B.** Present all three conflicting requirements as alternative options in the requirements document, leaving the resolution to the project's decision-making process later.
- **C.** Flag the conflicts in the requirements document, document the source for each side, and route the conflicts back to the originating stakeholders for resolution.
- **D.** Select the requirement that has the strongest business justification in the source notes, set the conflicting requirements aside, and proceed with the selected one.

**Answer:** C

**Explanation:** Claude can identify and organize conflicts, but the accountable stakeholders must resolve contradictory requirements. Recording each source preserves traceability and prevents an invented compromise from becoming an unauthorized decision.

---

### Question 20 of 60

**Question:** A project manager is defining how Claude can support requirements analysis for an upcoming engagement. Their team will conduct stakeholder interviews and review existing process documentation as part of discovery. Which activity fits this domain?

**Options:**
- **A.** Use Claude to synthesize stakeholder inputs and existing process documentation into a structured list of requirements with traceability to each source.
- **B.** Use Claude to generate a complete requirements list from the project name and a short description, since requirements for similar engagements are largely standard.
- **C.** Use Claude to prioritize the requirements the team has already gathered, leaving the gathering itself to manual analyst work since prioritization is more time-consuming.
- **D.** Use Claude to conduct the stakeholder interviews directly, with the analyst reviewing the recordings afterward to confirm the requirements Claude extracted.

**Answer:** A

**Explanation:** Requirements analysis is well suited to synthesizing actual discovery inputs into a structured, traceable set. Claude should not invent missing requirements or replace accountable stakeholder discovery and prioritization.

---

### Question 21 of 60

**Question:** You are a knowledge worker who decomposed a "draft a board memo" request into fifteen tiny steps and noticed the output now feels disjointed because related ideas were split apart. Which adjustment is most appropriate?

**Options:**
- **A.** Consolidate related steps into fewer cohesive sections that group naturally connected ideas.
- **B.** Subdivide each tiny step into ten more tiny steps for additional precision.
- **C.** Remove all sequencing so the steps run in random order.
- **D.** Combine the original request back into one unstructured sentence.

**Answer:** A

**Explanation:** Decomposition should create coherent, manageable units rather than fragment related ideas. Regrouping connected steps preserves both structure and narrative continuity.

---

### Question 22 of 60

**Question:** You are an analyst working on a one-off complex problem that genuinely requires multi-step reasoning over an extended chain of thought. Which model is best suited to this work?

**Options:**
- **A.** Haiku, because lightweight models are always preferred regardless of complexity.
- **B.** A non-Anthropic model, because the Claude lineup has no option for complex reasoning.
- **C.** Any model, because reasoning depth does not vary across the lineup.
- **D.** Opus, because it is positioned as the most capable for advanced reasoning on complex specialized tasks.

**Answer:** D

**Explanation:** Within the choices, Opus is the model tier intended for the most demanding reasoning tasks. The extra capability is appropriate when quality matters more than latency or usage cost.

---

### Question 23 of 60

**Question:** You are a research associate preparing inputs for a long task that references two lengthy regulatory documents, but only specific sections apply. Which approach best preserves context-window capacity?

**Options:**
- **A.** Paste the full text of both documents without trimming to maximize available material.
- **B.** Skip the documents entirely and rely on Claude to invent the missing context.
- **C.** Extract only the relevant sections from each document and include those, omitting unrelated chapters.
- **D.** Split each document into one-character pieces and feed them one at a time.

**Answer:** C

**Explanation:** Supplying only relevant sections preserves context-window capacity and reduces distracting material while retaining the evidence needed for the task.

---

### Question 24 of 60

**Question:** You are configuring a new Claude Project for a specific recurring workload. Which Project configuration step should be performed first?

**Options:**
- **A.** Invite collaborators to the Project and confirm the appropriate access levels.
- **B.** Add reference materials and instructions that the Project will rely on.
- **C.** Define the purpose of the Project and the recurring tasks it must support.
- **D.** Test the configured Project on a representative request from the workload.

**Answer:** C

**Explanation:** The Project's purpose and recurring workload determine which instructions, references, access, and tests are appropriate, so they must be defined first.

---

### Question 25 of 60

**Question:** As part of a workflow redesign, a process analyst is applying the AI Fluency Framework Delegation competency. Which two criteria most directly inform Delegation decisions? (Select two.)

**Options:**
- **A.** The length of time the workflow has existed in its current form, since well-established processes have been sufficiently validated for AI delegation.
- **B.** The seniority of the team member who currently performs the step, since more senior roles typically involve higher-stakes tasks that warrant human retention.
- **C.** The reversibility of the task and the consequence of an error, which together indicate whether the step is safe to delegate to Claude or should be retained for human decision-making.
- **D.** The visual complexity of the workflow diagram, since steps with more connections and dependencies are more likely to require human oversight.
- **E.** The need for human creativity, empathy, or judgment in the step, which indicates whether the task is appropriate for AI delegation or requires the human capabilities Claude cannot provide.

**Answer:** C and E

**Explanation:** Delegation depends on the risk and reversibility of errors and on whether the work requires distinctly human judgment, creativity, or empathy. Process age, employee seniority, and diagram complexity are weak proxies.

---

### Question 26 of 60

**Question:** You are a procurement associate decomposing a vendor-evaluation task. Which dependency ordering reflects sound sequencing?

**Options:**
- **A.** Rank vendors before any data is collected.
- **B.** Define evaluation criteria first, gather vendor data against those criteria, then score and rank.
- **C.** Score vendors first and decide on the criteria afterward.
- **D.** Skip criteria and ask Claude to produce a vendor recommendation from no inputs.

**Answer:** B

**Explanation:** Criteria must precede evidence collection and scoring so every vendor is assessed consistently. Ranking before defining criteria invites unsupported or post-hoc judgments.

---

### Question 27 of 60

**Question:** You are an operations lead and notice that a Project's outputs have been drifting from the team's current expectations. Which maintenance action should be tried first?

**Options:**
- **A.** Review the Project's instructions and reference materials against current standards.
- **B.** Retire the Project and rebuild a new one from scratch with fresh content.
- **C.** Switch the Project to a different Claude model in the hope it behaves better.
- **D.** Continue using the Project and accept the drift as the new baseline of behavior.

**Answer:** A

**Explanation:** Drift commonly comes from stale or conflicting persistent instructions and references. Reviewing those inputs is the least disruptive and most diagnostic first step.

---

### Question 28 of 60

**Question:** An operations assistant is redesigning a recurring data processing workflow step to use Code Execution. Which two design choices best support reliable integration? (Select two.)

**Options:**
- **A.** Define a brief output verification step in which the human reviewer confirms the computed result against an expected range or sanity check before the output advances to downstream consumers.
- **B.** Eliminate the human review step that follows Code Execution, since the sandboxed environment already verifies that the code ran without errors.
- **C.** Vary the input file format from run to run to accommodate the different source systems that supply the data each week.
- **D.** Standardize the input file format the step expects, so each run of the Code Execution step receives consistent input and produces comparable, verifiable output across recurring weekly cycles.
- **E.** Embed the Code Execution step inside the workflow without documenting the expected output format or the fields it produces.

**Answer:** A and D

**Explanation:** Standard inputs make recurring runs predictable and comparable, while a sanity check verifies the result before downstream use. Successful execution only proves that code ran, not that its result is correct.

---

### Question 29 of 60

**Question:** A finance manager must select a Claude feature for a task that requires deterministic calculations across a multi-tab spreadsheet. Which selection best fits the requirement?

**Options:**
- **A.** Use a standard chat prompt for the calculations, which generates text without running code and does not produce the verified deterministic output the multi-tab calculation task requires.
- **B.** Use Code Execution, which runs code in a sandbox to perform calculations on the uploaded file and produce verified outputs the associate can check.
- **C.** Use the Research feature for the calculations, which gathers and synthesizes external sources and is not the appropriate feature for deterministic computation on an uploaded spreadsheet.
- **D.** Use an Artifact alone for the calculations, which provides a stable editable surface for the result but does not perform the deterministic computation that Code Execution would run.

**Answer:** B

**Explanation:** Code Execution can parse spreadsheet tabs and run reproducible calculations in a sandbox. A chat response, Research, or an Artifact alone does not provide the same deterministic computation.

---

### Question 30 of 60

**Question:** A knowledge worker is explaining the cost, speed, and quality trade-offs across Claude models to a colleague. Which generalization correctly describes the trade-off?

**Options:**
- **A.** More capable models generally consume more of the rate limit and run more slowly, while lighter models are faster and consume less of the rate limit.
- **B.** Lighter models consume more of the rate limit per request than more capable models, since lighter models require multiple passes to match heavier-model quality.
- **C.** Speed and rate-limit consumption are independent of model capability; the difference between Haiku, Sonnet, and Opus is reasoning depth alone.
- **D.** More capable models generally consume less of the rate limit because their reasoning is more efficient, even though they run more slowly than lighter models.

**Answer:** A

**Explanation:** The general trade-off is capability versus speed and usage cost: heavier models tend to be slower and consume more allowance, while lighter models are optimized for fast, high-volume work.

---

### Question 31 of 60

**Question:** You are a business analyst reviewing prompt drafts written by teammates. Which two elements belong in a well-structured prompt for a business task? (Select two.) Each correct answer presents part of the solution.

**Options:**
- **A.** a comprehensive list of company products and services to provide the model with business context
- **B.** a short personal anecdote to make the prompt feel more conversational
- **C.** a friendly, conversational tone instruction to make responses feel more approachable
- **D.** relevant context such as the audience and the goal of the task
- **E.** a clear statement of the task that the model must perform

**Answer:** D and E

**Explanation:** A well-structured business prompt needs a clear task plus relevant context such as its goal and audience. Unrelated company detail, anecdotes, or a generic friendly tone are not universally required.

---

### Question 32 of 60

**Question:** A Claude associate is reviewing a Claude-drafted set of customer-segment descriptions for an internal marketing brief. One description applies a generalization about a demographic group's purchasing behavior that does not hold for individual customers in the segment. Which response is most appropriate?

**Options:**
- **A.** Revise the description to focus on observed behaviors rather than generalizations about people, and validate the revision against actual customer data.
- **B.** Add a disclaimer to the description, noting that the generalization may not apply to all individuals in the segment, and keep the underlying description unchanged.
- **C.** Remove the entire customer-segment description from the brief, since any segmentation that involves demographic characteristics is likely to introduce similar issues.
- **D.** Keep the description as written for the internal brief, since internal use does not carry the same risk as external publication of demographic generalizations.

**Answer:** A

**Explanation:** The description should be grounded in observed evidence rather than demographic assumptions. A disclaimer does not correct an unsupported generalization, and internal use does not remove fairness concerns.

---

### Question 33 of 60

**Question:** You are a business analyst evaluating a Claude-generated business case against the agreed acceptance criteria. Which is the correct order of evaluation steps?

1. Compare the business case to the source data and required topics.
2. Document gaps and inaccuracies for follow-up or correction.
3. Restate the acceptance criteria for the business case.
4. Decide whether to use the business case, iterate, or escalate.
5. Read the business case end to end to form an initial impression.

**Options:**
- **A.** 1, 3, 5, 2, 4
- **B.** 3, 5, 1, 2, 4
- **C.** 3, 1, 5, 2, 4
- **D.** 5, 3, 1, 2, 4

**Answer:** B — 3, 5, 1, 2, 4

**Explanation:** Restate the acceptance criteria before reviewing the full output, verify it against sources and required topics, record gaps, and then decide whether to accept, iterate, or escalate.

---

### Question 34 of 60

**Question:** You are a knowledge worker deciding whether to escalate a Claude-generated output. Which is the correct order of decision steps?

1. Identify the audience and the impact of the output if it is wrong.
2. Document the decision and the rationale for traceability.
3. Compare the output's risk profile to the organization's escalation criteria.
4. Decide whether to use, iterate further, or escalate.
5. Assess the output's accuracy, completeness, and any unverified claims.

**Options:**
- **A.** 1, 3, 5, 4, 2
- **B.** 1, 5, 3, 4, 2
- **C.** 3, 1, 5, 4, 2
- **D.** 5, 1, 3, 4, 2

**Answer:** B — 1, 5, 3, 4, 2

**Explanation:** Determine the impact of a wrong answer, assess output quality and unverified claims, compare the resulting risk with escalation rules, make the decision, and document it.

---

### Question 35 of 60

**Question:** You are evaluating whether a "redesign new-hire onboarding" request should be decomposed before prompting Claude. Which feature of the request most strongly indicates decomposition will help?

**Options:**
- **A.** The request is for a single structured document that can be produced from one set of inputs in one prompt.
- **B.** The request involves a single well-defined output with a clear input and a familiar format.
- **C.** The request involves content the associate has produced many times before and knows can be handled in a single well-structured prompt.
- **D.** The request requires multiple distinct outputs: a process map, supporting materials, and a measurement plan.

**Answer:** D

**Explanation:** Multiple distinct deliverables have different inputs, dependencies, and quality criteria, making decomposition useful. A single well-defined artifact may be handled effectively in one structured prompt.

---

### Question 36 of 60

**Question:** You are a business analyst deciding which output formatting and context-window practices to recommend to teammates. Which two practices represent effective use of the context window? (Select two.) Each correct answer presents part of the solution.

**Options:**
- **A.** Trim irrelevant material before submitting the request to keep context focused.
- **B.** Concatenate all source documents end-to-end with no separators between them.
- **C.** Use clear section headers to separate different parts of the input material.
- **D.** Reuse the same context block across multiple requests to avoid rebuilding it each time.
- **E.** Paste full email threads related to the project into context so the model has complete conversational history.

**Answer:** A and C

**Explanation:** Removing irrelevant material saves capacity, and clear headers help Claude distinguish sources and instructions. Unfiltered documents, threads, or stale reused context add noise.

---

### Question 37 of 60

**Question:** You are an HR specialist reviewing data items proposed for inclusion in a Claude prompt. Which two data items are appropriate to include in a Claude prompt for a routine task? (Select two.) Each correct answer presents a complete solution.

**Options:**
- **A.** accommodation request notes from an employee's HR file needed to draft a role adjustment memo
- **B.** employee ID numbers and hire dates for the team roster included to help Claude personalize onboarding communications
- **C.** an anonymized summary of an HR policy that the model will rephrase
- **D.** a redacted job description that the model will adapt for a posting
- **E.** a compensation band summary that includes employee names and current salary figures for a specific team

**Answer:** C and D

**Explanation:** These inputs are anonymized or redacted and contain only what the routine writing tasks require. Accommodation notes, identifiers, and named salary data are sensitive personal information.

---

### Question 38 of 60

**Question:** You are a marketing manager using Claude to ideate concepts for a campaign and must complete the framing steps before generating concepts. Which two framing steps must be completed BEFORE asking Claude to generate concepts? (Select two.) Each correct answer presents part of the solution.

**Options:**
- **A.** Schedule the campaign launch and the rollout dates with the agency.
- **B.** Select a finalist concept and prepare it for stakeholder approval.
- **C.** Define the brand voice and the audience the concepts will speak to.
- **D.** Define the goal of the campaign and the success metrics for the campaign.
- **E.** Review the Claude-generated concepts and select the two strongest for further development.

**Answer:** C and D

**Explanation:** Claude needs the campaign's audience, voice, objective, and success definition before ideation. Scheduling and concept selection occur after concepts have been generated.

---

### Question 39 of 60

**Question:** You are a project manager reviewing stakeholder messages that teammates have drafted about Claude's role in a workflow. Which two messages are appropriate for stakeholder communication about Claude? (Select two.) Each correct answer presents part of the solution.

**Options:**
- **A.** a vague reassurance that "the AI is taking care of it" without further detail
- **B.** an honest description of where Claude assists and where humans retain decisions
- **C.** a clear statement of the limits and known failure modes of the integration
- **D.** a claim that Claude will handle every task without any human involvement
- **E.** a claim that the model never makes errors and requires no quality review

**Answer:** B and C

**Explanation:** Stakeholders need a transparent account of where Claude assists, where humans retain authority, and what can fail. Absolute assurances conceal risk and create false expectations.

---

### Question 40 of 60

**Question:** A Claude associate is troubleshooting a Claude response that addressed only one of three required questions in a prompt. The prompt listed all three questions in a single paragraph separated by commas. Which root cause is most likely?

**Options:**
- **A.** The prompt's audience and tone specification overshadowed the task statement, so Claude prioritized voice over coverage.
- **B.** The prompt's task statement did not enumerate the three required questions explicitly enough for Claude to address each one in turn.
- **C.** The prompt was too long and Claude focused on the question with the strongest grounding in the surrounding context.
- **D.** The prompt's required questions were addressed implicitly across the response, even though the response did not visibly answer each question.

**Answer:** B

**Explanation:** Requirements embedded in one comma-separated paragraph are easy to under-specify. Numbering each question and requiring a corresponding answer makes coverage explicit and verifiable.

---

### Question 41 of 60

**Question:** You are a Claude associate running an ethics review on a Claude-assisted deliverable before publication. Which is the correct order of review steps?

1. Confirm transparency requirements are met for the audience receiving the deliverable.
2. Document the review outcome and any changes made.
3. Identify the audience and the potential impact of the deliverable on that audience.
4. Make targeted revisions or escalate if a concern requires more authority to resolve.
5. Examine the content for unsupported generalizations, fairness concerns, and accuracy issues.

**Options:**
- **A.** 1, 3, 5, 4, 2
- **B.** 3, 1, 5, 4, 2
- **C.** 5, 3, 1, 4, 2
- **D.** 3, 5, 1, 4, 2

**Answer:** B — 3, 1, 5, 4, 2

**Explanation:** Start with the audience and potential impact, determine the transparency requirements for that audience, inspect the content for accuracy and fairness concerns, revise or escalate issues, and document the review. Checking transparency after examining the content is also workable, but B is the likely intended sequence.

---

### Question 42 of 60

**Question:** You are a bank manager presented with a request to use Claude as the sole decision-maker on customer credit-line approvals. Which response is most appropriate?

**Options:**
- **A.** Decline the sole-decision-maker design and propose Claude assisting analysts who retain decision authority.
- **B.** Accept the sole-decision-maker design because Claude can process applications faster than a human review team.
- **C.** Implement the design on a pilot basis and notify compliance only if issues arise during production use.
- **D.** Expand the design so Claude both evaluates applications and issues final approval notices to customers directly.

**Answer:** A

**Explanation:** Credit decisions directly affect individuals in a high-risk financial domain. Claude may assist, but qualified humans must retain review and final decision authority.

---

### Question 43 of 60

**Question:** A Claude associate is evaluating whether to enable a Skill that was provided by an unfamiliar third party. Which two checks best support a sound trust decision? (Select two.)

**Options:**
- **A.** Review the permissions and capabilities the Skill requests and confirm that the requested access is appropriate for the task the Skill is intended to perform.
- **B.** Verify the source of the Skill against the organization's approved-Skill list before enabling it within claude.ai or any Project the team uses for its work.
- **C.** Skip permission review on the assumption that the Skill cannot exceed the boundaries of the workflow, even though Skills can request access that the task does not require.
- **D.** Enable the Skill immediately on the basis of strong external reviews, even though the source has not been validated against the organization's approved-Skill list and the permissions remain unverified.
- **E.** Treat the Skill's appearance in a public listing as sufficient validation, without confirming the source, the requested permissions, or alignment with the organization's approved-Skill list.

**Answer:** A and B

**Explanation:** Trust depends on verifying both provenance and least-privilege access. Public visibility or positive reviews do not replace organizational approval and permission inspection.

---

### Question 44 of 60

**Question:** A knowledge worker is applying the AI Fluency Framework Description competency while revising an underperforming prompt. Which revision best reflects Description principles?

**Options:**
- **A.** Remove the existing context from the prompt and submit only the bare task statement, eliminating the audience, format, and constraint information that Description principles call for in a clear specification.
- **B.** Replace the specific instructions with generic phrasing that broadens the task scope, undoing the specification work that Description principles require for a reliable, useful output on the next run.
- **C.** Add length to the prompt by inserting filler text that does not specify task scope, output format, audience, or constraints, leaving the original specification gaps in the underperforming prompt unaddressed.
- **D.** Specify the task scope, the required output format, the audience, and the relevant constraints with sufficient clarity that the prompt produces a useful, reliable output on the next run.

**Answer:** D

**Explanation:** Description is about specifying the work clearly: task, audience, format, and constraints. More words do not help unless they reduce ambiguity.

---

### Question 45 of 60

**Question:** An HR business partner is building a long-running workspace where a team handbook, a leveling guide, and a policies-FAQ document will be referenced across many separate chats by several team members. Which Claude feature is designed for this use case?

**Options:**
- **A.** Connect the team's Google Drive folder where the three documents live, so the connector surfaces them inside each chat at the moment the chat needs them.
- **B.** Attach all three documents to each chat as needed, since per-chat attachments give the chat direct access to the documents without additional setup.
- **C.** Create a Project, which provides a persistent workspace with its own knowledge base and custom instructions shared across chats and members.
- **D.** Generate an Artifact containing the three documents, which gives the team an editable surface for the reference content that persists across chats.

**Answer:** C

**Explanation:** A Project is designed to keep shared instructions and reference knowledge available across multiple related chats and collaborators. Reattaching files is repetitive, and an Artifact is an output surface rather than a shared knowledge base.

---

### Question 46 of 60

**Question:** You are reviewing a Claude-generated competitor brief for unsupported claims. Which is the correct order of review steps?

1. Cross-check each specific claim against the supplied source material or trusted external references.
2. Decide whether to correct, re-prompt, or escalate based on findings.
3. Document each unsupported or inconsistent claim with location and severity.
4. Identify the specific factual claims, statistics, and citations in the brief.
5. Read the brief end to end and flag any claims that feel surprising.

**Options:**
- **A.** 4, 5, 1, 3, 2
- **B.** 5, 1, 4, 3, 2
- **C.** 5, 4, 1, 3, 2
- **D.** 1, 4, 5, 3, 2

**Answer:** C — 5, 4, 1, 3, 2

**Explanation:** Read the brief for context, enumerate its checkable claims and citations, verify them against reliable sources, record unsupported findings, and then choose the appropriate corrective action.

---

### Question 47 of 60

**Question:** You are validating evaluation criteria proposed for a Claude-generated business brief. Which two criteria are valid for evaluating a Claude-generated brief? (Select two.) Each correct answer presents part of the solution.

**Options:**
- **A.** alignment of the output with the requested format and length constraints
- **B.** factual accuracy of the claims made against the supplied source material
- **C.** presence of an executive summary section as a structural completeness check
- **D.** total word count of the output relative to industry benchmarks for business briefs
- **E.** consistency of the writing style with the organization's established tone guidelines

**Answer:** A and B (likely intended)

**Explanation:** Format and length compliance and factual accuracy are directly grounded in the request and supplied sources. This item is under-specified: C would also be valid if an executive summary were required, and E would be valid if the organization's tone guideline applied to the brief.

---

### Question 48 of 60

**Question:** You are an operations lead sorting proposed Claude use cases by whether they are acceptable for your team to pursue. Which two proposed use cases are acceptable for the team to pursue with Claude? (Select two.) Each correct answer presents a complete solution.

**Options:**
- **A.** drafting a preliminary symptom summary to support a clinician's diagnostic review
- **B.** drafting an internal training summary from approved internal documentation
- **C.** summarizing performance review notes across a team to support a manager's promotion decisions
- **D.** drafting a legal summary that an attorney will review and edit before sharing with a client
- **E.** synthesizing themes across approved customer feedback under aggregation rules

**Answer:** B and E (likely intended)

**Explanation:** These are low-risk synthesis tasks using approved inputs and do not directly make decisions about individuals. Under Anthropic's current Usage Policy, A, C, and D may also be permissible with qualified human review, disclosure where required, and other applicable safeguards, so the “Select two” wording is not fully determined without the team's own policy.

---

### Question 49 of 60

**Question:** You are a knowledge worker reviewing a Claude-generated brief that asserts a "well-known industry standard" without naming any source. How should this assertion be handled?

**Options:**
- **A.** Accept the assertion because the phrase "well-known" is reassuring.
- **B.** Treat the assertion as unverified, and either source it from an authoritative reference or remove it.
- **C.** Strengthen the assertion by adding more confident wording.
- **D.** Republish the brief unchanged because the claim sounds authoritative.

**Answer:** B

**Explanation:** Confidence and phrases such as “well-known” are not verification. A factual assertion should be traceable to an authoritative source or omitted.

---

### Question 50 of 60

**Question:** You are a customer-success lead running an interactive workflow where each turn must respond quickly and the per-turn reasoning is light. Which selection best aligns to the requirements?

**Options:**
- **A.** Choose a model based on the alphabetical order of its name.
- **B.** Choose Haiku to keep latency low and to handle a light reasoning load efficiently at scale.
- **C.** Choose any model because latency does not vary by model.
- **D.** Choose Opus to maximize reasoning depth despite higher latency.

**Answer:** B

**Explanation:** Haiku is optimized for fast, efficient responses and is a suitable fit for lightweight, high-volume interactive work. Opus adds unnecessary latency for this requirement.

---

### Question 51 of 60

**Question:** You are a knowledge worker transitioning from a long, drifting conversation into a fresh focused session. Which is the correct order of transition steps?

1. Begin a new chat and paste the summary as its starting context.
2. Summarize the goals, key decisions, and open questions from the long conversation.
3. Identify which references should persist beyond the current chat.
4. Move persistent references into a Project's knowledge base or attach them as needed.
5. Confirm the new chat is on-task before continuing the work.

**Options:**
- **A.** 2, 4, 3, 1, 5
- **B.** 1, 2, 3, 4, 5
- **C.** 2, 3, 4, 1, 5
- **D.** 3, 2, 4, 1, 5

**Answer:** C — 2, 3, 4, 1, 5

**Explanation:** Summarize the current state, identify durable references, store or attach those references appropriately, start the fresh chat with the summary, and verify that the new session is focused.

---

### Question 52 of 60

**Question:** You are reviewing colleagues' responses to feedback received on Claude-drafted communications. Which two feedback responses are productive? (Select two.) Each correct answer presents a complete solution.

**Options:**
- **A.** mapping each piece of feedback to the specific change made in the next draft
- **B.** deferring all feedback to a later revision cycle to avoid disrupting the current draft's consistency
- **C.** asking clarifying questions when feedback is ambiguous before acting on it
- **D.** incorporating all feedback received, including contradictory suggestions, into the next draft simultaneously
- **E.** declining to revise sections that were generated by Claude on the basis that the model's output should be trusted as written

**Answer:** A and C

**Explanation:** Productive revision makes feedback traceable to concrete changes and resolves ambiguity before editing. Blindly applying contradictory feedback or deferring it prevents controlled improvement.

---

### Question 53 of 60

**Question:** You are designing a checklist for evaluating Claude outputs and must complete the upstream steps before scoring an output. Which two steps must be completed BEFORE scoring a Claude output against the checklist? (Select two.) Each correct answer presents part of the solution.

**Options:**
- **A.** Forward unacceptable outputs to a senior reviewer for second-pass review.
- **B.** Define the evaluation criteria that matter for the task at hand.
- **C.** Promote the approved output into the downstream production process.
- **D.** Specify the threshold that distinguishes acceptable from unacceptable output.
- **E.** Document the final score and the reviewer comments for the audit trail.

**Answer:** B and D

**Explanation:** Reviewers need defined criteria and a pass/fail threshold before scoring; otherwise the judgment is inconsistent or retrospective. Escalation, promotion, and documentation follow evaluation.

---

### Question 54 of 60

**Question:** You are an analyst fact-checking a Claude-generated report. Two cited sources give conflicting dates for the same event. Which approach is correct?

**Options:**
- **A.** Choose the more recent date on the basis that later sources typically reflect updated or corrected information.
- **B.** Average the two conflicting dates and use the average.
- **C.** Locate a primary or authoritative source for the event and use the date that source confirms.
- **D.** Publish both dates without resolving the conflict and let the reader choose.

**Answer:** C

**Explanation:** Conflicting claims should be resolved with the strongest available evidence, preferably a primary or authoritative source. Recency alone does not establish correctness.

---

### Question 55 of 60

**Question:** You are reviewing a Claude-generated report whose tone is confident throughout. Which question best separates plausibility from verification?

**Options:**
- **A.** Does the response cover the topic comprehensively based on its length and section count?
- **B.** Can each specific claim be traced to a credible source or to the supplied input material?
- **C.** Does the response open with a clear, well-framed statement of the main finding?
- **D.** Does the response use varied sentence structure across sections?

**Answer:** B

**Explanation:** A plausible statement becomes verified only when its claims can be traced to credible evidence. Tone, structure, and length cannot establish factual accuracy.

---

### Question 56 of 60

**Question:** A sales manager is iterating on a Claude-generated solution prototype after a stakeholder review identified two specific concerns. The rest of the prototype was accepted as written. Which iteration approach is most likely to produce a strong next version?

**Options:**
- **A.** Address the two specific concerns and add a third improvement the associate identified, since combining stakeholder feedback with self-identified improvements is more efficient.
- **B.** Rewrite the prototype from scratch incorporating the two specific concerns, since starting fresh integrates the feedback more cleanly than targeted edits.
- **C.** Address the two specific concerns and also revise unrelated sections to maintain consistent voice across the prototype after the edits.
- **D.** Address the two specific concerns directly, leave unrelated parts unchanged, and document the changes for the next review.

**Answer:** D

**Explanation:** Targeted revision responds to the diagnosed issues while preserving already accepted work and reducing regression risk. Documenting changes makes the next review efficient and traceable.

---

### Question 57 of 60

**Question:** You are a marketing manager deciding what to include in custom instructions for a writing-focused Project. Which two items belong in the custom instructions? (Select two.) Each correct answer presents a complete solution.

**Options:**
- **A.** the standard structure and the length expectations for typical deliverables
- **B.** the preferred writing style of the marketing manager who will review all final deliverables
- **C.** the prompt author's preferred response length for internal messages unrelated to external deliverables
- **D.** a representative sample of past writing that reflects the team's preferred style and structure
- **E.** the brand voice and the tonal expectations the writing must follow

**Answer:** A and E

**Explanation:** Persistent requirements for deliverable structure, length, brand voice, and tone belong in custom instructions. A writing sample is useful supporting reference material, but is better placed in Project knowledge than embedded as an instruction.

---

### Question 58 of 60

**Question:** Before uploading a customer file for a Code Execution analysis, a customer-success associate at Noventra, Ltd. is reviewing the planned task. Which two practices best align with sound data handling? (Select two.)

**Options:**
- **A.** Review the file for sensitive, confidential, or regulated fields before upload, and remove or redact any fields that are not required for the planned Code Execution analysis.
- **B.** Upload the full unredacted customer file without review, on the assumption that a sandboxed execution environment removes the need to apply the organization's data classification policy.
- **C.** Skip the upload review entirely on the basis of urgency, even though the file might contain regulated fields that organizational policy requires the user to redact before any code execution.
- **D.** Bypass the data classification policy because the task is internal, treating sandboxed processing as an exemption from the review the policy requires before sensitive data is uploaded.
- **E.** Confirm that the planned Code Execution task aligns with the organization's data classification policy and escalate to the appropriate contact if the data sensitivity exceeds approved use.

**Answer:** A and E

**Explanation:** Sandboxed execution does not waive data-governance obligations. The associate should minimize unnecessary sensitive data, verify policy alignment, and escalate when the proposed use exceeds approved handling.

---

### Question 59 of 60

**Question:** A Claude associate is identifying the bottleneck in a content workflow that takes too long to publish. The workflow has five steps: research, drafting, internal review, legal review, and publication. There is cycle-time data for each step from the past month. Which signal most directly identifies the bottleneck?

**Options:**
- **A.** the step with the highest average cycle time per item across the past month's runs
- **B.** the step with the longest queue or the largest backlog of items waiting to enter it
- **C.** the step where individual contributors report the highest workload based on their weekly status updates
- **D.** the step most recently added to the workflow, based on the assumption that process changes introduce the most friction

**Answer:** A (likely intended)

**Explanation:** Given the stated per-step cycle-time data, the highest average cycle time points to the slowest stage and is the likely intended answer. It does not conclusively prove a capacity constraint: if queue data is available, B can be a stronger bottleneck signal because a persistent backlog shows work accumulating.

---

### Question 60 of 60

**Question:** You are a knowledge worker summarizing common prompt failure patterns for the team. Which pattern most often produces vague or off-target output?

**Options:**
- **A.** a prompt that explicitly names the role, task, audience, and required output format
- **B.** a prompt that adds clear constraints on length and tone
- **C.** a prompt that includes a representative example of the desired output
- **D.** a prompt that names a topic but does not state the task, audience, or required output structure

**Answer:** D

**Explanation:** A topic alone leaves Claude to infer the action, audience, and desired form, which commonly produces vague or misdirected output. The other options reduce ambiguity.

---

## Disclaimer

This is an independent, unofficial study resource. It is not affiliated with, endorsed by, or an official certification guide from Anthropic. Exam details, pricing, policies, and product behavior may change; verify current information before registering.
