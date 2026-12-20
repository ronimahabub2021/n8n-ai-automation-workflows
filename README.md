# n8n AI Automation Workflows

Importable [n8n](https://n8n.io) workflow demos for AI business automation — order intake, lead capture with reply drafting, and a daily Telegram reminder. Built and taught by **Md. Roni Mahabub**, AI Automation Engineer & AI Trainer (Bangladesh).

> **Demo project — sample data only.** Every name, phone number, price and message in this repository is demo/sample data. The core workflows run with **zero credentials and no external AI call**; optional extras (Telegram bot, LLM API) use placeholders that you replace with your own credentials inside n8n. No real tokens, keys, client data or production URLs are included.

## Workflows

| # | Workflow | What it does | Credentials |
|---|---|---|---|
| 1 | [`workflows/01-ai-order-automation.json`](workflows/01-ai-order-automation.json) | Webhook order intake → validates customer + Bangladeshi mobile number + items → totals with delivery charge → Bangla + English confirmation (200) or error list (400) | None |
| 2 | [`workflows/02-lead-capture-ai-reply.json`](workflows/02-lead-capture-ai-reply.json) | Webhook lead form → keyword intent classification (pricing / order / course / support / partnership) → lead score 0–100 + priority → template reply draft. Optional disabled HTTP node for a real LLM API | None (optional LLM key) |
| 3 | [`workflows/03-daily-reminder-telegram.json`](workflows/03-daily-reminder-telegram.json) | Daily 9:00 AM (Asia/Dhaka) schedule + manual test trigger → reminder message → Telegram | Your own Telegram bot |

## Screenshots

My n8n automation project canvases (demo builds):

![AI Order Automation workflow in n8n](docs/n8n-order-automation.jpg)

![RAG Document Assistant workflow in n8n](docs/n8n-rag-assistant.jpg)

## Architecture

```mermaid
flowchart LR
    subgraph W1["1 · AI Order Automation"]
        A1[Webhook POST order] --> A2[Code: validate + normalize]
        A2 --> A3{Valid?}
        A3 -->|yes| A4[Edit Fields: confirmation BN + EN]
        A4 --> A5[Respond 200]
        A3 -->|no| A6[Respond 400 + errors]
    end
    subgraph W2["2 · Lead Capture + AI Reply"]
        B1[Webhook POST lead] --> B2[Code: score + classify intent]
        B2 --> B3[Edit Fields: reply draft + next action]
        B3 --> B4[HTTP: optional LLM - disabled]
        B4 --> B5[Respond: score, priority, draft]
    end
    subgraph W3["3 · Daily Reminder"]
        C1[Schedule 9 AM Asia/Dhaka] --> C3[Edit Fields: message]
        C2[Manual test trigger] --> C3
        C3 --> C4[Telegram sendMessage]
    end
```

## Import into n8n

1. Open your n8n instance (self-hosted or cloud).
2. Go to **Workflows → ⋮ menu → Import from file…** and choose a JSON file from `workflows/`.
3. Read the sticky note at the top of the canvas — each workflow carries its own setup steps.
4. Test with the manual/test path first; activate only when you are ready to use the production webhook URL or schedule.

### Self-hosting note (Docker)

These workflows were built and taught on a local Docker-based n8n. A minimal local run:

```bash
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Then open http://localhost:5678. For production, follow the official n8n hosting docs (HTTPS, backups, `N8N_ENCRYPTION_KEY` management) — do not expose an unsecured instance to the internet.

## Test each workflow

Replace `YOUR-N8N-HOST` with your instance host. In n8n, click **Execute workflow** first, then use the **test webhook URL** shown in the Webhook node (test URLs work for one execution; production URLs work while the workflow is active).

### 1 · AI Order Automation

```bash
curl -X POST "https://YOUR-N8N-HOST/webhook-test/ai-order-demo" \
  -H "Content-Type: application/json" \
  -d @examples/sample-order.json
```

Expected: `200` with `success: true`, a Bangla + English confirmation message, order summary and totals (subtotal ৳1200 + delivery ৳60 = ৳1260 for the sample). Try an invalid phone (e.g. `"phone": "123"`) to see the `400` error response.

### 2 · Lead Capture + AI Reply

```bash
curl -X POST "https://YOUR-N8N-HOST/webhook-test/lead-capture-demo" \
  -H "Content-Type: application/json" \
  -d @examples/sample-lead.json
```

Expected: `200` with classified `intent`, `score`, `priority`, a `draftReply` and a suggested `nextAction`. The sample lead scores high priority. To generate replies with a real LLM instead of templates, enable the disabled HTTP Request node, replace the placeholder endpoint, and add your own API credential in n8n.

### 3 · Daily Reminder to Telegram

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token.
2. In n8n, create a **Telegram** credential with that token (it stays encrypted inside n8n).
3. In the Telegram node, select your credential and replace `YOUR_CHAT_ID` with your own chat ID.
4. Run **Manual Trigger (Test)** → Execute workflow — the reminder should arrive in Telegram.
5. Activate the workflow for the daily 9:00 AM (Asia/Dhaka) schedule.

## Credentials needed

| Workflow | Required | Optional |
|---|---|---|
| 01 AI Order Automation | — | Connect your store/CRM/database after the IF node |
| 02 Lead Capture + AI Reply | — | Your own LLM API key for the disabled HTTP node |
| 03 Daily Reminder | Your Telegram bot token + chat ID | — |

## Security notes

- **Never commit tokens or API keys to Git.** Enter credentials only in n8n's credential store; this repo contains placeholders only (`YOUR_CHAT_ID`, `YOUR_API_KEY_HERE`, `YOUR-LLM-API-ENDPOINT.example.com`).
- Webhook endpoints are public URLs — for production, add authentication (header auth / signed payloads), rate limiting and input validation beyond this demo.
- Review every AI/template reply before sending it to a real customer; demo prices and policies must be replaced with your approved business rules.
- Keep your n8n instance updated and backed up; protect the encryption key.

## Roadmap

- [ ] RAG document assistant workflow (embeddings + vector store) as a public, credential-optional demo
- [ ] CRM handoff examples (Google Sheets / HubSpot) after lead scoring
- [ ] WhatsApp/Messenger reply channel examples
- [ ] Error-workflow + execution monitoring template

## Author

**Md. Roni Mahabub** — AI Engineer · AI Automation Engineer · AI Trainer, Dhaka, Bangladesh
GitHub: https://github.com/ronimahabub2021 · LinkedIn: https://www.linkedin.com/in/ronimahabub · Email: ronimahabub2021@gmail.com · Portfolio: https://ronimahabub2021.github.io/Roni-Mahabub/

*Open to AI Engineer and AI Automation Engineer roles, and to automation projects for businesses that want repetitive work handled by AI.*

## License

[MIT](LICENSE) © 2026 Md. Roni Mahabub
