# Lead Engine: AI lead capture, qualification and follow-up with n8n

Lead Engine turns every inbound inquiry into a scored CRM record and a personal reply within minutes. A human approves every first reply, and the whole system runs on free tools.

## Demo



https://github.com/user-attachments/assets/6875d0e2-f984-4e57-8a05-709f71e14629



## What it does

- Captures leads from a **website form (Tally)** and a **Gmail inbox**
- Uses **Google Gemini** to extract the service needed, budget and urgency, then assigns a 1–10 score and a category (hot, warm, cold, spam)
- Logs every lead in **Google Sheets**, merging duplicates by email
- Creates the contact and deal in **HubSpot**, with the AI summary on the deal
- Sends an **instant alert** for hot leads
- An **AI agent** drafts a personal reply, using a Business Info sheet for real prices and **Google Calendar** for free meeting slots
- **Nothing is sent until a human approves** it from an email with Approve / Decline buttons
- **Follows up automatically** after 2 days without a reply (maximum 2), and stops as soon as the lead answers
- **Error alerts** by email if any workflow fails, plus a **daily summary report**

## How it works

```mermaid
flowchart TD
    A[Tally form] --> C[AI scoring - Gemini]
    B[Gmail inbox] --> C
    C --> D[Log in Google Sheets]
    D --> E{Category?}
    E -- spam --> F[Logged only]
    E -- hot, warm, cold --> G[HubSpot contact and deal]
    G -- hot --> H[Instant alert]
    G -- hot and warm --> I[AI agent drafts reply<br/>Business Info + Calendar tools]
    I --> J{Human approves?}
    J -- approve --> K[Gmail sends reply]
    J -- decline --> L[Flagged for manual reply]
    K -- no answer after 2 days --> M[Automatic follow-up, max 2]
```

## Screenshots

**Lead Capture workflow:** form and email leads, AI scoring, CRM sync and the approval step
![Lead Capture workflow in n8n](screenshots/lead-capture.png)

**Leads sheet:** every lead with its AI score, category and summary
![Leads sheet in Google Sheets](screenshots/leads-sheet.png)

**HubSpot deals:** contacts and deals created automatically, hot leads in their own stage
![HubSpot deals board](screenshots/hubspot-deals.png)

**Approval email:** the AI draft arrives with Approve / Decline buttons before anything is sent
![Approval email](screenshots/confirmation-email.png)

**Follow-ups workflow:** checks for replies daily and sends up to two follow-ups
![Follow-ups workflow in n8n](screenshots/follow-ups.png)

**Error alerts and daily report**
![Error Alerts workflow](screenshots/error-alerts.png)
![Daily Report workflow](screenshots/daily-report.png)

## Workflows

| File | Trigger | Purpose |
| --- | --- | --- |
| `workflows/lead-capture.json` | Tally webhook, Gmail trigger | Capture, score, log, CRM, AI reply with approval |
| `workflows/follow-ups.json` | Schedule, daily at 10:00 | Find quiet leads, check for replies, send follow-ups |
| `workflows/error-alerts.json` | Error Trigger | Email an alert when any workflow fails |
| `workflows/daily-report.json` | Schedule, daily at 19:00 | Email a summary of the day's leads |

## Tech stack

n8n (self-hosted with Docker) · Google Gemini · Gmail · Google Sheets · Google Calendar · HubSpot CRM · Tally · ngrok · JavaScript (Code nodes)

The AI model is a single swappable node. This build uses Gemini's free tier, and it can run on OpenAI by swapping the chat model node.

## Setup

### 1. Run n8n

```bash
docker volume create n8n_data

docker run -d --name n8n --restart unless-stopped -p 5678:5678 \
  -e GENERIC_TIMEZONE="Asia/Karachi" -e TZ="Asia/Karachi" \
  -e N8N_PROXY_HOPS=1 \
  -e N8N_EDITOR_BASE_URL="http://localhost:5678/" \
  -e WEBHOOK_URL="https://YOUR-DOMAIN.ngrok-free.dev/" \
  -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Expose it for webhooks with `ngrok http 5678`, using your free ngrok dev domain. On Windows PowerShell, put the `docker run` command on one line.

### 2. Create the credentials in n8n

- **Google** (Gmail, Sheets, Drive, Calendar): an OAuth client from Google Cloud with the redirect URL `http://localhost:5678/rest/oauth2-credential/callback`
- **Google Gemini**: an API key from Google AI Studio (free tier)
- **HubSpot**: a service key with `crm.objects.contacts.read/write` and `crm.objects.deals.read/write`

### 3. Prepare the Google Sheet

Create a sheet with two tabs:

- **Leads**, with the headers: `lead_id, created_at, source, name, email, company, message, service, budget, urgency, score, category, summary, status, last_contacted, followup_count`
- **Business Info**, with the columns `topic` and `details` (services, pricing, timeline, process, meeting hours, support, reply style)

### 4. Import and connect

1. Import the four JSON files (**Workflows → Import from file**).
2. Select your credentials, sheet and calendar in each node.
3. Replace `YOUR_EMAIL` in the Gmail nodes with your address.
4. Point the Tally form webhook to `https://YOUR-DOMAIN.ngrok-free.dev/webhook/new-lead`.
5. In each workflow's settings, set **Error Workflow** to Error Alerts.
6. Publish all four workflows.

## Notes

- **Google logins:** while the Google OAuth app is in Testing mode, logins expire after about 7 days. Publish the app, or reconnect the credentials weekly.
- **Gemini 3 models:** Google recommends keeping temperature at the default of 1.0. Make extraction consistent through the prompt instead.
- **Gmail filter:** the Gmail trigger watches a plus address (for example `you+leads@gmail.com`), so normal email is ignored.
- **No secrets in this repo.** n8n exports reference credentials by name and never include keys.

## Results from testing

Measured on test leads in November 2026:

- Lead logged, scored and in HubSpot: about 10–20 seconds after submission
- AI reply drafted and sent for approval: about 1 minute
- Manual data entry: none
- Running cost: $0 on free tiers

## Author

**Rao Obaid**, Software Engineer and Automation Developer, Karachi
[LinkedIn](LINKEDIN_LINK_HERE)
