# Stage 12 CMS report: german-wedding-traditions

**Draft URL/ID:** not uploaded. Package only, as instructed: no browser was opened and the CMS was not touched. `content-system/cms/field-map.md` also says `Status: NOT YET MAPPED` (not confirmed). Nothing was saved, published or scheduled in the CMS.

**Status:** Draft only. Never publish; a human clicks Publish.

## Package
- `content/posts/german-wedding-traditions/11-publish-package.json` (stage 11, status draft, validates)
- `content/posts/german-wedding-traditions/11-body.md` (08-final.md wording unchanged; front matter and 119 fact markers removed; H1, byline line, the 2 META comments and 6 IMAGE SLOT comments kept; no CTA marker comments; all links exactly as in 08-final.md, including the 4 UTM links, each once; internal links relative; no [[VERIFY]] markers; no link to the 404 /expert-advice/wedding-traditions)
- `content/posts/german-wedding-traditions/booking-checklist.md` (German traditions planning checklist: which customs to keep, questions for family, venue and celebrant, the civil ceremony only as the copy states it, linking /destination-weddings/getting-married-in-germany)
- Type: **REFRESH** of the live page, in place.
- H1, title and meta title: German Wedding Traditions and What Each Custom Means (replaces the live H1 "What Are the German Wedding Traditions You Did Not Know?" and the old meta title "German Wedding Traditions: What Each Custom Means"; the Article headline in the schema matches)
- Slug: german-wedding-traditions (**do not change**). URL kept: /expert-advice/german-wedding-traditions (canonical https://weddedwonderland.com/expert-advice/german-wedding-traditions). **No new redirects.**
- Categories: Expert Advice (primary, kept as live), Culture (secondary)
- Tags: german wedding traditions, polterabend, german wedding customs, wedding traditions, destination weddings
- Author/byline: **change from Ayrton Christian Braga to Joseph Joshua Ngushual** (the person's choice). Flagged: confirm, including that the first-person judgements are his to sign. Also fix the og article:author (live: "Christian Baga").
- Meta description: German wedding traditions from the Polterabend to the veil dance, what each custom means, and which ones travel to a wedding outside Germany. (from 02-seo.json; 08-final.md agrees)
- Focus keyword: german wedding traditions. OG image: featured slot.
- Excerpt: 193 chars, no figures.
- Key takeaways: 4. FAQ: 6 pairs, as in 08-final.md (replaces the live FAQ).
- Schema: Article (author Joseph Joshua Ngushual, publisher Wedded Wonderland, articleSection Expert Advice), BreadcrumbList (Home > Expert Advice > post), FAQPage with the 6 FAQs. **FAQPage @id is https://weddedwonderland.com/expert-advice/german-wedding-traditions#faq and its url is this URL.** datePublished and dateModified left empty.
- CTAs (from 09-cro.json, already inline in the body, once each, relative links, order primary, secondary, magnet, closing):
  - primary: Wedded Concierge, below the "German wedding traditions at a glance" table (`utm_content=primary`)
  - secondary: Wedded Concierge, end of "Games and customs at the celebration" (`utm_content=secondary`)
  - lead magnet: Wedded Wonderland magazine, end of the regional section (`utm_content=magnet`)
  - closing: Wedded Concierge, final paragraph (`utm_content=closing`)
  - All `utm_source=blog&utm_medium=content&utm_campaign=german-wedding-traditions`. This fixes the live page's duplicated `secondary`.

## Draft note for the editor (in the package `draft_note`)
- **Replace the whole body** with 11-body.md; do not merge. The live body still has the long Standesamt section (Hannover CNI and exemption, Smartraveller CNI, Schengen, EES, the "Getting Married in Germany from Australia" H3), the "nearly 350,000 marriages in 2024" statistic, a CTA implying Concierge handles Standesamt paperwork, the note saying the Hamburg guide and deutschland.de were not drawn on, and two links to the 404 /expert-advice/wedding-traditions. None may survive.
- Headings in sentence case exactly as in the copy, no colons. The pre-wedding H2 is "German pre-wedding traditions".
- Show an updated date on the page; keep the original publish date if the CMS preserves it.

## Checklist (publish-checklist.md)
- [x] `11-publish-package.json` validates; primary_category equals categories[0] (Expert Advice)
- [ ] field-map.md CONFIRMED: no (NOT YET MAPPED); not needed for a package-only run
- [ ] Images uploaded with alt and caption: not done, all 6 slots `needed`
- [ ] Featured image: not done (slot `featured` needed)
- [ ] Title, slug, excerpt, author: in package, not entered
- [ ] Body: in package, not entered
- [ ] Key Takeaways block: in package, not entered
- [ ] CTA blocks: in package (already inline in the body), not entered
- [ ] FAQ: in package, not entered
- [ ] Categories, then primary category set explicitly to Expert Advice: in package; method unknown until the field map is confirmed
- [ ] Tags, SEO fields, schema, internal draft note: in package, not entered
- [ ] Save Draft: not done (package-only run)
- [ ] Preview screenshots (desktop, mobile): none taken

## Images
- Place images by the IMAGE SLOT comments in `11-body.md`:
  - `featured`: featured image (comment under the byline). If the live Brautentführung hero cannot be cleared, use the log-sawing fallback and rewrite the alt.
  - `polterabend`: end of "The Polterabend and its broken porcelain"
  - `brautschuh`: end of "Saving coins for the bridal shoes"
  - `rings`: end of "Rings on the right hand" (caption must not claim a right hand unless shown)
  - `baumstamm`: before "Baumstamm sägen, sawing the log" (caption says it shows the tool, not a wedding, with the date)
  - `schleiertanz`: end of "Schleiertanz, the veil dance" (caption describes a veil only unless the dance is shown)
- All 6 slots are `needed`, captions `[[VERIFY licence: credit]]`. The live hero is of unknown source and the live Unsplash images have no recorded photo page or licence: keep each only once cleared. **Never AI** for real weddings, people or places.
- The `standesamt` slot was dropped with the Standesamt section: remove the live Neues Rathaus image.
- Do not publish with `[[IMAGE NEEDED]]` or `[[VERIFY licence]]` captions.

## Before publish
- **URL-move warning: after saving, check the URL is still exactly /expert-advice/german-wedding-traditions** (category path and slug). If the CMS has moved it (a default path, another category, or a slug with a suffix such as `-2`), do not publish; fix it first. This is a live URL.
- **Schema:** make sure the old FAQPage and author are gone and only the new FAQPage is output.
- **Prices:** none in the post, so no price sign-off. Nic to approve the Wedded Concierge lines and the magazine link.
- **[[VERIFY]]: none in the body**; image licences only.
- The body starts with the two META comments, the H1 and a byline line. If the CMS renders the title field as the H1, delete the body H1; if the author field shows the byline, delete the byline line.

## Redirects and after publish
- No new redirects. /7-german-wedding-traditions-you-didnt-know-about already resolves here (code not seen); check only.
- Request indexing for the URL after publishing.
- Add the backlinks in 02-seo.json `backlinks_to_add` from `/cultural-wedding-traditions-around-the-world` and `/expert-advice/greek-wedding-traditions` (`/destination-weddings/getting-married-in-germany` already links here).
- Link map: add /destination-weddings/getting-married-in-germany and update the /expert-advice/german-wedding-traditions row on the next `/wedded-linkmap` run.

## Mismatches
- None checked on screen: package-only run, and the CMS field map is still not mapped. To upload through the browser later, run `/wedded-cms-discovery` in a logged-in Chrome tab, then `/wedded-blog resume=german-wedding-traditions`.
