# Foundations and LLMs

Core concepts interviewers probe first: what makes a system an agent, how agents plan and reason, and how the underlying LLM actually behaves. Answer with the concept, a concrete example, and the trade-off.

**Questions in this file: 18**

## Q1. What is an AI agent, and how is it different from a chatbot and a workflow?

A chatbot mainly maps input text to output text in a conversation. A workflow follows a fixed, developer-defined path: step A, then B, then C, with branches written in code. An agent uses an LLM to decide dynamically which steps to take, which tools to call, and when to stop, based on observations along the way.
For example, an HR policy assistant that only answers "how many PTO days do I get?" is a chatbot. One that checks your balance, verifies eligibility, files a leave request, and routes it for manager approval — choosing those steps based on your request — is acting as an agent.
**Say this:** "A workflow's path is written by the developer; an agent's path is chosen at runtime by the model, which is powerful but is exactly why it needs guardrails and evaluation."

## Q2. What is ReAct, and why did it matter?

ReAct (Reason + Act) interleaves reasoning traces with actions: the model thinks about what to do, calls a tool, observes the result, then reasons again. This loop grounds the model in real data instead of letting it answer purely from memory, which reduces hallucination on factual or stateful tasks.
For example: Thought — "I need the employee's leave balance"; Action — call `get_leave_balance`; Observation — "12 days"; Thought — "enough for a 5-day request, now check conflicts." Modern tool-calling APIs implement this loop natively, but the pattern is the same.
**Say this:** "ReAct turned the LLM from a text generator into a controller that can check facts mid-task instead of guessing them."

## Q3. What is chain-of-thought prompting, and when does it help or hurt?

Chain-of-thought (CoT) asks the model to produce intermediate reasoning steps before the final answer. It helps on multi-step problems — math, logic, planning — because each step conditions the next, effectively giving the model more compute per answer.
It hurts when the task is simple (added latency and cost), when reasoning traces leak into user-facing output, or when the model rationalizes a wrong answer convincingly. In production you usually keep reasoning internal and return only the answer or a summary.

## Q4. What is tree-of-thoughts, and when is it worth the cost?

Tree-of-thoughts explores multiple reasoning branches in parallel, scores them, and expands the most promising ones — like a search algorithm over thoughts. It suits problems with many possible paths and a way to evaluate partial progress, such as planning, puzzles, or code generation with tests.
The cost is many more model calls, so it is rarely the default. Most production agents use a single path with retries, and reserve search for high-value, verifiable tasks.

## Q5. How does plan-and-execute differ from ReAct?

In plan-and-execute, the model first produces a full plan (a list of steps), then an executor carries out each step, optionally replanning when something fails. ReAct decides one step at a time. Plan-and-execute is easier to inspect, approve, and parallelize; ReAct adapts more fluidly when the environment is unpredictable.
A common hybrid: generate a plan, show it or log it, execute step by step with observations, and replan only on failure. For example, an automation agent might plan "gather tickets, cluster them, draft fixes, request approval" before touching anything.

## Q6. What is reflection or self-critique in agents?

Reflection means the agent reviews its own output or trajectory against criteria — correctness, completeness, policy — and revises before finalizing. It can be the same model with a critic prompt, a separate evaluator model, or deterministic checks.
For example, a QA agent generates a test plan, then a critic pass checks whether edge cases like empty input and permission denial are covered, and the agent fills the gaps. Reflection improves quality but adds latency and can loop forever, so cap the number of revision rounds.

## Q7. What are autonomy levels, and when should you limit autonomy?

Autonomy ranges from suggest-only (human approves everything), to act-with-approval for risky steps, to fully autonomous within a scoped domain. The right level depends on reversibility, blast radius, and confidence: reading data is low risk; sending email, deleting records, or moving money is not.
Limit autonomy when actions are irreversible, affect other people, involve sensitive data, or when evaluation shows the model is not reliable enough yet. Human-in-the-loop approval for writes is the standard pattern in enterprise agents.
**Say this:** "I grant autonomy in proportion to reversibility — reads can be automatic, writes that affect other people go through approval."

## Q8. What are tokens and the context window, and why do they matter for agents?

Models read and write tokens — chunks of text roughly three-quarters of a word in English. The context window is the maximum tokens the model can consider at once, including system prompt, conversation history, tool results, and its own output.
Agents fill context fast: every tool result and reasoning step competes for space. If you exceed the window, older content is dropped or the call fails, so agents need summarization, retrieval, and disciplined tool outputs. Cost and latency also scale with tokens, so context is a budget, not free storage.

## Q9. What do temperature and top-p control, and how do you set them?

