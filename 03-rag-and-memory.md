# RAG and Memory

Retrieval-augmented generation end to end — ingestion, chunking, search, grounding, evaluation — plus how agents remember across turns and sessions. Expect follow-ups on failure modes; that is where interviewers separate demo experience from production experience.

**Questions in this file: 22**

## Q1. Walk me through a RAG system end to end.

Offline: collect documents, clean and parse them, split into chunks, embed each chunk, and store vectors plus metadata in an index. Online: embed the user's question, retrieve the most relevant chunks, optionally rerank them, then pass them as context to the LLM with instructions to answer only from that context and cite sources.
For example, an HR policy assistant retrieves the relevant PTO policy sections and answers with citations, instead of relying on what the model memorized in training. The two halves fail independently, so debug retrieval and generation separately.
**Say this:** "RAG is two systems — an indexing pipeline and a query pipeline — and most quality problems live in retrieval, not generation."

## Q2. What happens in the ingestion pipeline, and what goes wrong there?

Ingestion loads sources (docs, PDFs, wikis, tickets), parses them into text while preserving structure like headings and tables, cleans boilerplate, attaches metadata (source, date, owner, permissions), chunks, embeds, and indexes.
Things go wrong quietly: PDFs parse tables into gibberish, headers and footers pollute every chunk, duplicate versions of the same document compete in results, and stale copies outrank current ones. Garbage in, confidently cited garbage out — ingestion quality caps everything downstream.

## Q3. What chunking strategies exist, and how do you choose?

Fixed-size chunking splits every N tokens — simple, but cuts sentences and ideas in half. Recursive/structural chunking splits on headings, paragraphs, then sentences, respecting document structure. Semantic chunking splits where meaning shifts, using embedding similarity. Some systems index small chunks for retrieval but return the larger parent section for context.
Choose based on document type: policies and manuals suit structure-aware chunking; transcripts suit fixed windows. Whatever you choose, evaluate retrieval quality on real questions rather than trusting defaults.
**Say this:** "I chunk on document structure first — headings and paragraphs — because a chunk should be one complete idea, not an arbitrary slice."

## Q4. How do chunk size and overlap trade off?

Small chunks retrieve precisely but may lack the context to answer; large chunks carry context but dilute relevance, waste tokens, and mix topics so similarity scores blur. Overlap — repeating the tail of one chunk at the start of the next — prevents answers being split across boundaries, at the cost of a bigger index and duplicate results.
A common starting point is a few hundred tokens per chunk with 10–20% overlap, then tune with evals. Parent-child retrieval is the cleaner fix: search small, return large.

## Q5. How do you choose an embedding model?

By evaluating on your own data: build a set of real questions with known relevant documents, and measure retrieval recall for candidate models. Consider language coverage, domain fit (legal, medical, code), vector dimension versus storage and latency, max input length, and cost.
The same model must embed documents and queries, and switching models means re-embedding everything. A bigger model is not automatically better on your corpus — measure, do not assume.

## Q6. What does a vector database do, and what is an ANN index?

A vector database stores embeddings with metadata and answers "find the k nearest vectors to this query" fast, with filtering. Exact nearest-neighbor search over millions of vectors is too slow, so it uses approximate nearest neighbor (ANN) indexes such as HNSW (a navigable graph) or IVF (clustered partitions).
Approximation trades a little recall for a lot of speed; index parameters tune that trade-off. For small corpora, a plain library or your existing database with a vector extension is often enough — a dedicated vector DB earns its place at scale.

## Q7. What is hybrid search, and why combine BM25 with vector search?

Vector search matches meaning but can miss exact terms: product codes, error messages, names, acronyms. BM25 keyword search nails exact terms but misses synonyms and paraphrases. Hybrid search runs both and fuses the rankings, commonly with reciprocal rank fusion.
For example, "error E-4021 on login" needs the exact code (BM25) and the concept (vector). Most production RAG systems end up hybrid; pure vector search is a demo-stage choice.

## Q8. What is reranking, and why add it after retrieval?

First-stage retrieval is optimized for recall — get the right chunk somewhere in the top 50. A reranker, usually a cross-encoder model that reads query and chunk together, re-scores those candidates for precision and keeps the top few for the prompt.
Cross-encoders are too slow to run over the whole corpus but excellent on a shortlist. Reranking is often the single biggest quality jump after basic hybrid search, at the cost of added latency.

## Q9. What are query rewriting and HyDE?

Users ask vague, context-dependent questions ("what about for part-time staff?"). Query rewriting uses an LLM to expand or decontextualize the question before searching, sometimes generating multiple variants. HyDE (hypothetical document embeddings) generates a fake ideal answer, embeds that, and searches with it — matching documents that look like answers rather than questions.
Both improve recall when questions and documents use different vocabulary. Both add a model call and can drift off-topic, so measure them on your eval set before keeping them.

