# Stage 12 CMS report: most-expensive-wedding-dress

**Draft URL/ID:** not uploaded. Package only, as instructed: this cloud session has no browser, so no browser was opened and the CMS was not touched. `content-system/cms/field-map.md` also says `Status: NOT YET MAPPED` (not confirmed). Nothing was saved, published or scheduled in the CMS.

**Status:** Draft only. Never publish; a human clicks Publish.

## Package
- `content/posts/most-expensive-wedding-dress/11-publish-package.json` (stage 11, status draft, validates)
- `content/posts/most-expensive-wedding-dress/11-body.md` (08-final.md wording unchanged; front matter and 104 fact markers removed; H1, the 2 META comments and 5 IMAGE SLOT comments kept; no CTA marker comments; all links exactly as in 08-final.md, including the 4 UTM links; internal links relative; no [[VERIFY]] markers)
- `content/posts/most-expensive-wedding-dress/booking-checklist.md` (couture gown planning checklist, questions only: atelier, travel, venue; no claims, no prices)
- Type: **REFRESH** of the existing post, in place.
- H1 and title: What Are the Most Expensive Wedding Dresses Ever Made?
- Slug: most-expensive-wedding-dress (**do not change; no redirect for this URL**). URL kept: /style-advice/most-expensive-wedding-dress (canonical https://weddedwonderland.com/style-advice/most-expensive-wedding-dress)
- Categories: Style Advice (primary), Wedding Dresses, Trends & Celebrity (as in 01-brief.json)
- Tags: wedding dresses, couture wedding dresses, royal wedding dresses, celebrity wedding dresses, most expensive wedding dresses, bridal fashion
- Author/byline: **Mark Tuason**, the existing live byline recorded in 01-brief.json. Flagged: confirm it is kept.
- Meta title: Most Expensive Wedding Dresses Ever Made and What They Cost. **Replaces the old meta title "Most Expensive Wedding Dresses Ever Made, Ranked by Cost"** (the list is no longer ranked).
- Meta description: The most expensive wedding dresses ever made, from diamond showpiece gowns to royal and celebrity couture, with each reported price, designer and year. (08-final.md and 02-seo.json agree)
- Focus keyword: most expensive wedding dresses. OG image: featured slot.
- Excerpt: 256 chars, no figures.
- Key takeaways: 4. FAQ: 6 pairs. Schema: Article (author Mark Tuason, publisher Wedded Wonderland, articleSection Style Advice), BreadcrumbList (Home > Style Advice > post), FAQPage with the 6 FAQs; datePublished left empty.
- CTAs (from 09-cro.json, already inline in the body, once each, relative links):
  - primary: Wedded Concierge, end of "Celebrity wedding dresses with reported price tags" (`utm_content=primary`)
  - lead magnet: destination magazines, "Planning a wedding around a couture gown" (`utm_content=magnet`)
  - secondary: Wedded Concierge, end of "Planning a wedding around a couture gown" (`utm_content=secondary`)
  - closing: Wedded Concierge, final paragraph (`utm_content=closing`)
  - All `utm_source=blog&utm_medium=content&utm_campaign=most-expensive-wedding-dress`.

## Checklist (publish-checklist.md)
- [x] `11-publish-package.json` validates; primary_category equals categories[0]
- [ ] field-map.md CONFIRMED: no (NOT YET MAPPED); not needed for a package-only run
- [ ] Images uploaded with alt and caption: not done, all 5 slots `needed`
- [ ] Featured image: not done (slot `featured` needed; the live Diana image is not to be kept unless its licence is confirmed)
- [ ] Title, slug, excerpt, author: in package, not entered
- [ ] Body: in package, not entered
- [ ] Key Takeaways block: in package, not entered
- [ ] CTA blocks: in package (already inline in the body), not entered
- [ ] FAQ: in package, not entered
- [ ] Categories, then primary category set explicitly to Style Advice: in package; method unknown until the field map is confirmed
- [ ] Tags, SEO fields, schema, internal draft note: in package, not entered
- [ ] Save Draft: not done (no browser in this session)
- [ ] Preview screenshots (desktop, mobile): none taken

## Images
- Place images by the IMAGE SLOT comments in `11-body.md`; each slot's shot brief is in the comment and in the package `images` list:
  - `featured`: featured image (comment under the H1)
  - `jewelled-couture`: under "Diamond and pearl showpiece gowns"
  - `royal-gowns`: under "Royal wedding dresses and what they cost"
  - `celebrity-gowns`: under "Celebrity wedding dresses with reported price tags"
  - `couture-detail-still-life`: under "What makes a couture wedding gown so costly"
- All 5 slots are `needed`; no files exist yet. Licensed stock or owned shoots only. **Real dresses and real people (royal, celebrity, designer) are never used and never AI-generated.** AI only as a fallback for the couture-detail-still-life slot, with Nic's approval, captioned exactly "Illustrative image".
- **The live page's existing images, including the Diana featured image, must be checked for licence before any is kept.** If a licence cannot be shown, remove the image.
- Do not publish with `[[IMAGE NEEDED]]` or `[[VERIFY licence]]` captions.

## Before publish
- **URL-move warning: after saving, check the URL is still exactly /style-advice/most-expensive-wedding-dress** (category path and slug). If the CMS has moved it (a default path, another category, or a slug with a suffix such as `-2`), do not publish; fix it first. This is a live, ranking URL.
- **Prices:** every price in the post is a reported figure, linked at the claim, in its source's currency and year (no AUD conversions). Nic signs off each one, and **every reported price must be rechecked against its linked source at publication**:
  - Renee Strauss and Martin Katz: US$12 million (2006), Guinness World Records
  - Hany El Behairy: US$15 million (2020), brand's own figure, Evening Standard
  - Yumi Katsura: one billion yen (undated house valuation) and £5 million (Harper's Bazaar, 2016)
  - Diana: £9,000 (1981) and later estimates of £80,000 (as at 2016), Harper's Bazaar
  - Catherine: rumoured around £250,000 (2011), not confirmed by Clarence House, Harper's Bazaar
  - Kim Kardashian: US$400,000 (2014), Harper's Bazaar
  - Amal Clooney: US$380,000 gown within a wedding of around £8 million (2014), Harper's Bazaar
  - Victoria Swarovski: rumoured £700,000 (2017), Harper's Bazaar
- **Guinness World Records:** the guinnessworldrecords.com record page showed a test placeholder on 2026-12-04, so the post cites the guinnessworldrecords.ae record. Recheck it at publication.
- **Flowercard:** the live page's Flowercard price links are removed in this refresh; do not carry any back from the live version.
- **[[VERIFY]]: none in the body.**
- Author: confirm the Mark Tuason byline is kept.
- Nic to approve the Wedded Concierge lines (primary, secondary, closing) and the magazine link.
- The body starts with the two META comments and the H1. If the CMS renders the title field as the H1, delete the body H1 line so the page has one H1; the META comments are reference only (the values go in the SEO fields).
- Set datePublished at publish (keep the original publish date if the CMS preserves it, with a modified date).

## Redirects and after publish
- `/the-10-most-expensive-wedding-dresses-of-all-time` **already redirects** to this URL. Keep it.
- **Recommended 301** from `/the-most-expensive-celebrity-wedding-dresses-of-all-time` (live 2017 page, direct overlap) to `/style-advice/most-expensive-wedding-dress` after the refresh publishes. Team decision; not done by this stage.
- Add the 3 backlinks in 02-seo.json `backlinks_to_add` (from `/how-much-does-the-average-wedding-dress-cost`, `/9-of-the-most-expensive-weddings-of-all-time` and `/style-advice/wedding-dress-styles`).
- Add the page to link-map.csv on the next `/wedded-linkmap` run.

## Mismatches
- None checked on screen: package-only run, and the CMS field map is still not mapped. To upload through the browser later, run `/wedded-cms-discovery` in a logged-in Chrome tab, then `/wedded-blog resume=most-expensive-wedding-dress`.
