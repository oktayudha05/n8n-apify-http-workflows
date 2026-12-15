# Plain-HTTP n8n Workflows for Apify Scrapers

Ready-to-import n8n workflow JSON templates built around lightweight, plain-HTTP Apify Actors (no Playwright browsers, no residential proxies, no account logins).

Each workflow uses incremental sync cursors or date cutoffs so scheduled runs avoid re-processing old records and easily stay inside Apify's free $5/month tier for light monitoring.

## Included Workflows

| Workflow File | What It Monitors | Apify Actor |
|---|---|---|
| [`workflows/n8n-podcast-outreach-leads.json`](./workflows/n8n-podcast-outreach-leads.json) | Weekly verified podcast host emails, social links, release cadence, and hosting provider from active Apple Podcasts + multi-host RSS XML (`onlyWithEmail: true`, `onlyActive: true`, pre-RSS `syncKey`, zero start fee) | [Active Podcast Contact Finder](https://apify.com/ringtifetch/active-podcast-contact-finder) |
| [`workflows/n8n-sec-formd-funding-alerts.json`](./workflows/n8n-sec-formd-funding-alerts.json) | Daily newly funded US startups from official **SEC EDGAR Form D** XML filings (filters ~70% pooled fund noise, pre-XML `syncKey` + `onlyNew: true`, zero start fee) | [SEC EDGAR & Form D Startup Funding Scraper](https://apify.com/ringtifetch/sec-edgar-filings-scraper) |
| [`workflows/n8n-ats-hiring-signals.json`](./workflows/n8n-ats-hiring-signals.json) | Daily new job openings, salaries, tech stack, and hiring signals across **Greenhouse, Lever (US/EU), Ashby, Workable, SmartRecruiters, and Recruitee** using stateful `syncKey` + `onlyNew: true` | [ATS Jobs & Hiring Signals Scraper](https://apify.com/ringtifetch/ats-jobs-scraper) |
| [`workflows/n8n-appstore-negative-reviews.json`](./workflows/n8n-appstore-negative-reviews.json) | Daily 1-star and 2-star Apple App Store reviews across 170+ countries with OpenAI bug triage | [Apple App Store Scraper](https://apify.com/ringtifetch/apple-app-store-scraper) |
| [`workflows/n8n-hn-brand-monitor.json`](./workflows/n8n-hn-brand-monitor.json) | Hacker News brand mentions, comments, and Who is Hiring threads every 4 hours | [Hacker News Scraper](https://apify.com/ringtifetch/hacker-news-scraper) |
| [`workflows/n8n-telegram-ai-digest.json`](./workflows/n8n-telegram-ai-digest.json) | Public Telegram channels (`t.me/s/<channel>`) into an AI bullet digest without MTProto/phone login | [Telegram Channel Scraper](https://apify.com/ringtifetch/telegram-channel-scraper) |

## Quick Setup in n8n

1. Download any JSON file from [`workflows/`](./workflows/).
2. In n8n, open a new workflow and click **Import from File** (or paste the JSON directly onto the canvas).
3. Set `APIFY_TOKEN` in your n8n environment variables (from **Apify Console -> Settings -> Integrations**).
4. Adjust the keywords, filters, or target list inside the **HTTP Request** node.
5. Connect your Slack or Telegram credentials on the final notification node and activate the schedule.

## More Plain-HTTP Actors

All Actors are maintained at [apify.com/ringtifetch](https://apify.com/ringtifetch).
