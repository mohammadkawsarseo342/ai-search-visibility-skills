# 10 Claude Skills for AI Search Visibility

Optimize for ChatGPT, Google AI Overviews & Perplexity.

Save a skill once. Use it again for every client site — MedSpa,
roofing, landscaping, or any local service business.

AI answers are earned, not tricked. ChatGPT, Google AI Overviews
and Perplexity cite pages that are clear, trustworthy and easy to
understand — real facts, real expertise, clean structure. These
skills help you find where your brand is missing from AI answers
and fix the content, entity signals and technical access behind
it. No skill here can query ChatGPT or Perplexity live, and none
of them guarantees a citation. Anyone who promises that is
guessing.

This repo is the 10 skills from the Facebook post
"10 Claude Skills for AI Search Visibility".

## The 10 skills

| # | Skill | What it does |
| --- | --- | --- |
| 1 | `ai-visibility-audit` | Identifies where your brand or content is missing in AI search results |
| 2 | `geo-content-optimizer` | Improves content structure, coverage and clarity for AI-generated answers |
| 3 | `ai-citation-analyzer` | Checks if your content is likely to be cited by AI tools like ChatGPT and Perplexity |
| 4 | `entity-optimization` | Strengthens your brand, topic and related entities for better AI understanding |
| 5 | `schema-markup-builder` | Creates relevant structured data to help AI tools understand your content |
| 6 | `ai-crawler-audit` | Checks if AI crawlers can easily access, read and understand your key pages |
| 7 | `topical-authority-builder` | Builds topic clusters and content depth to establish expertise in your niche |
| 8 | `competitor-ai-visibility-analysis` | Compares your brand's AI presence with key competitors and finds gaps |
| 9 | `ai-search-content-auditor` | Finds content quality, structure and relevance gaps that limit AI visibility |
| 10 | `ai-visibility-tracker` | Monitors brand mentions and citations across AI search platforms over time |

## How to use

New here? Read `examples/ai-visibility-audit-example.md`
once to see the full workflow before starting. Not sure
which prompts to test? Start from
`templates/prompt-list-starter.md`. Beginners: follow the
30-day plan in `WORKFLOW.md` and copy your prompts from
`templates/starter-prompts.md` — weak prompt, weak output.

### 1. Copy the business info template

For each client, copy `templates/business.json` to
`work/<client>-business.json` and fill it in from the client's
website — name, address, phone, services, cities served.
Never invent these. Every skill reads that file first.

### 2. Install the skills

**Claude Code / Muse:**
```bash
cp -r skills/* ~/.claude/skills/
# or, for this project only:
cp -r skills/* .claude/skills/
```

**Claude.ai (Project):**
Create a Project for the client, paste the skill text into the
project instructions (or upload the SKILL.md files as project
knowledge), and add the client's `business.json` too.

**Muse (custom skills):**
Copy a skill folder into your custom-skills folder and use it
the same way as any other skill.

### 3. Use them in this order

1. AI Visibility Audit (01) — where is the brand missing?
   Test real prompts by hand and record what you actually see.
2. AI Crawler Audit (06) — can AI crawlers even read the site?
3. AI Search Content Auditor (09) — which pages are too weak
   or unclear to be cited?
4. GEO Content Optimizer (02) — rewrite key pages so AI tools
   can extract clear, complete answers.
5. AI Citation Analyzer (03) — check each key page against
   what gets cited: direct answers, facts, sources, freshness.
6. Entity Optimization (04) — make the brand, services and
   location unambiguous everywhere.
7. Schema Markup Builder (05) — structured data from real
   facts only.
8. Topical Authority Builder (07) — clusters and depth around
   the money services.
9. Competitor AI Visibility Analysis (08) — who gets named
   instead of you, and why?
10. AI Visibility Tracker (10) — re-test the same prompts
    monthly and record the change honestly.

## Rules every skill follows

- **Real data only.** No invented AI visibility scores,
  citation rates, mention counts, rankings, traffic or results.
  If it was not actually tested, it says "not checked".
