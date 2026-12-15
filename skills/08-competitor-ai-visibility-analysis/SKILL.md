---
name: competitor-ai-visibility-analysis
description: Compare a brand's AI presence with key competitors using manually tested prompts — who gets mentioned and cited, for which prompts, and what their cited pages and profiles do better — then turn the gaps into a fix list. Use when the user asks "why does ChatGPT recommend our competitor", "competitor AI visibility", "who is AI citing instead of us" or wants GEO competitor research.
---

# Competitor AI Visibility Analysis

## When to use it

When the audit (Skill 01) shows competitors named in AI answers
while the client is absent, and the client asks why. This skill
answers with evidence: the same prompts, tested by hand, with
every mention and citation recorded, then a side-by-side look
at what the cited competitors actually have — clearer pages,
stronger entity signals, deeper content, more reviews. It never
invents competitor scores or citation rates. If nobody has run
the prompts, the first step is running them.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- 3–5 real competitors (named by the client, same city/service)
- The audit prompt list and results (Skill 01), or time to run
  the prompts now. Without tested data there is no analysis —
  only speculation, which this skill refuses to dress up
- Competitor website URLs and profile links (Google Business
  Profile, socials) for the side-by-side check
- The client's own key pages, for honest comparison

## Exact steps

1. **Use one prompt list for everyone.** The audit prompts
   (Skill 01) are the test set. Same prompts, same platforms,
   same recording: date, platform, prompt, every brand
   mentioned, every URL cited. Fair comparison needs identical
   tests.
2. **Count mentions and citations from the log.** Per brand:
   mentioned in X of Y recorded answers, cited URLs listed.
   Counts always carry denominators. No visibility score, no
   share-of-voice percentage invented from thin data — if you
   show a share, show the raw counts beside it.
3. **Identify where each competitor wins.** Group by prompt
   intent: who owns best-of prompts, cost prompts, comparison
   prompts? A competitor cited for cost answers probably
   publishes real prices. The pattern points at the fix.
4. **Read the cited pages.** Open every competitor URL that
   was actually cited. Note: direct answer up front? Real
   prices/facts? FAQ? Named providers? Fresh dates? Compare
   against the client's equivalent page, section by section.
   Only analyse pages you have seen cited — do not guess what
   AI tools "probably" like.
5. **Compare entity signals.** Google Business Profile
   completeness, category accuracy, review count and rating
   as publicly shown (record the date seen), directory
   consistency, social activity. Record only what is publicly
   visible; mark the rest "not checked".
6. **Compare depth.** How many pages/posts does each competitor
   have around the money service vs the client (Skill 07)?
   Count real, substantive pieces, not thin filler. Depth gaps
   explain many citation gaps.
7. **Separate fixable gaps from structural ones.** Fixable:
   missing cost page, unclear service page, inconsistent
   listings, no FAQ. Structural: competitor is a large chain
   with national authority, or has a decade of reviews. Be
   honest about which is which — it sets realistic targets,
   often specific prompts where the client can win.
8. **Write the gap-to-fix list.** Each gap maps to a skill:
   content clarity (02), citation conditions (03), entity
   cleanup (04), schema (05), crawler access (06), depth (07),
   page quality (09). Prioritise by money prompts first.
9. **Re-test after fixes.** Same prompts, same sheet
   (Skill 10), monthly. Report movement in the recorded
   counts. Competitors move too; a fair report says so.

## Output

- `work/<client>-competitor-ai-visibility.md` — test data,
  mention/citation counts with denominators, win patterns by
  intent, cited-page comparisons, entity/depth comparison
- A prioritised gap-to-fix list mapped to skills
- Realistic target prompts where the client can compete first

## Quality bar

- All competitor claims come from prompts actually run and
  pages actually read, dated. Untested = "not checked".
- No invented scores, citation rates or traffic estimates.
- Public data only; no scraping behind logins, no fake
  reviews, no disparaging competitors to clients or AI tools.
- Structural disadvantages are named honestly, not hidden.
- No promise to "beat" a competitor in AI answers by a date.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Client wants competitor scores from a tool | Explain tools estimate; offer the manual test record instead — smaller, but real. |
| Competitor cited everywhere, client nowhere | Work the fixable list in order: access (06), entity (04), money-page clarity (02), then depth (07). Target specific prompts first. |
| Results swing between test rounds | Normal AI variance. Keep prompts identical, judge 3-round trends, report counts with denominators. |
| Competitor page looks weaker but gets cited | Look beyond the page: entity strength, reviews, directories, depth. The citation reason is often off-page. |
| Client suggests fake reviews to catch up | Refuse plainly. Fake reviews risk platform penalties and poison the entity. Earn real ones instead. |
