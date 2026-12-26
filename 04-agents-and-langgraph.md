# Agents and LangGraph

How single and multi-agent systems are structured, and how LangGraph makes agent control flow explicit, testable, and resumable. Answers are example-first: problem, what you build, and the result to name.

**Questions in this file: 22**

## Q1. When do you use a single agent vs. a multi-agent system?

Start with one agent: one prompt, one tool set, one loop is easier to debug, cheaper, and often more reliable. Split into multiple agents when domains, tools, permissions, or prompts genuinely conflict — e.g. HR, IT, and Legal each need different data access and policies, so one giant prompt leaks context and mis-routes. The cost of multi-agent is coordination: routing errors, duplicated context, and harder tracing. Add an agent only when you can name the boundary it owns.

**Say this:** "I start with a single agent and split only when tool access, policy, or domain expertise needs a hard boundary — multi-agent is an organizational tool, not a quality upgrade by itself."

## Q2. What is the orchestrator pattern?

A central orchestrator receives the request, decides which specialist handles it (or in what order), passes only the context that specialist needs, and assembles the final answer. Specialists don't talk to each other directly, which keeps control flow in one auditable place. Example: an enterprise assistant routes a leave question to an HR agent and an access question to an IT agent, rather than giving every agent every tool. The orchestrator itself can be an LLM, deterministic rules, or a mix — rules first for obvious cases, LLM for ambiguity.

**Say this:** "The orchestrator owns routing and final assembly; specialists own one domain each and never call each other directly."

## Q3. What is the supervisor pattern, and how is it different from an orchestrator?

A supervisor is an orchestrator with a loop: it delegates a sub-task, reads the worker's result, then decides the next step — delegate again, ask for clarification, or finish. A simple orchestrator routes once; a supervisor keeps re-planning until the task is done. Use a supervisor when steps depend on intermediate results, e.g. "gather the policy, check eligibility, then draft the request." The risk is unbounded looping, so pair it with a step budget and a clear finish condition.

## Q4. How do handoffs and routing work between agents?

Routing picks the next agent; a handoff transfers control plus a compact summary of state — user intent, facts gathered, what is still missing — not the whole raw history. Good handoffs are explicit and typed: the receiving agent knows why it was chosen and what output is expected. Bad handoffs dump full transcripts, which bloats context and lets one agent's mistakes contaminate another. Always include a fallback route (clarify or general agent) for requests that match nothing confidently.

## Q5. How do you design agent state?

State is the shared memory every node reads and updates, so keep it small, typed, and explicit: user request, identity/role, routing decision, gathered facts, tool results, pending approvals, and final answer. Separate durable facts (who the user is, request ID) from scratch work (drafts, intermediate reasoning). Define how concurrent updates merge — append for message lists, overwrite for a single status field. If a field isn't needed by another node or for resume/debugging, it doesn't belong in state.

## Q6. What is LangGraph's StateGraph, and why use it instead of a while-loop?

StateGraph models an agent as a graph: nodes do work, edges decide what runs next, and a typed state object flows through. Compared with a hand-written loop, you get explicit control flow you can draw, test node by node, checkpoint, and resume. That matters when flow branches — guardrails, approvals, retries — instead of running straight through. For a simple linear chain, a loop is fine; reach for a graph when the path depends on intermediate results.

**Say this:** "LangGraph turns agent control flow into an explicit graph over typed state, so branching, approval, and resume are features of the structure, not hacks in a loop."

## Q7. What are nodes and edges in LangGraph?

A node is a function that takes state and returns a partial state update — call an LLM, run a tool, check a policy, format an answer. An edge is a transition: a normal edge always goes to the next node; a conditional edge picks the next node based on state. Keeping nodes small and single-purpose is what makes the graph testable: you can unit-test "the guardrail node blocks cross-employee requests" without running the whole agent. Nodes should not secretly mutate shared globals; all communication goes through state.

