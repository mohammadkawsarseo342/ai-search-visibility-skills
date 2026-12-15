---
name: entity-optimization
description: Strengthen how AI tools understand a brand as an entity — consistent name, address, phone, services and categories across the website, Google Business Profile, directories and social profiles, with clear sameAs links between them. Use when the user asks about "entity optimization", "AI confuses our business", "wrong info in ChatGPT answers", "NAP consistency" or wants brand signals cleaned up for AI search.
---

# Entity Optimization

## When to use it

When AI answers describe the business wrongly, confuse it with
another business, or never mention it despite good pages. AI
tools build an internal picture of a business — an entity — from
every mention they can find: website, Google Business Profile,
directories, social profiles, reviews. If those sources
disagree on name, address, phone, services or category, the
picture blurs and the business loses mentions to clearer
competitors. This skill makes the entity unambiguous. It is
unglamorous work and it is often the actual fix.

## Inputs needed — do not guess

Read `templates/business.json` for this client first — it is
the single source of truth for this skill. You also need:

- The client's real profile URLs: Google Business Profile,
  Facebook, Instagram, and any directories they know of
  (Yelp, Bing Places, Apple Maps, industry directories)
- Any wrong facts seen in AI answers (from Skill 01), quoted
  exactly, so fixes can be traced to sources
- The client's confirmation of the one correct business name,
  address format, phone number and primary category

If a profile's current details cannot be viewed, mark it
"not checked". Never report a profile as consistent without
looking at it.

## Exact steps

1. **Freeze the source of truth.** Confirm every field in
   `business.json` with the client: exact business name
   (including punctuation), street address, suite, city,
   state, ZIP, phone, hours, primary category, services,
   service areas. Every fix below copies from this file.
2. **Inventory every mention.** List each place the business
   appears: website contact/about pages, Google Business
   Profile, Bing Places, Apple Maps, Yelp, Facebook,
   Instagram, industry directories. Record name/address/phone
   exactly as shown on each. Mark unviewable ones "not
   checked".
3. **Diff against the source of truth.** Flag every mismatch:
   old address, tracking phone number, name variations
   ("ABC Med Spa" vs "ABC MedSpa"), wrong category, services
   listed that are not offered, missing services that are.
   Wrong facts in AI answers usually trace to one of these.
4. **Fix in priority order.** Google Business Profile first
   (it feeds Google AI Overviews heavily), then the website,
   then major directories, then social profiles. The client
   or account owner makes changes in accounts you cannot
   access; give exact before/after values to paste. Never ask
   for passwords — the client logs in themselves.
5. **Make the website state the entity plainly.** Business
   name, address, phone and hours in text on the contact page
   and footer; an About page saying what the business is, who
   runs it, where, and since when (only verified facts);
   service pages naming service + city. Then add LocalBusiness
   schema with `sameAs` links to the real profiles (Skill 05).
6. **Connect the profiles.** Each profile links to the website;
   the website links back to each profile. Same logo, same
   name, same category wording everywhere. These mutual links
   are how AI tools confirm all mentions are one entity.
7. **Strengthen topic association.** The business should be
   consistently described with its real services and city in
   profile descriptions, categories and page titles — the
   entity is "brand + services + place", not just a name.
   Do not add services or cities the business does not serve.
8. **Handle duplicates and old listings.** Duplicate Google or
   directory listings split the entity. Report them to the
   client with the merge/removal path for that platform;
   only the owner can usually complete it. Track status in
   the audit file; do not claim removal until confirmed.
9. **Re-test and record.** After fixes are live, re-run the
   audit prompts (Skill 01/10) and record whether wrong facts
   persist. AI answers lag behind source fixes — report the
   lag honestly instead of promising instant correction.

## Output

- `work/<client>-entity-audit.md` — inventory of mentions,
  exact mismatches vs `business.json`, fix status per profile
- A paste-ready fix list for the client: profile, field,
  current value, correct value
- Website entity fixes: contact/about text and `sameAs` list
  for Skill 05

## Quality bar

- One source of truth (`business.json`, client-confirmed);
  every fix copies from it exactly.
- No profile reported as checked or consistent without being
  viewed; gaps say "not checked".
- No invented services, cities, credentials or history to
  make the entity look bigger.
- No passwords requested; account changes are made by the
  owner or with their direct login.
- No promise that cleanup guarantees AI mentions — it removes
  confusion, which is necessary but not sufficient.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| AI gives the old address | Find every listing still showing it (step 3), fix at each source, then re-test after a lag. Editing only the website is not enough. |
| Two businesses with similar names get mixed | Sharpen distinguishing facts everywhere: full legal/trading name, city, category, website links. Schema `sameAs` (05) helps disambiguate. |
| Client cannot access an old directory listing | Use the platform's claim/recovery process as the owner; document it as pending, not fixed. |
| Name differs across profiles ("LLC" here, not there) | Pick the one customer-facing name with the client and standardise everywhere. |
| Everything consistent, still not mentioned | Entity is necessary, not sufficient. Move to content depth (07), citation conditions (03) and competitor gaps (08). |
