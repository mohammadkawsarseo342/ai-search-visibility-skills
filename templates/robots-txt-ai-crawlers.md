# robots.txt for AI Crawlers — Three Owner Choices

Copy-paste snippets for the three choices a site owner can
make about AI crawlers. This is the owner's decision, not a
ranking trick: each option has a real trade-off, explained
below. Read the warnings first — a careless robots.txt edit
can hurt normal Google/Bing search, which still sends most
customers.

## Before you touch anything

1. Open `https://[your-domain]/robots.txt` and read what is
   already there. Merge these rules into the existing file.
   Never replace the whole file blindly.
2. Do not delete or change existing rules for `Googlebot`
   or `Bingbot`, and keep any `Sitemap:` line. Google AI
   Overviews are fed by Googlebot, not by the AI crawlers
   below — blocking Googlebot removes the site from Google
   Search entirely.
3. After publishing, reload `/robots.txt` to confirm the
   live file, then test key pages in Google Search Console
   (URL Inspection) to confirm Googlebot is still allowed.

## Know the crawlers

Training crawlers collect content to train AI models.
Search crawlers index pages so AI answers can cite them.
User fetchers load a page because a person asked the AI to
look at it. The names that matter:

| User-agent | Who | Type |
| --- | --- | --- |
| `GPTBot` | OpenAI | Training |
| `OAI-SearchBot` | OpenAI | Search (ChatGPT search) |
| `ChatGPT-User` | OpenAI | User-triggered fetch |
| `ClaudeBot` | Anthropic | Training |
| `Claude-SearchBot` | Anthropic | Search |
| `Claude-User` | Anthropic | User-triggered fetch |
| `PerplexityBot` | Perplexity | Search/indexing |
| `Perplexity-User` | Perplexity | User-triggered fetch |
| `Google-Extended` | Google | Gemini training/grounding control only — does not affect Google Search or AI Overviews |
| `CCBot` | Common Crawl | Dataset used for training |
| `Bytespider` | ByteDance | Training/data collection |
| `Amazonbot` | Amazon | Service improvement/AI |
| `Applebot-Extended` | Apple | Apple Intelligence training opt-out — separate from `Applebot` (Siri/Spotlight search) |
| `meta-externalagent` | Meta | AI training |

## Option A — Allow AI search and training crawlers

Default state: if robots.txt says nothing about these
agents, they are allowed. Most local businesses that want
AI visibility choose this and add nothing. The explicit
version below only documents the choice:

```text
# AI crawlers: allowed (search + training)
User-agent: GPTBot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Claude-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /
```

Trade-off: maximum chance of being found and cited in AI
answers. Your public content may also be used to train AI
models. For a local service business whose pages are
marketing, that is usually an acceptable — often intended —
exchange.

## Option B — Allow AI search, block training

Stay citable in ChatGPT search, Claude search and
Perplexity, but opt out of model training where the
platforms offer a separate switch:

```text
# AI training crawlers: blocked
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: Bytespider
Disallow: /

User-agent: Amazonbot
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: meta-externalagent
Disallow: /

# AI search crawlers: allowed
User-agent: OAI-SearchBot
Allow: /

User-agent: Claude-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /
```

Trade-off: keeps the citation path open while declining
training use. Limits, honestly: `Google-Extended` does not
control AI Overviews (Googlebot does), and content cited
in an answer is still read by the search crawler. This is
an opt-out signal, not a guarantee about every dataset.

## Option C — Block AI crawlers

```text
# AI crawlers: blocked
User-agent: GPTBot
Disallow: /

User-agent: OAI-SearchBot
Disallow: /

User-agent: ChatGPT-User
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: PerplexityBot
Disallow: /

User-agent: Perplexity-User
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: Bytespider
Disallow: /

User-agent: Amazonbot
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: meta-externalagent
Disallow: /
```

Trade-off, plainly: blocking the search crawlers
(`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`)
removes the business from those AI answers — competitors
who allow them get named instead. Choose this only when
the owner genuinely does not want AI presence, and say
that consequence out loud before publishing. It does not
remove the site from Google AI Overviews; only Googlebot
controls and snippet settings affect those, and blocking
Googlebot would also kill normal Google Search.

## Honest warnings

- robots.txt is a request, not a lock. Well-behaved
  crawlers honor it; not every scraper does. Anything
  truly private belongs behind a login, not in robots.txt.
- User-triggered fetchers (`ChatGPT-User`, `Claude-User`,
  `Perplexity-User`) load pages because a person asked.
  Platforms treat these differently from automated
  crawling, so a Disallow may not stop a user-requested
  fetch. Do not promise a client otherwise.
- Do not block `Applebot` itself unless you also want out
  of Siri/Spotlight suggestions; `Applebot-Extended` is
  the training opt-out.
- One `User-agent` group per agent, blank line between
  groups, paths starting with `/`. A typo in an agent name
  means the rule silently does nothing — copy names from
  the table above, do not retype them from memory.
- Re-check after any site migration, theme change or SEO
  plugin update; robots.txt edits get overwritten quietly.
  Skill 06 (AI Crawler Audit) is the re-check routine.
