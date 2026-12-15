# Entity / NAP Consistency Checklist

AI tools answer "who is this business?" by comparing every
place the business is named. If the name, address, phone,
category or hours disagree between profiles, the AI gets
unsure — and unsure businesses get skipped or described
wrong. This checklist makes every listing say the same
true thing. Work top to bottom; check a box only when you
have seen the live listing yourself.

Source of truth: the client's `business.json`, filled from
the client's website and own words. If a listing disagrees
with business.json, confirm with the client which is
correct before editing either one — never guess.

## 1. The facts to make consistent

Fill this in once from business.json, then compare every
listing against it character for character:

| Field | Correct value (from business.json) |
| --- | --- |
| Business name (exact spelling/punctuation) | |
| Street address + suite | |
| City, state, ZIP | |
| Phone (one primary number) | |
| Website URL | |
| Primary category | |
| Secondary categories | |
| Hours, Mon–Sun (incl. closed days) | |
| Service areas | |

Consistency rules:

- [ ] One business name everywhere — no added keywords
      ("Best MedSpa in Peoria") in the name field anywhere
- [ ] One primary phone number everywhere; tracking
      numbers, if used, do not replace it on profiles
- [ ] Address format identical (St vs Street is minor;
      wrong suite or old address is not)
- [ ] Hours identical, including Saturday/Sunday and
      holiday exceptions where the platform allows them
- [ ] Categories describe the real business; no category
      for a service the business does not offer

## 2. Core listings

- [ ] Google Business Profile — claimed, verified, name/
      address/phone/category/hours match the table,
      website link correct, services listed match
      business.json
- [ ] Website footer — name, address, phone, hours in
      plain text (not only inside an image)
- [ ] Website contact page — same facts, plus service
      areas named in text
- [ ] Website schema — LocalBusiness block matches the
      visible footer (`templates/schema-examples.md`)

## 3. Social profiles

For each: profile name = business name, bio states city
and main service, website link correct, phone/address
filled where the platform allows, profile photo is the
real logo.

- [ ] Facebook Page
- [ ] Instagram
- [ ] LinkedIn company page
- [ ] YouTube channel (About section: city, services,
      website, contact)
- [ ] TikTok (if the business uses it)

## 4. Directories and maps

- [ ] Apple Maps (Apple Business Connect)
- [ ] Bing Places
- [ ] Yelp
- [ ] BBB (Better Business Bureau)
- [ ] Nextdoor business page (if relevant locally)
- [ ] Industry directories the client actually belongs
      to (only real memberships — never invent one)

For each listing record: live URL, date checked, what
was wrong, what you changed. "Not checked" is an honest
entry; a blank you meant to check is not.

| Listing | URL | Date checked | Matches table? | Fix needed |
| --- | --- | --- | --- | --- |
| Google Business Profile | | | | |
| Website footer | | | | |
| Facebook | | | | |
| Instagram | | | | |
| LinkedIn | | | | |
| YouTube | | | | |
| Apple Maps | | | | |
| Bing Places | | | | |
| Yelp | | | | |
| BBB | | | | |

## 5. sameAs URL list builder

Collect the official profile URLs — only profiles the
business controls — for the schema `sameAs` field and
for business.json `social_profiles`:

```text
[Google Business Profile URL]
[Facebook Page URL]
[Instagram URL]
[LinkedIn URL]
[YouTube URL]
[Yelp URL]
```

- [ ] Every URL opens the correct business (click each
      one; do not copy from memory)
- [ ] No personal profiles, no fan pages, no competitor
      or similarly-named business
- [ ] List pasted into schema `sameAs` and business.json
      `social_profiles`, identical in both

## 6. Duplicate listings

Duplicates split reviews and confuse AI tools about which
listing is real. When you find one:

1. [ ] Confirm both listings are the same business (same
       address/phone) and note both URLs
2. [ ] Keep the listing that is claimed/verified and has
       the reviews; that is the survivor
3. [ ] Request a merge/removal of the duplicate through
       the platform's own process (Google: suggest an
       edit / report duplicate; Yelp/Bing/Apple: claim
       then request merge) — never create a third listing
       to "fix" it
4. [ ] If the duplicate has wrong facts (old address,
       old phone), correct or remove those first; wrong
       facts spread to AI answers faster than missing ones
5. [ ] Re-check in 2–4 weeks and record the outcome;
       merges are slow and sometimes need a second request

## 7. Re-check rhythm

- [ ] After any move, phone change, hours change or
      rebrand: redo sections 1–4 the same week
- [ ] Quarterly: spot-check Google, Apple Maps, Bing,
      Yelp and the website footer against the table
- [ ] When AI answers show wrong facts about the
      business: find the listing the wrong fact came from
      and fix it at the source (Skill 04), then re-test
      the prompt (Skill 10) and record what changed
