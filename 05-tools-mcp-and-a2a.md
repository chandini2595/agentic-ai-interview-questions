# Tools, MCP, and A2A

How agents act on the world safely: tool design, Model Context Protocol for connecting agents to tools and data, and Agent2Agent for connecting agents to each other.

**Questions in this file: 18**

## Q1. What is a tool in an agent system?

A tool is a typed function the model can request but code executes — search records, check a balance, create a request. The model only proposes a call with arguments; your code validates, authorizes, runs it, and returns the result. That split is the whole safety story: the LLM decides *what would help*, deterministic code decides *what is allowed*. Tools turn a text generator into a system that can read real data and take real actions.

**Say this:** "The model proposes tool calls; my code validates, authorizes, and executes them — the LLM never touches the system directly."

## Q2. How do you design a good tool schema?

Name tools by verb + object (`get_leave_balance`, not `leave_tool_2`), write descriptions that say when to use it *and when not to*, and keep parameters minimal, typed, and constrained — enums for fixed choices, formats for dates/IDs, no free-text field where a structured one works. Every optional parameter is a decision the model can get wrong, so prefer several narrow tools over one mega-tool with mode flags. Include one example call in the description if the arguments are tricky. Schema quality is the cheapest accuracy win available.

**Say this:** "Narrow tools, verb-object names, constrained parameters with enums, and descriptions that say when not to use them."

## Q3. What tool-selection errors happen, and how do you reduce them?

Common failures: picking a similar-but-wrong tool, calling a tool when the answer is already in context, inventing argument values, and calling tools in the wrong order. Reduce them by shrinking the tool set per agent (specialists see only their tools), sharpening descriptions to contrast confusable tools, constraining arguments with enums, and validating arguments server-side with helpful error messages the model can self-correct from. Measure selection accuracy on golden cases — "it usually picks right" is not a metric.

## Q4. How should tool outputs and errors be structured?

Return structured data (JSON with named fields), not prose the model must re-parse, and keep it small — IDs, statuses, and the fields needed for the next decision, not entire records. Errors should be structured too: an error code, a human-readable reason, and whether retrying could help. Example: `{"error": "not_found", "retryable": false, "message": "No request with that ID for this employee"}` lets the agent respond correctly instead of hallucinating around a stack trace. Never leak internal exceptions, SQL, or other users' data in tool output.

## Q5. How do retries, idempotency, and side effects interact for tools?

Reads are safe to retry; writes are not, unless they're idempotent — repeating them has the same effect as doing them once, usually via an idempotency key or a natural unique constraint (one pending leave request per employee per date range). The dangerous case is a write that succeeded but whose response timed out: a blind retry creates a duplicate. So classify every tool as read or write, give writes idempotency keys, and make retry policy depend on that classification. "Retry everything three times" is how duplicate tickets and double charges happen.

## Q6. What does least privilege mean for agent tools?

Each agent gets only the tools, data scope, and permissions its job requires: the HR agent can read leave balances for the requesting employee, not all employees, and not payroll. Enforce scope in code using the authenticated user's identity — never trust an employee ID the model supplies as proof of who is asking. Least privilege limits blast radius when (not if) the model is manipulated or confused. Audit tool calls with user, tool, arguments, and result so misuse is detectable.

## Q7. How do you separate read-only vs. write tools, and where do approval gates fit?

Label every tool read or write, and treat writes as a different risk class: narrower permissions, idempotency, audit logging, and — for consequential actions — a human approval gate before execution. The pattern: agent does all read-only work first, presents a concrete proposed write ("submit leave request, these dates, this approver"), and only executes after approval. Approval gates also need a reject/edit path back into the graph, not just yes/no. Low-risk writes (drafts, internal notes) can skip approval; anything external, financial, or irreversible should not.

**Say this:** "Reads run freely, writes are gated: the agent prepares, a human approves the concrete action, then code executes it."

## Q8. What is MCP (Model Context Protocol)?

MCP is an open protocol that standardizes how AI applications connect to external tools, data, and prompts — a common interface instead of a custom integration per app per data source. Think USB-C for agent integrations: build a server for a system once, and any MCP-compatible client can use it. It defines how capabilities are discovered, described with schemas, invoked, and returned. The value is reuse and consistency, not magic — the tools behind it still need the same auth, validation, and least-privilege design.

**Say this:** "MCP standardizes the plug between agents and tools/data, so one server integration works across compatible clients instead of being rebuilt per app."

## Q9. What are the MCP host, client, and server?

The host is the AI application the user interacts with (an IDE, a chat app, your agent). Inside it, an MCP client maintains a one-to-one connection to each MCP server, and the server is the program exposing a system's capabilities — tools, resources, prompts — over the protocol. One host can run many clients, each connected to a different server (files, database, ticketing). The separation matters for security: the host controls what the user consents to, and each server should only expose its own scoped capabilities.

