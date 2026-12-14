# Plain-HTTP n8n Workflows for Apify Scrapers

Ready-to-import n8n workflow JSON templates built around lightweight, plain-HTTP Apify Actors (no Playwright browsers, no residential proxies, no account logins).

Each workflow uses incremental sync cursors or date cutoffs so scheduled runs avoid re-processing old records and easily stay inside Apify's free $5/month tier for light monitoring.

## Included Workflows

| Workflow File | What It Monitors | Apify Actor |
|---|---|---|
| [`workflows/n8n-ats-hiring-signals.json`](./workflows/n8n-ats-hiring-signals.json) | Daily new job openings, salaries, tech stack & hiring signals across **Greenhouse, Lever (US/EU), Ashby, Workable, SmartRecruiters, and Recruitee** using stateful `syncKey` + `onlyNew: true` | [ATS Jobs & Hiring Signals Scraper](https://apify.com/ringtifetch/ats-jobs-scraper) |
| [`workflows/n8n-appstore-negative-reviews.json`](./workflows/n8n-appstore-negative-reviews.json) | Daily 1-star and 2-star Apple App Store reviews across 170+ countries with OpenAI bug triage | [Apple App Store Scraper](https://apify.com/ringtifetch/apple-app-store-scraper) |
| [`workflows/n8n-hn-brand-monitor.json`](./workflows/n8n-hn-brand-monitor.json) | Hacker News brand mentions, comments, and Who is Hiring threads every 4 hours | [Hacker News Scraper](https://apify.com/ringtifetch/hacker-news-scraper) |
| [`workflows/n8n-telegram-ai-digest.json`](./workflows/n8n-telegram-ai-digest.json) | Public Telegram channels (`t.me/s/<channel>`) into an AI bullet digest without MTProto/phone login | [Telegram Channel Scraper](https://apify.com/ringtifetch/telegram-channel-scraper) |

## Quick Setup in n8n

1. Download any JSON file from [`workflows/`](./workflows/).
2. In n8n, open a new workflow and click **Import from File** (or paste the JSON directly onto the canvas).
3. Set `APIFY_TOKEN` in your n8n environment variables (from **Apify Console -> Settings -> Integrations**).
4. Edit the target list inside the **HTTP Request** node (for example, company domains like `stripe.com`, `linear.app`, `ramp.com` or `greenhouse:stripe` in `n8n-ats-hiring-signals.json`).
5. Connect your Slack or Telegram credentials on the final notification node and activate the schedule.

## Featured: Daily ATS Hiring Signals (`n8n-ats-hiring-signals.json`)

The 5-node ATS workflow checks your target companies every morning at 8 AM:

1. **Daily 8 AM Trigger** starts the scheduled run.
2. **Fetch New ATS Jobs** calls `ringtifetch~ats-jobs-scraper` over HTTP with `syncKey: "daily-hiring-signals"` and `onlyNew: true`. Filters (`keywords`, `departments`, `seniorityLevels`, `locations`) run server-side before saving or billing.
3. **Has New Jobs?** stops quietly on days with zero new roles.
4. **Format Hiring Digest** compiles company name, role title, normalized department, seniority, salary range, detected tech stack (80+ tools), and hiring flags (`Leadership`, `AI`, `Enterprise`).
5. **Send Slack Alert** posts one compact digest (swap for Telegram, Discord, HubSpot, or Clay).

### Direct `curl` Example (Company Rollup for Clay / Sheets)

```bash
curl -X POST "https://api.apify.com/v2/acts/ringtifetch~ats-jobs-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "targets": ["stripe.com", "linear.app", "ramp.com"],
    "mode": "companies_summary",
    "includeDescription": false
  }'
```

## More Plain-HTTP Actors

All Actors are maintained at [apify.com/ringtifetch](https://apify.com/ringtifetch).
