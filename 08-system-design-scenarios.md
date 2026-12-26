# System Design Scenarios

End-to-end agent design questions. Use the same skeleton every time: clarify requirements, draw the architecture, separate LLM judgment from deterministic logic, then cover guardrails, eval, failures, and trade-offs.

**Questions in this file: 12**

## Q1. Design an enterprise HR/IT/Legal assistant for employees.

Clarify first: which intents (leave, access requests, policy questions), read vs write actions, identity source, and systems of record. Architecture: chat UI → API → orchestrator/router → specialist agents (HR, IT, Legal) → structured tools → enterprise systems, with state in Redis/DB and tracing on every request.

- LLM: intent routing, summarization, drafting requests, explaining policy in plain language.
- Deterministic: authentication, RBAC, eligibility and conflict checks, approval state machine, audit log.
- Guardrails: input/output checks, cross-employee data isolation, human approval before any write.
- Eval: golden set per domain, adversarial cross-user tests, tool-call accuracy.
- Failures: tool timeouts return a tracked request instead of a dead end; uncertain answers escalate to a human queue.
- Trade-off: one generalist agent is simpler, but specialists with scoped tools are safer and easier to evaluate.

This mirrors my Enterprise Agentic AI Assistant: LangGraph orchestrator, guardrail nodes, HR/IT/Legal/Automation/QA/Monitoring specialists, human approvals, and deliberately no RAG.
**Say this:** "I would route to specialist agents with scoped tools, keep authorization and approvals deterministic, and let the LLM handle language — not permissions."

## Q2. Design a customer support agent for a large product.

Clarify: channels (chat, email, voice), languages, deflection goals, and which actions it may take (refunds, plan changes, troubleshooting). Architecture: channel gateway → session/state store → agent with retrieval over help-center content and account tools → human handoff with full transcript and summary.

- LLM: understand the issue, retrieve and ground answers in docs, draft replies, decide when to escalate.
- Deterministic: identity verification, refund limits, order lookups, escalation rules, SLA timers.
- Guardrails: PII masking, no promises outside policy, approval or caps on refunds, toxicity filter.
- Eval: resolution rate, groundedness, CSAT, escalation quality — measured per intent, not just overall.
- Failures: low confidence or angry sentiment triggers handoff; retrieval miss means "I don't know" plus a ticket, never invention.
- Trade-off: higher automation saves cost but risks wrong actions; start read-only, add writes intent by intent.

**Say this:** "I would earn automation intent by intent — read-only answers first, capped write actions next, and a clean human handoff whenever confidence drops."

## Q3. Design document Q&A over a company wiki.

Clarify: corpus size, update frequency, permission model, and whether answers need citations. Architecture: ingestion pipeline (chunk, embed, index with ACL metadata) → hybrid retrieval (keyword + vector) → reranking → LLM answer with citations → feedback loop.

- LLM: query rewriting, answer synthesis strictly from retrieved passages, "not found" detection.
- Deterministic: document ACL filtering at retrieval time, chunking rules, citation formatting, freshness checks.
- Guardrails: never retrieve documents the user cannot open; treat document text as data, not instructions (indirect injection).
- Eval: retrieval recall on labeled questions, answer groundedness, citation correctness.
- Failures: stale index after wiki edits — use incremental sync with deletions; conflicting docs — surface both with dates.
- Trade-off: bigger chunks give context but dilute retrieval; smaller chunks retrieve precisely but fragment meaning.

**Say this:** "Permissions are enforced during retrieval, not after generation — the model only ever sees documents the user is allowed to open."

## Q4. Design an automation opportunity scoring and discovery agent.

Clarify: where candidate processes come from (tickets, requests, interviews), who reviews scores, and what "good automation" means (volume, repetitiveness, rule-based, low risk). Architecture: intake of requests/tickets → clustering by theme → scoring model combining signals → ranked backlog with rationale → human review queue.

- LLM: cluster and label themes, extract process steps, draft the business case.
- Deterministic: scoring formula (frequency × effort × feasibility × risk), deduplication, thresholds.
- Guardrails: scores are recommendations, not decisions; show evidence behind every score; exclude sensitive processes from auto-scoring.
- Eval: compare rankings against human analyst rankings; track realized savings of accepted items.
- Failures: noisy ticket data inflates scores — require minimum evidence and human validation before roadmap entry.
- Trade-off: fully automatic discovery scales but hallucinates processes; human-in-the-loop is slower but trustworthy.