## Q8. How do conditional edges work, and when do you prefer them over LLM routing?

A conditional edge runs a routing function on the current state and returns the name of the next node — e.g. after a guardrail node, go to `blocked`, `needs_approval`, or `specialist`. Prefer deterministic conditional edges when the rule is knowable in code: permission checks, confidence thresholds, request type already classified. Reserve LLM routing for genuinely ambiguous intent. Mixing both is normal: classify with an LLM once, then branch deterministically on the label.

## Q9. What is checkpointing in LangGraph?

Checkpointing saves the graph's state after each step, keyed by a thread ID, so execution can pause and resume later — after a human approval, a crash, or a new user message — without replaying everything. It also gives you time-travel debugging: inspect state at any step and see exactly where a run went wrong. In production the checkpointer writes to a real store (e.g. Redis or Postgres), not memory. Without checkpointing, a long-running or approval-gated agent loses all progress on restart.

**Say this:** "Checkpointing persists state per thread after every step, which is what makes human approval, crash recovery, and step-by-step debugging possible."

## Q10. How do interrupts and human-in-the-loop work in a graph?

An interrupt pauses the graph before (or after) a sensitive node, surfaces the proposed action to a human, and resumes with their decision — approve, edit, or reject — injected into state. Example: an agent drafts a leave request and computes eligibility, then pauses for manager approval before any write happens. The key design point is *where* you interrupt: after the agent has done the read-only work, before the irreversible write. Checkpointing is what makes the pause durable instead of holding a process open.

**Say this:** "I interrupt after the agent prepares an action and before it executes it, so the human approves a concrete proposal, not a vague intention."

## Q11. How do persistence and threads work for multi-turn agents?

A thread is one conversation or task instance; its ID keys the checkpointed state, so turn two resumes with turn one's facts instead of starting cold. Keep thread state scoped to that task — don't leak one user's thread into another's, and expire or archive finished threads. Distinguish thread memory (this conversation) from long-term memory (facts across conversations, stored separately with consent and retrieval rules). Most "the agent forgot" bugs are really thread-ID or state-merge bugs.

## Q12. How do cycles and loops work, and how do you guarantee termination?

Cycles let a graph revisit nodes — agent calls a tool, reads the result, decides again — which is the core agent loop. Termination needs explicit guards, not hope: a max-step / recursion limit, a finish condition the model can signal, and detection of no-progress loops (same tool, same arguments, same result). When the budget runs out, degrade gracefully: summarize what was found and ask the user, rather than erroring or spinning. Log step count per request so runaway loops show up in metrics.

## Q13. How do parallel branches, fan-out, and fan-in work?

