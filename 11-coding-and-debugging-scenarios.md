# Coding and Debugging Scenarios

Debugging scenarios for agentic systems, answered as symptoms -> likely causes -> how to isolate with traces, logs, and evals -> fix -> prevention.

**Questions in this file: 16**

## Q1. Your agent loops forever and never answers. What do you do?

- **Symptoms:** The run never finishes, tool calls repeat, and cost and latency grow until something times out.
- **Likely causes:** No stopping condition, the model keeps requesting the same tool, tool output never satisfies the goal, or a graph edge routes back to the same node unconditionally.
- **Isolate:** Read the trace — find the repeating node/tool cycle and check what state changes between iterations; if nothing changes, the loop has no progress signal.
- **Fix:** Add a hard max-steps limit, detect repeated identical tool calls, and make the exit edge depend on state, not on the model deciding it is done.
- **Prevention:** Step budgets and loop-detection in the runtime, plus an eval case that previously looped, kept as a regression test.
- **Say this:** "I check the trace for the repeating cycle, then enforce a step budget and a state-based exit so the loop cannot depend on the model stopping itself."

## Q2. The agent keeps choosing the wrong tool. How do you debug it?

- **Symptoms:** Valid-looking runs that call a similar but incorrect tool, producing wrong or irrelevant results.
- **Likely causes:** Overlapping tool names or descriptions, too many tools exposed at once, vague parameter schemas, or examples in the prompt that bias selection.
- **Isolate:** Inspect traces for the chosen tool versus the expected one across several cases; check whether errors cluster on one confusing tool pair.
- **Fix:** Sharpen names and descriptions so each tool's job is unmistakable, narrow the tool set per agent or step, and add explicit "use this when / not when" guidance.
- **Prevention:** Tool-selection eval cases for the confusable pairs, run whenever a tool description changes.
- **Say this:** "Wrong-tool errors are usually a tool-design problem — I make names and descriptions unambiguous and keep the exposed tool set small, then lock it in with selection evals."

## Q3. The agent hallucinated a citation. How do you handle that?

- **Symptoms:** The answer cites a source, page, or quote that does not exist or does not support the claim.
- **Likely causes:** The model generated citation-shaped text from memory, retrieval returned weak chunks, or nothing verified that cited text came from retrieved content.
- **Isolate:** Compare the citation against the retrieved chunks in the trace; if the cited text is not in any chunk, generation invented it.
- **Fix:** Require citations to reference retrieved chunk IDs, verify quoted text exists in the source before showing it, and let the agent say "not found" instead of forcing an answer.
- **Prevention:** Groundedness evals with questions whose answer is absent from the corpus, and citation checks in the output guardrail.
- **Say this:** "A citation must point to a retrieved chunk I can verify — if the quoted text is not in the source, the answer does not ship with that citation."

## Q4. Latency suddenly spikes. Where do you look first?

- **Symptoms:** Response times jump while answer quality stays roughly the same.
- **Likely causes:** More agent steps per request, a slow tool or downstream API, larger prompts or context, model provider slowdown, or retries hiding inside the run.
- **Isolate:** Use trace timings per node and tool to find which step grew; compare step count and token count before and after the spike.
- **Fix:** Depends on the culprit — cache repeated read-only lookups, trim context, parallelize independent tool calls, or route simple requests to a faster path.
- **Prevention:** Latency budgets per node with alerts, and dashboards split by step count so "slower" is attributable, not anecdotal.
- **Say this:** "I break latency down by trace step first — model time, tool time, and step count — because each one has a completely different fix."

## Q5. Evals regress after a prompt or model change. What is your process?

- **Symptoms:** Golden-case pass rate drops right after a prompt edit or a model version change.
- **Likely causes:** The new prompt shifted routing or formatting, the new model follows instructions differently, or the eval set itself contains brittle expectations.
- **Isolate:** Diff failing cases against the previous version — same inputs, old versus new outputs — and group failures by type: routing, guardrail, format, or content.
- **Fix:** Revert or adjust the specific instruction causing the cluster; do not rewrite the whole prompt and lose the comparison.
- **Prevention:** Version prompts and models, run evals in CI before merge, and never change prompt and model in the same step.
- **Say this:** "I change one variable at a time, diff the failing golden cases, and treat the eval suite as a merge gate, not a report I read afterward."

## Q6. JSON output from the model keeps failing to parse. How do you fix it?

