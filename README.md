# Hi, I'm Hui Xiao 👋

Senior software engineer focused on **data acquisition and data platforms**: large-scale web crawling, ingestion pipelines, multilingual data cleaning, and LLM-powered data workflows. Based in Connecticut (NYC area).

## What I've built

**Large-scale web data acquisition platform** (9 years, production)
- Owned an ingestion platform collecting news and web content from roughly 100,000–200,000 external sites through 7,000+ production crawlers
- Python crawlers from plain HTTP to Playwright browser automation, with proxies, per-site crawl frequency control, retries, and anti-bot/WAF handling
- Monitoring with database markers (crawl start/finish, article counts, 403 trends, encoding issues) and SMS/email alerts; crawling and ingestion monitored separately
- API ingestion of customer XML, text, and news feeds converted to JSON, with automatic fixes for missing dates and garbled encodings
- A roughly 10-billion-token multilingual cleaning process
- LLMs in production: crawl-difficulty assessment for new sources and structured metadata generation

📐 **Architecture write-up:** [Building a large-scale web crawler: three hard problems](ARCHITECTURE.md)

**Insight-X** — cross-lingual monitoring and analysis platform
- Collects and normalizes economic and financial web discussions
- RAG-style retrieval: chunking, multilingual `bge-m3` embeddings, Qdrant/pgvector, hybrid BM25 (Meilisearch) + vector search merged with Reciprocal Rank Fusion
- LLM summarization and email/SMS/webhook alerts

## Tech

Python · Playwright · FastAPI · Docker · PostgreSQL · MySQL · Valkey (Redis-compatible) · Linux · LLM APIs · Qdrant · pgvector · Meilisearch

> Most of my work is in private repositories. Happy to walk through architecture and code in an interview.

## Contact

- LinkedIn: [hui-xiao](https://www.linkedin.com/in/hui-xiao-bb83791b7/)
- Email: hxiaolife@gmail.com
