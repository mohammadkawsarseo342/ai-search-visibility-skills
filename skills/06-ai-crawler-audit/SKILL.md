---
name: ai-crawler-audit
description: Check whether AI crawlers (GPTBot, ClaudeBot, PerplexityBot, Google-Extended and others) can access, read and understand a site's key pages — robots.txt rules, blocking, rendering and indexability — and explain the allow/block trade-off honestly. Use when the user asks "can AI crawlers access my site", "robots.txt for AI", "should I block GPTBot", "AI crawler audit" or why AI tools cannot see their pages.
---

# AI Crawler Audit

## When to use it

When AI tools never cite a site, cite it with stale facts, or
the owner is deciding whether to allow or block AI crawlers.
If crawlers cannot fetch key pages, no content fix matters.
This skill checks access first, then explains the real
trade-off: allowing AI crawlers makes citation possible but
also lets platforms use the content to train or ground answers;
blocking protects content but forfeits AI visibility. That is
the site owner's decision. Your job is accurate information,
not pushing either way.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The site URL and its key pages (home, top services, contact)
- The current `robots.txt` content (fetch `domain/robots.txt`
  or ask the client/developer for it). If you cannot retrieve
  it, mark the check "not checked" — never assume it is open
- Whether a CDN/firewall (Cloudflare etc.) sits in front of
  the site, and who controls it
- The owner's current stance, if any, on AI training vs AI
  search visibility — ask, do not assume

## Exact steps

1. **Read robots.txt as the crawlers see it.** Fetch
   `https://[domain]/robots.txt`. Note rules for the known AI
   user-agents: `GPTBot` and `OAI-SearchBot` (OpenAI),
   `ClaudeBot` and `Claude-SearchBot` (Anthropic),
   `PerplexityBot` (Perplexity), `Google-Extended` (Google AI
   training opt-out; note it does not control Google Search
   or AI Overviews indexing — that is `Googlebot`), `CCBot`
   (Common Crawl), `Bytespider`, `Amazonbot`, `Applebot-
   Extended`. Record exactly what is allowed or disallowed.
2. **Separate training crawlers from search crawlers.** This
   distinction decides the trade-off. Search/grounding
   crawlers (e.g. OAI-SearchBot, Claude-SearchBot,
   PerplexityBot, Googlebot) fetch pages so answers can cite
   them. Training crawlers (e.g. GPTBot, ClaudeBot, CCBot,
   Google-Extended) collect content to train models. An owner
   can allow search visibility while declining training —
   explain both switches separately.
3. **Check for accidental blocks.** Look for blanket
   `User-agent: *` disallows, staging rules left live,
   `noindex` tags on key pages, and login/paywall walls on
   pages meant to be public. Accidental blocks are more
   common than deliberate ones.
4. **Check CDN/firewall rules.** Cloudflare and similar tools
   can block AI bots by default or by a one-click setting,
   regardless of robots.txt. Ask who controls the CDN and
   have them check AI-bot rules. If nobody can check, record
   "CDN rules: not checked" — do not declare the site open.
5. **Check the pages render as text.** Key facts (name, phone,
   services, prices) must exist in HTML text, not only in
   images, sliders or JavaScript that may not execute for
   crawlers. View page source or a text-only rendering and
   confirm the money facts are present.
6. **Check basic indexability.** Key pages return 200, are in
   the sitemap, have unique titles, and are not canonicalised
   to other pages. AI search leans heavily on the same index
   signals as classic search; a page Google cannot index is
   unlikely to be cited anywhere.
7. **Explain the trade-off and let the owner decide.** Present
   three honest options: allow all (maximum AI visibility,
   content may be used for training), allow search crawlers
   only (citable, training declined where platforms honour
   it), block all AI crawlers (content protected, no AI
   visibility). Note robots.txt is a request, not a lock —
   well-behaved crawlers honour it, others may not.
8. **Write the exact robots.txt changes** for the chosen
   option, ready to paste, keeping existing rules for classic
   search engines intact. Show before/after so the owner sees
   precisely what changes.
9. **Verify after deployment.** Re-fetch robots.txt, confirm
   the new rules are live, and re-test audit prompts after a
   reasonable lag (Skill 10). Record dates; crawler behaviour
   changes take time to show in answers.

## Output

- `work/<client>-ai-crawler-audit.md` — current rules per AI
  crawler, accidental blocks found, render/indexability checks,
  each marked checked or "not checked"
- A plain-language trade-off summary with the three options
- Paste-ready robots.txt before/after for the owner's choice

## Quality bar

- Crawler names and purposes are accurate; training vs search
  crawlers are never blurred together.
- Google-Extended is never described as controlling Google
  Search/AI Overviews — that misunderstanding is common and
  costly.
- Nothing is declared "open" or "blocked" without evidence;
  unviewable layers (CDN) say "not checked".
- The allow/block decision is the owner's, made with the
  trade-off explained — never pushed.
- No promise that allowing crawlers produces citations; it
  only removes an access barrier.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| robots.txt allows all, AI still never cites | Access is not the blocker. Move to content/entity causes (02, 04, 09) and check CDN rules before concluding. |
| Owner blocked everything after reading a headline | Explain the training/search split; offer the middle option (search crawlers allowed) with exact rules. |
| Cloudflare blocking bots silently | Owner checks CDN AI-bot settings; align them with the robots.txt decision so the two layers agree. |
| Key facts only in images/JavaScript | Move facts into HTML text (Skill 02). Crawlers cannot cite what they cannot read. |
| Staging noindex left on live site | Remove it, verify key pages index, then re-test. Record the fix date for the tracker. |
