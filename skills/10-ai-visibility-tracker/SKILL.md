---
name: ai-visibility-tracker
description: Monitor brand mentions and citations across ChatGPT, Google AI Overviews and Perplexity over time by re-testing the same prompt list monthly and recording exactly what each platform answers. Use when the user asks to "track AI visibility", "monitor ChatGPT mentions", "monthly AI report", "are we improving in AI search" or wants proof fixes are working.
---

# AI Visibility Tracker

## When to use it

After the baseline audit (Skill 01) and every month after.
AI answers change constantly — platforms update models, sources
shift, competitors publish. A single test proves little; the
same prompts re-tested monthly, recorded the same way, show
whether fixes are landing. This skill is the discipline: stable
prompts, honest recording, counts with denominators, trends
over snapshots. It cannot automate querying ChatGPT or
Perplexity, and it must never present estimates as measurements.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The baseline prompt list and results (Skill 01) — the exact
  prompts, in the exact wording, or the comparison is void
- The tracker sheet (`templates/ai-visibility-tracker.md`)
  copied per client
- A fixed monthly test date and tester, so rounds are
  comparable (same platforms, similar conditions)
- A log of what changed on the site/profiles since last round,
  with dates, so movement can be discussed honestly

If no baseline exists, run Skill 01 first. Tracking without a
baseline is just anecdotes.

## Exact steps

1. **Freeze the prompt list.** Re-test the identical prompts
   every round. New prompts may be added at the bottom with
   the date added; they start their own trend line. Never
   quietly reword a prompt — wording changes answers.
2. **Test under consistent conditions.** Same platforms
   (ChatGPT, Google AI Overview, Perplexity), fresh chat per
   prompt where possible, same location context. Note anything
   unusual: platform outage, no AI Overview shown, answer
   refused. Record the test date and tester.
3. **Record exactly what you saw.** Per prompt per platform:
   brand mentioned yes/no, cited URL (exact), competitors
   named, wrong facts quoted word for word. Blank or
   "not checked" for anything not run. Never backfill from
   memory or copy last month's row.
4. **Summarise with denominators.** "Mentioned in 7 of 36
   recorded answers, up from 3 of 36" — always raw counts.
   List cited URLs and their counts, top competitors by
   mentions in the log, and wrong facts still appearing.
   No visibility score, no bare percentage.
5. **Compare like with like.** Only compare rounds with the
   same prompt set. If prompts were added, report the original
   set's trend separately from the new prompts. Note platform
   changes you observed (e.g. AI Overviews appearing for more
   queries) as context, not as client wins or losses.
6. **Connect movement to changes — cautiously.** Line up the
   change log (pages rewritten, entity fixes, schema added)
   against movement. Say "mentions rose the month after the
   cost page was published" if true; do not claim proof of
   causation from one month of noisy data.
7. **Flag regressions and wrong facts immediately.** A lost
   citation on a money prompt or a new wrong fact (old price,
   wrong hours) goes to the client now, with the source-fix
   path (Skills 04/09), not buried in next month's report.
8. **Write the monthly summary.** One page: test date, counts
   with denominators, cited pages, competitors named, wrong
   facts, changes made, next fixes. Save with the tracker
   sheet so the full history stays in one place.
9. **Review the prompt list quarterly.** Customer language
   evolves; add new real questions, retire prompts nobody
   asks (mark retired, keep history). The list serves the
   business, not the other way round.

## Output

- Updated tracker sheet with the new round's raw rows
- A one-page monthly summary: counts with denominators,
  citations, competitors, wrong facts, next fixes
- Immediate alerts for regressions or wrong facts on money
  prompts

## Quality bar

- Identical prompts, consistent conditions, dated rounds.
- Only recorded observations are reported; untested prompts
  say "not checked", missed months stay missed.
- Counts always carry denominators; no invented scores or
  percentages without raw numbers.
- Trends judged over 3+ rounds; one month is a snapshot and
  is labelled as such.
- Causation claimed cautiously; platform changes named as
  context.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Numbers bounce month to month | Expected AI variance. Widen the prompt set slightly, keep conditions consistent, and report the 3-round trend. |
| Client wants a single score for the report | Offer the honest counts and trend line instead. A made-up score will eventually embarrass everyone. |
| A month was missed | Record "not checked" for that month and resume. Never reconstruct results after the fact. |
| Mentions up, bookings flat | Say so plainly. AI visibility is one channel; check whether cited pages convert (clear CTA, phone, booking path) before chasing more mentions. |
| Wrong fact keeps reappearing | The source fix did not reach every listing (Skill 04). Trace remaining sources, fix, and keep flagging until two clean rounds. |
