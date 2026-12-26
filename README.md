# Agentic AI Interview Questions

A practical, interview-ready question bank for **Agentic AI / AI Engineer** roles — LLM agents, RAG, LangGraph, tools and MCP, evaluation, guardrails, system design, and production deployment.

Every question has a concise answer: the key points an interviewer is listening for, a real-life example, and — for the most important ones — a **"Say this:"** line you can adapt out loud. The goal is not memorizing definitions; it is being able to explain *what you would build, why, and how you would know it works*.

**194 questions** across 11 topic files, plus a 50-question rapid-fire checklist for last-minute revision.

## How to use this repo

1. **Study in order the first time.** Files 01–03 build the foundations (agents, prompting, RAG and memory). Files 04–05 cover agent architecture (LangGraph, tools, MCP, A2A). Files 06–07 cover evaluation, observability, and safety — the topics that separate senior answers from demos. Files 08–09 are system design and production. Files 10–11 prepare you to talk about your own project and debug real agent failures.
2. **Answer out loud before reading.** Read the question, say your answer in 60–90 seconds, then compare with the answer and the "Say this:" line. Fix only what was actually wrong or missing.
3. **Use the framework below** for every project and design answer.
4. **Finish with the rapid-fire checklist** the day before the interview, and tick off the self-test items honestly.

## Contents

| # | File | Questions | What it covers |
|---|------|-----------|----------------|
| 1 | [01-foundations-and-llms.md](01-foundations-and-llms.md) | 18 | Agents vs chatbots vs workflows, ReAct, planning, autonomy, LLM basics |
| 2 | [02-prompting-and-structured-output.md](02-prompting-and-structured-output.md) | 16 | Prompt design, structured output, JSON schema, function calling, validation |
| 3 | [03-rag-and-memory.md](03-rag-and-memory.md) | 22 | RAG end-to-end, chunking, hybrid search, reranking, citations, memory types |
| 4 | [04-agents-and-langgraph.md](04-agents-and-langgraph.md) | 22 | Multi-agent patterns, orchestrators, LangGraph state, checkpointing, human-in-the-loop |
| 5 | [05-tools-mcp-and-a2a.md](05-tools-mcp-and-a2a.md) | 18 | Tool design, MCP client/server, least privilege, A2A vs MCP |
| 6 | [06-evaluation-and-observability.md](06-evaluation-and-observability.md) | 18 | Golden datasets, LLM-as-judge, regression evals, tracing, LangSmith, drift |
| 7 | [07-safety-security-and-guardrails.md](07-safety-security-and-guardrails.md) | 18 | Prompt injection, PII, RBAC, data isolation, guardrails, OWASP LLM risks |
| 8 | [08-system-design-scenarios.md](08-system-design-scenarios.md) | 12 | Enterprise assistant, support agent, document Q&A, automation scoring, scaling |
| 9 | [09-production-deployment-and-cost.md](09-production-deployment-and-cost.md) | 18 | FastAPI serving, streaming, caching, retries, cost/latency, CI/CD, testing |
| 10 | [10-project-deep-dive-and-behavioral.md](10-project-deep-dive-and-behavioral.md) | 16 | Explaining your own agent project, STAR answers, "why no RAG" |
| 11 | [11-coding-and-debugging-scenarios.md](11-coding-and-debugging-scenarios.md) | 16 | Agent loops, wrong tool, hallucinated citations, latency and eval regressions |
| — | [rapid-fire-checklist.md](rapid-fire-checklist.md) | 50 one-liners | Last-minute revision + self-test checklist |

**Total: 194 questions + 50 rapid-fire one-liners.**

## The answer framework: problem → built → result

Interviewers remember stories with a shape. For project, design, and behavioral answers, use:

1. **Problem** — Who had what pain? What was manual, slow, or error-prone? (One or two sentences.)
2. **Built** — What did you build, and what were the key design decisions? Name the architecture, the trade-offs, and where you used deterministic code instead of the LLM. This is where depth shows.
3. **Result** — How do you know it works? Evaluation numbers, tests, traces, user feedback — evidence, not adjectives. Then one line on what you would do next.

Example skeleton: *"Employees had to chase HR, IT, and Legal over email and tickets, so I built a multi-agent assistant where a LangGraph orchestrator routes each request through guardrail checks to a specialist agent, with human approval before any write action. I verified it with a golden eval set and tracing, so routing, guardrails, and task completion are measured, not assumed."*

## My project in 60 seconds

> I built an **Enterprise Agentic AI Assistant** — a multi-agent system for HR, IT, and Legal workflows. A **LangGraph orchestrator** (StateGraph) runs every request through **guardrail nodes** first — PII checks, cross-employee data isolation, and role-based access — then routes it to a specialist agent: **HR, IT, Legal, Automation, QA, or Monitoring**. Agents act through **structured tools**, and any write action, like a leave request or an access grant, needs **human-in-the-loop approval** before it takes effect. State persists in **Upstash Redis**, every request is traced in **LangSmith**, and the system is verified by an **evaluation suite (38/38 golden cases** covering routing, guardrails, and task completion) plus **279 automated tests**. The enterprise connectors, like Workday, are honestly mocked — the agent, guardrail, approval, and evaluation layers are real, and real connectors would plug into the same tool interface. I deliberately did **not** add RAG: this app is structured workflow automation with approvals, not document search, and I can explain exactly when I would add retrieval.

## A note on honesty in interviews

- Label mocked/demo components as mocked, and explain how the real integration would work. Interviewers trust candidates who know where their system's edges are.
- Claim only metrics you can explain: how the eval set was built, what the tests cover, what a trace shows.
- If you don't know something, say what you do know, how you would find out, and how you would verify it. That is itself an engineering answer.

## License

Personal interview-preparation notes. Use freely for your own preparation.
