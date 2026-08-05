# Claude Certifications Study Repository

This repository collects unofficial Claude certification study materials from four
practice question banks in `certs/`. Each file follows a shared format: exam overview,
domain weights, study instructions, and scenario-based questions with options,
likely intended answers, and explanations.

- [Claude Certified Associate — Foundations](certs/claude-certified-associate-foundations.md)
- [Claude Certified Developer — Foundations](certs/claude-certified-developer-foundations.md)
- [Claude Certified Architect — Foundations](certs/claude-certified-architect-foundation.md)
- [Claude Certified Architect — Professional](certs/claude-certified-architect-professional.md)

The materials are independent study resources and are not official Anthropic exam
guides. Exam details, product behavior, prices, and policies can change, so verify
current information against [Anthropic documentation](https://docs.anthropic.com/)
before registering or studying.

## Exam Comparison

| Exam | Role | Level | Questions | Duration | Price | Passing Score | Delivery | Best Fit |
| --- | --- | --- | ---: | --- | --- | --- | --- | --- |
| Claude Certified Associate — Foundations | Associate | Foundations | 60 | 120 minutes | $99 USD | 720 (100–1,000 scale) | Online proctored or Pearson test center | Business and knowledge workers using Claude in daily workflows |
| Claude Certified Developer — Foundations | Developer | Foundations | 53 | 120 minutes | $125 USD | 720 (100–1,000 scale) | Online proctored or Pearson test center | Engineers building Claude applications, agents, tools, and integrations |
| Claude Certified Architect — Foundations | Architect | Foundations | 60 | 120 minutes (~135 min seat time) | $125 USD | 720 (100–1,000 scale) | Online proctored or Pearson test center | Builders moving from implementation into agent and workflow architecture |
| Claude Certified Architect — Professional (CCAR-P) | Architect | Professional | 63 | 120 minutes | $175 USD | 720 (100–1,000 scale) | Online proctored or Pearson test center | Senior architects designing enterprise Claude systems at scale |

All four exams share:

- **Validity:** 12 months
- **Language:** English
- **Question types:** Multiple choice and multiple response

## How The Exams Differ

The **Associate — Foundations** exam is the broadest non-developer certification.
It validates practical Claude usage: writing clear prompts, evaluating outputs,
configuring Projects and knowledge sources, integrating Claude into everyday work,
understanding responsible AI, and troubleshooting common workflow issues. It is
best suited to business analysts, operations leads, project managers, learning
specialists, HR and marketing users, and other knowledge workers who use Claude
without building production software.

The **Developer — Foundations** exam shifts from using Claude to building with it.
It emphasizes API integration, agents and workflows, prompt and context
engineering, model selection, cost optimization, custom tools, MCP servers,
security, safety, Claude Code configuration, and testing. It is the best fit for
software engineers and technical teams implementing Claude-powered products or
internal tooling.

The **Architect — Foundations** practice bank sits between implementation and
enterprise architecture. Its 60 questions are organized into four scenario groups
of 15 questions each: customer support agents, multi-agent research systems, code
generation with Claude Code, and structured data extraction. The questions focus
on agentic loop design, tool boundaries, MCP error handling, escalation, context
management, structured outputs, batch processing, and practical reliability
patterns.

The **Architect — Professional (CCAR-P)** exam is the most advanced and
enterprise-focused set. It covers integration strategy, solution architecture,
evaluation and optimization, governance, safety, risk management, stakeholder
communication, lifecycle management, model and context strategy, Claude Code
operational enablement, and enterprise configuration. It is aimed at architects
who must turn business goals, compliance constraints, and production requirements
into durable Claude system designs.

## Domain Coverage

### Associate — Foundations

- **Output Evaluation and Validation:** 21%
- **Workflow Integration and Solution Design:** 16%
- **Governance, Risk, and Responsible Use:** 15%
- **Prompting and Task Execution:** 14%
- **Product and Model Selection:** 12%
- **Configuration and Knowledge Management:** 12%
- **Troubleshooting and Optimization:** 10%

This exam is about responsible and effective use of Claude in business contexts.
Expect questions about prompt structure, task decomposition, evaluation criteria,
source validation, privacy and data minimization, Project configuration,
Connectors, Code Execution, model choice, stakeholder communication, and when to
escalate or verify AI-assisted work.

> **Note:** According to the certification page, Associate — Foundations does not
> count toward Claude Partner Network tier eligibility.

### Developer — Foundations

**Format**

- **Question types:** Multiple choice and multiple response
- **Passing score:** 720 (scaled 100–1,000)
- **Delivery:** Online proctored or Pearson test center

**Domains**

- **Applications and Integration:** 33.1%
- **Model Selection and Optimization:** 16.8%
- **Agents and Workflows:** 14.7%
- **Prompt and Context Engineering:** 11.0%
- **Tools and MCPs:** 10.6%
- **Security and Safety:** 8.1%
- **Claude Code:** 3.1%
- **Eval, Testing, and Debugging:** 2.6%

This exam is implementation-centered. Expect questions about API usage, streaming,
prompt caching, structured output validation, session lifecycle, strict tool
schemas, MCP transports, secrets management, threat modeling, error handling,
test strategy, rate limits, and production maintenance.

### Architect — Foundations

- **Agentic Architecture and Orchestration:** 27%
- **Tool Design and MCP Integration:** 18%
- **Claude Code Configuration and Workflows:** 20%
- **Prompt Engineering and Structured Output:** 20%
- **Context Management and Reliability:** 15%

The practice bank is grouped into four scenario tracks:

1. **Customer Support Agent** — Questions 1–15
2. **Multi-Agent Research System** — Questions 16–30
3. **Code Generation with Claude Code** — Questions 31–45
4. **Structured Data Extraction** — Questions 46–60

Expect practical architecture decisions: where to enforce business rules, how to
design human handoffs, how to avoid stale context, how to normalize tool outputs,
when to compose tools, how to handle third-party MCP trust boundaries, how to
preserve critical context, and how to design extraction schemas and batch pipelines.

### Architect — Professional (CCAR-P)

- **Integration:** 19%
- **Solution Design and Architecture:** 17%
- **Evaluation, Testing and Optimization:** 16%
- **Governance, Safety and Risk Management:** 14%
- **Stakeholder Communication and Lifecycle Management:** 14%
- **Claude Models, Prompting and Context Engineering:** 13%
- **Developer Productivity and Operational Enablement:** 7%

This exam tests senior architecture judgment. Expect questions about enterprise
tool scoping, least privilege, HIPAA and governance controls, prompt and model
versioning, ADRs, handoff packages, RAG strategy, evaluation design, observability,
business-value trade-offs, stakeholder-specific communication, and production
iteration.

> **Note:** The Professional question bank includes independently reasoned answers,
> not an official Anthropic exam key. Questions 27 and 61 cannot be answered
> because their source screenshots are missing.

## Recommended Study Path

1. Start with **Associate — Foundations** if you are new to Claude certification
   or primarily use Claude through product workflows.
2. Take **Developer — Foundations** if you build applications, agents, MCP
   servers, Claude Code workflows, or production integrations.
3. Use **Architect — Foundations** to practice applied architecture scenarios
   around agents, tool design, context management, and structured extraction.
4. Move to **Architect — Professional (CCAR-P)** when you are ready for
   enterprise-scale architecture, governance, lifecycle, evaluation, and
   stakeholder trade-offs.

## Question Bank Format

Each file in `certs/` uses the same study structure:

1. **Exam Overview** — role, level, timing, price, delivery, and passing score
2. **Domains Covered** — published blueprint weights
3. **How to Use It** — answer first, then check explanations and Anthropic docs
4. **Questions** — numbered practice items with options, answer, and explanation
5. **Disclaimer** — unofficial study resource notice

Architect — Foundations adds a **Scenario Guide** with a table of contents and
per-scenario context before its question blocks. Architect — Professional also
includes **Product Documentation References** at the end of the file.

Files:

- `certs/claude-certified-associate-foundations.md` — 60 questions
- `certs/claude-certified-developer-foundations.md` — 53 questions
- `certs/claude-certified-architect-foundation.md` — 60 questions in 4 scenarios
- `certs/claude-certified-architect-professional.md` — 63 questions
