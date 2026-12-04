# Stage 12 CMS report: 8-turkish-wedding-traditions-you-didnt-know

**Draft URL/ID:** not uploaded. Package only, as instructed: no browser was opened and the CMS was not touched. `content-system/cms/field-map.md` also says `Status: NOT YET MAPPED` (not confirmed). Nothing was saved, published or scheduled in the CMS.

**Status:** Draft only. Never publish; a human clicks Publish.

## Package
- `content/posts/8-turkish-wedding-traditions-you-didnt-know/11-publish-package.json` (stage 11, status draft, validates)
- `content/posts/8-turkish-wedding-traditions-you-didnt-know/11-body.md` (08-final.md wording unchanged; front matter and 130 fact markers removed; H1, the 2 META comments and 6 IMAGE SLOT comments kept; no CTA marker comments; all links exactly as in 08-final.md, including the 4 UTM links; internal links relative; no [[VERIFY]] markers)
- `content/posts/8-turkish-wedding-traditions-you-didnt-know/booking-checklist.md` (Turkish traditions planning checklist: which customs each family keeps, questions for family, venue and celebrant, legal steps only as the copy states them)
- Type: **REFRESH** of the existing post, in place.
- H1 and title: Turkish Wedding Traditions and What Each One Means (replaces the old H1 "8 Turkish Wedding Traditions You Didn't Know"; the Article headline in the schema matches)
- Slug: 8-turkish-wedding-traditions-you-didnt-know (**do not change**). URL kept: /culture/8-turkish-wedding-traditions-you-didnt-know (canonical https://weddedwonderland.com/culture/8-turkish-wedding-traditions-you-didnt-know)
- Categories: Culture (primary, as on the live page), Wedding Traditions, Cultural Weddings, Destination Weddings, Europe (as in 01-brief.json; confirm against the CMS category list)
- Tags: turkish wedding traditions, kina gecesi, henna night, taki toreni, turkish wedding, traditional weddings
- Author/byline: **Joseph Joshua Ngushual**, the existing live byline recorded in 01-brief.json. Flagged: confirm it is kept.
- Meta title: Turkish Wedding Traditions and What Each One Means (replaces "8 Turkish Wedding Traditions and What Each One Means")
- Meta description: Turkish wedding traditions in the order they happen, from kız isteme and kına gecesi to the red sash, takı and halay, and what each one means. (from 02-seo.json; 08-final.md agrees)
- Focus keyword: turkish wedding traditions. OG image: featured slot.
- Excerpt: 262 chars, no figures.
- Key takeaways: 4. FAQ: 6 pairs, as in 08-final.md (replaces the live 8-question FAQ).
- Schema: Article (author Joseph Joshua Ngushual, publisher Wedded Wonderland, articleSection Culture), BreadcrumbList (Home > Culture > post), FAQPage with the 6 FAQs. **FAQPage @id is https://weddedwonderland.com/culture/8-turkish-wedding-traditions-you-didnt-know#faq and its url is the /culture/8 URL** (the live schema wrongly points at /5-turkish-wedding-traditions-you-didnt-know). datePublished left empty.
- CTAs (from 09-cro.json, already inline in the body, once each, relative links):
  - primary: Wedded Concierge, end of "How Turkish wedding traditions vary by region and family" (`utm_content=primary`)
  - secondary: Wedded Concierge, "Bringing Turkish traditions into your celebration" (`utm_content=secondary`)
  - lead magnet: Wedded Wonderland magazine, same section (`utm_content=magnet`)
  - closing: Wedded Concierge, final paragraph (`utm_content=closing`)
  - All `utm_source=blog&utm_medium=content&utm_campaign=8-turkish-wedding-traditions-you-didnt-know`.

## Checklist (publish-checklist.md)
- [x] `11-publish-package.json` validates; primary_category equals categories[0] (Culture)
- [ ] field-map.md CONFIRMED: no (NOT YET MAPPED); not needed for a package-only run
- [ ] Images uploaded with alt and caption: not done, all 6 slots `needed`
- [ ] Featured image: not done (slot `featured` needed)
- [ ] Title, slug, excerpt, author: in package, not entered
- [ ] Body: in package, not entered
- [ ] Key Takeaways block: in package, not entered
- [ ] CTA blocks: in package (already inline in the body), not entered
- [ ] FAQ: in package, not entered
- [ ] Categories, then primary category set explicitly to Culture: in package; method unknown until the field map is confirmed
- [ ] Tags, SEO fields, schema, internal draft note: in package, not entered
- [ ] Save Draft: not done (package-only run)
- [ ] Preview screenshots (desktop, mobile): none taken

## Images
- Place images by the IMAGE SLOT comments in `11-body.md`:
  - `featured`: featured image (comment under the H1)
  - `henna-night`: under "Kına gecesi, the henna night"
  - `gelin-alma-davul-zurna`: under "Gelin alma, collecting the bride"
  - `turkish-coffee`: under "Turkish coffee"
  - `taki-toreni-halay`: under "Takı töreni, pinning the gold" (rewrite the alt if the halay alternative is used)
  - `turkiye-setting`: under "Marrying legally in Türkiye as an Australian"
- All 6 slots are `needed`. Licensed or consented real photos only. **Real weddings, people, dress, ceremony and places are never AI.** AI only as a fallback for the turkish-coffee still life, with Nic's approval, captioned exactly "Illustrative image".
- **The live page's existing images (Pexels and Wikimedia credits) must be checked for licence before any is kept.**
- Do not publish with `[[IMAGE NEEDED]]` or `[[VERIFY licence]]` captions.

## Before publish
- **URL-move warning: after saving, check the URL is still exactly /culture/8-turkish-wedding-traditions-you-didnt-know** (category path and slug). If the CMS has moved it (a default path, another category, or a slug with a suffix such as `-2`), do not publish; fix it first. This is a live, ranking URL.
- **Remove the live "Venues & Vendors to Explore" block** (UAE and Croatian venues). If the CMS cannot remove it for this post, do not publish; flag it.
- **Schema:** make sure the old FAQPage pointing at /5-... is gone and only the new one is output.
- **Prices:** none in the post, so no price sign-off. Nic to approve the Wedded Concierge lines and the magazine link.
- **[[VERIFY]]: none in the body.**
- Recheck dated facts at publication: Smartraveller Türkiye advice (as at 4 December 2026), Smartraveller marriage advice and Beyoğlu requirements (as at November 2026). The UNESCO link returned a bot-check page on 4 December 2026; confirm it opens.
- Author: confirm the Joseph Joshua Ngushual byline is kept.
- The body starts with the two META comments and the H1. If the CMS renders the title field as the H1, delete the body H1 line so the page has one H1; the META comments are reference only.
- Keep the original publish date if the CMS preserves it, with a modified date.

## Redirects and after publish
- **301 /5-turkish-wedding-traditions-you-didnt-know to /culture/8-turkish-wedding-traditions-you-didnt-know** if it is not already a 301 (the SEO step saw a redirect but could not see its code). Single hop, no chain. Human action.
- Keep /expert-advice/turkish-wedding-traditions (retired draft) unpublished.
- Request indexing for the URL after publishing.
- Add the 3 backlinks in 02-seo.json `backlinks_to_add` (from `/how-to-plan-a-turkish-wedding`, `/destinations/europe/turkey` and `/cultural-wedding-traditions-around-the-world`).
- Correct the stale link-map rows on the next `/wedded-linkmap` run.

## Mismatches
- None checked on screen: package-only run, and the CMS field map is still not mapped. To upload through the browser later, run `/wedded-cms-discovery` in a logged-in Chrome tab, then `/wedded-blog resume=8-turkish-wedding-traditions-you-didnt-know`.