- **No citation promises.** Being clear, trustworthy and
  well-structured makes a page eligible to be cited. It does
  not guarantee ChatGPT, Google AI Overviews or Perplexity
  will cite it.
- **Manual testing, recorded honestly.** These skills cannot
  query AI tools live. They give you the exact prompts to run
  by hand and a sheet to record date, platform, prompt,
  mentioned yes/no, cited URL and competitors named — only
  what you actually saw.
- **Business facts come from the client.** Name, city,
  services, prices and hours are copied from `business.json`,
  never invented — including inside schema markup. Never ask
  for a password in chat.
- **No fake claims.** Never invent a rating, a review, a
  result or a testimonial to look more citable. AI tools and
  customers both punish that.

## Repo layout

```text
ai-search-visibility-skills/
  README.md
  LICENSE
  WORKFLOW.md                30-day plan using all 10 skills
  GLOSSARY.md                Plain-English term meanings
  examples/
    ai-visibility-audit-example.md   Full worked example
    geo-rewrite-example.md           Before/after page rewrite
  templates/
    business.json            Fill in once per client
    business-example.json    Sample, filled in — copy the format
    ai-visibility-tracker.md Manual prompt-testing sheet
    prompt-list-starter.md   Starter prompts by business type
    robots-txt-ai-crawlers.md AI crawler robots.txt choices
    schema-examples.md       Copy-paste JSON-LD examples
    entity-checklist.md      NAP consistency checklist
    starter-prompts.md       Copy-paste prompt per skill
    output-quality-checklist.md Check output before sending
    client-intake.md         Facts to collect from the client
    audit-report-template.md Client report format
  skills/
    01-ai-visibility-audit/SKILL.md
    02-geo-content-optimizer/SKILL.md
    03-ai-citation-analyzer/SKILL.md
    04-entity-optimization/SKILL.md
    05-schema-markup-builder/SKILL.md
    06-ai-crawler-audit/SKILL.md
    07-topical-authority-builder/SKILL.md
    08-competitor-ai-visibility-analysis/SKILL.md
    09-ai-search-content-auditor/SKILL.md
    10-ai-visibility-tracker/SKILL.md
```

## FAQ

**Will this get me cited by ChatGPT?**
No one can promise that, and you should not trust anyone who
does. What these skills do is remove the reasons AI tools skip
you: unclear pages, missing facts, weak entity signals,
blocked crawlers, no depth on your topic. That makes your
pages eligible to be cited. Whether ChatGPT, Google AI
Overviews or Perplexity actually cite you also depends on
competitors, the exact prompt, and changes the platforms make
without telling anyone.

**Do I need Claude Code?**
No. Claude Code is one option. You can also paste a skill
into a Claude.ai Project, or copy a skill folder into Muse
custom skills — see the install options above. The skills are
plain text instructions; they work wherever Claude can read
them.

**Can I use these for clients?**
Yes. The pack is MIT licensed, so you can use it for your
own business or for client work, and adapt it as you like.
See `LICENSE`.

**How do I check if AI mentions my business?**
By hand — there is no honest shortcut. Write down the prompts
a real customer would type ("best medspa in Peoria AZ",
"how much does Botox cost in Peoria"), run each one in
ChatGPT, Google (check the AI Overview) and Perplexity, and
record the date, platform, prompt, whether your brand was
mentioned, which URL was cited, and which competitors were
named. `templates/ai-visibility-tracker.md` is the sheet for
exactly that. AI answers change often, so one test is a
snapshot, not a score.

**Is GEO different from SEO?**
Mostly it is SEO done properly, with a different reader in
mind. Classic SEO helps a page rank in a list of links. GEO
(generative engine optimization) helps a page be understood,
trusted and quoted inside an AI-written answer. The overlap
is large: clear structure, real expertise, accurate facts,
good technical access. The difference is emphasis — direct
answers up front, unambiguous entity information, and content
that stands on its own when an AI lifts one paragraph out of
it. If a GEO tactic would look like spam to a human reader,
do not do it.

## Licence

MIT — see `LICENSE`. Use it for your clients, share it, improve it.
