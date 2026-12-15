---
name: ai-visibility-audit
description: Audit where a brand is missing from AI search answers (ChatGPT, Google AI Overviews, Perplexity) by building a real prompt list, testing it manually, and recording exactly what each platform answered. Use when the user asks "does ChatGPT mention my business", "AI visibility audit", "why is AI not recommending us", "check our AI presence" or wants a GEO/AI search baseline.
---

# AI Visibility Audit

## When to use it

At the start of any AI search / GEO engagement, and again after
major fixes. Before changing content, you need a baseline: for
the prompts real customers type, does the brand appear in AI
answers at all, which pages get cited, and who gets named
instead? This skill produces that baseline honestly. It cannot
query ChatGPT or Perplexity for you — it gives you the exact
prompts to run by hand and the recording discipline that makes
the result trustworthy. Output feeds Skills 02, 04, 05, 08, 09
and the tracker (10).

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their own accounts — never invented:

- Business name, city, service areas, and the money services
  (the ones the client wants more of)
- The questions customers actually ask: call logs, WhatsApp /
  Facebook messages, Google Business Profile Q&A, review text.
  Ask the client; do not invent "typical" questions and present
  them as real
- 3–5 named competitors the client actually loses work to
- Existing key pages (home, top service pages, location pages)
  with URLs
- Access to test: ChatGPT, Google search (for AI Overviews),
  Perplexity. Note which plan/account is used — answers differ

If real customer questions are unavailable, say so in the audit
and build prompts from services + city only, marked as such.

## Exact steps

1. **Build the prompt list.** Write 10–20 prompts across four
   intents: best-of ("best [service] in [city]"), near me
   ("[service] near me"), cost ("how much does [service] cost
   in [city]"), and how-it-works / comparison ("is [service]
   worth it", "[brand] vs [competitor]"). Use the customer's
   wording where you have it. Save the list in
   `templates/ai-visibility-tracker.md` format — this exact
   list gets re-tested monthly, so keep it stable.
2. **Test manually, one platform at a time.** For each prompt,
   run it in ChatGPT, Google (record whether an AI Overview
   even appeared), and Perplexity. Use a fresh chat per prompt
   where possible so earlier answers do not steer later ones.
3. **Record exactly what you saw.** Per prompt per platform:
   date, platform, prompt, brand mentioned yes/no, cited URL
   (exact page, if any), competitors named, and notes. Quote
   any wrong facts about the business word for word — wrong
   hours, old address, services not offered. Anything you did
   not run is "not checked", never a guess.
4. **Map the gaps.** Group the results: prompts where the brand
   is absent entirely, prompts where competitors are named
   instead, prompts where the brand appears but with wrong
   facts, and prompts where a weak page (homepage, old blog
   post) is cited instead of the right service page.
5. **Check the obvious blockers.** For absent prompts, note the
   likely cause to verify next: no page answers that question
   (Skill 09), page exists but is unclear (Skill 02), entity
   signals are inconsistent (Skill 04), or crawlers are blocked
   (Skill 06). Mark each cause as a hypothesis, not a finding,
   until the follow-up skill confirms it.
6. **Write the audit file.** Save as
   `work/<client>-ai-visibility-audit.md`: prompt list, results
   table, gap map, wrong-facts list, and the fix order. Counts
   always carry their denominator ("mentioned in 3 of 36
   recorded answers"). No visibility score, no percentage
   without the raw count behind it.
7. **Present honestly.** Tell the client this is a snapshot:
   AI answers vary by run, wording, location and platform
   updates. The value is the baseline and the fix list, not a
   grade. Agree the re-test date (Skill 10) before closing.

## Output

- `work/<client>-ai-visibility-audit.md` — prompt list, full
  results table, gap map, wrong-facts list, prioritised fixes
- A filled tracker sheet (`templates/ai-visibility-tracker.md`)
  that becomes the monthly re-test baseline
- A short client summary: where the brand is missing, who is
  named instead, and what gets fixed first

## Quality bar

- Every result row comes from a prompt actually run, dated,
  with the platform named. Untested = "not checked".
- No invented scores, citation rates, or mention counts.
  Counts always show their denominator.
- Prompts sound like customers, not marketers.
- Wrong facts about the business are quoted exactly, so they
  can be corrected at the source.
- No promise that fixes will produce citations — only that
  they remove known reasons for being skipped.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Brand mentioned nowhere | Normal starting point. Check crawler access (06) and whether any page directly answers the prompts (09) before rewriting anything. |
| Answers differ every run | Expected. Record each run as-is, keep prompts identical, and judge the trend over 3+ monthly rounds (10), not one snapshot. |
| Google shows no AI Overview | Record "no overview shown". That is data about the query, not a failure of the audit. |
| Client wants a single visibility score | Refuse the invented number. Offer the honest counts: mentions and citations out of recorded answers, tracked monthly. |
| Wrong facts in AI answers | Trace them to the source: old directory listings, outdated pages, inconsistent profiles. Fix at the source (Skill 04), then re-test. |
