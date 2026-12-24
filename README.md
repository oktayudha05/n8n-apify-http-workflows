# Plain-HTTP n8n Workflows for Apify Scrapers

Ready-to-import n8n workflow JSON templates built around lightweight, plain-HTTP Apify Actors (no headless browsers, no residential proxies, no account logins).

The production pipelines below use native n8n **HTTP Bearer Auth** credentials, quiet-day guards (so weekends and empty runs never trigger OpenAI or blank alerts), batched OpenAI strict `json_schema` scoring, deduplicated Google Sheets `appendOrUpdate`, and tiered Slack or Telegram notifications.

## The Actors Behind These Workflows

Each workflow calls one pay-per-event Actor. Small runs cost cents, and every Actor page has a prefilled example input you can run as is.

| Actor | What it returns | Price |
|---|---|---|
| [ATS Jobs & Hiring Signals](https://apify.com/ringtifetch/ats-jobs-scraper) | Jobs, salary, tech stack, hiring signals from 6 ATS platforms | $1.00 / 1,000 jobs |
| [SEC EDGAR & Form D Funding](https://apify.com/ringtifetch/sec-edgar-filings-scraper) | Parsed Form D funding rounds, pooled funds filtered out | $2.50 / 1,000 leads, $0 start fee |
| [Telegram Channel](https://apify.com/ringtifetch/telegram-channel-scraper) | Public channel posts, views, clean Markdown, no login | $0.50 / 1,000 messages |
| [Apple App Store](https://apify.com/ringtifetch/apple-app-store-scraper) | Reviews, ratings, ASO rankings, top charts, 170+ countries | $0.25 / 1,000 reviews |
| [Hacker News](https://apify.com/ringtifetch/hacker-news-scraper) | Stories, comments, brand mentions, Who is Hiring jobs | $0.30 / 1,000 items |

## Production 17-Node AI Pipelines

| Workflow File | What It Does | Apify Actor |
|---|---|---|
| [`workflows/n8n-sec-formd-ai-deal-flow.json`](./workflows/n8n-sec-formd-ai-deal-flow.json) | Daily SEC EDGAR Form D startup funding feed -> OpenAI ICP scoring -> deduplicated Google Sheets CRM -> tiered VIP + Digest Slack alerts (filters ~70% pooled fund noise, $0 actor-start fee) | [SEC EDGAR & Form D Startup Funding Scraper](https://apify.com/ringtifetch/sec-edgar-filings-scraper) |
| [`workflows/n8n-ats-hiring-ai-radar.json`](./workflows/n8n-ats-hiring-ai-radar.json) | Daily new openings and buying signals across Greenhouse, Lever, Ashby, Workable, SmartRecruiters, and Recruitee -> OpenAI intent scoring -> Google Sheets upsert -> tiered Slack alerts | [ATS Jobs & Hiring Signals Scraper](https://apify.com/ringtifetch/ats-jobs-scraper) |
| [`workflows/n8n-telegram-ai-intel-pipeline.json`](./workflows/n8n-telegram-ai-intel-pipeline.json) | Daily public Telegram channel monitor (`t.me/s/<channel>`) -> OpenAI relevance triage -> deduplicated Google Sheets log -> High-Signal + Digest Telegram Bot alerts | [Telegram Channel Scraper](https://apify.com/ringtifetch/telegram-channel-scraper) |

## Lightweight Starter Workflows

| Workflow File | What It Monitors | Apify Actor |
|---|---|---|
| [`workflows/n8n-appstore-negative-reviews.json`](./workflows/n8n-appstore-negative-reviews.json) | Daily 1-star and 2-star Apple App Store reviews across 170+ countries with OpenAI bug triage | [Apple App Store Scraper](https://apify.com/ringtifetch/apple-app-store-scraper) |
| [`workflows/n8n-hn-brand-monitor.json`](./workflows/n8n-hn-brand-monitor.json) | Hacker News brand mentions, comments, and monthly Who is Hiring threads every 4 hours | [Hacker News Scraper](https://apify.com/ringtifetch/hacker-news-scraper) |
| [`workflows/n8n-sec-formd-funding-alerts.json`](./workflows/n8n-sec-formd-funding-alerts.json) | Minimal 5-node SEC Form D funding alerts straight to Slack | [SEC EDGAR & Form D Startup Funding Scraper](https://apify.com/ringtifetch/sec-edgar-filings-scraper) |
| [`workflows/n8n-ats-hiring-signals.json`](./workflows/n8n-ats-hiring-signals.json) | Minimal ATS new-job alerts to Slack | [ATS Jobs & Hiring Signals Scraper](https://apify.com/ringtifetch/ats-jobs-scraper) |
| [`workflows/n8n-telegram-ai-digest.json`](./workflows/n8n-telegram-ai-digest.json) | Minimal Telegram channel bullet digest | [Telegram Channel Scraper](https://apify.com/ringtifetch/telegram-channel-scraper) |

## Quick Setup in n8n

1. Download any JSON file from [`workflows/`](./workflows/) and import it into n8n (**Import from File**).
2. Create an **HTTP Bearer Auth** credential in n8n using your token from **Apify Console -> Settings -> Integrations** and attach it to the HTTP Request node.
3. Connect your OpenAI, Google Sheets, and Slack or Telegram credentials.
4. Edit the first **Config (Set)** node to customize your target companies, channels, filters, and ICP criteria.
5. Run once via **Manual Trigger**, verify the output in Google Sheets, and activate the schedule.

## Maintained Actors

Browse all public plain-HTTP Actors and ready-to-run Example Tasks at [apify.com/ringtifetch](https://apify.com/ringtifetch).
