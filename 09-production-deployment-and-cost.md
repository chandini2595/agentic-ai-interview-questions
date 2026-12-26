# Production, Deployment, and Cost

Running agents reliably for real users: serving, streaming, caching, cost and latency control, testing in CI, and safe rollouts. The theme: agents are distributed systems with a probabilistic component.

**Questions in this file: 18**

## Q1. How do you serve an agent with FastAPI?

Expose a small, typed API: POST /chat or /runs with request/response schemas (Pydantic), authentication middleware, and structured errors. Keep handlers thin — validate input, load session state, invoke the agent graph, persist results, return or stream the answer. Use async endpoints since agent work is I/O-bound (model and tool calls), and set timeouts on every downstream call. Add health/readiness endpoints, request IDs, and structured logging from day one. Example: one endpoint creates a run, another streams its events, a third fetches final state for reconnecting clients.
**Say this:** "FastAPI stays a thin async shell — auth, validation, state loading, and streaming — while the agent graph does the reasoning behind it."

## Q2. How do streaming responses work — SSE vs WebSockets?

Streaming sends tokens or agent events as they are produced, so users see progress instead of waiting for the full answer. Server-Sent Events (SSE) are one-way server→client over plain HTTP: simple, auto-reconnecting, enough for token streaming and tool-progress events. WebSockets are full-duplex: needed for voice, live interruption, or collaborative editing, but more stateful to scale. For most chat agents, SSE wins on simplicity; send typed events (token, tool_start, tool_end, final) so the UI can show "checking your leave balance…" while tools run.
**Say this:** "I default to SSE for token and tool-progress streaming — it is plain HTTP and reconnects cleanly — and reach for WebSockets only when the client must talk back mid-stream."

## Q3. What caching layers help an agent, and what are the risks?

Prompt caching reuses the provider's processed prefix (system prompt, tool schemas) to cut cost and latency. Response caching stores exact answers for repeated identical questions. Semantic caching matches near-duplicate questions by embedding similarity. Tool-result caching avoids re-calling slow APIs for stable data. Risks: stale answers, and the serious one — leaking one user's cached answer to another. So cache keys must include user/tenant and permissions scope, with TTLs matched to data freshness, and never cache personalized or sensitive responses across users.

## Q4. How do retries, backoff, and idempotency work for agent tool calls?

Retry only transient failures (timeouts, 429s, 5xx) with exponential backoff plus jitter, capped attempts, and a total deadline so the user is not waiting forever. Never blindly retry non-idempotent writes — a retried "create request" can create two. Use idempotency keys: the client or agent generates a unique key per intended action, and the server deduplicates on it. Also make tool calls themselves idempotent where possible (upserts instead of inserts). Example: submitting a leave request twice with the same key returns the original request, not a duplicate.
**Say this:** "Retries with backoff and jitter for transient errors, and idempotency keys on every write so a retry can never double-apply an action."

## Q5. How do you handle rate limits and quotas?

Rate limits protect you from providers and protect the system from users. Track usage per user, per tenant, and per API key; enforce with token buckets in Redis so limits hold across instances. Handle provider 429s by backing off, queueing, or routing to another model — never hammering. Quotas should be visible: return clear errors with retry-after, and give admins usage dashboards. Separate limits for expensive operations (long agent runs, file processing) from cheap ones (simple Q&A).

## Q6. How do you optimize agent cost with model routing and token budgets?

Route by difficulty: small, cheap models for classification, routing, extraction, and summarization; large models only for hard reasoning or final synthesis. Set token budgets per request, per user, and per tenant, and stop or degrade gracefully when exceeded. Trim context aggressively — summarize history, retrieve fewer but better chunks, keep tool outputs compact. Cache repeated work, batch where possible, and measure cost per successful task, not cost per token. A cheap model that fails and retries can cost more than one good call.
**Say this:** "I route easy steps to small models, reserve large models for hard reasoning, and enforce per-request token budgets — measuring cost per successful task."

## Q7. How do you optimize agent latency?

Attack the biggest delays first: model generation and sequential tool calls. Stream tokens so perceived latency drops immediately. Run independent tool calls in parallel instead of one-by-one. Use smaller/faster models for routing and simple steps, cache aggressively, and keep prompts lean — every extra thousand tokens is time. Precompute what you can (embeddings, summaries) and show progress events during unavoidable waits. Measure p50/p95 per stage (retrieval, model, tools) so optimization targets the real bottleneck, not guesses.
**Say this:** "Stream early, parallelize independent tool calls, use small models for simple steps, and profile p95 by stage before optimizing anything."

## Q8. How do you choose a model for an agent task?

Evaluate on your own tasks, not leaderboards: build a small golden set and compare candidates on quality, latency, cost, context window, tool-calling reliability, and structured-output support. Consider data handling (retention, residency), rate limits, and provider reliability. Often the answer is a mix — one model for routing, another for reasoning. Re-evaluate periodically; models and prices change fast. Document the choice and the eval numbers so switching later is a data decision, not a rewrite.

## Q9. Containers vs serverless for deploying agents — what are the trade-offs?