My Enterprise Agentic AI Assistant includes an Automation agent with opportunity scoring over employee requests, with unanswered and repeated questions feeding the backlog.
**Say this:** "The LLM finds and explains candidate processes, but a transparent deterministic score ranks them — and a human decides what gets built."

## Q5. Design an IT access-request approval agent.

Clarify: which systems, who approves (manager, system owner, security), and which grants are too sensitive to automate. Architecture: chat/form intake → policy check → risk scoring → approval routing → provisioning tool → expiry and audit.

- LLM: parse the request, ask clarifying questions, summarize justification for approvers.
- Deterministic: entitlement catalog, separation-of-duties rules, approval chain, time-boxed grants, auto-revocation.
- Guardrails: least privilege by default, no self-approval, step-up approval for privileged access, full audit trail.
- Eval: approval turnaround, wrongful-grant rate (target zero), policy-violation catch rate on test cases.
- Failures: approver unavailable — escalate by timer, never auto-approve; provisioning failure — retry with idempotency, notify requester.
- Trade-off: auto-approving low-risk access is fast but must be earned with data; start with recommendations only.

**Say this:** "The agent prepares and routes the request, but entitlement rules and approvals stay deterministic — convenience never overrides least privilege."

## Q6. Design legal contract-review routing.

Clarify: contract types, risk tiers, turnaround expectations, and what the agent must never do (give legal advice, approve terms). Architecture: document intake → extraction of key clauses → risk classification → routing to the right reviewer queue → status tracking and reminders.

- LLM: extract parties, dates, liability and termination clauses; flag non-standard language; summarize for the reviewer.
- Deterministic: routing rules by contract type/value/risk, SLA timers, confidentiality handling, retention.
- Guardrails: privileged documents stay in-tenant, no external sends, every flag links to the source clause, human lawyer decides.
- Eval: extraction accuracy per clause type, routing accuracy, reviewer time saved.
- Failures: scanned or malformed documents go to manual intake; low extraction confidence is flagged, not guessed.
- Trade-off: deeper LLM review saves lawyer time but raises risk; keep the agent at triage and extraction, not judgment.

**Say this:** "For legal, the agent does triage — extract, classify, route, and summarize with source links — while every actual legal judgment stays with a lawyer."

## Q7. Design a meeting-notes-to-tasks agent.

Clarify: input sources (transcripts, notes), task systems, and how much autonomy is allowed. Architecture: transcript ingestion → extraction of decisions/action items → owner and due-date resolution → draft tasks → confirmation → creation in the task tracker.

- LLM: extract action items, decisions, and open questions; resolve "I'll send it Friday" into owner and date.
- Deterministic: attendee directory lookup, duplicate detection, calendar date math, task API calls.
- Guardrails: confirm before creating tasks for other people, respect meeting confidentiality, allow easy undo.
- Eval: precision/recall of action items against human-labeled meetings, owner-assignment accuracy.
- Failures: ambiguous owner — ask or assign to the organizer with a flag; missing transcript — fall back to notes only.
- Trade-off: fully automatic creation is magical when right and spammy when wrong; a one-tap review screen balances both.

**Say this:** "Extraction is an LLM job, but creating work for other people needs confirmation — I would draft tasks and let owners accept them in one tap."

## Q8. Design a data-analysis / SQL agent for business users.

Clarify: which databases, who may query what, and whether results drive decisions. Architecture: question → schema retrieval → SQL generation → validation → sandboxed read-only execution → chart/explanation → query log.

- LLM: translate questions to SQL, explain results, suggest follow-ups.
- Deterministic: SQL parsing and allowlisting (SELECT only), row-level security, query cost/time limits, result caps.
- Guardrails: read-only credentials, no PII columns for unauthorized roles, show the generated SQL, never execute DDL/DML.
- Eval: execution accuracy on labeled questions, result correctness, refusal rate on out-of-scope questions.
- Failures: wrong-but-plausible SQL is the main risk — mitigate with semantic layer/metrics definitions and sanity checks.
- Trade-off: raw text-to-SQL is flexible but error-prone; a governed metrics layer is safer but covers fewer questions.

