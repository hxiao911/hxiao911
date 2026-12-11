# Building a large-scale web crawler: three hard problems

For about nine years I owned a news and web data acquisition platform that collected content from roughly **100,000–200,000 sites** through **7,000+ production crawlers**. The code is private, so this page describes the architecture and the three problems that took the most iteration.

## Architecture at a glance

```mermaid
flowchart LR
    REG[("Precrawl<br/>+ per-site rules<br/>MySQL")] --> SCH["Scheduler<br/>one process per site"]
    SCH --> HTTP["HTTP crawler<br/>browser-like TLS, proxies"]
    SCH --> BRW["Browser crawler<br/>Playwright + pooled Chrome"]
    HTTP --> DISC["URL discovery<br/>+ scoring"]
    BRW --> DISC
    DISC --> DD{"Seen before?<br/>Valkey + MySQL"}
    DD -- new --> EXT["Article extraction<br/>+ noise cleaning"]
    DD -- seen --> DROP(["skip"])
    EXT --> STG["JSON staging"]
    STG --> ING["Ingestion workers<br/>structured rows"]
    ING --> OUT[("Article store")]
    LLM["LLM: onboarding difficulty<br/>+ metadata"] -.-> REG
    LLM -.-> ING
    SCH -.-> MON["Monitoring<br/>status markers + alerts"]
    ING -.-> MON
```

## 1. URL deduplication at scale

Every discovered URL needs a fast answer to "have I stored this already?", across thousands of crawlers and billions of URL records. I compared several approaches, from single-database management to text-file based management, and settled on a roughly 100 GB in-memory URL lookup in Valkey (Redis-compatible), keyed by URL MD5, with MySQL as the durable store. When concurrent crawlers saturated a single endpoint, I reproduced it under load testing and put a Predixy proxy in front to pool connections. The tradeoff is RAM and a second system to keep in sync with the database.

## 2. Identifying article links with weights

Most links on a news site are not articles: section fronts, tag pages, search, ads. Crawling them all wastes requests and pollutes the data, while skipping too aggressively misses stories. I combined URL-shape checks (date paths, numeric IDs, article-style slugs) with weighted scoring: article-like signals raise a link's score, and listing, ad or tracking hints lower it. The score sets crawl order, so the most article-like links are fetched first and links are not silently dropped. Per-site boosts and penalties, plus a page-level article-versus-listing check after extraction, handle sites that break the general pattern. The tradeoff is some wasted fetches in exchange for fewer missed articles.

## 3. Cleaning noise out of content

Navigation, cookie banners, related-story widgets and ads sit in the same HTML as the article. A shared configuration covers most sites: it strips non-content elements, tries a ranked list of common article-body containers, compares several extraction strategies, and drops short, link-heavy or boilerplate blocks. Per-site configurations handle the exceptions with their own path rules, ad-blocking and listing exceptions. The tradeoff is keeping the shared rules broad enough for fast onboarding without bending them to fit one difficult site.

## Fetching, monitoring and LLMs

- **Fetching:** most sites use an HTTP client with a browser-like TLS identity; JavaScript-heavy sites use Playwright with pooled Chrome. Politeness and resilience come from per-host delays with jitter, per-host page budgets, bounded retries and backoff on bot challenges.
- **Monitoring:** crawling and ingestion are monitored separately through database markers (crawl start and completion, article counts, URL-finding status, encoding issues), with SMS and email alerts.
- **LLMs:** an LLM assesses how hard a new source is to crawl before it goes into production, and LLMs generate structured metadata for ingested articles.

---

*Happy to walk through the architecture and code in an interview.*
