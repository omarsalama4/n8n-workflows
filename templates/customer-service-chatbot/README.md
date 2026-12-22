# Bilingual customer-service chatbot for a CRM open channel

A customer-service chatbot for Bitrix24 Open Channels (WhatsApp and web chat) that answers in English, Arabic or Franco (Arabic in Latin letters), only from approved knowledge, and hands over to a person cleanly. It is published as a **preview build**: every write (CRM updates, filing, booking, transfer, sending) is disabled or simulated, and the demo paths use fictional data only.

## Design

- **The model does not choose tools.** `00` detects intents with bilingual rules, runs the approved lookups itself, and gives the model the results as `facts`. The model only writes the reply.
- **Every reply is checked.** `00.15` rejects replies with unsupported numbers, unapproved prices, discounts, links, claims of actions taken, claims of being human, internal words or promises of contact, and rebuilds the reply from approved wording when a check fails.
- **Recognition is not permission.** `01` only grants account access for a verified phone that matches exactly one authorized contact.
- **CRM writes are minimal and evidenced.** `03` writes only allowlisted fields, only from the customer's exact words, never over an existing value.
- **One owner at a time.** `06` never transfers twice while a deal-owner sync is running, and the bot stays silent once a person owns the chat.

## Workflows

| File | Role |
|---|---|
| `00-main-conversation.json` | Webhook intake, trust checks, de-duplication, fragment grouping, intent detection, lookups, the reply model and the reply check. Includes a private demo chat (`/uae`, `/ksa`, `/new`, `/notes`, `/bot`, `/reset`) and a nine-step self-test. |
| `01-customer-context-and-identity.json` | Resolves the customer from a verified phone and returns minimal context. |
| `02-knowledge-and-services.json` | Matches the question to approved bilingual passages, from a Bitrix24 knowledge base (pages under a top page named "Approved") or a reviewed snapshot. |
| `03-crm-enrichment-and-memory.json` | Builds an allowlisted CRM patch and a short memory. |
| `04-consultation-booking.json` | Shares the public booking form for the market and language, and validates offers and consent. |
| `05-customer-support.json` | Reads the verified customer's requests and appointments; previews complaint filing. |
| `06-human-handover.json` | Previews a transfer with a staff-only brief. |
| `07-knowledge-import.json` | Validates a reviewed knowledge manifest and produces a snapshot for review. |

## Setup

1. Import all files and replace each `REPLACE_WITH_CHATBOT_0X_WORKFLOW_ID` with the ID of the imported workflow it names.
2. In every `Settings · Company Bitrix` node, set a restricted inbound webhook base URL. Keep the node disabled; the workflows read its value without copying it into execution data.
3. Replace the portal domain, open line ID, excluded bot ID, complaint sources, CRM field codes and option IDs, booking form IDs and slugs, the services summary in the agent prompt, and the topics and demo wording in `02` and `07`.
4. Select a chat model credential (OpenRouter by default).
5. Run the manual demo first. Enable each disabled HTTP node only after you have checked what it writes.

The intent rules and examples cover two Gulf markets (`UAE`, `KSA`) and an accounting and tax services business; change them to your own markets and services.
