---
name: schema-markup-builder
description: Create JSON-LD structured data (LocalBusiness, Service, FAQPage, BreadcrumbList) from verified business facts only, so search engines and AI tools can understand the business, its services, hours and location. Use when the user asks for "schema markup", "structured data", "JSON-LD", "LocalBusiness schema" or wants FAQ/service schema added to a page.
---

# Schema Markup Builder

## When to use it

When key pages lack structured data, or carry schema with wrong
or invented values. Schema is machine-readable labelling: it
tells Google and AI tools "this is the business name, this is
the address, these are the hours, this page is about this
service, these are the FAQs". It helps machines understand and
attribute content correctly. It does not guarantee rich results
or AI citations, and fake schema (invented ratings, reviews,
prices) can trigger manual actions and destroy trust. Every
value in this skill comes from `business.json` or the page
itself — nowhere else.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- Verified: business name, type/category, address, phone,
  hours, website, service areas, social profile URLs
- The page URL and its visible content (schema must match
  what a human sees on the page)
- For Service schema: the real service name, description and
  price ONLY if the price is published on the page
- For FAQPage schema: questions and answers visible on the
  page, word for word

Hard rule: never invent ratings, review counts, prices,
opening hours, awards or credentials in structured data. If a
field is not verified, omit it. Empty schema fields are honest;
filled fake ones are spam.

## Exact steps

1. **Pick the right types.** Homepage/contact: `LocalBusiness`
   (or the specific subtype matching the real category, e.g.
   `MedicalBusiness`, `RoofingContractor` — only if accurate).
   Service page: `Service` plus the business as `provider`.
   FAQ section: `FAQPage`. Inner pages: `BreadcrumbList`.
   Do not stack types the page does not support.
2. **Build LocalBusiness from business.json.** Include `name`,
   `url`, `telephone`, `address` (street, city, state, ZIP,
   country), `openingHoursSpecification` from verified hours,
   `areaServed` from real service areas, and `sameAs` with the
   real profile URLs (Google, Facebook, Instagram). Omit any
   field that is empty in `business.json`.
3. **Build Service schema per service page.** `name`,
   `description` (from the page), `provider` referencing the
   business, `areaServed`. Add `offers` with price ONLY when
   that exact price is visible on the page and confirmed by
   the client. No price on page = no price in schema.
4. **Build FAQPage from visible FAQs.** Copy questions and
   answers exactly as shown. If the FAQ is not visible to
   visitors, it does not go in schema. Keep answers factual —
   an AI may quote them verbatim.
5. **Add BreadcrumbList** matching the real site structure
   (Home > Services > [Service]). URLs must be the live ones.
6. **Write clean JSON-LD.** One `<script type="application/
   ld+json">` block per type, valid JSON, no trailing commas,
   absolute URLs. Use `@id` references so the business entity
   is defined once and reused, instead of contradictory copies.
7. **Validate before handing over.** Run the markup through
   Google's Rich Results Test / Schema Markup Validator (the
   client or developer can paste it if you cannot browse).
   Fix every error; read warnings and fix the real ones.
   Record what was validated and what was "not checked".
8. **Check page/schema agreement.** Read the page and the
   schema side by side: name, phone, hours, prices, FAQs must
   match exactly. Mismatch is the most common schema failure
   and the fastest way to feed AI tools wrong facts.
9. **Hand over with placement notes.** Deliver each block with
   the page it belongs on and where it goes (head or body end
   is fine for JSON-LD). Note what was deliberately omitted
   and why (unverified), so nobody "helpfully" fills it in
   with invented values later.

## Output

- JSON-LD blocks per page: LocalBusiness, Service, FAQPage,
  BreadcrumbList as applicable, ready to paste
- A field-source list: every value and where it came from
  (`business.json` field or page section)
- Validation result, or "not checked" with the exact test URL
  for the client/developer to run
- An omitted-fields list with reasons

## Quality bar

- Every value traces to `business.json` or visible page
  content. No invented ratings, reviews, prices or hours —
  ever.
- Schema and visible page agree exactly.
- Valid JSON-LD, correct types for the real business category.
- `sameAs` contains only real, live profile URLs.
- No promise of rich results or AI citations; schema aids
  understanding and attribution only.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Validator errors | Fix syntax first (commas, quotes, absolute URLs), then missing required properties for the type. Re-validate; do not ship unvalidated markup. |
| Client asks to add 5-star rating schema | Only with real, visible reviews from a named source and accurate counts. Otherwise refuse — fake review schema risks penalties and misleads AI answers. |
| Hours/prices changed on site but not schema | Update both together, every time. Add schema to the client's change checklist. |
| Plugin already outputs schema | Check for duplicates and conflicts before adding more. Two LocalBusiness blocks with different phones confuse machines more than one correct block. |
| Rich results do not appear | Normal — Google decides. Schema makes the page eligible and understandable; report that honestly. |
