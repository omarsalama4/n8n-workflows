# Question-answering agent with independent review

An n8n pipeline that answers a client's question about one listing from that listing's facts and its documents, has a second model check every claim against the cited sources, and only then lets the backend release the answer. The backend owns all customer-facing text and every write; n8n runs the agent loop, the tools and the review.

## Workflows

| File | Role |
|---|---|
| `00-dispatcher.json` | Receives a question by webhook, waits 12 s so follow-up messages can be grouped, and dispatches it. A 2-minute sweep picks up questions the webhook missed. |
| `00-worker.json` | Runs one question: claim, agent loop, evidence review, then finalize, or the error handler. |
| `01-claim-and-group.json` | Claims the question on the backend so two runs never answer it twice, and waits for a quiet window while the client is still typing. |
| `02-main-agent.json` | The agent loop. Each turn the agent returns one tool name and its JSON arguments; a Code node allowlists the tool and its argument keys and binds the question ID itself, so the model never chooses an endpoint or an ID. A backup agent takes over for the rest of the question if the main one fails. At most 12 turns. Token use is metered per turn. |
| `03-tool-router.json` | Sends a tool call to the backend's JSON-RPC (MCP-style) endpoint. Document searches get a query embedding first (OpenRouter, `baai/bge-m3`). |
| `03b-fast-answer.json` | Returns verified listing facts for questions the listing alone answers. |
| `04-evidence-review.json` | A separate model, with no tools, judges the proposed answer as `supported`, `contradicted` or `insufficient` against the full text of the cited sources. The backend applies the verdict. |
| `05-finalize.json` / `06-error-handler.json` | Close the run with model, token, latency and failure-stage diagnostics. |

## Setup

1. Import all files, then replace each `REPLACE_WITH_*_WORKFLOW_ID` with the ID n8n gave the imported workflow it names.
2. Create two n8n Agents (main and backup) with the instructions in [`agent-instructions.md`](./agent-instructions.md), and set their IDs in `02-main-agent.json`.
3. Set `REPLACE_WITH_APP_API_BASE_URL` and a bearer credential for your backend, a header-auth credential on the dispatcher webhook, and an OpenRouter credential for the review models and embeddings.
4. Your backend must provide: `/questions/agent/claim/`, `/sweep/`, `/mcp/` (tools `get_listing_facts`, `search_documents`, `get_client_memory`, `propose_client_memory_note`, `propose_answer`), `/review/`, `/verdict/` and `/finish/`. It must check every proposed answer itself; the review here is a second line, not the only one.

`02-main-agent.json` uses the n8n Agents feature (`messageAnAgent`), so it needs an n8n version that has it.
