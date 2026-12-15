# WORKFLOW — 30 Days to Better AI Search Visibility

A step-by-step plan using all 10 skills in order, for one
client. It assumes the skills are installed (see README) and
you work a few focused sessions per week — not full days.
Time estimates are honest ranges for a typical local business;
a large site takes longer, a small one less.

**Before Day 1:** send the client the intake questions in
`templates/client-intake.md`. Do not start until the facts
come back — guessing facts is how bad output happens.

Golden rules for the whole month:

- Facts come from `business.json` or the client's own pages.
  Missing fact = `[NEEDS]`, then ask the client.
- You test AI tools by hand and record exactly what you saw.
  No skill can query ChatGPT or Perplexity live.
- Run `templates/output-quality-checklist.md` on every output
  before you publish or send it.
- Use `templates/starter-prompts.md` — weak prompt, weak output.

---

## Week 1 — Baseline: where are we now?

### Day 1–2: Intake and business.json
- **Skill:** none yet — `templates/client-intake.md`
- **Input:** client's answers (facts, services, profiles,
  competitors, customer questions, never-claim list, approver)
- **Output:** filled `business.json`, open questions list
- **Time:** 30–60 min once answers arrive

### Day 2–3: Prompt list
- **Skill:** 01 AI Visibility Audit (setup part)
- **Input:** `business.json`, customer questions from intake,
  `templates/prompt-list-starter.md`
- **Output:** frozen list of ~10 customer prompts with intent
  labels. Frozen means: same wording every month.
- **Time:** 30–45 min

### Day 3–4: Manual baseline test
- **Skill:** 01 AI Visibility Audit
- **Input:** frozen prompt list, `templates/ai-visibility-tracker.md`
- **Output:** recorded results — date, platform, prompt,
  mentioned yes/no, cited URL, competitors named — for
  ChatGPT, Google AI Overviews and Perplexity
- **Time:** 1–2 hours (10 prompts × 3 platforms, recorded
  properly, not rushed)

### Day 4–5: Crawler audit
- **Skill:** 06 AI Crawler Audit
- **Input:** website URL, current `robots.txt`
- **Output:** which AI crawlers are allowed/blocked, owner's
  choice made with trade-offs understood, exact `robots.txt`
  lines if a change is agreed (see
  `templates/robots-txt-ai-crawlers.md`)
- **Time:** 30–60 min, plus client decision time

**End of Week 1:** you can say, with evidence, "mentioned in
X of Y answers, cited in X of Y, on these dates" — and whether
AI crawlers can even read the site.

## Week 2 — Fix the content AI tools would quote

### Day 8–9: Content audit
- **Skill:** 09 AI Search Content Auditor
- **Input:** top service pages, `business.json`
- **Output:** pass/fail per page (coverage, facts, structure,
  entity clarity, duplication, linking) with fixes in
  priority order
- **Time:** 1–2 hours for 3–5 pages

### Day 9–11: Rewrite the money pages
- **Skill:** 02 GEO Content Optimizer
- **Input:** audit fixes, `business.json`, client answers to
  every `[NEEDS]`
- **Output:** rewritten pages — direct answer first, question
  headings, extractable real facts, clear call to action.
  Client approves before publishing.
- **Time:** 1–2 hours per page including approval round

### Day 11–12: Citation check
- **Skill:** 03 AI Citation Analyzer
- **Input:** rewritten pages
- **Output:** condition checklist (met / missing / not checked)
  and the top 3 remaining fixes. No citation probability —
  nobody can know that.
- **Time:** 30–45 min

**End of Week 2:** the pages that matter answer real customer
questions clearly, with real facts, in a shape AI tools can
quote.

## Week 3 — Entity, schema and depth

### Day 15–16: Entity consistency
- **Skill:** 04 Entity Optimization +
  `templates/entity-checklist.md`
- **Input:** `business.json`, every profile URL from intake
- **Output:** mismatch table, corrected text per profile,
  `sameAs` URL list, duplicates flagged for merging
- **Time:** 1–3 hours depending on how messy listings are;
  some fixes wait on platform verification

### Day 16–17: Schema markup
- **Skill:** 05 Schema Markup Builder +
  `templates/schema-examples.md`
- **Input:** `business.json`, published pages, `sameAs` list
- **Output:** validated JSON-LD (LocalBusiness, Service, FAQ,
  Breadcrumb) using only real, visible facts
- **Time:** 1–2 hours including validation

### Day 17–19: Topic clusters
- **Skill:** 07 Topical Authority Builder
- **Input:** services, customer questions, existing pages
- **Output:** cluster map (pillar + supporting pages), titles,
  internal links, 8-week publishing order — quality over
  volume, no invented search volumes
- **Time:** 1–2 hours to plan; writing the pages is ongoing
  work beyond this month

**End of Week 3:** every listing says the same thing, machines
can read the facts cleanly, and there is a depth plan instead
of random blog posts.

## Week 4 — Competitors, tracking and the client report

### Day 22–23: Competitor comparison
- **Skill:** 08 Competitor AI Visibility Analysis
- **Input:** Week 1 baseline results, competitor names from
  intake (same frozen prompts — no new questions)
- **Output:** mention/citation counts with denominators per
  platform, which competitor pages get cited and why, gaps
  split into fixable vs structural
- **Time:** 1–2 hours

### Day 23–24: Tracker setup
- **Skill:** 10 AI Visibility Tracker
- **Input:** frozen prompt list, baseline results,
  `templates/ai-visibility-tracker.md`
- **Output:** monthly re-test system — same prompts, same
  platforms, same recording sheet, next test date in the diary
- **Time:** 30 min

### Day 24–26: Client report
- **Skill:** none — `templates/audit-report-template.md`
- **Input:** baseline numbers, gaps, fixes done/planned mapped
  to skills, next re-test date
- **Output:** plain-words report with honest limits paragraph.
  Quality-check it before sending.
- **Time:** 45–90 min

### Day 26–30: Buffer and approvals
- Chase client approvals, publish anything still waiting,
  fix `[NEEDS]` items as answers arrive, re-validate schema
  after any page change.
- **Time:** as needed — this buffer is why the plan is
  30 days and not 20.

**End of Week 4:** client has an honest report, you have a
repeatable monthly system, and nothing published contains an
invented fact or a promised result.

---

## Monthly repeat cycle (from Month 2)

Same rhythm every month, roughly 3–5 hours total:

1. **Re-test** the frozen prompts on the same platforms
   (skill 10). Record date, platform, mentioned, cited URL,
   competitors named. *(1–2 hours)*
2. **Compare honestly** with last month — identical prompts
   and platforms only. Note what improved, what got worse,
   and do not claim a fix caused a change without direct
   evidence; AI answers move on their own. *(30 min)*
3. **Fix the next gap** from the list: one more page rewrite
   (02), one cluster page published (07), one listing
   corrected (04) — whatever the evidence points to.
   *(1–2 hours)*
4. **Send the monthly report** using
   `templates/audit-report-template.md`, quality-checked.
   *(45 min)*
5. **Quarterly:** re-check entity listings
   (`templates/entity-checklist.md`), re-validate schema,
   and review whether the prompt list still matches what
   customers ask. If you change prompts, start a new
   baseline — old and new rounds are not comparable.

That is the whole system: real facts in, honest testing,
clear pages, consistent entity, measured monthly. No tricks,
no guarantees — just removing every reason an AI tool would
skip your client.