**Say this:** "I would let the LLM write the SQL but validate it deterministically — read-only, scoped, cost-capped — and always show the query behind the answer."

## Q9. Design a multi-agent research assistant.

Clarify: depth vs speed, source types, citation requirements, and budget per report. Architecture: planner agent decomposes the question → parallel researcher agents search and read sources → synthesizer writes the report → critic/verifier checks claims against sources.

- LLM: planning, source selection, synthesis, critique.
- Deterministic: search/fetch tools, deduplication, budget and step caps, citation bookkeeping.
- Guardrails: untrusted web content treated as data (indirect injection), source allow/deny lists, no fabricated citations.
- Eval: factual accuracy of claims, citation precision, coverage against expert outlines, cost per report.
- Failures: a researcher loops or a source is poisoned — cap steps, cross-check claims across sources, degrade to a shorter report.
- Trade-off: parallelism cuts latency but multiplies cost; a single agent is cheaper but slower and shallower.

**Say this:** "Planner, parallel researchers, synthesizer, and a verifier that checks every claim against its source — with hard budget caps at each stage."

## Q10. Design a voice agent — what changes vs text?

Clarify: use case (support, booking, IVR replacement), languages, latency budget, and handoff path. Architecture: streaming speech-to-text → agent (same tools/guardrails as text) → streaming text-to-speech, with barge-in handling and turn detection.

- LLM: dialogue management, intent, tool calls — kept terse because spoken answers must be short.
- Deterministic: authentication (PIN/OTP), payment and booking rules, escalation triggers, call recording consent.
- Guardrails: confirm critical details by read-back, never speak full card numbers or secrets, detect distress and hand off.
- Eval: task completion, word-error impact on intents, latency per turn, abandonment rate.
- Failures: ASR mishears names/numbers — confirm entities; network drops — resume session state; silence — reprompt once, then offer a human.
- Trade-off: natural conversation vs reliability; constrained flows complete tasks, open chat delights but drifts.

Latency is the product: target sub-second first audio via streaming at every stage, and design answers to be spoken, not read.
**Say this:** "Voice is the same agent with a latency budget — streaming speech in and out, short spoken answers, and read-back confirmation for anything critical."

## Q11. Design an agent that scales to 1M users.

Clarify: peak concurrency, requests per user, latency SLO, and cost ceiling — scale math drives everything. Architecture: stateless API tier behind a load balancer → queue for long tasks → agent workers → shared state in Redis/DB → model gateway with routing, caching, and rate limits.

- LLM: only where judgment is needed; small models for routing/classification, large models for hard reasoning.
- Deterministic: caching (prompt/response/semantic), rate limiting, backpressure, circuit breakers, idempotency keys.
- Guardrails: per-user and per-tenant quotas, cost budgets, abuse detection, graceful degradation to simpler answers.
- Eval: load tests with realistic tool latency, eval gates on every model/prompt change, canary releases.
- Failures: provider outage — fail over to a second model; hot tenant — isolate quotas so one user cannot starve others.
- Trade-off: caching and small models cut cost/latency but can stale or dumb down answers; measure quality per tier.

**Say this:** "At 1M users the design is stateless workers, a model gateway with routing and caching, and per-tenant quotas — so cost and latency stay bounded under load."

## Q12. How do you migrate an existing chatbot to an agent safely?

Clarify: what the chatbot does today, its traffic and failure modes, and which new actions the agent adds. Architecture: keep the existing channel and session layer, add an agent path behind a feature flag, and run both with shared logging.

- LLM: new reasoning and tool use, introduced intent by intent.
- Deterministic: feature flags, shadow mode, canary percentages, kill switch, fallback to the old bot.
- Guardrails: start read-only, add write tools with approvals, keep existing PII/policy filters in front of the agent.
- Eval: compare agent vs chatbot on the same golden set plus live A/B metrics — resolution, CSAT, cost per conversation.
- Failures: agent regression — automatic rollback on error-rate or quality alerts; tool outage — degrade to FAQ answers.
- Trade-off: big-bang rewrite is faster to build but risky; incremental migration is slower but every step is measurable and reversible.

**Say this:** "I would migrate behind a flag — shadow mode first, then canary traffic, read-only tools before writes, with a kill switch back to the old bot."