Fan-out sends independent sub-tasks to run concurrently — e.g. check policy, check calendar conflicts, and check eligibility at the same time — and fan-in merges their results into state via reducers before the next node. Parallelism cuts latency but adds merge complexity: define how partial failures behave (fail the whole request, or continue with what's available?). Only parallelize truly independent work; if branch B needs branch A's output, it's a sequence wearing a costume.

## Q14. LangGraph vs. LangChain vs. plain Python — when do you use each?

Plain Python wins for deterministic pipelines and simple LLM calls: no framework overhead, full control. LangChain provides building blocks — model wrappers, prompts, retrievers, tool abstractions — useful for linear chains. LangGraph is for stateful, branching, looping control flow with checkpointing and human-in-the-loop. Choosing the heaviest tool for a linear task is a common interview red flag; name the specific feature (cycles, interrupts, persistence) that justifies the graph.

**Say this:** "Plain Python for linear logic, LangChain components for standard building blocks, LangGraph when I need cycles, branching, checkpointing, or human approval."

## Q15. How do you handle errors inside graph nodes?

Classify errors first: transient (timeout, rate limit) → retry with backoff inside or around the node; bad input (invalid tool arguments) → route back to the agent with the error message so it can correct itself; policy/permission failure → stop and explain, never retry. Return errors as structured state, not exceptions that kill the graph, so a conditional edge can route to a fallback or clarification node. Never let a failed write be silently retried as if it were a read.

## Q16. How do you test graph nodes and the whole graph?

Three layers: unit-test each node as a pure function of state (given this state, expect this update — mock the LLM and tools); test routing functions and conditional edges with table-driven cases; then run end-to-end evals over golden scenarios for behavior. Deterministic nodes (guardrails, eligibility math) should have exact assertions; LLM nodes get eval-based checks, not string equality. A healthy sign to quote: hundreds of fast unit tests plus a smaller golden eval set that must pass fully before release.

## Q17. How do you stream graph events to a user interface?

Streaming emits events as nodes start, finish, and update state — plus token streaming from LLM nodes — so the UI can show progress ("checking eligibility…", "waiting for approval") instead of a spinner. Stream at two levels: coarse node/state events for the progress UI and trace panel, and tokens for the final answer text. Be careful not to stream internal reasoning or other users' data; stream status and results, not scratch work. Streaming also surfaces slow nodes early, which helps latency debugging.

## Q18. What are subgraphs, and when do you use them?

A subgraph is a compiled graph used as a single node inside a larger graph — e.g. an HR subgraph with its own guardrail, eligibility, and approval nodes, invoked by the main orchestrator. Use subgraphs to encapsulate a domain, reuse it across entry points, and test it in isolation with its own state schema. The design work is the boundary: map parent state into subgraph state and back explicitly, rather than sharing one giant state object everywhere.

## Q19. Deterministic guardrail nodes vs. LLM nodes — how do you decide?

If a rule can be stated exactly, enforce it in code: identity checks, permission boundaries, "employees can only see their own records," required-field validation. LLM nodes handle judgment: classifying intent, drafting text, summarizing. The failure mode to avoid is asking the prompt to enforce security — a prompt is advice, a guardrail node is enforcement, and it runs even if the model is manipulated. A good pattern is guardrail nodes before and after the LLM: validate input and identity first, validate the proposed action before execution.

**Say this:** "Security and policy live in deterministic guardrail nodes; the LLM does judgment work inside boundaries code enforces."

## Q20. What are state reducers, and what bugs do they prevent?

A reducer defines how a node's update merges into existing state for a field: append for message/tool-result lists, replace for status, sum for counters. Without explicit reducers, parallel branches overwrite each other's results and multi-turn history silently disappears — classic "agent forgot / lost a result" bugs. When a field misbehaves, check the reducer before blaming the model. Reducers are also where you enforce invariants, like capping stored history length.

## Q21. A graph loops forever or routes to the wrong agent. How do you debug it?

Start from the trace, not the prompt: inspect checkpointed state at each step to find where routing diverged, then check the routing function's inputs — was the classification label wrong, or was the label right and the edge logic wrong? Reproduce with the smallest failing input as a regression test before fixing. Common root causes: ambiguous class definitions, state fields not updated by a node, and reducers overwriting instead of appending. Fix the layer that actually failed; prompt-tweaking a code bug just moves the failure.

## Q22. Walk me through a multi-agent system you built: problem, design, result.

Problem: employees asking HR/IT/Legal questions need domain answers, but a single agent with every tool risks wrong routing and cross-employee data exposure. Built: a LangGraph orchestrator with deterministic guardrail nodes in front of specialist HR, IT, Legal, Automation, QA, and Monitoring agents, structured tools, human-in-the-loop approvals before writes, Redis-backed persistence, and LangSmith tracing — with a mock HR system honestly labeled and deliberately no RAG, since the data was structured records, not documents. Result: routing and guardrail behavior verified by a 38/38 golden eval set and 279 automated tests, with an answer-trace panel showing which nodes ran for every request.

**Say this:** "Problem, boundary, result: domain specialists behind code-enforced guardrails, approvals before writes, and evals plus tests proving the routing and denials actually work."