- **Symptoms:** Intermittent parse errors, missing fields, or prose wrapped around the JSON your code expected.
- **Likely causes:** Free-form generation with only a prompt asking for JSON, schema drift, truncated output, or unescaped characters in strings.
- **Isolate:** Log the raw model output for failing cases and check whether failures are format, truncation, or wrong field types.
- **Fix:** Use structured outputs or tool calling with a schema, validate against that schema, and retry once with the validation error fed back.
- **Prevention:** Schema validation at the boundary, parse-failure rate as a metric, and eval cases with long or quote-heavy inputs.
- **Say this:** "I do not parse hope — I request schema-constrained output, validate it, and retry with the validation error when it does not conform."

## Q7. A tool returns errors or times out mid-run. How should the agent behave?

- **Symptoms:** Runs fail outright, hang, or the model invents an answer after a tool failure.
- **Likely causes:** Downstream outage, slow dependency, bad input the tool rejects, or no timeout configured so one call blocks the run.
- **Isolate:** Check tool-level logs and trace timing; separate "tool errored fast" from "tool never returned," and check whether inputs were valid.
- **Fix:** Set explicit timeouts, return structured errors the graph can route on, retry only transient failures with backoff, and degrade gracefully with an honest message.
- **Prevention:** Circuit breakers for failing dependencies, health checks, and eval cases that simulate tool failure.
- **Say this:** "Tool failures are normal events, not exceptions — timeouts, structured errors, bounded retries, and an honest fallback instead of a fabricated answer."

## Q8. The agent leaked another user's data. What do you do?

- **Symptoms:** A user sees information belonging to someone else — the highest-severity agent bug.
- **Likely causes:** Missing per-user scoping on a tool or retrieval filter, shared cache keys, session state bleeding between users, or trusting the model to respect boundaries.
- **Isolate:** Reproduce with two test accounts, then trace which tool or query returned the other user's record and what identity it ran under.
- **Fix:** Enforce identity scoping in code at the tool and data layer — every query filtered by the authenticated user — and purge any poisoned cache.
- **Prevention:** Cross-user denial eval cases, RBAC checks as graph nodes, and treating any prompt-only boundary as no boundary at all.
- **Say this:** "Isolation belongs in code, not in the prompt — every tool call is scoped to the authenticated user, and I test cross-user access as an explicit denial case."

## Q9. Cost suddenly doubles. How do you find out why?

- **Symptoms:** Token spend jumps with no matching jump in traffic or features.
- **Likely causes:** Longer prompts or context, more steps per run, a retry or loop bug, a pricier model deployed, or verbose tool outputs fed back into context.
- **Isolate:** Split cost by trace: tokens per request, steps per request, and model used; compare against the period before the jump.
- **Fix:** Trim context and tool outputs, cap steps, cache repeated lookups, and route simple requests to a cheaper model.
- **Prevention:** Per-request token budgets, cost alerts by feature, and evals that also assert on step count, not just correctness.
- **Say this:** "Cost is tokens times steps times price — I decompose the trace to find which factor moved before changing anything."

## Q10. Tests pass and fail randomly. How do you handle flaky agent tests?

- **Symptoms:** The same test suite flips between green and red with no code change.
- **Likely causes:** Non-deterministic model output asserted too strictly, temperature above zero, time- or order-dependent tests, or a genuinely borderline behavior.
- **Isolate:** Run the failing test repeatedly and diff outputs; decide whether the variation is acceptable phrasing or a real behavior flip.
- **Fix:** Assert on structure and outcomes instead of exact wording, use temperature zero or seeded settings where supported, and mock the model for pure logic tests.
- **Prevention:** Keep deterministic unit tests separate from evals, and track eval pass rates over runs instead of demanding a single perfect run.
- **Say this:** "I separate deterministic code tests from model evals — exact assertions for logic, pass-rate thresholds for behavior that is inherently variable."

## Q11. Long chats overflow the context window. How do you design for that?

- **Symptoms:** Errors or degraded answers in long conversations; early instructions get forgotten.
- **Likely causes:** Full history resent every turn, huge tool outputs stored in context, and no summarization or trimming strategy.
- **Isolate:** Track tokens per turn in traces and find what dominates — history, tool results, or system prompt.
- **Fix:** Summarize older turns, keep only relevant state in structured form, truncate or summarize tool outputs, and retrieve details on demand instead of carrying everything.
- **Prevention:** Token budgets per section of the prompt, with tests using deliberately long conversations.
- **Say this:** "Context is a budget — I summarize history, keep structured state instead of raw transcript, and fetch details when needed rather than carrying them forever."

