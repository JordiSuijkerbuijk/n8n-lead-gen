# Local Business Lead Gen — n8n Pipeline

Automatically discovers local businesses in Spijkenisse/Rotterdam, scores their
websites, generates AI redesign mockups, and sends personalised Dutch cold emails.

## What it does

1. **Discover** — queries Google Places for 10 business categories in the area
2. **Analyse** — runs PageSpeed, detects tech stack (Wappalyzer), takes a screenshot
3. **Score** — computes a lead score (0–100) based on how much room for improvement exists
4. **Filter** — only processes leads scoring ≥ 40
5. **Dedup** — skips businesses already in your Airtable
6. **AI Analysis** — Claude analyses the site and identifies the 3 main issues
7. **Mockup** — Claude generates a modern HTML redesign, Browserless screenshots it
8. **Email** — Claude writes a personalised Dutch cold email
9. **Log** — saves everything to Airtable; sends email if address was guessed

---

## Quick start

### 1. Prerequisites
- Docker + Docker Compose installed
- API keys (see below)

### 2. Clone & configure
```bash
cp .env.example .env
# Edit .env and fill in all API keys
nano .env
```

Also open `docker-compose.yml` and:
- Change `N8N_BASIC_AUTH_PASSWORD` to something strong
- Generate a real encryption key: `openssl rand -hex 32` → paste into `N8N_ENCRYPTION_KEY`

### 3. Start
```bash
docker compose up -d
```

n8n will be available at: http://localhost:5678

### 4. Import the workflow
1. Log in with the credentials you set
2. Go to **Workflows → Import from file**
3. Upload `workflow.json`
4. Open the workflow and configure credentials (see below)

### 5. Configure credentials in n8n
Go to **Settings → Credentials** and add:

- **Airtable** — Personal Access Token from https://airtable.com/create/tokens
  - Scopes needed: `data.records:read`, `data.records:write`
- **Anthropic** — API key from https://console.anthropic.com
  - Used by the 3 Claude nodes — attach this credential to each

The other services (Google Places, ScreenshotOne, Resend) use API keys injected
via environment variables and plain HTTP nodes — no credential objects needed.

### 6. Set up Airtable base
Create a base called anything, with a table called **Leads** and these fields:

| Field name | Type |
|---|---|
| Business Name | Single line text |
| Website | URL |
| Lead Score | Number |
| Tech Stack | Single line text |
| PageSpeed Score | Number |
| Business Type | Single line text |
| Analysis Summary | Long text |
| Main Issues | Long text |
| Opportunity | Long text |
| Recommended Approach | Single line text |
| Contact Email | Email |
| Email Subject | Single line text |
| Email Body | Long text |
| Address | Single line text |
| Google Rating | Number (decimal) |
| Status | Single select: New / Email Sent / No Email — Manual Review |
| Analysis Date | Date |

Copy your Base ID from the URL: `https://airtable.com/appXXXXXXXX/...`
→ `appXXXXXXXX` is your Base ID.

### 7. Update the sender email
In the **Send Email via Resend** node, change:
```
"from": "Jouw Naam <jij@jouwdomein.nl>"
```
to your actual verified Resend sender address.

### 8. Test run
- Open the workflow, click **Execute workflow** manually first
- Watch the execution log — each stage should pass data through
- Check your Airtable for new rows

### 9. Enable schedule
Toggle the workflow to **Active** — it will run every Monday.

---

## API keys & costs

| Service | Where to get it | Free tier |
|---|---|---|
| Google Places | console.cloud.google.com — enable Places API | $200 credit/mo (~1000s of searches) |
| Anthropic | console.anthropic.com | Pay per use, ~€0.05–0.15/lead |
| ScreenshotOne | screenshotone.com | 100 screenshots/mo |
| Resend | resend.com | 3,000 emails/mo |
| Airtable | airtable.com | Free up to 1,000 records |

**Estimated cost per processed lead: €0.10–0.20**
(dominated by Claude API calls — 3 calls per lead)

---

## Tuning the pipeline

### Add more search areas
Edit the **Build Search Queries** node and add more entries to the `queries` array.
Examples:
```js
{ query: 'schoonheidssalon Hoogvliet', type: 'beauty' },
{ query: 'elektricien Barendrecht', type: 'electrician' },
{ query: 'webshop Rotterdam Zuid', type: 'ecommerce' },
```

### Adjust the score threshold
Change the value in **Filter: Score ≥ 40** to 30 (more leads) or 55 (higher quality).

### Add the mockup to the email
The mockup HTML is stored in `mockup_html` and the screenshot in the binary data.
To attach the screenshot: add a **Convert to File** node after **Screenshot Mockup**,
then add the file as an attachment in the Resend payload.

### Manual review flow
Leads without a guessed email land in Airtable with status **No Email — Manual Review**.
You can find them with this Airtable filter view and reach out via LinkedIn or their
contact form instead.

---

## Architecture

```
Weekly Trigger
  └── Build Search Queries (10 business types)
        └── Google Places API (per query)
              └── Flatten Results (extract website URLs)
                    ├── PageSpeed Insights
                    ├── Wappalyzer (tech stack)
                    └── ScreenshotOne (original screenshot)
                          └── Compute Lead Score
                                └── Filter ≥ 40
                                      └── Airtable dedup check
                                            └── Claude: Analyse
                                                  └── Claude: Generate HTML mockup
                                                        └── Browserless screenshot
                                                              └── Claude: Write email
                                                                    └── Airtable: Save
                                                                          ├── Resend (if email found)
                                                                          └── Flag manual review
```

---

## Stopping / updating

```bash
# Stop
docker compose down

# Update n8n image
docker compose pull && docker compose up -d

# View logs
docker compose logs -f n8n
```

Your data (workflows, credentials, execution history) persists in Docker volumes.
