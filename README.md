# Blog Post Automation

An automated blogging system that researches trending topics, writes detailed
articles, adds relevant photos, audits quality and copyright, publishes to
Blogger on a schedule, and submits every post to search engines — fully
hands-free, 24 hours a day.

> **Live demo:** [LiveTrendInfo](https://livetrendinfo.blogspot.com) runs
> entirely on this automation. Every post there is researched, written,
> illustrated, audited, published and index-submitted by the system.

## How it works

```
Trend / Source selection
        ↓
Topic chosen (banned topics filtered out)
        ↓
Article writing (detailed, paragraph style)
        ↓
Relevant photos per section (layout + text wrap)
        ↓
Second-language mirror (exact, with photos)
        ↓
SEO (title, description, slug, labels, internal links)
        ↓
Quality + copyright audit (hard gate — fail = no publish)
        ↓
Queue → Publish to Blogger at the scheduled slot
        ↓
Search engine indexing submit (auto) + index tracking
```

## Features

- **Automatic posting** — a new post every 30–40 minutes, category by
  category in a cycle, around the clock
- **Trend-based topics** — Bangladesh trends first, foreign topics in a set
  time window, always original writing with source credit, never copied
- **Bilingual posts** — Bangla primary with an exact English mirror of every
  post, same structure and photos
- **Smart photos** — topic-relevant image per section, generated or
  licence-free, uploaded to the blog's own hosting, with SEO alt text
- **Quality gate** — copyright check, banned-topic filter (religion,
  politics), duplicate detection, photo relevance, source check and SEO
  score must all pass before a post can publish
- **Auto indexing** — every published URL is automatically submitted to
  Bing / Yahoo / DuckDuckGo, with per-post **Indexed / Not yet** tracking,
  automatic retry and resubmission until indexed
- **Job circulars** — a daily combined circular post from verified official
  sources, each circular linked to its official notice
- **Multi-website, multi-user** — connect any Blogger website with its own
  rules, language, timing and command box; each account is fully isolated
- **API fallback** — multiple free AI/photo/trend APIs per account with
  priority order; if one hits its limit, the next takes over automatically
- **Ads inside posts** — ad units placed by size and position, only inside
  articles
- **Self-recovery** — draft/queue never stall, failed steps retry on the
  next cycle, login tokens refresh automatically

## Tech stack

- **Cloudflare Workers** — the automation engine and web dashboard
- **Supabase (PostgreSQL)** — accounts, profiles, posts, queue, indexing
- **Blogger API** — publishing
- **Bing Webmaster API** — automatic index submission and tracking
- **Free AI APIs** — writing and photo generation with fallback
- **Google Search Console** — sitemap and indexing monitoring

## Demo

**[LiveTrendInfo — livetrendinfo.blogspot.com](https://livetrendinfo.blogspot.com)**

A mixed-topic informative news portal (Bangla + English) powered end-to-end
by this system: trend selection, writing, photos, audit, publishing and
indexing all happen automatically.

## Get access / Contact

Want this automation for your own Blogger website? Access is available on
request.

**Developer:** [Md Tayhid Hasan](https://tayhidofficial.github.io/) —
portfolio and contact details are on the portfolio site.

---

*This repository is a showcase. The production system source code is
private.*
