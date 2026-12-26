# Rapid-Fire Checklist

Fifty one-line questions and answers for last-minute review, followed by a self-test checklist — say each answer out loud before reading it.

## One-line Q&A

1. **Q:** What is an AI agent? **A:** A system where an LLM decides actions in a loop — reasoning, calling tools, observing results — until a goal is met or a limit stops it.
2. **Q:** What is ReAct? **A:** A pattern alternating reasoning and acting: think, call a tool, observe the result, then think again.
3. **Q:** Agent versus workflow? **A:** A workflow follows fixed code paths; an agent lets the model choose the next step dynamically.
4. **Q:** When should you not use an agent? **A:** When the steps are known and deterministic — plain code is cheaper, faster, and more reliable.
5. **Q:** What is a tool call? **A:** The model emitting a structured request naming a function and its arguments, which your code validates and executes.
6. **Q:** What is the agent loop stopping condition? **A:** A final answer with no tool calls, plus hard limits on steps, time, and cost as backstops.
7. **Q:** What is multi-agent orchestration? **A:** Splitting work across specialist agents coordinated by a router or supervisor, each with a narrow job and tool set.
8. **Q:** Supervisor versus swarm? **A:** A supervisor centrally routes and controls agents; a swarm lets agents hand off to each other directly.
9. **Q:** What is agent memory? **A:** State carried across steps or sessions — short-term in context, long-term in external storage retrieved when needed.
10. **Q:** Why do agents fail silently? **A:** Fluent text hides wrong tool choices or invented facts, so you need traces and evals, not eyeballing.
11. **Q:** What is RAG? **A:** Retrieval-augmented generation: fetch relevant documents first, then have the model answer grounded in them.
12. **Q:** What is an embedding? **A:** A vector representation of text where similar meanings land close together, enabling semantic search.
13. **Q:** What is chunking? **A:** Splitting documents into smaller pieces for embedding and retrieval, sized to balance context and precision.
14. **Q:** Why chunk overlap? **A:** So meaning that crosses a chunk boundary is not lost between two pieces.
15. **Q:** Vector search versus keyword search? **A:** Vector search matches meaning; keyword search matches exact terms — hybrid search combines both.
16. **Q:** What is reranking? **A:** A second, more precise model reorders retrieved candidates so the best chunks reach the prompt.
17. **Q:** What is metadata filtering in RAG? **A:** Restricting retrieval by fields like owner, date, or department before or during vector search — key for access control.
18. **Q:** How do you evaluate RAG? **A:** Measure retrieval quality (right chunks found) separately from answer quality (grounded, cited, complete).
19. **Q:** What is a hallucinated citation? **A:** A reference the model invented that is not in the retrieved sources — verify citations against chunk IDs.
20. **Q:** When is RAG the wrong tool? **A:** For structured workflow data and approvals, where typed lookups and tools are more predictable than document search.
21. **Q:** What is LangGraph? **A:** A framework for building agents as state graphs — nodes, edges, and shared state — instead of free-form loops.
22. **Q:** What is a StateGraph? **A:** The graph definition where each node reads and updates a common state object as execution flows through it.
23. **Q:** What is a conditional edge? **A:** A routing rule that picks the next node based on current state, such as guardrail pass versus fail.
24. **Q:** Why use a graph instead of a loop? **A:** Branching, approvals, and guardrails become explicit, testable control flow rather than model behavior.
25. **Q:** How do you pause a graph for approval? **A:** Interrupt execution at a node, persist state, and resume when the human decision arrives.
26. **Q:** What is checkpointing? **A:** Saving graph state at each step so a run can resume, be inspected, or recover after failure.
27. **Q:** How do you test a graph node? **A:** Call it with a fixed state and assert on the state update — no model call needed for deterministic nodes.
28. **Q:** What belongs in graph state? **A:** Only what later nodes need — user, role, intent, tool results, approval status — not raw everything.
29. **Q:** What is MCP? **A:** Model Context Protocol, an open standard for connecting models to tools and data sources through a common interface.
30. **Q:** Why does MCP matter? **A:** Tools built once can be reused across clients instead of rewritten for every application.
31. **Q:** MCP server versus client? **A:** The server exposes tools and data; the client (your app) connects and calls them on the model's behalf.
32. **Q:** What makes a good tool description? **A:** A clear name, one job, when to use it and when not to, and typed parameters with constraints.
33. **Q:** Why structured tool outputs? **A:** Downstream code, tests, and evals can assert on fields instead of parsing prose.
34. **Q:** How do you secure a tool? **A:** Least-privilege scope, input validation, per-user authorization in code, and audit logging of every call.
35. **Q:** What is a golden dataset? **A:** Fixed cases with expected behavior used to measure agent quality consistently across changes.
36. **Q:** Eval versus unit test? **A:** Tests assert deterministic code behavior; evals measure model behavior that can vary run to run.
37. **Q:** What is LLM-as-judge? **A:** Using a model to score outputs against criteria — useful at scale, but calibrate it against human labels.
38. **Q:** What should agent evals cover? **A:** Routing, tool selection, guardrail denials, task completion, and groundedness — not just final-answer text.
39. **Q:** How do you prevent eval regressions? **A:** Run evals in CI on every prompt, model, or tool change and gate merges on the result.
40. **Q:** What do you do with a production failure? **A:** Turn it into a permanent golden case so that exact failure can never silently return.
41. **Q:** What is prompt injection? **A:** Untrusted input trying to override instructions — treat retrieved and user content as data, not commands.
42. **Q:** Where do guardrails belong? **A:** In deterministic code around the model — input, permission, and output checks — not only in the prompt.
43. **Q:** How do you prevent cross-user data leaks? **A:** Scope every tool call and query to the authenticated user in code, and test denial cases explicitly.
44. **Q:** What is human-in-the-loop? **A:** A person approves consequential actions, especially writes, before the agent executes them.
45. **Q:** How do you handle PII? **A:** Minimize what is sent, mask sensitive fields, restrict by role, and never echo it back unnecessarily.
46. **Q:** What is tracing for agents? **A:** A per-request record of nodes, tool calls, timing, and tokens so failures are debugged from evidence.
47. **Q:** How do you control agent cost? **A:** Cap steps and tokens, trim context, cache read-only lookups, and route simple requests to cheaper paths.
48. **Q:** How do you handle tool timeouts? **A:** Explicit timeouts, structured errors, bounded retries with backoff, and an honest fallback message.
49. **Q:** Why idempotency keys? **A:** So a retried write cannot create duplicate records when the first attempt actually succeeded.
50. **Q:** What is the first thing you check when an agent misbehaves? **A:** The trace — which node, tool, and state produced the wrong step — before touching the prompt.

