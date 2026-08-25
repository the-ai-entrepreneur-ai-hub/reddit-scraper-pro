# Reddit Scraper Pro

> Extract posts, comments, user profiles, and subreddit data from Reddit at scale without API keys

[![Try on Apify](https://img.shields.io/badge/Try_on-Apify_Store-00C7B7?style=for-the-badge&logo=apify)](https://apify.com/george.the.developer/reddit-scraper-pro?fpr=bbquoh)
[![GitHub](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/the-ai-entrepreneur-ai-hub/reddit-scraper-pro)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

---

## Overview

Reddit Scraper Pro bypasses Reddit API limitations to extract comprehensive data from any subreddit, user profile, or search query. Get posts with full comment threads, upvote counts, awards, and engagement metrics in structured JSON or CSV format. Built on Crawlee for reliable, scalable scraping with automatic retry handling and proxy rotation.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white) ![Crawlee](https://img.shields.io/badge/Crawlee-00C7B7?style=flat&logo=apify&logoColor=white) ![Cheerio](https://img.shields.io/badge/Cheerio-E88C1F?style=flat&logo=javascript&logoColor=white) ![Apify](https://img.shields.io/badge/Apify_SDK-00C7B7?style=flat&logo=apify&logoColor=white)

---

## Architecture

```mermaid
graph LR
    A["Input: Subreddit URL / Search"] --> B["Crawlee Engine"]
    B --> C["Reddit"]
    C --> D["Data Extraction"]
    D --> E["Clean & Structure"]
    E --> F["Output: JSON/CSV"]

    style A fill:#F5C542,stroke:#D4A017,color:#1a1a2e
    style B fill:#6366f1,stroke:#4338ca,color:#ffffff
    style C fill:#f97316,stroke:#c2410c,color:#ffffff
    style D fill:#8b5cf6,stroke:#6d28d9,color:#ffffff
    style E fill:#06b6d4,stroke:#0891b2,color:#ffffff
    style F fill:#34d399,stroke:#065f46,color:#1a1a2e
```

---

## How It Works

```mermaid
sequenceDiagram
    participant U as User
    participant A as Reddit Scraper Pro
    participant T as Reddit
    participant D as Apify Dataset

    U->>A: Provide input (Subreddit URL / Search)
    A->>A: Validate & configure
    A->>T: Navigate & extract data
    T-->>A: Raw HTML / JSON
    A->>A: Parse, clean & deduplicate
    A->>D: Store structured results
    D-->>U: Download JSON / CSV / Excel
```

**Step-by-step:**

1. **Input Validation** — Your configuration is validated and the scraping session is initialized with optimal proxy settings
2. **Smart Crawling** — Crawlee manages request queues, retries, and proxy rotation automatically for maximum reliability
3. **Data Extraction** — Structured data is parsed from each page using optimized selectors and anti-detection measures
4. **Deduplication** — Results are deduplicated and cleaned to ensure high data quality with no duplicates
5. **Output Delivery** — Clean, structured data is saved to your Apify dataset for download or API access

---

## Input Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `startUrls` | `Array` | Reddit URLs to scrape (subreddits, posts, profiles) |
| `searchQuery` | `String` | Search terms to find relevant posts |
| `maxItems` | `Number` | Maximum posts/comments to extract |
| `includeComments` | `Boolean` | Extract full comment threads |
| `sortBy` | `String` | Sort order: hot, new, top, rising |

### Input Example

```json
{
  "startUrls": [
    "https://www.reddit.com/r/webdev/"
  ],
  "searchQuery": "best scraping tools 2026",
  "maxItems": 100,
  "includeComments": true,
  "sortBy": "top"
}
```

---

## Output Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | `String` | Post title |
| `author` | `String` | Poster username |
| `subreddit` | `String` | Source subreddit |
| `score` | `Number` | Net upvotes |
| `numComments` | `Number` | Total comments |
| `content` | `String` | Full post text |
| `url` | `String` | Direct URL |
| `createdAt` | `String` | ISO timestamp |
| `awards` | `Array` | Awards received |

### Output Example

```json
{
  "title": "What scraping tools are you using in 2026?",
  "author": "dev_enthusiast",
  "subreddit": "webdev",
  "score": 847,
  "numComments": 234,
  "content": "Looking for recommendations on modern web scraping tools...",
  "url": "https://reddit.com/r/webdev/comments/abc123",
  "createdAt": "2026-03-10T14:30:00Z",
  "awards": [
    "Helpful",
    "Gold"
  ]
}
```

---

## Use Cases

- **Market Research** — Monitor brand mentions and sentiment across subreddits for customer perception
- **Competitor Analysis** — Track competitor discussions, complaints, and feature requests from real users
- **Content Strategy** — Discover trending topics and high-engagement content patterns in your niche
- **Lead Generation** — Find users actively seeking solutions your product provides
- **Academic Research** — Collect large-scale social media datasets for NLP studies

---

## Data Flow

```mermaid
flowchart TD
    subgraph Input
        A["Subreddit URL / Search"] --> B[Proxy Configuration]
        B --> C[Max Results & Filters]
    end
    subgraph Processing
        D[Smart Request Queue] --> E[Anti-Bot Handling]
        E --> F[Data Extraction]
        F --> G[Deduplication & Cleaning]
    end
    subgraph Output
        H[JSON Dataset] --> I[CSV Export]
        I --> J[API Access]
    end
    Input --> Processing --> Output

    style A fill:#F5C542,stroke:#D4A017,color:#1a1a2e
    style G fill:#06b6d4,stroke:#0891b2,color:#ffffff
    style J fill:#34d399,stroke:#065f46,color:#1a1a2e
```

---

## Pricing

This actor uses Apify's **Pay-Per-Event** pricing. You only pay for what you use.

| Event | Price | Description |
|-------|-------|-------------|
| `page-scraped` | $0.003 | Per Reddit page loaded and parsed |
| `comment-extracted` | $0.001 | Per comment thread extracted |

> Free tier available on Apify. No credit card required to start.

---

## Getting Started

### Run on Apify Console

1. Go to [Reddit Scraper Pro on Apify Store](https://apify.com/george.the.developer/reddit-scraper-pro?fpr=bbquoh)
2. Click **"Try for free"**
3. Configure your input parameters
4. Click **"Start"** and wait for results
5. Download your data as JSON, CSV, or Excel

### Run via API

```bash
curl -X POST "https://api.apify.com/v2/acts/george.the.developer~reddit-scraper-pro/runs" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -d '{"startUrls":["https://www.reddit.com/r/webdev/"],"searchQuery":"best scraping tools 2026","maxItems":100,"includeComments":true,"sortBy":"top"}'
```

### Run with Python

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("george.the.developer/reddit-scraper-pro").call(
    run_input={
    "startUrls": [
        "https://www.reddit.com/r/webdev/"
    ],
    "searchQuery": "best scraping tools 2026",
    "maxItems": 100,
    "includeComments": true,
    "sortBy": "top"
}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Node.js** | Runtime environment |
| **Crawlee** | Web scraping and crawling framework |
| **Cheerio** | Fast HTML parsing and data extraction |
| **Apify SDK** | Actor lifecycle, storage, and proxy management |

---

## Related Actors

More data extraction tools by [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh):

- [AI Training Data Scraper](https://apify.com/george.the.developer/ai-training-data-scraper?fpr=bbquoh) — Collect structured, clean datasets from the web purpose-built for training machi
- [Influencer Marketing Intel](https://apify.com/george.the.developer/influencer-marketing-intel?fpr=bbquoh) — Discover and analyze social media influencers with engagement metrics, audience 
- [Google Maps Leads & Website Audit](https://apify.com/george.the.developer/google-maps-leads-website-audit?fpr=bbquoh) — Extract business leads from Google Maps with automated website audits for contac
- [App Review Pain Miner](https://apify.com/george.the.developer/app-review-pain-miner?fpr=bbquoh) — Extract and analyze app store reviews to discover user pain points, feature requ
- [TikTok Shop Affiliate Sales Scraper](https://apify.com/george.the.developer/tiktok-shop-affiliate-sales-scraper?fpr=bbquoh) — Extract TikTok Shop products, affiliate commissions, sales volumes, and trending

[View all actors on Apify Store >>>](https://apify.com/george.the.developer?fpr=bbquoh)

---

## Support

- **Apify Store**: [https://apify.com/george.the.developer/reddit-scraper-pro?fpr=bbquoh](https://apify.com/george.the.developer/reddit-scraper-pro?fpr=bbquoh)
- **GitHub Issues**: [Report a bug](https://github.com/the-ai-entrepreneur-ai-hub/reddit-scraper-pro/issues)
- **Author**: [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh)

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

*Built with Crawlee and the Apify SDK by [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh). Star this repo if you find it useful!*
