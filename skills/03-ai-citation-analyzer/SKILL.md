---
name: ai-citation-analyzer
description: Check whether a page is likely to be cited by AI tools like ChatGPT and Perplexity, by scoring it against what actually gets cited — direct answers, verifiable facts, clear structure, entity clarity, freshness — and listing exact fixes. Use when the user asks "will ChatGPT cite this", "citation check", "why isn't AI citing our page" or wants a page reviewed before publishing for AI search.
---

# AI Citation Analyzer

## When to use it

Before publishing or after rewriting a key page (Skill 02), to
judge honestly whether an AI tool has what it needs to cite it.
AI tools cite pages that answer a question directly, state
verifiable facts, are easy to parse, and clearly belong to a
real, identifiable business. This skill checks those conditions
one by one. It does not predict citations and must never output
a percentage chance — nobody outside the platforms can know
that. It outputs a condition checklist: met, missing, or not
checked, each with the fix.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The page URL or full draft text to analyze
- The prompt(s) the page should be cited for (from Skill 01)
- Verified business facts to check the page against
- If available: examples of pages currently cited for those
  prompts, from manual testing (Skill 01 / tracker). If nobody
  has tested, mark competitor comparison "not checked" — do
  not invent what AI tools are citing

## Exact steps

1. **State the target prompt.** Write the exact question this
   page should be cited for. Every check below is judged
   against that prompt, not against "quality" in the abstract.
2. **Direct-answer check.** Does the page answer the prompt
   completely in its first 2–4 sentences, naming the business,
   service and city? If the answer is buried below marketing
   copy, that is the first fix (Skill 02, step 2).
3. **Fact-density check.** List the verifiable facts on the
   page: prices or price factors, durations, process steps,
   inclusions, service areas, hours, phone. AI tools cite
   pages that contain the specific fact the answer needs.
   Vague pages get skipped for specific ones.
4. **Claim check.** Flag every unverifiable claim ("#1",
   "best results", invented statistics, ratings with no
   source). Each one is a trust risk: if an AI quotes it and
   it is wrong, the client owns the error. Recommend removal
   or a named source for each.
5. **Structure check.** One H1 (service + city), H2s as real
   sub-questions, lists where content is list-shaped, FAQ for
   follow-up questions, facts in text not only in images.
   Check that sections stand alone if quoted separately.
6. **Entity check.** Is it unambiguous which business this is,
   where it is, and what it offers? Name, address, phone in
   text; consistent with `business.json` and profiles
   (Skill 04). Ambiguous pages lose citations to clear ones.
7. **Freshness and authorship check.** Is the content current
   (prices, offers, hours still true)? Is there a named author
   or provider with real credentials where expertise matters?
   Undated, anonymous, possibly-stale pages are weaker citation
   candidates. Never fake a date or an author.
8. **Compare with what gets cited — only if tested.** If
   manual testing (Skill 01) captured cited competitor pages
   for this prompt, diff them against this page: what facts,
   sections or clarity do they have that this page lacks? If
   no testing exists, write "competitor citations: not
   checked" and recommend testing before rewriting blind.
9. **Score conditions, not chances.** Produce the checklist:
   each condition marked met / missing / not checked, with
   the exact fix and the skill that does it (02, 04, 05, 09).
   Close with the honest sentence: meeting every condition
   makes citation possible, never guaranteed.

## Output

- `work/<client>-citation-check-<page>.md` — target prompt,
  condition checklist (met / missing / not checked), flagged
  claims, and fixes mapped to skills
- A prioritised fix list: the 3 changes most likely to matter
- The manual test prompts to run after fixes are live

## Quality bar

- No citation probability, score or percentage is invented.
  Conditions are reported; outcomes are not predicted.
- Every flagged claim is quoted from the page, with the fix.
- Competitor comparison uses only pages actually seen cited
  in manual tests, dated — otherwise "not checked".
- Facts on the page are checked against `business.json`;
  conflicts are reported, not silently corrected.
- The client hears plainly that citation is earned and
  variable, never guaranteed.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Page meets every condition, still not cited | Check crawler access (06) and indexing; then accept platform variance and track monthly (10). Report honestly instead of rewriting endlessly. |
| Client asks "what are our chances, in percent?" | Decline the invented number. Offer the condition checklist and the before/after test record instead. |
| Page is cited but with wrong facts | The page or profiles carry the error. Find the source, fix it (04), and re-test; AI answers follow source data. |
| Competitor cited with a weaker page | Look for what they have that you lack: entity signals, reviews, directory presence, depth (07/08). Often it is not the page itself. |
| Draft full of superlatives | Replace each with a verifiable fact or delete it. Superlatives are the fastest way to look untrustworthy. |
