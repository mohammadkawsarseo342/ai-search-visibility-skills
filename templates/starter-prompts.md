# Starter Prompts — Copy, Paste, Get Good Output

Weak prompt = weak output. "Check my AI visibility" gives you a
generic answer. The prompts below force good output: they make
Claude read `business.json` first, refuse to invent facts, mark
unknowns "not checked", and follow each skill's output format.

**How to use:** copy one prompt, replace the `[bracket]` blanks
with your client's real details, paste it into Claude (with the
skill installed or pasted, and `business.json` attached or in
the project). One skill at a time.

Every prompt below assumes this rule, stated inside each one so
it works even on its own: *facts come from `business.json` or
the page I give you — never invent a name, price, hour, rating,
score or result; anything you cannot verify, mark "not checked"
or `[NEEDS]`.*

---

## 1. AI Visibility Audit (skill 01)

```text
Use the ai-visibility-audit skill for [business name] in [city].
Website: [website URL]
First read business.json and list the facts you found. Do not
invent anything that is not in that file.
Build a prompt list of 10 questions a real customer would ask
ChatGPT, Google AI Overviews and Perplexity about [main service]
in [city]. Use templates/prompt-list-starter.md as a starting
point if it helps.
I will run each prompt by hand — you cannot query those tools
live, so do not pretend you did. Give me: (1) the frozen prompt
list with intent labels, (2) exact recording instructions
(date, platform, prompt, mentioned yes/no, cited URL,
competitors named), (3) a blank results table I can fill in.
Mark everything not yet tested as "not checked".
```

## 2. GEO Content Optimizer (skill 02)

```text
Use the geo-content-optimizer skill to rewrite this page for
[business name] in [city]: [page URL or paste the page text]
First read business.json. Every fact in your rewrite — name,
city, phone, services, prices, hours — must come from
business.json or the page itself. If a fact is missing, write
[NEEDS] instead of guessing.
Rewrite rules: direct answer in the first 2 lines, headings
written as real customer questions, short extractable facts,
no filler phrases, one clear call to action with the real
phone number.
Output: (1) the rewritten page, (2) a short list of what you
changed and why, (3) every [NEEDS] item collected at the end
so I can ask the client.
```

## 3. AI Citation Analyzer (skill 03)

```text
Use the ai-citation-analyzer skill on this page:
[page URL or paste the page text]
Business: [business name], [city]. First read business.json.
Check the page against what AI tools tend to cite: direct
answer up front, clear facts with sources, named author or
business, fresh date, question headings, unambiguous entity
(name, city, service), structured data present.
Output a checklist table: condition | met / missing /
not checked | evidence from the page | exact fix.
Do not give a citation probability, score or percentage —
nobody can know that. End with the 3 highest-impact fixes
in order.
```

## 4. Entity Optimization (skill 04)

```text
Use the entity-optimization skill for [business name] in [city].
First read business.json and state the one correct version of:
business name, address, phone, category, hours, website.
Then compare it against every profile URL I give you:
Google Business Profile: [URL]
Facebook: [URL]  Instagram: [URL]  Yelp: [URL]  Other: [URLs]
Output: (1) a table of every mismatch you can see from what I
provided, (2) the exact corrected text for each profile,
(3) a sameAs URL list ready for schema, (4) anything you
could not check marked "not checked" — do not claim you
visited a page you were not given.
Use templates/entity-checklist.md as the checklist.
```

## 5. Schema Markup Builder (skill 05)

```text
Use the schema-markup-builder skill for [business name].
Page: [page URL]  Page type: [service / FAQ / location / home]
First read business.json. Build JSON-LD using ONLY facts from
business.json and facts visible on the page. Never add
aggregateRating, reviews, prices or opening hours unless they
are real and visible on the page.
Follow templates/schema-examples.md.
Output: (1) the complete JSON-LD block ready to paste,
(2) a list of every value and where it came from
(business.json field or page section), (3) any field you left
out because the fact was missing, marked [NEEDS],
(4) validation steps (Google Rich Results Test and
Schema.org validator) and what a pass looks like.
```

## 6. AI Crawler Audit (skill 06)

