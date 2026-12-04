# Google Maps No-Website Leads

Find US local businesses on Google Maps that have **no website listed** — plumbers, electricians, roofers, landscapers, pest control, cleaners, movers, handymen and more. A business visible on Maps but with no website is a prospect for a web design, local SEO or online-presence offer — and this Actor hands you the list.

Pull **no-website leads for US local businesses** — trades and services that customers can find on Maps but cannot reach online — straight from Google Maps, with the phone number shown on Maps attached so you can call them.

You get one structured record per business: **place data** (name, category, address, phone as shown on Maps, rating, review count, Maps URL) — and nothing else, because there is no website to extract contacts from. The input comes prefilled with a US search pack covering Austin, Seattle, Portland, Denver, Chicago, New York, Los Angeles and San Francisco, and the proxy country is prefilled to **US**, so categories and addresses render the way a US buyer sees them.

Built for **agencies that sell websites to local businesses** — web design, local SEO, online-presence packages — and for anyone building a prospect list of trades and services that are visible on Maps but have no website yet.

## Quickstart

Default input — eight US trades/services across eight cities; swap in your own terms and cities:

```json
{
  "searchTerms": [
    "plumber in Austin",
    "electrician in Seattle",
    "roofing contractor in Portland",
    "landscaper in Denver",
    "pest control in Chicago",
    "house cleaning in New York",
    "moving company in Los Angeles",
    "handyman in San Francisco"
  ],
  "maxPlaces": 200,
  "onlyNoWebsite": true,
  "proxyCountry": "US"
}
```

One trade + one city per term, written exactly as a local customer would type it into Maps. To cover several markets, duplicate the pack per city. To go deep on one trade (say, every plumber in Austin), keep a single term and raise `maxPlaces`. Businesses are deduplicated by Google place ID across all terms, so overlapping terms never double-charge you. `maxPlaces` counts the businesses *examined* — only the ones with no website are pushed to the dataset and charged.

**US search wording that works well on Maps:** `plumber`, `electrician`, `roofing contractor`, `landscaper`, `pest control`, `house cleaning`, `moving company`, `handyman`, `garage door repair`, `tree service`, `carpet cleaning`, `junk removal`, `locksmith`, `concrete contractor`, `pressure washing`.

## Use cases

- **Agency prospecting for web design** — build lists of local trades with no website, then pitch the website.
- **Local SEO and online-presence offers** — the same list works for Google Business Profile setup, review management and local ads.
- **City-by-city territory lists** — the prefilled pack covers Austin, Seattle, Portland, Denver, Chicago, New York, Los Angeles and San Francisco; duplicate it per city.
- **Market research** — ratings and review counts for any US local niche, filtered to the businesses that are hardest to reach online.

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Place scraped** | **$0.004 / business** | For every no-website business record in the dataset |
| **Lead scraped** | **$0.10 / lead** | **Only** when a business's website yields at least one public email or phone (`contactFound: true`) — which **does not happen in no-website mode** |

In no-website mode every record costs exactly $0.004 — there is no premium lead charge, because there is no website to extract a contact from. A business with a website is dropped by the filter before it is pushed, so you never pay for it. Turn `onlyNoWebsite` off and the Actor behaves like the general engine: every place is kept and the $0.10 lead charge applies when a website yields a contact.

## How it works

1. **Maps phase (browser).** For each search term, the Actor opens `google.com/maps/search/<term>` in Chromium through Apify Proxy (residential by default, exit IP pinned to the US unless you change `proxyCountry`), dismisses the consent dialog if shown, scrolls the results feed and harvests every result card. It then navigates to each place page directly and reads the detail panel. Places are deduplicated by Google place ID across all search terms.
2. **No-website filter.** Every place is checked against the website field from its Maps detail panel. With `onlyNoWebsite` on (the default), only businesses with **no website listed** are kept. Website-having places were examined — they count against `maxPlaces` — but are dropped before anything is pushed or charged.
3. **Contact phase (plain HTTP, no browser).** Skipped in no-website mode: there are no websites to visit, so records carry `contactFound: false` and `_contact: null`. With `onlyNoWebsite` off, the Actor fetches each kept business's homepage plus up to 3 likely contact pages and extracts public emails, phones and social links, exactly like the general engine.

If Google serves its bot-detection "sorry" page for a search (rare through residential IPs), the Actor detects it, marks that term `BLOCKED_BY_GOOGLE` in the run metrics and finishes honestly with whatever it has — it does not crash or fabricate results.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `searchTerms` | string array | eight-term US pack (Austin / Seattle / Portland / Denver / Chicago / New York / Los Angeles / San Francisco) | One trade + one city per term, typed exactly as in Google Maps. |
| `maxPlaces` | integer | `200` | Cap on unique businesses *examined* across all terms (max 1000). Only no-website businesses are pushed. |
| `onlyNoWebsite` | boolean | `true` | The defining filter — keep only businesses with no website listed on Maps. Turn off for the unfiltered parent behaviour. |
| `extractContacts` | boolean | `true` | Only applies when `onlyNoWebsite` is off (no websites to visit in no-website mode). |
| `proxyGroup` | string | `RESIDENTIAL` | Apify Proxy group for the Maps browser phase. Residential is strongly recommended. |
| `proxyCountry` | string | `US` | Exit-IP country. Prefilled to the US; change only when retargeting the pack to another market. |
| `useApifyProxy` | boolean | `true` | Off only for local diagnostics. |

