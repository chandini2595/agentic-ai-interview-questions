# Evaluation and Observability

How you prove an agent works, keep it working as prompts and models change, and see what it is doing in production. Evaluation is what separates an agent demo from an agent system.

**Questions in this file: 18**

## Q1. Why is evaluating agents harder than evaluating a normal ML model or API?

An agent's output is a path, not a point: it chooses tools, orders steps, and phrases answers, so there are many acceptable trajectories and many subtle failure points. The same input can produce different runs, correctness often depends on side effects (did it create the right request?), and there's rarely one exact expected string. You therefore evaluate at several levels — routing, tool calls, guardrails, final outcome — instead of one accuracy number. "It worked in my demo" covers maybe five of the paths users will actually take.

**Say this:** "Agents produce trajectories with side effects, so I evaluate routing, tool use, guardrails, and outcome separately — one accuracy number hides where it fails."

## Q2. How do you build a golden dataset for an agent?

Start from real or realistic requests across every intent and edge case: happy paths, ambiguous asks, out-of-scope asks, and adversarial ones (asking for another employee's data). Each case records the input, expected routing/tool behavior, and the criteria for a correct outcome — exact assertions where deterministic, rubric criteria where judgment is involved. Fifty well-chosen cases covering the failure modes beat five hundred near-duplicates. Include the cases that embarrassed you in testing; those are the highest-value rows.

## Q3. How do you maintain a golden dataset over time?

Version it like code, review changes, and add a case for every production failure before fixing it, so the bug can never silently return. Retire or update cases when intended behavior genuinely changes — and record why, so a dropping score isn't "fixed" by quietly editing expectations. Watch coverage as features grow: a new specialist agent with no golden cases is untested by definition. Keep the set fast enough to run on every change, or it will stop being run.

## Q4. What is LLM-as-judge, and when is it appropriate?

LLM-as-judge uses a model to score outputs against a rubric — correctness, groundedness, tone, completeness — where exact-match checks can't work, e.g. judging whether a summary covers the required points. It's appropriate for open-ended quality at scale, and inappropriate as the only check for deterministic behavior like permissions or math, which should be asserted in code. Validate the judge itself against human-labeled examples before trusting its scores. A judge you haven't calibrated is just another unmeasured model in the pipeline.

**Say this:** "Use LLM judges for open-ended quality, code assertions for deterministic behavior, and calibrate the judge against human labels first."

## Q5. What biases do LLM judges have, and how do you mitigate them?

Position bias (favoring the first or last option in pairwise comparisons), verbosity bias (longer answers score higher regardless of quality), and self-preference (a model rates its own family's outputs higher). Mitigations: randomize/swap order and average both runs, use rubrics that penalize padding and reward only specified criteria, use a judge from a different model family than the generator, and anchor with a few human-scored examples. For high-stakes decisions, spot-check judge verdicts with humans on a sample.

**Say this:** "Swap positions, rubric against verbosity, judge with a different model family, and keep humans auditing a sample of verdicts."

## Q6. How do you evaluate routing decisions?

Build labeled cases per intent — including near-boundary and ambiguous phrasings — and measure routing accuracy plus a confusion breakdown: which intents get mistaken for each other. Confusions are actionable in a way a single score isn't; HR-vs-Legal confusion means sharpening definitions or adding a clarification step for that boundary. Also evaluate the fallback: out-of-scope requests should route to clarification/refusal, not to the nearest specialist. Routing is upstream of everything, so a routing regression poisons every downstream metric.

## Q7. How do you evaluate guardrails?

Test both directions: attacks that must be blocked (cross-employee data requests, prompt injection, policy-violating writes) and legitimate requests that must *not* be blocked, because an over-blocking guardrail is also a product failure. Measure block rate on adversarial cases and false-positive rate on benign ones separately — averaging them hides both problems. Guardrail checks should be deterministic where possible, so most of these evals are exact assertions in the test suite, not judge scores. Every new attack pattern found in production becomes a permanent case.

## Q8. How do you evaluate task completion?

Check the end state, not the conversation: was the request created with the right fields, the approval routed to the right manager, the record updated exactly once? Define success criteria per task type before running, including partial credit rules (right request, wrong date is a failure with a specific shape, not a pass). In a sandbox or mock backend you can assert state directly, which is far more reliable than judging the agent's claim that it succeeded. Agents are optimistic narrators; verify the world, not the story.

**Say this:** "Task completion is verified against end state in the backend, never against the agent's own claim that it finished."

## Q9. Trajectory evaluation vs. final-answer evaluation — what's the difference?

Final-answer eval asks "was the outcome right?"; trajectory eval asks "was the path right?" — correct routing, sensible tool order, no redundant or forbidden calls, approvals obtained before writes. A right answer via a wrong path is fragile: it may have read data it shouldn't, or gotten lucky. Trajectory checks catch wasted steps (cost/latency), policy violations mid-run, and near-misses that final-answer scores miss. Use both: outcome for user value, trajectory for safety, cost, and debuggability.

## Q10. How do you regression-test prompt and model changes?

Run the full golden set plus unit tests on every prompt, model, or tool-description change, and compare against the previous baseline — not just "did it pass," but "which cases flipped, in which direction." Treat a model upgrade as a behavior change requiring the same gate as a code deploy; newer models regress specific behaviors regularly. Keep prompts and model versions in source control with the eval results attached. If a change improves the average but breaks a guardrail case, it doesn't ship.

**Say this:** "Every prompt or model change runs the golden set against baseline, and a single guardrail regression blocks the release regardless of average gains."

## Q11. Offline vs. online evaluation — how do they fit together?

Offline eval runs golden datasets before release: controlled, repeatable, catches regressions, but only covers cases you imagined. Online eval measures real traffic after release: task completion, user feedback, escalation rate, guardrail triggers — covering the distribution you didn't imagine, at the cost of real users seeing failures. The loop connecting them is the point: mine online failures into new offline golden cases. Neither alone is sufficient; offline without online is overfitting to your imagination.

## Q12. How do you A/B test agent changes?

Randomize at the user or session level (not per message, so a conversation doesn't switch personalities mid-task), define one primary metric in advance — task completion, resolution without escalation — plus guardrail metrics like block rate, latency, and cost that must not degrade. Run long enough to cover weekly patterns, and segment results by intent, since an overall win can hide a broken niche flow. For risky changes, start with a small percentage and automatic rollback thresholds. Don't A/B test safety fixes; ship those.

## Q13. What does observability and tracing look like for an agent (spans, LangSmith)?

A trace is the full record of one request; spans are its timed steps — routing decision, each LLM call with tokens, each tool call with arguments and result, guardrail verdicts, approvals. Tools like LangSmith collect these so you can replay exactly what happened for a bad answer instead of guessing. The minimum viable setup: trace ID per request, node/tool spans with inputs and outputs (redacted for sensitive data), and the ability to filter by user, intent, or failure. If you can't reconstruct a run, you can't debug it or learn from it.

**Say this:** "Every request gets a trace with spans for routing, LLM calls, tools, and guardrails — if I can't replay a run, I can't debug it."

## Q14. Which latency and cost metrics do you track per request?

Latency: total response time, time to first token, and per-node/per-tool breakdown, watched at p50 and p95 — averages hide the slow tail users complain about. Cost: input/output tokens per LLM call, calls per request, tool calls per request, and cost per completed task (not just per request, since a cheap failure is still a failure). Track steps-per-request too; a rising step count often signals looping or degrading routing before users report it. Break all of these down by intent, because one expensive flow can hide inside a healthy average.

## Q15. What do you monitor in production for an agent?

Four families: quality (task completion, escalation/handoff rate, user feedback), safety (guardrail trigger rate, blocked attempts, approval rejection rate), reliability (error rate by tool, timeout rate, loop/step-limit hits), and efficiency (latency p95, cost per task). Also monitor input mix — a sudden shift in intents often means an upstream change or an attack, not a model problem. Dashboards matter less than the habit: someone looks, trends are compared week over week, and anomalies get investigated.

## Q16. How do you detect drift in an agent system?

Drift comes from three directions: user inputs change (new phrasings, new intents), the underlying model or tools change behavior, or the world changes (policies, data) so yesterday's correct answer is wrong. Detect it by tracking intent distribution, routing confidence, guardrail trigger rates, and judge scores on sampled live traffic over time — then confirm with a fresh human-labeled sample. Scheduled re-runs of the golden set catch model/tool drift even when no code changed. A metric moving without a deploy is the definition of drift; alert on the movement, not just absolute thresholds.

## Q17. How do feedback loops and user thumbs-up/down fit into evaluation?

Thumbs signals are cheap and plentiful but biased — unhappy users and delighted users over-report, and a thumbs-down rarely says *why*. Use them as a triage signal: sample thumbs-down traces for human review, categorize failure modes, and convert confirmed failures into golden cases. Pair with an optional reason prompt and with implicit signals (rephrasing the same question, abandoning, escalating to a human). Never train or tune directly on raw thumbs without review; you'd optimize for the loudest users, not correctness.

## Q18. How do you set alerting thresholds for agents?

Alert on user-impacting changes with enough signal to act: error-rate spikes, guardrail-trigger surges, p95 latency breaches, cost-per-task jumps, and completion-rate drops versus a rolling baseline rather than a fixed number alone. Tune thresholds to avoid alert fatigue — an alert nobody trusts gets ignored, which is worse than no alert. Each alert should link straight to example traces so the responder starts from evidence. Page on safety and availability; ticket the slower quality drifts for next-business-day review.