```text
Use the ai-crawler-audit skill for [website URL].
Here is the current robots.txt: [paste it, or say "fetch it"
only if you actually can]
Tell me, for each major AI crawler (GPTBot, OAI-SearchBot,
ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User,
PerplexityBot, Perplexity-User, Google-Extended, CCBot):
allowed, blocked, or not mentioned — and whether it is a
training crawler, a search crawler, or user-triggered.
Explain the trade-off of each choice in plain words, including
that blocking a search crawler removes the business from that
tool's answers. Then give me the exact robots.txt lines for
the option I choose from templates/robots-txt-ai-crawlers.md,
merged into the existing file without touching Googlebot or
Bingbot rules. Do not claim you tested the live site unless
you did — mark that "not checked".
```

## 7. Topical Authority Builder (skill 07)

```text
Use the topical-authority-builder skill for [business name]
in [city]. Main services: [service 1, service 2, service 3]
First read business.json. Build topic clusters around the
money services using questions real customers ask — cost,
how it works, who it is for, who should skip it, aftercare,
comparisons, local questions.
Output: (1) cluster map (pillar page + supporting pages),
(2) for each page: working title, the exact customer question
it answers, which existing page it links to, (3) a publishing
order for the next 8 weeks, quality over volume.
Do not invent search volumes or traffic numbers. If you do
not know demand, say "not checked" and base the order on
customer value instead.
```

## 8. Competitor AI Visibility Analysis (skill 08)

```text
Use the competitor-ai-visibility-analysis skill.
My business: [business name], [city]. First read business.json.
Competitors the client named: [competitor 1, competitor 2,
competitor 3]
Use the same frozen prompt list from my audit:
[paste prompt list, or say "build one from
templates/prompt-list-starter.md"]
I will run the prompts by hand on ChatGPT, Google AI
Overviews and Perplexity and paste the results back. Do not
invent mentions or citations for any business.
Once I paste results, output: (1) mention/citation counts with
denominators (e.g. mentioned in 4 of 30 answers), per
platform, with test dates, (2) which competitor pages get
cited and what those pages do better, (3) gaps split into
"fixable by us" vs "structural", (4) the next 3 actions.
No visibility score, no percentage without a denominator.
```

## 9. AI Search Content Auditor (skill 09)

```text
Use the ai-search-content-auditor skill on these pages:
[page URL 1] [page URL 2] [page URL 3]
Business: [business name], [city]. First read business.json.
Audit each page for: coverage (does it fully answer the
customer question?), facts (real, specific, sourced — or
vague?), structure (direct answer first, question headings),
entity clarity (name, city, service unambiguous), duplication
with other pages, internal linking.
Output per page: pass/fail per check with one line of evidence,
then fixes in priority order. Quote the weak sentence when you
flag filler. Do not rewrite yet — audit first.
Anything you cannot see from what I gave you: "not checked".
```

## 10. AI Visibility Tracker (skill 10)

```text
Use the ai-visibility-tracker skill for [business name].
Here is my frozen prompt list: [paste it]
Here are this month's manual test results: [paste the filled
table from templates/ai-visibility-tracker.md]
Here are last month's results, if any: [paste, or "none yet"]
Summarise honestly: mentioned X of Y, cited X of Y, per
platform, with test dates. Compare with last month only if
the prompt list and platforms were identical — if anything
changed, say the rounds are not comparable.
Do not turn this into a score. Do not claim a fix caused a
change unless the evidence is direct; AI answers change on
their own. End with: what improved, what got worse, what to
do next month, next re-test date.
```

---

## Follow-up prompts (use after any output)

**Make it shorter**

```text
Same content, half the length. Keep every fact, number, date
and [NEEDS] / "not checked" marker. Cut filler and repetition
only. Do not add anything new.
```

**Show me only what is missing**

```text
List only what is missing, wrong, or unverified in that
output: missing facts ([NEEDS]), anything marked "not
checked", any claim without a source, any section that is
generic. One line each, in priority order. Nothing else.
```

**Turn this into a client report**

```text
Turn that output into a client report using
templates/audit-report-template.md. Plain words a business
owner understands. Keep every number exactly as recorded,
with dates, platforms and denominators. Keep the honest
limits paragraph. No new claims, no guarantees, no scores.
```
