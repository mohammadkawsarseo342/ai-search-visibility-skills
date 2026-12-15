---
name: ai-search-content-auditor
description: Audit a site's key pages for the quality, structure and relevance gaps that limit AI visibility — thin or duplicated pages, missing answers, buried facts, stale information, weak internal linking — and prioritise fixes. Use when the user asks for a "content audit for AI search", "why aren't our pages cited", "which pages need fixing" or wants existing content reviewed before rewriting.
---

# AI Search Content Auditor

## When to use it

Before rewriting anything. Most local business sites already
have the pages AI tools need — buried under thin copy, duplicated
topics, stale offers and facts locked in images. This skill
reviews the existing content against one question: if an AI
tool needed to answer a customer's prompt, could it use this
page? The output is a prioritised fix list, so effort goes to
money pages first instead of random blog posts. Pair with the
visibility audit (01) for prompt evidence and the GEO optimizer
(02) for the rewrites themselves.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The site's page list (sitemap or crawl export; if neither
  exists, list pages from navigation + search and mark the
  inventory "partial")
- The money services and the prompts they must answer
  (from Skill 01, or the client's real customer questions)
- Verified facts to check pages against: services, prices,
  hours, areas, offers and their end dates
- Analytics/Search Console data only if the client exports
  it; otherwise mark traffic data "not available" — never
  estimate it

## Exact steps

1. **Inventory and classify.** List every page: home, service,
   location, blog, about, contact, legal. Mark each as money
   page (drives bookings), support page (answers questions),
   or dead weight (thin, duplicated, outdated, off-topic).
2. **Check answer coverage.** For each money prompt, is there
   a page that answers it directly? Missing answer = new page
   or new section. Answer spread across three thin pages =
   merge into one strong page. Answer present but buried =
   restructure (Skill 02).
3. **Check fact accuracy.** Read money pages against
   `business.json`: services still offered, prices current,
   hours right, offers not expired, phone correct. Stale
   facts are worse than missing ones — AI tools quote them
   back to customers. List every conflict exactly.
4. **Check structure for extraction.** Direct answer in the
   first paragraph? H1 = service + city? H2s as real
   questions? Facts in text, not only images? Lists where
   content is list-shaped? FAQ present? Score each money page
   pass/fail per item — conditions, not invented grades.
5. **Check entity clarity on-page.** Business name, address,
   phone in text; about page stating what/where/who; service
   pages naming service + city. Pages that never name the
   business or city cannot be attributed by AI tools.
6. **Check duplication and cannibalisation.** Multiple pages
   targeting the same question split signals and confuse
   machines about which to cite. Recommend merge + redirect,
   keeping the strongest URL.
7. **Check internal linking.** Money pages should be linked
   from home, navigation and relevant support content with
   descriptive anchors. Orphan pages (no internal links) are
   nearly invisible to crawlers and AI tools alike.
8. **Check freshness signals honestly.** Last genuine update,
   current photos, current team/providers. Recommend refresh
   where content truly changed; never recommend date-faking.
9. **Prioritise and write the audit.** Order fixes: wrong
   facts first (trust risk), then money-page structure, then
   missing answers, then merges, then support content. Each
   fix names the page, the problem, the action and the skill
   that does it (02, 04, 05, 07). Save as
   `work/<client>-content-audit.md`.

## Output

- `work/<client>-content-audit.md` — page inventory with
  classification, coverage map vs money prompts, fact
  conflicts, structure pass/fail per money page
- A prioritised fix list mapped to skills, money pages first
- A merge/redirect list for duplicated pages

## Quality bar

- Every finding points at a real page and quotes the problem;
  no generic advice without evidence.
- Fact conflicts are checked against `business.json` and
  listed exactly, never silently assumed.
- No traffic, ranking or citation numbers unless exported
  from the client's own accounts, dated — else "not
  available".
- Conditions are reported pass/fail; no invented content
  scores.
- Fixes are ordered by booking impact, not by ease.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Site has hundreds of thin blog posts | Classify honestly: keep/refresh the few answering real questions, merge or remove the rest. Volume is not authority (Skill 07). |
| Money pages are image-heavy, text-light | Move facts into HTML text with real headings (Skill 02). AI tools cannot cite a flyer image. |
| Offers from last year still live | Remove or update immediately and check schema/profiles for the same stale offer (04/05). |
| No sitemap or page list available | Build a partial inventory from navigation and site search, mark it partial, and recommend generating a sitemap. |
| Client wants every page fixed at once | Sequence it: wrong facts, money pages, missing answers, then the rest. Show the order and why. |
