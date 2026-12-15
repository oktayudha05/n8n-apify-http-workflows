# Plain-HTTP n8n Workflows for Apify Scrapers

Ready-to-import n8n workflow JSON templates built around lightweight, plain-HTTP Apify Actors (no Playwright browsers, no residential proxies, no account logins).

Each workflow uses incremental sync cursors or date cutoffs so scheduled runs avoid re-processing old records and easily stay inside Apify's free $5/month tier for light monitoring.

## Included Workflows

| Workflow File | What It Monitors | Apify Actor |
|---|---|---|
| [`workflows/n8n-sec-formd-funding-alerts.json`](./workflows/n8n-sec-formd-funding-alerts.json) | Daily newly funded US startups from official **SEC EDGAR Form D** XML filings (filters ~70% pooled fund noise, pre-XML `syncKey` + `onlyNew: true`, zero actor-start fee) | [SEC EDGAR & Form D Startup Funding Scraper](https://apify.com/ringtifetch/sec-edgar-filings-scraper) |
| [`workflows/n8n-ats-hiring-signals.json`](./workflows/n8n-ats-hiring-signals.json) | Daily new job openings, salaries, tech stack & hiring signals across **Greenhouse, Lever (US/EU), Ashby, Workable, SmartRecruiters, and Recruitee** using stateful `syncKey` + `onlyNew: true` | [ATS Jobs & Hiring Signals Scraper](https://apify.com/ringtifetch/ats-jobs-scraper) |
| [`workflows/n8n-appstore-negative-reviews.json`](./workflows/n8n-appstore-negative-reviews.json) | Daily 1-star and 2-star Apple App Store reviews across 170+ countries with OpenAI bug triage | [Apple App Store Scraper](https://apify.com/ringtifetch/apple-app-store-scraper) |
| [`workflows/n8n-hn-brand-monitor.json`](./workflows/n8n-hn-brand-monitor.json) | Hacker News brand mentions, comments, and Who is Hiring threads every 4 hours | [Hacker News Scraper](https://apify.com/ringtifetch/hacker-news-scraper) |
| [`workflows/n8n-telegram-ai-digest.json`](./workflows/n8n-telegram-ai-digest.json) | Public Telegram channels (`t.me/s/<channel>`) into an AI bullet digest without MTProto/phone login | [Telegram Channel Scraper](https://apify.com/ringtifetch/telegram-channel-scraper) |

## Quick Setup in n8n

1. Download any JSON file from [`workflows/`](./workflows/).
2. In n8n, open a new workflow and click **Import from File** (or paste the JSON directly onto the canvas).
3. Set `APIFY_TOKEN` in your n8n environment variables (from **Apify Console -> Settings -> Integrations**).
4. Adjust the filters or target list inside the **HTTP Request** node.
5. Connect your Slack or Telegram credentials on the final notification node and activate the schedule.

## Featured Combo: Funding Signals + Hiring Signals for B2B Outbound

Pair these two plain-HTTP workflows to spot high-intent US startups before they hit Crunchbase or LinkedIn:

1. **Daily SEC Form D Startup Funding Alerts (`n8n-sec-formd-funding-alerts.json`)**: pulls newly filed Form D rounds from official SEC EDGAR XML, drops ~70% hedge/PE/VC fund noise, extracts amount sold, offering size, industry, location, and executive names, and skips already-seen filings before XML fetch (`syncKey` + `onlyNew: true`). Zero actor-start fee means weekend 0-result runs cost `$0`.
2. **Daily ATS Hiring Signals (`n8n-ats-hiring-signals.json`)**: monitors Greenhouse, Lever, Ashby, Workable, SmartRecruiters, and Recruitee boards for leadership hires, salaries, and 80+ tech-stack keywords.

### Direct `curl` Example (SEC Form D Startup Funding Leads)

```bash
curl -X POST "https://api.apify.com/v2/acts/ringtifetch~sec-edgar-filings-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "formD",
    "lastNDays": 3,
    "maxItems": 20,
    "excludePooledInvestmentFunds": true,
    "includeAmendments": false,
    "minAmountSoldUsd": 500000,
    "syncKey": "daily-form-d-funding",
    "onlyNew": true
  }'
```

## More Plain-HTTP Actors

All Actors are maintained at [apify.com/ringtifetch](https://apify.com/ringtifetch).
