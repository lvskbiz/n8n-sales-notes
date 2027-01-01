# Sales Notes · Voice CRM for Telegram

After a sales call, send your Telegram bot a voice memo or a text message while the details are fresh. Two n8n workflows look up the customer, record what happened, track the offer, and turn each promise into a separate Google Task.

**Status** — These are inactive templates for self-hosted n8n. Connect your own services and run the checks below with fictional data before using real customer records.

## One call, two promises

> Demo Garden needs 20 metres of rebar. I quoted 80 UAH per metre plus 450 UAH for delivery. They think delivery is too expensive. I promised to send photos tomorrow and call back the day after.

Here’s what to look for when you test this fictional note.

| Destination | Expected result |
| --- | --- |
| [Contacts](sheets/Contacts.csv) | A customer record for Demo Garden. For a new contact, the name and phone fields should stay blank because the note supplies neither. |
| [Interactions](sheets/Interactions.csv) | The customer objects to the delivery fee. The rep promised photos and a follow-up call. |
| [Deals_Orders](sheets/Deals_Orders.csv) | A quote for 20 × 80 = 1,600 UAH in goods, plus a separate 450 UAH delivery fee. The order is still unconfirmed. |
| [Tasks](sheets/Tasks.csv) and Google Tasks | Two tasks with different due dates. Send photos tomorrow and call the following day. |

When the customer calls back, use `customer_id` to find the quote and pick up the conversation at the delivery fee.

## How a note becomes a CRM record

```mermaid
flowchart TD
    T[Telegram] -->|Voice| W[MLX Whisper]
    T -->|Text| P[Extract customer profile]
    W --> P
    P --> M{Search Contacts}
    M -->|Match| U[Update contact]
    M -->|New customer| N[Create contact]
    M -->|Uncertain| R[Ask for confirmation in Telegram]
    U --> A[Classify the note]
    N --> A
    A --> I[Interactions]
    A --> D[Deals_Orders]
    A --> G[Google Tasks]
    G --> S[Tasks]
```

**[Telegram intake](workflows/telegram-intake.json)** extracts customer details and searches Google Sheets. If several records fit or the match is uncertain, the bot asks you to choose or confirm a customer. After saving the contact, the workflow passes `customer_id` and `text` to the second workflow without waiting for it to finish.

**[Sales agents](workflows/sales-agents.json)** can assign several categories to one note. Separate agents summarize the interaction, split commitments into tasks, and decide whether to create or update a deal. The `Other` branch writes nothing. Check both execution histories to confirm that all records were saved.

The prompts support English, Ukrainian, and mixed-language notes. Agents write new descriptions and task titles in English while preserving original names, identifiers, and quoted text.

## Setup

### 1. Prepare the services

- **Self-hosted n8n** needs a public HTTPS webhook for Telegram. If a temporary tunnel changes address, update `WEBHOOK_URL` and register the trigger again.
- **LM Studio** or another OpenAI-compatible server handles extraction and matching. Set the base URL in an n8n OpenAI credential, for example `http://127.0.0.1:1234/v1`. Select an available model that supports tool calls and structured output in all six OpenAI Chat Model nodes.
- **MLX Whisper** handles voice notes. Supply a separate transcription service that accepts a multipart audio upload in the `file` field and returns JSON with a `text` field. If n8n runs in a container, use addresses reachable from inside that container.

You can start with text alone. To check transcription separately, use a short sample recording.

```bash
curl -fS -F 'file=@demo.ogg' http://127.0.0.1:8001/transcribe
```

The response should look like `{"text":"Send photos tomorrow."}`.

### 2. Create the spreadsheet and task list

Import each [CSV header template](sheets/) into a separate tab in one Google spreadsheet. Use the filename without the extension as the tab name and preserve column capitalization. Create a dedicated test list in Google Tasks. Connect Google Sheets and Google Tasks through their respective OAuth2 credentials in n8n.

### 3. Import and connect the workflows

Use **Import from File** in a separate workflow for each JSON file. Save [sales-agents.json](workflows/sales-agents.json) first, then import [telegram-intake.json](workflows/telegram-intake.json). Assign credentials to all service nodes, including the tools connected to AI agents.

| Setting | Where to configure it |
| --- | --- |
| `YOUR_SPREADSHEET_ID` | Select your spreadsheet in every Google Sheets node across both workflows. Check tab names and column mappings. |
| `YOUR_TASK_LIST_ID` | Select your test list in `Create a task2`. |
| `YOUR_SUBWORKFLOW_ID` | Select the saved Sales agents workflow in the intake workflow’s Execute Workflow node. Verify the `customer_id` and `text` inputs. |
| Telegram | Connect the same bot to `Telegram Trigger` and `Get a file`. Provide its token through `TELEGRAM_BOT_TOKEN` for `HTTP Request1` and `HTTP Request2`. |

Both HTTP nodes read `$env.TELEGRAM_BOT_TOKEN` to construct the Telegram API URL. If your installation blocks environment access, replace these requests with credential-backed Telegram nodes that preserve the message text and inline buttons. Keep raw tokens out of exports and full request URLs out of logs.

### 4. Run a test with fictional data

1. Add an access check immediately after Telegram Trigger. Allow only authorized user IDs and private chat IDs for both `message` and `callback_query` updates. The template does not include this filter.
2. Send the sample note as text. With an empty Contacts tab, check for `CUST-0001`. Compare both execution histories and the resulting records against the example above.
3. Send a voice note saying “Demo Garden agreed to collect the order instead of paying for delivery.” Check the transcript, confirm that the contact was reused, and inspect the updated deal.
4. Create two similar test contacts. Try selecting a candidate and rejecting a match. Check whether the original note survives each button click.

## Operational limits

- **Customer confirmation.** A button click starts a separate execution. The template has no persistent store for the original note between executions. Verify context recovery and rejection handling before using real records.
- **Due dates.** If the date is missing or invalid, `Create a task2` uses today’s date in `Europe/Kyiv`. The time goes into the task notes. This version creates no Google Calendar events.
- **Duplicate records.** New customer IDs use the highest existing number plus one. Concurrent runs can pick the same ID. Add a uniqueness check and track processed message IDs before sharing the bot with a team.
- **Privacy.** Transcription and analysis can run locally. Messages still pass through Telegram, and Google stores CRM records and tasks. Restrict access to the spreadsheet and n8n execution history. Remove pinned data, private identifiers, and secrets before sharing an export.
