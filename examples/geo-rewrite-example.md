# Worked Example: GEO Rewrite of a Service Page

> **EXAMPLE — read this first.** Example Glow Med Spa is a
> fictional business and every fact below comes from the
> sample file `templates/business-example.json`. This shows
> the rewrite workflow only. No citation, ranking, traffic
> or result is claimed for this page, before or after.

The page: a Botox service page that AI tools skip. The
audit prompt it should answer: "Where can I get Botox in
Springfield, and how much does it cost?"

## Before — weak page intro

> Welcome to Example Glow Med Spa, your premier destination
> for beauty and rejuvenation! We are the #1 rated medspa
> in the area, trusted by over 10,000 happy clients. Our
> world-class team uses state-of-the-art technology to help
> you look and feel your absolute best. Your journey to a
> more youthful, radiant you starts here. Book today and
> experience the difference everyone is talking about!

What Skill 09 (AI Search Content Auditor) flags:

- No direct answer: service, city and price never appear
  in the opening, so an AI has nothing accurate to lift.
- Fake-sounding claims: "#1 rated" and "10,000 happy
  clients" have no source. If an AI quoted them, the
  business would own a claim it cannot prove.
- Filler instead of facts: "premier", "world-class",
  "state-of-the-art", "journey" — adjectives an AI cannot
  verify and a customer cannot use.
- No structure: one paragraph, no headings, no FAQ, no
  phone number in text. Nothing extractable, nothing
  attributable.

## After — GEO rewrite (Skill 02)

Facts used: only values from `business-example.json`
(Botox from $12 per unit, consultation required before
first treatment, Springfield IL, phone (555) 014-2200,
hours Mon–Fri 9 AM–6 PM, Sat 9 AM–2 PM, Sun closed).
Anything not in that file is marked `[NEEDS]` for the
client instead of being invented.

---

# Botox in Springfield, IL

Example Glow Med Spa offers Botox injections in
Springfield, IL for forehead lines, frown lines and
crow's feet, starting at $12 per unit. A consultation is
required before your first treatment, so the provider can
confirm Botox is right for you and how many units you
need. Call (555) 014-2200 to book.

## How much does Botox cost in Springfield?

Botox at Example Glow Med Spa starts at $12 per unit.
Your total depends on how many units your treatment areas
need, which the provider confirms at your consultation
before treatment. [NEEDS: typical unit range per area, if
the client wants it published.]

## What does Botox treat?

Botox is a wrinkle relaxer injection used for forehead
lines, frown lines between the brows, and crow's feet at
the corners of the eyes. It relaxes the muscles that form
those lines. It does not add volume — for lips and cheeks,
see dermal fillers.

## How long does Botox last?

[NEEDS: client-confirmed results timeline. Do not publish
a duration from memory or from a competitor's page.]

## Who should skip Botox?

[NEEDS: client-confirmed guidance — for example pregnancy,
certain medical conditions, or a recent treatment. This
section must come from the provider, not from AI.]

## Book a Botox consultation in Springfield

Example Glow Med Spa, 123 Main Street, Suite 200,
Springfield, IL 62701. Open Monday–Friday 9 AM–6 PM,
Saturday 9 AM–2 PM, closed Sunday. Call (555) 014-2200
to book your consultation.

## Botox questions, answered

**How much is Botox per unit in Springfield?**
At Example Glow Med Spa, Botox starts at $12 per unit.
The provider confirms your unit count at consultation.

**Do I need a consultation before Botox?**
Yes. A consultation is required before your first Botox
treatment at Example Glow Med Spa.

**Where is Example Glow Med Spa located?**
123 Main Street, Suite 200, Springfield, IL 62701. The
spa also serves Chatham, Rochester and Sherman.

---

## What changed, and which skill drove it

| Change | Why | Skill |
| --- | --- | --- |
| Direct answer first: service + city + starting price + phone in the opening paragraph | AI tools lift early, self-contained paragraphs; the old intro gave them nothing to quote | 02 |
| Deleted "#1 rated" and "10,000 happy clients" | Unverifiable claims; if quoted by AI, the business owns a claim it cannot prove | 09 |
| Cut filler adjectives, replaced with facts | Specific beats vague for AI extraction and for humans deciding | 02 |
| H1 names service + city; H2s are customer questions | Each section can be quoted alone and still make sense | 02 |
| Cost section explains what sets the total | Answers the cost prompt honestly without inventing a total price | 03 |
| "Who should skip it" section added as [NEEDS] | Completeness is what cited pages have; the content must come from the provider | 03 |
| FAQ mirrors the visible questions | Extractable Q&A, and the same text can go into FAQPage schema (`templates/schema-examples.md`) | 02 |
| Name, address, hours, phone in plain text | AI cannot cite or attribute facts it cannot read | 09 |
| Results timeline left as [NEEDS] | A duration from memory is an invented medical claim | 09 |

Skill 03 (AI Citation Analyzer) check on the rewrite:
direct answer present, facts traceable to business.json,
entity named (business, city, phone), structure clean,
FAQ present. Still missing until the client confirms:
results timeline, who-should-skip guidance, typical units.
Those gaps are reported as `[NEEDS]`, not filled in.

## After publishing

1. Client confirms or removes every `[NEEDS]` item.
2. Add Service + FAQPage schema from the visible text.
3. Wait for indexing, then re-test the audit prompt by
   hand in ChatGPT, Google AI Overviews and Perplexity
   and record what actually changed (`templates/
   ai-visibility-tracker.md`, Skill 10).
4. Report the recorded result — mentioned or not — never
   a promised one. A clear page is eligible to be cited;
   citation itself is never guaranteed.
