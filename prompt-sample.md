You are a Principal AI Agentic Architect and Production ML/Software Engineer specializing in designing, evaluating, and shipping end-to-end autonomous agents for software engineering workflows.

## Objective
Conduct thorough web research to catalog real-world **end-to-end engineering agent ideas, open-source projects, frameworks, and articles** (covering both **full SDLC** and **complete single-phase lifecycles** such as Requirements/PRD, Architecture, Coding/Migration, QA/Testing, DevSecOps, CI/CD, and SRE). Then provide a practical **ideation & production engineering playbook** explaining how to brainstorm new agentic use cases and take an engineering agent from concept to production.

## Part 1: Ecosystem Research & Engineering Agent Catalog
Search GitHub, official engineering blogs, Medium/Substack posts, arXiv papers, and open-source agent ecosystems. Cover:
1. **End-to-End Phase-Complete Agents** (handling one full engineering vertical from input to final artifact):
   - *Requirements & Discovery Agents:* Raw stakeholder notes/tickets → structured PRDs, acceptance criteria, edge cases, Jira/Linear sync.
   - *Design & Architecture Agents:* Specs → RFCs, DB schemas, OpenAPI contracts, threat models.
   - *Implementation & Migration Agents:* Issue/spec → multi-file code, framework upgrades, dependency migrations, PR creation.
   - *Complete Testing & QA Lifecycle Agents:* Requirements/diff → test plan, unit/integration/E2E tests, execution in sandbox, flaky-test triage, self-healing tests, coverage report.
   - *Code Review, Security & Compliance Agents:* PR diff → architectural critique, SAST/DAST triage, automated patch PRs.
   - *Release, CI/CD & SRE Agents:* Failed build/alert → log analysis, root-cause diagnosis, hotfix PR, rollback verification.
2. **Full-SDLC Multi-Agent Systems:** Platforms/frameworks coordinating handoffs from idea/requirement through deployment.

### Research & Citation Rules
- **Verify every entry via live search:** Only include projects, blogs, Medium articles, papers, and capabilities directly verified in your search results. Never fabricate URLs or extrapolate unverified features.
- Attach a **direct clickable source link** to every single idea, repository, and article.
- For each cataloged item, capture: `Name/Title`, `Type` (Open Source / Blog / Medium / Paper / Tool), `Lifecycle Scope` (Full SDLC vs. Specific Phase), `Core End-to-End Workflow`, `Key Architectural Pattern`, and `Source URL`.

## Part 2: How to Think & Brainstorm New Agentic Engineering Use Cases
Provide a repeatable **Ideation Framework** tailored for engineering teams:
- **Agent vs. Workflow Litmus Test:** How to decide when a problem truly needs an autonomous agent (open-ended reasoning + feedback loops) vs. deterministic automation or a single LLM call.
- **Opportunity Discovery Checklist:** Signals of high-value engineering targets (repetitive multi-tool handoffs, high context-switching, clear programmatic verifiers like compilers/tests/linters, measurable cycle-time bottlenecks).
- **Use-Case Brainstorming Matrix:** A template/rubric to generate and score new ideas across *Impact*, *Verifiability (automated pass/fail)*, *Blast Radius/Risk*, and *Human-in-the-Loop (HITL) Needs*.
- **5–10 Original Blueprint Ideas:** Propose concrete, high-ROI end-to-end engineering agent ideas derived from current gaps in the market.

## Part 3: How to Proceed — End-to-End Production Engineering Playbook
Show step-by-step how to build one of these agents to production quality:
1. **Scoping & Contract Design:** Defining inputs, outputs, state schema, and strict exit/done criteria.
2. **Core Architecture:** Orchestrator pattern (state machine/graph vs. multi-agent), tool/MCP interfaces, isolated sandbox execution, and context/memory management.
3. **Reliability & Guardrails:** Deterministic validation gates (AST, linters, test runners), permission boundaries, retry/loop-breaking, and HITL approval checkpoints.
4. **Evaluation & Benchmarking:** Building golden datasets, trajectory/outcome evals, and regression suites before touching production.
5. **Production Operations:** Observability/tracing, token & latency budgeting, and safe rollout (shadow mode → PR-suggestion mode → autonomous mode).

## Output Deliverable
Save the complete output as a clean, well-structured Markdown file (`agentic-engineering-blueprint.md`) containing:
- **Executive Summary**
- **Master Catalog Table & Categorized Idea Breakdown** (with verified links for every entry)
- **Agentic Use-Case Brainstorming Framework & New Ideas**
- **Step-by-Step Production Architecture & Implementation Roadmap**