Both control sampling randomness. Temperature scales how sharply the model favors its most likely next token; top-p (nucleus sampling) restricts choices to the smallest set of tokens whose cumulative probability exceeds p. Low values make output more deterministic; high values make it more varied.
For agents doing tool calls, extraction, or classification, use temperature near 0 for consistency. For brainstorming or drafting varied options, higher values help. Tune one of them, not both, and validate with evals rather than vibes.

## Q10. What are embeddings, in plain terms?

An embedding is a vector of numbers representing the meaning of a piece of text, positioned so that semantically similar texts are close together. That geometry lets you search by meaning instead of exact keywords: "time off" can match "PTO policy" even with no shared words.
Embeddings power semantic search, RAG retrieval, clustering, and deduplication. The same embedding model must be used for indexing and querying, and changing models means re-embedding your corpus.

## Q11. Why do LLMs hallucinate?

An LLM predicts plausible next tokens; it is not a database and has no built-in fact-checker. When the needed fact is not in context, the model fills the gap with statistically plausible text — a confident, well-formatted, wrong answer. Training also rewards fluent answers over "I don't know."
Mitigations: ground answers in retrieved sources, require citations, use tools for facts and calculations, constrain output with schemas, verify with evals, and design the agent to abstain or escalate when evidence is missing.

## Q12. How do you choose between prompting, RAG, and fine-tuning?

Start with prompting: cheapest, fastest to iterate, good when the model already knows the task and needs instructions or examples. Add RAG when the answer depends on private, fresh, or large document collections the model cannot know. Fine-tune when you need consistent behavior, style, format, or domain skill baked in, and you have quality training data.
They compose: a fine-tuned model can still use RAG for facts. The common mistake is fine-tuning to teach facts that change — that is retrieval's job — or using RAG to fix a behavior problem.
**Say this:** "Prompt for instructions, RAG for knowledge, fine-tuning for behavior — in that order of cost and effort."

## Q13. What are LLMs good at, and where do they reliably fail?

Strengths: understanding messy natural language, summarizing, drafting, classifying, extracting structure from text, translating between formats, and writing code in common patterns. They are strong generalists with broad world knowledge.
Reliable weaknesses: precise arithmetic, exact recall of obscure facts, counting, long-horizon consistency, knowing what they do not know, and following many simultaneous constraints. Design around this: calculators and tools for math, retrieval for facts, schemas for format, and tests for code.

## Q14. Where do you draw the line between deterministic code and LLM judgment?

Use deterministic code for anything with a provably correct answer: permission checks, calculations, validation, state transitions, routing rules you can state exactly. Use the LLM where inputs are ambiguous and judgment is the point: interpreting intent, summarizing, drafting, classifying fuzzy cases.
For example, in an HR assistant the LLM interprets "can I take next Friday off?" but code checks the balance, the policy, and who may approve. If a wrong answer would be a bug you could have prevented with an `if`, write the `if`.
**Say this:** "The LLM proposes, deterministic code disposes — judgment from the model, guarantees from code."

## Q15. What are the core components of an agent system?

Typically: the LLM as decision-maker, tools it can call, memory or state, a planning/reasoning loop, guardrails and policy checks, and observability (traces, logs, evals). Around that sit the product pieces: authentication, permissions, human approval, and error handling.
Interviewers want to hear that the model is one component, not the system. Most production work is the scaffolding: scoping tools, validating inputs and outputs, handling failures, and measuring quality.

## Q16. When is a multi-agent system justified over a single agent?

When the work splits into genuinely different roles with different tools, permissions, or expertise — for example, separate HR, IT, and Legal specialists behind one orchestrator, each with only its own tools. That scoping improves safety and makes prompts smaller and more focused.
The costs are real: more latency, harder debugging, coordination failures, and duplicated context. If one agent with well-scoped tools can do the job, prefer it. Multi-agent is an organizational tool, not a quality guarantee.

## Q17. LLMs are stateless — how does an agent remember anything?

Each model call is independent; the model remembers nothing between calls. The application supplies memory by storing conversation history, task state, and retrieved facts outside the model, then injecting the relevant parts into each prompt.
That means memory is an engineering decision: what to store, what to summarize, what to retrieve, and what to forget for privacy. It also means state must survive restarts — for example, persisting requests and approvals in a database rather than in process memory.

## Q18. When should you not build an agent at all?

When the task is deterministic, high-volume and cheap, or fully specifiable as rules — a form, a script, or a classic workflow will be faster, cheaper, and testable. Also skip agents when errors are unacceptable and unverifiable, or when there is no way to evaluate quality.
Agents earn their complexity when inputs are open-ended, steps vary per request, and judgment is required. The honest answer in an interview — "I would not use an agent here" — often scores better than an elaborate design.
**Say this:** "If I can write the flowchart, I write the flowchart; agents are for when the path genuinely depends on the request."