## Output — one record per no-website business

| Field | Description |
|---|---|
| `name` | Business name. |
| `category` | e.g. "Plumber", "Electrician". |
| `address` | Address as shown on Maps. |
| `phone` | Phone as shown on Maps — your contact route, since there is no website. Every record with a Maps listing phone is callable. |
| `website` | Always `null` in no-website mode — that is the point of the filter. |
| `rating` / `reviewsCount` | Rating and review count from Maps — your prioritisation signal (a 4.8-star plumber with 200 reviews and no website is a different prospect from a 3.9 with 12). |
| `mapsUrl` | Link to the place on Google Maps. |
| `featureId` | Maps feature id (`0x…:0x…`). |
| `placeId` | Google `ChIJ…` place id — the deduplication key. |
| `searchTerm` | Which search produced this business. |
| `contactFound` | Always `false` in no-website mode (no website to extract from). |
| `_contact` | Always `null` in no-website mode. |

A run summary (businesses examined, no-website businesses kept, per-search states such as `RENDERED` / `BLOCKED_BY_GOOGLE`) is stored in the key-value store record `metrics` and printed at the end of the run log.

### Sample record (real output)

From the pre-publish test run (`handyman in Austin`, 30-place cap): **30 businesses examined, 4 with no website listed — a 13.3% no-website rate** — and 2 of the 4 list a phone on Maps. One of the 4, verbatim:

```json
{
  "name": "HMS Handyman Services of Austin",
  "category": "Handyman/Handywoman/Handyperson",
  "address": "4505 Terry-O Ln #201, Austin, TX 78745",
  "phone": "512) 787-9725",
  "website": null,
  "rating": 4,
  "reviewsCount": 25,
  "mapsUrl": "https://www.google.com/maps/place/HMS+Handyman+Services+of+Austin/data=!4m7!3m6!1s0x8644b499216a32e3:0xa3d94e5a11a93b69!8m2!3d30.2139432!4d-97.7597996!16s%2Fg%2F11gz6vsgq!19sChIJ4zJqIZm0RIYRaTupEVpO2aM?authuser=0&hl=en&g_ep=EgoyMDI2MTEzMC4wIJJjKgBIAVAD&rclk=1",
  "featureId": "0x8644b499216a32e3:0xa3d94e5a11a93b69",
  "placeId": "ChIJ4zJqIZm0RIYRaTupEVpO2aM",
  "searchTerm": "handyman in Austin",
  "contactFound": false,
  "_contact": null
}
```

The other three kept records were Handyman Mike (5★ / 1 review, no phone listed), The Fixer (5★ / 8 reviews, no phone listed) and COMPLETE CULTURE SERVICES LLC (5★ / 4 reviews, phone `512) 848-6798`). Two of the four carry a Maps phone — those are the immediately callable leads; the two without a phone are still prospects (name + address + Maps URL). Note the phone format `512) 787-9725` — that is the number exactly as Maps shows it. A first smoke attempt on `plumber in Austin` (10-place cap) returned 0 no-website businesses — all 10 top-ranked plumbers had websites — so the pack's handyman term and deeper caps are the better smoke; top-ranked results in established trades usually have websites, and the no-website businesses sit deeper in the results.

**Cost per lead, in plain numbers:** in no-website mode a lead costs exactly $0.004 — the place event, and nothing else. A 200-business examination that keeps 40 no-website leads costs $0.16 in place events, plus the $0.0002 Actor start. Every run's summary reports how many businesses were examined and how many were kept, so you can price your client report or your resale list from real numbers, not promises.

## Run it on a schedule

US local businesses gain and lose websites constantly. Run this Actor on a monthly schedule per trade and city, and diff the fresh list against the last one — new no-website businesses are new prospects, and businesses that gained a website drop off the list.

## FAQ

**What if a business has a website?** With `onlyNoWebsite` on, it is dropped — you never see it and never pay for it. Turn the filter off and the Actor keeps every place and extracts contacts from websites like the general engine.

**Do I get emails?** No — in no-website mode there is no website to extract an email from. The contact route is the phone number shown on Maps. If a record has no Maps phone either, it is still a lead (name + address + Maps URL), just one you reach by other means.

**Could a business on the list actually have a website?** Possibly, rarely. The filter reads the website field from the Maps detail panel; if Maps fails to serve that field for a place, the Actor treats it as no-website. Spot-check before pitching — a business whose website simply did not render is a false positive, not a prospect.

