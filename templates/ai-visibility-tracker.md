# AI Visibility Tracker — Manual Testing Sheet

Copy this file per client: `work/<client>-ai-visibility-tracker.md`

AI answers change often and differ by platform, location and
wording. There is no honest automated score. This sheet records
what you actually saw, so change over time is real evidence,
not a guess.

**The one rule: record only what you actually saw.** If you did
not run a prompt, leave it blank or write "not checked". Never
fill a cell from memory, hope, or a tool's estimate.

## 1. Prompt list

Write the prompts a real customer would type. Cover four intents:
best-of / near me, cost, how it works, comparison. Keep the list
stable month to month — changing prompts destroys the comparison.
Add new prompts at the bottom with the date added.

| # | Prompt | Intent | Platforms to test |
| --- | --- | --- | --- |
| 1 | best [service] in [city] | best-of | ChatGPT, Google AI Overview, Perplexity |
| 2 | [service] near me in [city] | near me | ChatGPT, Google AI Overview, Perplexity |
| 3 | how much does [service] cost in [city] | cost | ChatGPT, Google AI Overview, Perplexity |
| 4 | is [service] worth it | how it works | ChatGPT, Perplexity |
| 5 | [your brand] vs [competitor] | comparison | ChatGPT, Perplexity |
| 6 | who offers [service] in [city] | best-of | ChatGPT, Google AI Overview, Perplexity |

## 2. Results log

One row per prompt per platform per test date. Run prompts in a
fresh chat/session where possible, and note if the answer used
browsing/search. "Mentioned" means your brand name appears in the
answer. "Cited URL" is the exact page linked as a source, if any.

| Date | Platform | Prompt # | Brand mentioned? | Cited URL | Competitors named | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| YYYY-MM-DD | ChatGPT | 1 | yes / no | | | |
| YYYY-MM-DD | Google AI Overview | 1 | yes / no / no overview shown | | | |
| YYYY-MM-DD | Perplexity | 1 | yes / no | | | |

Notes worth recording:

- Wrong facts about your business in the answer (old address,
  wrong hours, service you do not offer) — quote them exactly.
- Which of your pages was cited, and for what claim.
- Whether the answer recommended booking, calling, or visiting
  a competitor instead.

## 3. Monthly summary

At the end of each monthly test round, summarise only from the
log above. Counts must come from rows you actually recorded.

- Test date(s) and who ran them:
- Prompts tested: __ of __ on the list (untested = "not checked")
- Brand mentioned in __ of __ recorded answers
- Your pages cited: list each URL and how many times
- Competitors named most often: name + count from the log
- Wrong facts found about the business: list, or "none seen"
- What changed since last month: gained / lost mentions,
  new citations, fixes that seem to have landed
- Next fixes planned (map to skills 02 / 04 / 05 / 09):

## Honest reporting

- Report counts with their denominator: "mentioned in 4 of 18
  recorded answers", never a bare percentage or a made-up
  "visibility score".
- One month is a snapshot. AI answers vary run to run; look at
  the trend over 3+ rounds before claiming progress.
- If a platform showed no AI answer for a prompt, record that.
  "No overview shown" is data, not failure.
- Never backfill old rows. A missed month stays missed; note
  "not checked" and move on.
