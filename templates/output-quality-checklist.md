# Output Quality Checklist — Check Before You Use or Send

Run this on **any** output from these skills before you publish
it, send it to a client, or act on it. Two ways to use it:

1. **Yourself:** read the output with this list open, tick each box.
2. **With Claude:** paste the output back with this file and say
   "Check this output against every box. List each failure with
   the exact sentence quoted. Do not rewrite yet."

A box you cannot verify is a failed box. Fix it or mark it
"not checked" — never ship it as fact.

---

## Facts

- [ ] Every business name, address, phone number and city
      matches `business.json` exactly.
- [ ] Every price, opening hour and service claim comes from
      `business.json` or the client's own page — or is marked
      `[NEEDS]`.
- [ ] No invented rating, review count, client count, years in
      business, or "number one / best in town" claim.
- [ ] No invented AI visibility score, citation rate, mention
      count, ranking, traffic number or search volume.
- [ ] Staff names, qualifications and photos are real and the
      client approved using them.
- [ ] Competitor facts (names, services, prices) come from
      what was actually seen, with the source noted.

## Honesty

- [ ] No sentence guarantees or promises a citation, ranking,
      mention or result in ChatGPT, Google AI Overviews or
      Perplexity. Words to hunt for: *guarantee, will rank,
      will be cited, ensure, boost your visibility by X%*.
- [ ] Every manual test result shows: date, platform, exact
      prompt, mentioned yes/no, cited URL (or "none"),
      competitors named.
- [ ] Every count has a denominator — "mentioned in 4 of 30
      answers", never just "4 mentions" or a bare percentage.
- [ ] Anything not actually tested or visited is marked
      "not checked", not quietly assumed.
- [ ] Sample or example data is clearly labelled as sample.
- [ ] Before/after or improvement claims compare identical
      prompt lists on identical platforms — or say plainly
      that the rounds are not comparable.

## Clarity

- [ ] The direct answer is in the first 2 lines — a reader
      (or an AI tool lifting one paragraph) gets the point
      without scrolling.
- [ ] Headings are real questions customers ask, or clear
      labels — not clever slogans.
- [ ] No filler phrases. Hunt and delete: *in today's fast-paced
      world, look no further, we pride ourselves, state-of-the-art,
      cutting-edge solutions, your one-stop shop, nestled in the
      heart of, when it comes to, it is important to note,
      unlock, elevate, delve, landscape, game-changer*.
- [ ] Specific beats vague: real service names, real city,
      real process steps, real timeframes from the client —
      not "high-quality services tailored to your needs".
- [ ] One clear next step (call, book, visit) with the real
      phone number or link from `business.json`.
- [ ] A business owner with no SEO knowledge can understand
      every sentence. Jargon is explained or removed
      (see `GLOSSARY.md`).

## Technical

- [ ] Schema / JSON-LD values match what is visible on the
      page — same name, phone, hours, services. No
      `aggregateRating` or review data that is not real and
      visible.
- [ ] Schema was validated (Google Rich Results Test and
      Schema.org validator) after the last edit, not before.
- [ ] Any `robots.txt` change was merged into the existing
      file — Googlebot/Bingbot rules untouched — and tested
      after publishing.
- [ ] Every link in the output works and goes to the page it
      claims to go to.
- [ ] Internal links point to real pages on the client's site,
      with anchor text that describes the target page.
- [ ] Dates are correct and current (test dates, "updated"
      dates, event dates) — no stale "today" or last month's
      date left in.

---

## If any box fails

Do not fix it silently and do not send it anyway. Send the
output back to Claude with the failed item quoted, like this:

```text
This output failed the quality checklist:
- [quote the failed checklist item]
- The problem sentence is: "[exact sentence]"
Fix only that. Keep everything else unchanged. If the fact
is not in business.json, replace it with [NEEDS] — do not
invent a replacement.
```

Repeat until every box passes. That loop — generate, check,
quote the failure, fix — is what turns average AI output into
output you can put your name on.