## Q10. How do citations and grounding work, and why insist on them?

Grounding means the answer must come from retrieved context, not model memory. Citations attach each claim to the source chunk it came from, so users can verify and you can debug. Implementation: number the chunks in the prompt, instruct the model to cite by number, then render links to the original documents.
Citations also expose failure: if the model cannot cite a claim, it probably invented it. For enterprise use, an answer without a source is a liability, not a feature.
**Say this:** "Citations turn trust into verification — every claim points at the chunk it came from, or it does not ship."

## Q11. What are the classic RAG failure modes?

Retrieval miss: the right chunk exists but is not retrieved — wrong embedding, bad chunking, vocabulary mismatch. Chunk splits the answer: half the fact in each of two chunks, neither retrieved alone. Stale docs: an outdated policy outranks the current one. Hallucinated citation: the model cites a source that does not support the claim. Context overload: too many mediocre chunks bury the good one.
Diagnose by checking the retrieved chunks first. If the answer is not in the context, it is a retrieval bug; if it is in the context but the answer is wrong, it is a generation or prompt bug.
**Say this:** "I debug RAG by reading the retrieved chunks before blaming the model — most failures are visible right there."

## Q12. How do you evaluate a RAG system?

Evaluate retrieval and generation separately. Retrieval: context precision (are retrieved chunks relevant?) and context recall (did we retrieve everything needed?). Generation: faithfulness (is every claim supported by context?) and answer relevance (does it address the question?).
Build a golden set of questions with known source documents and expected answers, run it on every pipeline change, and use a mix of deterministic checks and LLM-as-judge scoring. Frameworks exist, but the golden set is the asset — it encodes what "good" means for your documents.
**Say this:** "Faithfulness and context recall are my two headline metrics: did we find the right evidence, and did the answer stick to it?"

## Q13. When should you not use RAG?

When the corpus is small enough to fit in context directly, when answers need computation over structured data (use SQL/tools instead), when the knowledge is stable and behavioral (fine-tuning or prompting may fit better), or when there are no documents and the model already knows the domain.
Also skip RAG when you cannot maintain the index — an unmaintained RAG system confidently serves stale answers, which is worse than no system. RAG is a data pipeline commitment, not a one-time feature.

## Q14. How do you enforce access control in retrieval?

Filter at retrieval time, not after generation. Each chunk carries permission metadata (owner, group, classification), and the query only searches chunks the requesting user is allowed to see — pre-filtering in the vector store or index partitioning per tenant.
Post-filtering answers is too late: the model has already seen the content and can leak it in paraphrase. The same rule applies to citations — never cite a document the user cannot open. Test with accounts that should get "no results" and verify they do.
**Say this:** "Permissions are a retrieval filter, not a prompt instruction — the model cannot leak what it never saw."

## Q15. What are the types of memory in an agent system?

Short-term or working memory: the current conversation and task state in context. Long-term memory: facts persisted across sessions in a database or vector store. Within long-term memory, people distinguish episodic (what happened), semantic (facts and preferences), and procedural (how to do things — skills, workflows, prompts).
The practical question is always: what is stored, where, for how long, and who can see it. Memory without a deletion and privacy story is a liability.

## Q16. How do short-term and long-term memory differ in implementation?

Short-term memory is the context window: recent messages, tool results, and current state, passed in every prompt. It is fast and exact but bounded and gone when the session ends. Long-term memory lives outside the model — a database for structured facts, a vector store for searchable history — and relevant pieces are retrieved into context when needed.
For example, an assistant remembers "the user prefers morning meetings" in long-term storage and injects it when scheduling, rather than carrying every past conversation in the prompt.

## Q17. Give examples of episodic, semantic, and procedural memory.

Episodic: "last Tuesday the user asked about parental leave and was routed to HR" — a record of events. Semantic: "the user's manager is Priya; the user is based in the Austin office" — distilled facts. Procedural: the steps and tools for filing a leave request — know-how, usually encoded in prompts, workflows, and code rather than learned.
Agents typically get procedural memory from developers, semantic memory from extraction pipelines, and episodic memory from logs. Confusing the three leads to storing raw transcripts forever and calling it memory.

## Q18. What is the difference between state and memory?

State is the current truth of an ongoing task: which step you are on, what has been approved, what IDs are in play. It must be exact, structured, and transactional. Memory is accumulated knowledge used to inform future behavior; it can be fuzzy, summarized, and retrieved approximately.
For example, a pending leave request with status "awaiting manager approval" is state — it belongs in a database with the request record. "This user usually takes leave in December" is memory. Systems break when state is kept only in the prompt or chat history.

## Q19. How does conversation summarization work, and what are its risks?

