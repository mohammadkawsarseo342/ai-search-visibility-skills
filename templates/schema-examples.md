# Schema Markup Examples — Copy, Fill From business.json

Copy-paste JSON-LD examples. Replace every
`[fill from business.json]` blank with the client's real,
verified value — or delete the field. Never guess a value
to make the block look complete.

**Hard rule:** never add `aggregateRating`, `review`,
`price` or `openingHours` that are not real and visible on
the page. Invented ratings in schema are fake claims with
extra steps; search engines and AI tools both punish them,
and a customer who catches one stops trusting everything
else on the page.

General rules for every block below:

- Paste inside a `<script type="application/ld+json">`
  tag in the page `<head>` or before `</body>`, exactly as
  shown. One block per type per page is enough.
- Every value must match visible page content: same name,
  same phone, same address, same hours. Schema that
  disagrees with the page teaches AI tools the wrong facts.
- After publishing, validate: Google Rich Results Test
  (search.google.com/test/rich-results) and the Schema.org
  validator (validator.schema.org). Fix every error;
  warnings about optional fields you honestly cannot fill
  are fine to leave.
- Re-validate after any phone, address or hours change.

## 1. LocalBusiness (with sameAs)

Where: homepage and contact page. Use the most specific
`@type` that is true — `MedicalSpa`, `Dentist`,
`RoofingContractor`, `LandscapingBusiness` — from
`business_type` in business.json. `sameAs` lists the
business's own official profiles only (Skill 04 builds
this list); never add a profile the business does not
control.

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "[fill from business.json: business_type]",
  "name": "[fill from business.json: business_name]",
  "url": "[fill from business.json: website]",
  "telephone": "[fill from business.json: phone]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[fill from business.json: street_address + suite]",
    "addressLocality": "[fill from business.json: city]",
    "addressRegion": "[fill from business.json: state]",
    "postalCode": "[fill from business.json: zip]",
    "addressCountry": "US"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "[fill from business.json: hours, 24h format e.g. 09:00]",
      "closes": "[fill from business.json: hours, 24h format e.g. 18:00]"
    }
  ],
  "areaServed": [
    "[fill from business.json: service_areas, one entry per city]"
  ],
  "sameAs": [
    "[fill from business.json: google_business_profile_url]",
    "[fill from business.json: social_profiles, one entry per profile]"
  ]
}
</script>
```

Must match the page: name, phone, address and hours
exactly as printed in the footer/contact section. If
Saturday hours differ, add a second
`openingHoursSpecification` entry — do not average them.
If the business has no public street address
(service-area business), remove `streetAddress` rather
than inventing one.

## 2. Service

Where: each individual service page, one block for that
page's service.

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "[fill from business.json: services[].name]",
  "description": "[fill from business.json: services[].description]",
  "url": "[fill from business.json: services[].url]",
  "provider": {
    "@type": "[fill from business.json: business_type]",
    "name": "[fill from business.json: business_name]",
    "telephone": "[fill from business.json: phone]"
  },
  "areaServed": [
    "[fill from business.json: service_areas, one entry per city]"
  ]
}
</script>
```

Must match the page: the service name and description as
written on the page. Add an `offers`/`price` field only
if the real price is printed on that page — if the price
is "confirmed at consultation", leave price out entirely.

## 3. FAQPage

Where: a page that visibly shows those exact questions
and answers. The schema text must match the visible text;
hidden FAQ schema for questions not on the page is a
spam signal, not a shortcut.

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[exact question as shown on the page]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[exact answer as shown on the page]"
      }
    },
    {
      "@type": "Question",
      "name": "[exact question as shown on the page]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[exact answer as shown on the page]"
      }
    }
  ]
}
</script>
```

Must match the page: word for word is safest. Write the
visible FAQ first (Skill 02), then copy it into the
schema — never the other way around.

## 4. BreadcrumbList

Where: service and location pages below the homepage.
URLs must be the real, live URLs.

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "[fill from business.json: website]"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Services",
      "item": "[real services index URL]"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "[fill from business.json: services[].name]",
      "item": "[fill from business.json: services[].url]"
    }
  ]
}
</script>
```

Must match the page: the actual site structure. If there
is no Services index page, drop that level — do not link
to a page that does not exist.

## 5. WebSite / Organization

Where: homepage only. This names the entity behind the
site; keep it consistent with the LocalBusiness block.

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "[fill from business.json: business_name]",
  "url": "[fill from business.json: website]",
  "publisher": {
    "@type": "Organization",
    "name": "[fill from business.json: business_name]",
    "url": "[fill from business.json: website]",
    "telephone": "[fill from business.json: phone]",
    "sameAs": [
      "[fill from business.json: social_profiles, one entry per profile]"
    ]
  }
}
</script>
```

Must match the page: business name exactly as branded on
the site. Do not add a `logo` URL unless that logo file
really exists at that address.

## Validation checklist

- [ ] Every `[fill from business.json]` blank replaced
      with a verified value or the field deleted
- [ ] No rating, review, price or hours that are not real
      and visible on the page
- [ ] Name, phone, address, hours identical to the
      visible footer/contact text
- [ ] Rich Results Test: no errors
- [ ] Schema.org validator: no errors
- [ ] Live page re-checked after publishing (view source,
      confirm the block survived the CMS/theme)
