---
name: geo-content-optimizer
description: Rewrite a page so AI tools (ChatGPT, Google AI Overviews, Perplexity) can extract clear, complete, citable answers from it — direct answer first, clean heading structure, real facts, full topic coverage. Use when the user asks to "optimize for GEO", "make this page AI-friendly", "improve content for AI answers", "ChatGPT doesn't cite this page" or wants a service page rewritten for AI search.
---

# GEO Content Optimizer

## When to use it

When a key page exists but AI tools skip it: the audit (Skill 01)
shows the brand missing for prompts that page should answer, or
the content audit (Skill 09) flags the page as unclear, thin or
buried under marketing copy. GEO here means generative engine
optimization — structuring content so an AI can understand it,
trust it, and quote one paragraph of it accurately. It is not
keyword stuffing for robots. If a change would make the page
worse for a human reader, do not make it.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The page URL and its current full text
- The prompt(s) this page should answer, from the audit
  (Skill 01) or the client's real customer questions
- Verified facts for the page: services, prices, process,
  hours, service areas — from `business.json` and the client.
  Any fact not verified stays out or is marked `[NEEDS]`
- What the currently-cited competitor pages cover that this
  page misses (from Skill 08, if run; otherwise read the cited
  pages yourself and note the gaps)

Never invent a price, result, credential or statistic to make
the page look more citable. One invented fact that an AI quotes
back to a customer costs more trust than a missing paragraph.

## Exact steps

1. **Name the one question.** Every page gets one primary
   prompt it must answer ("how much does [service] cost in
   [city]?"). Write it at the top of your working notes. If
   the page tries to answer five questions equally, split it
   or demote the extras to sections.
2. **Put the direct answer first.** Open with 2–4 sentences
   that answer the question completely: what it is, who it is
   for, where, and the key number if verified (price range,
   duration). AI tools lift early, self-contained paragraphs;
   a page that opens with "Welcome to our clinic, where your
   journey begins…" gives them nothing to lift.
3. **Rebuild the heading structure.** One H1 naming service +
   city. H2s phrased as the sub-questions customers ask
   ("How much does it cost?", "How long does it take?", "Who
   should skip it?"). Each section must make sense read alone,
   because an AI may quote it alone.
4. **Cover the topic completely.** Check the page against the
   full question set: what, cost, process, duration, results
   timeline, risks/limits, who it suits, alternatives, booking.
   Missing sections are why competitor pages get cited instead.
   Fill gaps only with verified facts; mark the rest `[NEEDS]`
   for the client.
5. **Make facts extractable.** Real numbers in plain text, not
   only inside images. Lists for steps, inclusions and service
   areas. A short FAQ section answering 3–5 real questions in
   2–3 sentences each. Name the business, city and phone in
   text on the page — AI tools cannot cite what they cannot
   attribute.
6. **Add proof a human would trust.** Named provider and real
   credentials (only if verified), real photos with descriptive
   alt text, links to related service and location pages.
   Date-stamp genuinely updated content; never fake freshness
   by changing the date alone.
7. **Cut the filler.** Delete generic claims ("world-class",
   "#1 rated", "state-of-the-art") unless a verifiable source
   backs them. Replace adjectives with facts. Shorter and
   specific beats longer and vague, for AI and humans alike.
8. **Re-read as an AI would.** For each section ask: if this
   paragraph were quoted alone in an answer, would it be
   accurate, complete and clearly about this business? Fix
   pronouns with no referent ("we offer it here") into named
   facts ("[Business] offers [service] in [city]").
9. **Hand over with a change list.** Deliver the rewritten page
   plus a short list of what changed and which `[NEEDS]` facts
   the client must confirm before publishing. Then re-test the
   target prompts after indexing (Skill 10) — and report what
   actually changed, not what you hoped.

## Output

- The rewritten page copy: title, meta description, H1/H2
  structure, body, FAQ, CTA with real phone/address
- A change list mapping each edit to the prompt it serves
- A `[NEEDS]` list of unverified facts for client confirmation
- The re-test prompts to run after the page is indexed

## Quality bar

- The first paragraph answers the page's primary question
  completely, with named business, service and city.
- Every number and claim traces to `business.json` or a named
  source. No invented prices, ratings or results.
- Each section stands alone accurately if quoted by an AI.
- Headings match real customer questions, not slogans.
- No citation guarantee — the page is made eligible and clear,
  nothing more is promised.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Page reads like an ad, no facts | Lead with the direct answer and verified numbers; move brand story below the facts or cut it. |
| Client has no prices to publish | Say what determines the price and give the consultation path. Never invent a range to look complete. |
| Rewrite still not cited after indexing | Re-check crawler access (06), entity consistency (04) and competitor depth (08). Citation also depends on factors outside the page; report that honestly. |
| Temptation to stuff "best [service] in [city]" everywhere | Stop. One natural use in title/H1 is enough; repetition reads as spam to humans and AI alike. |
| Facts conflict between page and profiles | Fix the source data first (Skill 04). Optimizing a page with wrong hours just spreads the error faster. |