**Chains and multi-location businesses — do I get duplicates?** Two kinds, two answers. The *same location* surfaced by several of your search terms is deduplicated by Google place ID before anything is pushed or charged — you never pay twice for one business. *Different locations* of a chain are separate records on purpose: each location has its own phone, its own reviews and its own manager, and for local outreach the location is the buying unit.

**Do you charge for duplicates?** No. Deduplication by place ID happens before pushing and charging.

**Can I use it from the API / n8n / Make / Zapier?** Yes — like every Apify Actor it runs via the Apify API and the official integrations. Send the input JSON, read the default dataset when the run finishes. Run it on a schedule to rebuild a city's trade list monthly and diff against last month's for new businesses and closed ones.

**Which countries are supported?** Anywhere Google Maps has listings. This pack is tuned for the US (US terms, `proxyCountry: US`); for another market, change the cities in the terms and the `proxyCountry` code to match.

## Limitations (stated plainly)

- **DOM-based extraction.** Google Maps changes its markup regularly; the Actor leans on the most stable hooks available (`div[role="feed"]`, `data-item-id` attributes, the panel `h1`), but a field coming back `null` usually means a selector drifted, not that the data does not exist. Report it and it gets fixed.
- **No-website is a Maps-field reading, not a web check.** The Actor does not visit a business's (nonexistent) website to confirm the absence — it trusts the Maps detail panel. A small share of records may be businesses whose website simply did not render in the panel. Verify before pitching.
- **No emails in this mode.** The value is the list and the Maps phone, not inbox-ready contacts.
- **Public data only — and your responsibility under US law.** The Actor collects business details that businesses publish on Google Maps. It does not access private data. Cold outreach to US businesses is regulated (CAN-SPAM for email, TCPA for calls/texts — and this Actor gives you phone numbers, so the call rules matter). Use the output for research and consented outreach, and take your own legal advice before running cold campaigns.

## Support

Questions, trade-pack requests, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor saved you a morning of manual list-building, please leave a review — it helps other agencies selling websites to local businesses find it.*

## More from Apitory

Same family, different cut:

- [Google Maps Contacts & Leads](https://github.com/Apitory/google-maps-contacts) — run it on Apify: https://apify.com/apitory/google-maps-contacts
- [Google Maps Home Services Leads](https://github.com/Apitory/google-maps-home-services-leads) — run it on Apify: https://apify.com/apitory/google-maps-home-services-leads
- [Google Maps Dentist Leads](https://github.com/Apitory/google-maps-dentist-leads) — run it on Apify: https://apify.com/apitory/google-maps-dentist-leads
- [Google Maps Lead Extractor for Spain](https://github.com/Apitory/leads-negocios-google-maps) — run it on Apify: https://apify.com/apitory/leads-negocios-google-maps
- [Google Maps Real Estate Lead Extractor](https://github.com/Apitory/google-maps-real-estate-leads) — run it on Apify: https://apify.com/apitory/google-maps-real-estate-leads
- [Google Maps Business Contacts for Germany](https://github.com/Apitory/firmen-kontakte-google-maps) — run it on Apify: https://apify.com/apitory/firmen-kontakte-google-maps
- [Google Maps Restaurant & Hospitality Leads](https://github.com/Apitory/google-maps-restaurant-leads) — run it on Apify: https://apify.com/apitory/google-maps-restaurant-leads
- [Google Maps Law Firm Leads](https://github.com/Apitory/google-maps-law-firm-leads) — run it on Apify: https://apify.com/apitory/google-maps-law-firm-leads
- [Google Maps Coffee Shop Leads](https://github.com/Apitory/google-maps-coffee-shop-leads) — run it on Apify: https://apify.com/apitory/google-maps-coffee-shop-leads
- [Google Maps Gym Leads](https://github.com/Apitory/google-maps-gym-leads) — run it on Apify: https://apify.com/apitory/google-maps-gym-leads
- [Google Maps Salon Leads](https://github.com/Apitory/google-maps-salon-leads) — run it on Apify: https://apify.com/apitory/google-maps-salon-leads
- [Google Maps Auto Repair Leads](https://github.com/Apitory/google-maps-auto-repair-leads) — run it on Apify: https://apify.com/apitory/google-maps-auto-repair-leads
- [Google Maps Vet Leads](https://github.com/Apitory/google-maps-vet-leads) — run it on Apify: https://apify.com/apitory/google-maps-vet-leads
- [Google Maps Hotel Leads](https://github.com/Apitory/google-maps-hotel-leads) — run it on Apify: https://apify.com/apitory/google-maps-hotel-leads
- [Google Maps France Leads](https://github.com/Apitory/google-maps-france-leads) — run it on Apify: https://apify.com/apitory/google-maps-france-leads
- [Google Maps Italy Leads](https://github.com/Apitory/google-maps-italy-leads) — run it on Apify: https://apify.com/apitory/google-maps-italy-leads

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