Containers (Docker on Kubernetes or a managed container service) give control, predictable performance, and no cold starts, but you own scaling and operations. Serverless functions scale to zero and are cheap for spiky, short requests, but cold starts, execution time limits, and statelessness hurt long agent runs and streaming. A common split: serverless or managed hosting for the API/UI tier, containers or a queue-plus-workers setup for long-running agent execution. My Enterprise Agentic AI Assistant runs on Vercel with Redis-backed state, which forced stateless design — sessions and data survive because they live outside the process.

## Q10. What does CI/CD look like for agents and prompts?

Treat prompts, tool schemas, and model configs as code: versioned in git, reviewed in pull requests, deployed through the same pipeline as the app. CI runs unit tests, integration tests with mocked tools, and an eval suite on a golden set; a quality regression blocks the merge like a failing test. CD uses canary or staged rollout with dashboards on quality, latency, and cost, plus automatic rollback triggers. Never edit a production prompt by hand — if it is not in version control, it does not exist.
**Say this:** "Prompts are code — versioned, reviewed, and gated by evals in CI, then rolled out as a canary with quality and cost dashboards watching."

## Q11. How do you test agents — unit, integration, and evals in CI?

Unit-test the deterministic parts: tools, guardrails, routing rules, state transitions, permission checks — these should have high coverage and run in seconds. Integration-test the graph end to end with mocked model/tool responses to verify wiring, retries, and error paths. Then run evals: a golden set of representative and adversarial cases scored for correctness, tool choice, and policy compliance, with thresholds that fail CI on regression. My Enterprise Agentic AI Assistant pairs 279 tests with a 38/38 eval suite — deterministic tests for the machinery, evals for the judgment.
**Say this:** "Unit tests for tools and guardrails, integration tests with mocks for the graph, and a golden-set eval gate in CI for model judgment."

## Q12. How do you persist agent state with Redis or a database?

Agent state includes conversation history, run checkpoints, pending approvals, and user data — and it must survive restarts and work across instances. Use Redis for fast, ephemeral state (sessions, rate limits, cached results, short-lived checkpoints) and a relational database for durable records (requests, approvals, audit logs). Serialize graph state at checkpoints so a crashed or paused run can resume, especially around human approvals. Design keys with tenant/user scoping and TTLs, and never keep the only copy of state in process memory — serverless and multi-instance deployments will lose it.

## Q13. When do you use queues and async jobs for agents?

Anything slow or long-running should not block an HTTP request: research reports, document processing, multi-step workflows, batch scoring. Put the job on a queue (with workers pulling tasks), return a job ID immediately, and let the client poll or receive events. Queues give backpressure, retries with dead-letter handling, and independent scaling of workers. Design for partial progress: checkpoint state, report status, support cancellation, and make job handlers idempotent so redelivery is safe.
**Say this:** "Long agent runs go on a queue with checkpointed state and a job ID for the client — HTTP requests should never wait minutes on an agent."

## Q14. How do you version prompts and models?

Every prompt template, tool schema, and model choice gets a version identifier stored with each run's trace, so any answer can be reproduced and debugged. Change one variable at a time and compare on the eval set before rollout. Pin model versions in production rather than floating on "latest," because silent provider updates can change behavior overnight. Keep a changelog tying versions to eval results, so "why did quality drop Tuesday?" has a concrete answer.

## Q15. What is your rollback strategy when an agent change goes wrong?

Make rollback boring and fast: feature flags to disable new tools or routes, previous prompt/model versions kept deployable, and canary releases so only a slice of traffic sees a change first. Define automatic triggers — error rate, latency, cost, or eval/quality signals crossing thresholds — that roll back without waiting for a human. Keep data migrations backward-compatible so old code can run against new data. Practice it: a rollback you have never tested is a hope, not a strategy.
**Say this:** "Canary first, feature flags for instant disable, previous versions always deployable, and automatic rollback on error, latency, or quality thresholds."

## Q16. How do you implement multi-tenancy in production?

Isolate at every layer: tenant ID on every record and query, per-tenant quotas and rate limits, tenant-scoped caches and vector indexes, and encryption with tenant-aware key management where required. Configuration (prompts, tools, policies) can vary per tenant, but code paths stay shared. Test isolation adversarially — one tenant's agent must never retrieve another's data, even under prompt injection. Watch noisy neighbors: one tenant's spike should not degrade others' latency or exhaust shared provider quotas.

## Q17. What SLOs and error budgets make sense for agents?

Define SLOs users feel: availability, p95 latency to first token and to completion, task success rate, and cost per task. Quality needs an SLO too — for example, grounded-answer rate or eval score on sampled production traffic. Error budgets turn reliability into a decision tool: while budget remains, ship changes; when it burns fast, freeze risky releases and fix reliability. Track these per intent and per tenant, because averages hide the broken slice. Alert on burn rate, not just raw errors.

## Q18. How do you observe and debug a production agent?

Trace every run end to end — inputs, routing decisions, tool calls with arguments and results, model calls with token counts, guardrail decisions, and the final answer — using tracing tools like LangSmith. Log structured events with request and tenant IDs, redact PII and secrets, and dashboard quality, latency, and cost together. For debugging, replay a failing trace against a new prompt or model version before shipping the fix. Sample production conversations into the eval set (with privacy controls) so real failures become regression tests.
**Say this:** "Every run is traced — routing, tool calls, tokens, guardrail decisions — so debugging is replaying a trace, not guessing what the agent did."