## Self-test checklist

- [ ] I can explain what an agent is and when not to use one
- [ ] I can explain the ReAct loop with a real-life example
- [ ] I can explain tool calling and why structured outputs matter
- [ ] I can explain RAG end to end: chunking, embeddings, retrieval, reranking, citations
- [ ] I can explain when RAG is the wrong tool and what to use instead
- [ ] I can explain LangGraph StateGraph, nodes, conditional edges, and checkpointing
- [ ] I can explain why a graph beats a free-form loop for approvals and guardrails
- [ ] I can explain MCP and the client/server split
- [ ] I can explain golden datasets and what agent evals should cover
- [ ] I can explain LLM-as-judge and its limits
- [ ] I can explain prompt injection and why guardrails live in code, not prompts
- [ ] I can explain cross-user isolation, RBAC, and PII handling
- [ ] I can explain human-in-the-loop approvals for writes
- [ ] I can explain tracing and debugging from a trace before changing prompts
- [ ] I can explain latency and cost breakdown by step, tokens, and model
- [ ] I can explain timeouts, retries with backoff, circuit breakers, and idempotency
- [ ] I can explain context-window management for long conversations
- [ ] I can write a simple agent loop in Python from memory
- [ ] I can give a 60-second project pitch in problem -> built -> result order
- [ ] I can answer a question I do not know honestly, with a reasoning path