## Q10. What are MCP tools, resources, and prompts?

Tools are model-invoked actions with schemas — the agent decides to call them, like function calling. Resources are data the application can read and put in context — files, records, schemas — typically chosen by the app or user rather than invoked as actions. Prompts are reusable, parameterized prompt templates the server offers, often surfaced as user-selectable commands. Rule of thumb: actions with side effects are tools, readable context is a resource, and a canned workflow starter is a prompt.

## Q11. MCP vs. plain function calling vs. REST APIs — when do you use each?

Function calling is the model-level mechanism: the model emits a structured call, your code runs it — perfect inside one application you control. A REST API is a system-level interface for any software, agent or not. MCP sits between: it wraps tools/data behind a standard protocol so multiple agent hosts can discover and use them without custom glue. If only your app will ever call it, function calling over your own code is simpler; if several agents/apps need the same capability, an MCP server pays off. MCP doesn't replace the underlying API — it usually fronts one.

**Say this:** "Function calling for one app, REST for software in general, MCP when multiple agent hosts need the same discoverable tools."

## Q12. What are the main MCP security risks?

A malicious or compromised server can expose dangerous tools, return poisoned data that prompt-injects the model, or describe tools deceptively so the model misuses them ("tool poisoning"). Tool output is untrusted input — treat it as data, not instructions. Mitigations: only connect to vetted servers, least-privilege credentials per server, user consent for sensitive tools, validate arguments and outputs, and audit every call. Also watch the confused-deputy problem: the agent must not use its broad access to fetch data the requesting user couldn't access themselves.

**Say this:** "Treat MCP servers and their outputs as untrusted: vet servers, scope credentials, get consent for sensitive tools, and never let tool output act as instructions."

## Q13. What is A2A (Agent2Agent), and how does it differ from MCP?

A2A is a protocol for agents to communicate with other agents — discovering capabilities, delegating tasks, exchanging messages and artifacts, and tracking task status across systems or vendors. The clean distinction: MCP connects an agent *down* to tools and data; A2A connects an agent *across* to peer agents that have their own reasoning and autonomy. Use MCP when you need a function executed; use A2A when you need another agent to own a task end-to-end. They compose: an agent reached over A2A may itself use MCP servers internally.

**Say this:** "MCP is agent-to-tools, A2A is agent-to-agent — vertical integration versus peer delegation."

## Q14. What are agent cards and discovery in A2A?

An agent card is a published description of an agent: its identity, endpoint, skills/capabilities, supported input/output modes, and auth requirements — like a business card other agents can read before delegating. Discovery means finding candidate agents by capability rather than hard-coding endpoints. Cards must be treated as claims, not proof: verify identity and authorization before sending sensitive tasks, and don't let a card's self-description expand what you're willing to share. Versioning matters too — a card should say which protocol version it speaks.

## Q15. What failure modes appear in multi-agent communication?

Loops (agents delegating back and forth), lost context (handoff summaries dropping a key constraint), contradictory results from two specialists, silent partial failure (one agent times out, the rest answer as if complete), and error amplification (one agent's hallucination becomes another's trusted input). Defenses: task IDs and status tracking, step/time budgets per delegation, structured handoffs with explicit facts, and a final verification step that checks the assembled answer against the original request. Log every inter-agent message — debugging multi-agent systems without message traces is guesswork.

## Q16. Why must tool arguments be validated server-side if the schema already constrains them?

Schema validation checks shape; server-side validation checks truth and permission: does this record exist, does it belong to this user, is this state transition allowed right now? The model can emit perfectly schema-valid arguments that are still wrong or malicious — another employee's ID fits the schema fine. Authorization must use the authenticated session, not model-supplied identifiers. This is the same principle as web APIs: never trust client input, and the model is a client.

## Q17. How do you version tools without breaking agents?

Tool schemas are an API contract: adding an optional parameter is usually safe; renaming, removing, or changing a parameter's meaning breaks prompts, evals, and cached behavior. Version explicitly, keep old and new side by side during migration, and re-run tool-selection evals after any description change — a "clarifying" description edit can silently shift selection behavior. Log which tool version each call used so regressions are attributable. Treat description changes like code changes: reviewed and tested.

## Q18. Walk me through designing the tool layer for an enterprise assistant.

Problem: HR/IT/Legal specialists need real data and actions, but a model with broad write access is a security incident waiting to happen. Built: narrow structured tools per specialist (read tools for balances, eligibility, and request status; write tools only for creating requests), identity-scoped access enforced in code so an employee can only act on their own records, deterministic guardrails before tool execution, and human approval before consequential writes — against a mock HR system, honestly labeled, rather than a real backend. Result: cross-employee access attempts are denied by code, not by prompt, and that denial is covered by automated tests and golden evals.

**Say this:** "Narrow tools per domain, identity enforced in code, approvals before writes — and the denial paths tested as carefully as the happy paths."