## Q12. Retries turn into a retry storm. How do you stop it?

- **Symptoms:** A struggling dependency gets hammered by retries, making the outage worse and spiking cost.
- **Likely causes:** Retrying non-transient errors, no backoff or jitter, retries nested at multiple layers multiplying attempts, and no overall deadline.
- **Isolate:** Count attempts per original request in logs; if one user request fans out into dozens of calls, find each retry layer.
- **Fix:** Retry only transient errors, with exponential backoff, jitter, a max attempt count, and a total deadline; add a circuit breaker that fails fast.
- **Prevention:** One retry policy in one place, idempotency keys on writes so retries are safe, and load-shedding under failure.
- **Say this:** "Retries need backoff, jitter, a hard cap, and a circuit breaker — otherwise my recovery mechanism becomes the outage."

## Q13. Routing sends an HR question to the IT agent. How do you debug routing?

- **Symptoms:** Requests land with the wrong specialist and get wrong or refused answers.
- **Likely causes:** Ambiguous intent, overlapping agent descriptions, keyword triggers firing on incidental words, or a router prompt change.
- **Isolate:** Pull misrouted examples from traces, check the router's decision and confidence, and see whether the input was genuinely ambiguous.
- **Fix:** Sharpen agent boundaries and router examples, add a clarification path for ambiguous requests, and let a specialist hand back misrouted work.
- **Prevention:** Routing eval cases, including tricky near-boundary questions, run on every router change.
- **Say this:** "I debug routing from misrouted traces, sharpen the agent boundaries, and give ambiguous requests a clarification path instead of a confident wrong route."

## Q14. An approval task never reaches the manager. Where do you look?

- **Symptoms:** A request is submitted but the approver sees nothing, and the requester waits forever.
- **Likely causes:** Wrong approver resolution, the task was created but notification failed, state was lost between instances, or the graph paused without persisting the pending task.
- **Isolate:** Follow the request ID through logs and persisted state: was the task created, assigned to whom, and was a notification sent?
- **Fix:** Persist the approval task before notifying, make notification retryable, and add a fallback escalation if a task sits unclaimed.
- **Prevention:** End-to-end tests of the approval path, monitoring on pending-task age, and idempotent task creation.
- **Say this:** "I trace the request ID through persisted state first — task created, assignee resolved, notification sent — because each break point has a different fix."

## Q15. A streaming response hangs halfway. How do you debug it?

- **Symptoms:** Tokens stream, then stop; the UI spins and the request eventually times out.
- **Likely causes:** A tool call after partial output blocks, the connection dropped without an error event, buffering somewhere in the proxy chain, or the model stream stalled.
- **Isolate:** Check server logs and trace timing to see whether generation continued after the client stopped receiving; test whether the hang correlates with tool calls.
- **Fix:** Heartbeats or keep-alive events, explicit stream timeouts, resumable or restartable responses, and a clear error event instead of silent hanging.
- **Prevention:** End-to-end streaming tests through the real proxy path, and alerts on streams that end without a completion event.
- **Say this:** "I check whether the server kept generating after the client stopped receiving — that one fact splits it into a generation problem or a transport problem."

## Q16. Write a simple agent loop in Python.

- The interviewer wants the core pattern: call the model, execute requested tools, feed results back, stop on a final answer or a step limit.
- Keep tools as plain functions with a name-to-function map, and validate arguments before executing.
- Always include the guardrails a production loop needs: max steps, tool error handling, and no silent infinite loop.

```python
def run_agent(user_msg, tools, max_steps=8):
    messages = [{"role": "user", "content": user_msg}]
    for _ in range(max_steps):
        reply = llm(messages, tools=tools.schemas)
        if not reply.tool_calls:
            return reply.text
        for call in reply.tool_calls:
            try:
                result = tools[call.name](**call.args)
            except Exception as e:
                result = f"tool error: {e}"
            messages.append({"role": "tool", "content": str(result)})
    return "Stopped: step limit reached."
```

- **Say this:** "The loop is model, tools, results, repeat — with a hard step limit and tool errors fed back as observations instead of crashes."
