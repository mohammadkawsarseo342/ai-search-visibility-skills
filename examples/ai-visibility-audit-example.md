# Worked Example: An AI Visibility Audit, Start to Finish

> **EXAMPLE — read this first.** Example Glow Med Spa is a
> fictional business. Every name, prompt result, competitor and
> detail in this file is made up to show the workflow. The test
> results below are sample data, not real measurements, and no
> rankings, citations or results are claimed for any real
> business. In real work, every result comes from prompts you
> actually ran, recorded in the tracker sheet.

This example follows the pack's order: audit first (01), then
fixes mapped to the content auditor (09), GEO optimizer (02),
entity optimization (04) and schema builder (05), then a
re-test plan with the tracker (10).

## The business (fictional)

From the example `business.json`:

- **Name:** Example Glow Med Spa
- **City:** Example City, EX — serving Example City and
  Sample Town
- **Money services:** Botox, laser hair removal, medical
  weight loss
- **Phone:** (555) 014-2200
- **Competitors named by the client:** Radiant Example Clinic,
  Sample Skin Studio (both fictional)

## Step 1 — Prompt list (Skill 01)

Ten prompts, built from the money services and the questions
the front desk hears. This exact list will be re-tested monthly.

| # | Prompt | Intent |
| --- | --- | --- |
| 1 | best medspa in Example City | best-of |
| 2 | Botox near me in Example City | near me |
| 3 | how much does Botox cost in Example City | cost |
| 4 | how much does laser hair removal cost in Example City | cost |
| 5 | is medical weight loss worth it | how it works |
| 6 | Example Glow Med Spa vs Radiant Example Clinic | comparison |
| 7 | who offers laser hair removal in Example City | best-of |
| 8 | how long does Botox last | how it works |
| 9 | best place for Botox in Sample Town | best-of |
| 10 | medspa open on Saturday in Example City | near me |

## Step 2 — Manual test results (sample data)

Each prompt was run once in ChatGPT, Google (AI Overview) and
Perplexity: 30 recorded answers. **The table below is sample
data invented for this example.** In real work it comes from
your tracker sheet, one row per prompt per platform.

Summary of the sample round:

- Example Glow Med Spa mentioned in **4 of 30** recorded
  answers; cited in **1 of 30** (the homepage, for prompt 6,
  the comparison prompt).
- Radiant Example Clinic mentioned in 14 of 30; Sample Skin
  Studio in 9 of 30.
- Google showed no AI Overview for 3 of the 10 prompts —
  recorded as "no overview shown", not as a failure.
- Wrong fact found: one answer gave the spa's old Saturday
  hours ("closed Saturdays"). The business is open Saturdays
  9 AM–3 PM. The wrong hours trace to an outdated directory
  listing.

Sample rows (excerpt):

| Date | Platform | Prompt # | Mentioned? | Cited URL | Competitors named |
| --- | --- | --- | --- | --- | --- |
| 2026-01-05 | ChatGPT | 1 | no | — | Radiant Example Clinic, Sample Skin Studio |
| 2026-01-05 | Perplexity | 3 | no | — | Radiant Example Clinic |
| 2026-01-05 | Google AI Overview | 6 | yes | exampleglow.example/ | Radiant Example Clinic |
| 2026-01-05 | ChatGPT | 10 | yes (wrong hours) | — | Sample Skin Studio |

## Step 3 — Gaps found

Reading the sample results against the site, four gaps explain
most of the absence:

1. **No cost answers anywhere (prompts 3, 4).** The Botox and
   laser pages never mention price or what determines it.
   Radiant Example Clinic publishes a price range and gets
   cited for both cost prompts.
2. **Service pages open with marketing, not answers.** The
   Botox page starts with "Welcome to your glow journey…"
   and answers "how long does Botox last" (prompt 8) nowhere.
3. **Entity inconsistency (prompt 10).** Saturday hours differ
   across the website, Google profile and one directory. AI
   answers repeat the wrong version.
4. **No structured data.** No LocalBusiness or FAQ schema, so
   machines must guess at hours, services and service areas —
   and sometimes guess wrong.

Note what is *not* claimed: no visibility score, no citation
rate, no promise that fixing these gaps produces mentions.
The counts above are a baseline, with denominators, from one
sample round.

## Step 4 — Fixes, mapped to skills

**Content audit first (Skill 09).** Inventory confirmed: Botox
and laser pages exist but are thin; no page answers cost
questions; an old 2024 offers page is still live with expired
prices — flagged for removal before it gets quoted.

**GEO rewrite of the Botox page (Skill 02).** New opening
paragraph (facts from the example `business.json` only):

> Example Glow Med Spa offers Botox in Example City, EX.
> Treatment takes about 15 minutes, results typically last
> 3–4 months, and pricing is confirmed at a consultation
> because it depends on the areas treated. Call
> (555) 014-2200 to book.

Wait — "15 minutes" and "3–4 months" must be verified with the
client before publishing, exactly as any real fact would be.
In this example they are placeholders marked `[NEEDS]` in the
working draft until the client confirms. The page also gains
H2 sections for cost factors, duration, who should skip it,
and a 4-question FAQ.

**Entity cleanup (Skill 04).** Saturday hours corrected on the
directory listing and checked on the Google profile and
website footer, all copied from `business.json`. Business name
standardised to "Example Glow Med Spa" everywhere (one profile
said "Example Glow MedSpa").

**Schema (Skill 05).** LocalBusiness JSON-LD built only from
verified fields — name, address, phone, hours, service areas,
`sameAs` profile links. No rating or review schema: the
example business has no verified review count to publish, so
the fields are omitted, not invented. FAQPage schema copied
word-for-word from the new visible FAQ.

**Crawler check (Skill 06)** was run before the rewrites:
robots.txt allowed the search crawlers; no accidental blocks
found. (In a real audit this is checked, never assumed.)

## Step 5 — Re-test plan (Skill 10)

- Same 10 prompts, same 3 platforms, re-run monthly on the
  5th, recorded in the tracker sheet.
- Report counts with denominators against the baseline:
  mentioned in 4 of 30, cited in 1 of 30.
- Watch prompt 10 specifically: two consecutive rounds with
  correct Saturday hours before calling the entity fix done.
- Judge the trend after 3 rounds. One good or bad month is a
  snapshot, not a verdict.
- Log every site/profile change with its date beside the
  results, and describe movement cautiously: "mentions rose
  after the cost content was added" — not "the rewrite caused
  a 40% visibility increase".

## What made this example honest

- The business, competitors and results are labelled fictional
  and sample, at the top, before any numbers appear.
- Counts carry denominators (4 of 30), never a bare score.
- Every fix traces to a gap seen in recorded answers.
- Unverified facts are marked `[NEEDS]`, schema omits what is
  not verified, and no citation outcome is promised.