When history grows too long for the context window, older turns are compressed into a summary that replaces them in the prompt, keeping recent turns verbatim. This bounds cost and latency while preserving the gist.
The risk is silent loss: details the summarizer judged unimportant — a constraint, a name, a correction — disappear, and the agent later contradicts them. Mitigate by extracting structured facts (decisions, preferences, IDs) into state before summarizing, and summarizing incrementally rather than re-summarizing summaries.

## Q20. What are memory poisoning and memory privacy risks?

Memory poisoning: an attacker (or a mistaken user) plants false facts in long-term memory — via a document, a chat, or a tool result — and the agent later acts on them as truth. Privacy risk: memory retains sensitive personal data beyond its purpose, leaks it to other users through shared retrieval, or cannot be deleted on request.
Defenses: only write memory from trusted sources, tag provenance, scope memory per user with access control, expire and delete on policy, and let users inspect and erase what is stored about them.

## Q21. How do you keep a RAG index fresh as documents change?

Treat indexing as a sync problem: track document versions and timestamps, re-embed only changed documents, delete chunks for removed documents, and propagate permission changes immediately. Scheduled re-crawls catch what webhooks miss.
Freshness failures are silent — the system answers fluently from last quarter's policy. Monitor index lag, log which document version each answer cited, and include "recently changed document" cases in your eval set.

## Q22. A RAG answer is wrong in production — how do you debug it?

Reproduce with the logged trace: the exact query, retrieved chunks, reranker scores, prompt, and answer. Then classify: was the right chunk in the index? Retrieved? Ranked into the prompt? Used correctly by the model? Each answer points at a different fix — ingestion, chunking, hybrid search, reranking, or prompt.
Add the failing question to the golden eval set so the fix is verified and the regression cannot return unnoticed. Without traces and an eval set, debugging RAG is guesswork.
**Say this:** "I trace every RAG request end to end, so a wrong answer tells me exactly which stage failed — and then it becomes a permanent eval case."

## My RAG pipeline walkthrough

### Why RAG?

An LLM has two main limitations:

1. It only knows its training data. It does not know a company's internal documents, wiki pages, Confluence pages, or Jira tickets.
2. It can hallucinate — produce a confident answer that is incorrect.

RAG addresses both by retrieving relevant, grounded context at query time and giving that context to the LLM to answer from.

RAG has two pipelines: an **indexing pipeline** (offline) and a **query pipeline** (online).

### Indexing pipeline

1. **Ingest and parse** source documents (PDFs, wiki pages, internal docs).
2. **Clean** the extracted text — remove blank pages, repeated headers and footers, and other noise. Keep useful metadata such as the source document and which roles may access it.
3. **Chunk** the cleaned content into smaller pieces.
   - Chunk size matters: too large dilutes the relevant context, too small loses the semantic context between pieces.
   - Strategies:
     - **Fixed-size** — split by a set number of tokens or characters.
     - **Recursive** — try larger boundaries first (paragraphs, sections), then smaller boundaries if a piece is still too large.
     - **Structure-aware** — split following headings and paragraphs.
     - **Semantic** — split based on semantic relationships between sentences.
   - I chose **recursive chunking**: it keeps paragraphs and sections together, which preserves relevance. Semantic chunking was too costly, and structure-aware chunking was not sufficient because many PDFs and files do not have reliable structure.
4. **Embed** each chunk with an embedding model. An embedding is a dense numerical vector representation of the chunk's meaning. With an AWS-based stack, Amazon Titan embeddings are a natural fit.
5. **Store** the embeddings in a vector database such as Pinecone, with metadata stored alongside each embedding — for example the source document and which roles can access that chunk. That metadata is what enables multi-tenant isolation and role-based filtering at query time.
6. **Re-index** when a document changes, so the vector store stays in sync with the source and stale chunks are removed.

### Query pipeline

1. Embed the user's query with the same embedding model.
2. Retrieve candidates with **hybrid search**:
   - **Semantic search** using cosine similarity over embeddings.
   - **Keyword search** using BM25, which is strong on exact terms, names, and IDs that embeddings can blur.
3. Apply **metadata / role-based filtering**, so a user only retrieves chunks their role is allowed to access.
4. **Rerank** the retrieved chunks by relevance to the query.
5. Pass the **top-k** chunks to the LLM as grounded context, and generate the answer from that context — ideally with citations back to the source documents.

### Say this in an interview

> "RAG has an indexing pipeline and a query pipeline. In indexing, we parse and clean documents, chunk them — I used recursive chunking so paragraphs and sections stay together — embed the chunks, and store them in Pinecone with metadata for role-based access. At query time we embed the question, run hybrid search with cosine similarity and BM25, filter by the user's role, rerank, and give the top-k chunks to the LLM so the answer is grounded in company documents instead of hallucinated."
