# Client Intake — Collect This Before Running Any Skill

Good output needs real facts. Collect everything below from the
client **before** you run a skill, put it into `business.json`,
and Claude will never need to guess.

**The rule: an empty field means ask the client. It never means
invent.** If the client does not answer, leave the field empty
and let the skills mark it `[NEEDS]`.

---

## 1. Business facts (go into `business.json`)

| Field | Client's answer |
| --- | --- |
| Exact business name (as on the sign / Google listing) | |
| Street address | |
| City, state, ZIP | |
| Phone number (the one customers should call) | |
| Email for enquiries | |
| Website URL | |
| Opening hours, each day | |
| Year founded (only if the client confirms it) | |
| Owner / main provider name and title | |
| Short description in the client's own words | |

## 2. Services and prices

| Service (exact name the client uses) | Price if public | Notes (who it is for, how long it takes) |
| --- | --- | --- |
| | | |
| | | |
| | | |

- Prices only if the client publishes them or agrees to publish.
  If prices are "call for a quote", write that — do not estimate.
- Cities / areas served, exactly as the client defines them:

| City / area | Served? (yes/no) | Notes |
| --- | --- | --- |
| | | |
| | | |

## 3. Profiles and links

| Profile | URL | Who controls it? |
| --- | --- | --- |
| Google Business Profile | | |
| Facebook Page | | |
| Instagram | | |
| YouTube | | |
| LinkedIn | | |
| Yelp | | |
| Apple Maps / Bing Places | | |
| Other directories | | |

## 4. Competitors and customers

- Competitors the client names (the ones they lose customers to,
  not a list you invent):
  1.
  2.
  3.
- Questions customers actually ask, in their words — from calls,
  messages, front desk, reviews:
  1.
  2.
  3.
  4.
  5.
- What makes customers choose this business? (Client's words,
  specific — not "quality service".)
- Any real reviews, ratings or testimonials the client can prove
  and approves quoting? Source link for each:

## 5. Rules and approvals

- What must **never** be claimed? (e.g. no prices, no
  before/after photos, no medical claims, no staff photos,
  a person who must not appear in content)
- Who approves content before it is published? Name + how to
  reach them:
- How fast do they usually approve? (Same day / few days)
- Anything seasonal — offers, events, holiday hours — with
  exact dates? Only confirmed ones:

---

## Message to send the client

Copy, adjust the brackets, send as one message:

```text
Hi [name], before I start the AI search visibility work, I need
a few facts from you so everything we publish is accurate.

Could you please confirm:
1. Exact business name, address, phone and opening hours
2. Your main services, and prices if you are happy to publish them
3. Cities/areas you serve
4. Links to your Google profile, Facebook, Instagram and any
   other listings
5. Your top 3 competitors
6. The questions customers ask you most often
7. Anything we must never claim or publish
8. Who approves content before it goes live

If anything is easier by phone, we can do a 15-minute call
instead. Thank you!
```

## After the client replies

1. Fill `templates/business.json` from the answers — copy facts
   exactly, do not "improve" names, hours or prices.
2. Anything still blank stays blank. Note it here as an open
   question for the client; the skills will flag it `[NEEDS]`.
3. Only then start skill 01 (AI Visibility Audit) — see
   `WORKFLOW.md` for the full order.
