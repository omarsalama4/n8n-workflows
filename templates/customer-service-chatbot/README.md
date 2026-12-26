# Bilingual customer-service chatbot for a CRM open channel

A customer-service chatbot for Bitrix24 Open Channels (WhatsApp and web chat) that answers in English, Arabic or Franco (Arabic in Latin letters), only from approved knowledge, and hands over to a person cleanly. It is published as a **preview build**: booking, complaint filing and transfer are simulated, and the only CRM writes (customer memory and the live test mode) are limited to records whose name starts with `ZZ TEST` until you set `REAL_CUSTOMERS` to `true` in `03`.

## Design

- **The model does not choose tools.** `00` detects intents with bilingual rules, runs the approved lookups itself, and gives the model the results as `facts`. The model only writes the reply.
- **Every reply is checked.** `00.15` rejects replies with unsupported numbers, unapproved prices, discounts, links, claims of actions taken, claims of being human, internal words or promises of contact, and rebuilds the reply from approved wording when a check fails.
- **Recognition is not permission.** `01` only grants account access for a verified phone that matches exactly one authorized contact.
- **CRM writes are minimal and evidenced.** `03` writes only allowlisted fields, only from the customer's exact words, never over an existing value.
- **One owner at a time.** `06` never transfers twice while a deal-owner sync is running, and the bot stays silent once a person owns the chat.
- **One message at a time per customer.** `00` keeps a waiting line in an n8n data table, so replies keep the order of the questions, and a repeated delivery is answered once.
- **The CRM chat is the source of truth.** `00` reads the Bitrix24 chat to find which customer messages a turn answers, so late, swapped or repeated gateway deliveries get one reply.
- **Voice notes become text.** `01` downloads a voice note from Bitrix24 and transcribes it through OpenRouter; a note that can't be read gets a polite request to type.
- **Memory is checked after it is saved.** `03` writes short memory lines to the contact and deal, fills only empty CRM fields, and reads every record back before it reports success.
- **Failures reach staff.** A refused send is retried only when the gateway clearly did not take it, and a missing reply, failed save, unreadable voice note or stopped workflow sends a Bitrix24 notification without customer text.

## Workflows

| File | Role |
|---|---|
| `00-main-conversation.json` | Webhook intake, trust checks, the per-customer queue, chat reading, voice notes, intent detection, lookups, the reply model, the reply check, delivery with a safe retry and staff alerts. Includes a private demo chat (`/uae`, `/ksa`, `/new`, `/notes`, `/bot`, `/reset`), a live test mode and a nine-step self-test. |
| `01-customer-context-and-identity.json` | Resolves the customer from a verified phone and returns minimal context. Also runs the Bitrix24 jobs for `00`: reading the bot chat, fetching and transcribing voice notes, sending alerts and reading the test records. |
| `02-knowledge-and-services.json` | Matches the question to approved bilingual passages from a Bitrix24 knowledge base (pages under a top page named "Approved"), with rules for prices, VAT, cancellations and named products. |
| `03-crm-enrichment-and-memory.json` | Builds an allowlisted CRM patch and a short memory, saves the memory to the contact and deal with a read-back, and carries out the single write of the live test mode. |
| `04-consultation-booking.json` | Shares the public booking form for the market and language, and validates offers and consent. |
| `05-customer-support.json` | Reads the verified customer's requests and appointments; previews complaint filing. |
| `06-human-handover.json` | Previews a transfer with a staff-only brief. |
| `07-knowledge-import.json` | Validates a reviewed knowledge manifest and produces a snapshot for review. |

## Setup

1. Import all files and replace each `REPLACE_WITH_CHATBOT_0X_WORKFLOW_ID` with the ID of the imported workflow it names. Set `00` as the error workflow of `01` to `06`, so a stopped workflow raises an alert.
2. Create an n8n data table for the message queue with the columns `chat`, `line`, `event` (text), `at`, `started` (number), `done` (boolean), `human`, `ai` and `msgs` (text), and put its ID in place of `REPLACE_WITH_DATA_TABLE_ID`.
3. In every `Settings · Company Bitrix` node, set a restricted inbound webhook base URL. Keep the node disabled; the workflows read its value without copying it into execution data.
4. Replace the portal domain, open line ID, excluded bot ID, owner user ID (the user whose chat the webhook can read and who gets alerts), knowledge base ID, complaint sources, CRM field codes and option IDs, booking form IDs and slugs, and the services summary in the agent prompt.
5. The live test mode uses sample IDs that you must change to your own `ZZ TEST` records: company `1001`, contact `2001`, smart process `1100` with pipeline `9` (stages `DT1100_9:*`), booking resource `7`, and list option IDs from `101` to `501`.
6. Select an OpenRouter credential for the chat model and for voice transcription.
7. Run the manual demo first. Enable each disabled HTTP node only after you have checked what it writes.

Knowledge answers come only from your Bitrix24 knowledge base; there are no built-in sample answers. The intent rules and examples cover two Gulf markets (`UAE`, `KSA`) and an accounting and tax services business; change them to your own markets and services.
