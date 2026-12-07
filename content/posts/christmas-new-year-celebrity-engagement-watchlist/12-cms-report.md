# Stage 12 CMS report: christmas-new-year-celebrity-engagement-watchlist

**Draft URL/ID:** not uploaded. Package only, as instructed: no browser was opened and the CMS was not touched. `content-system/cms/field-map.md` also says `Status: NOT YET MAPPED` (not confirmed). Nothing was saved, published or scheduled in the CMS.

**Status:** Draft only. Never publish; a human clicks Publish.

## Package
- `content/posts/christmas-new-year-celebrity-engagement-watchlist/11-publish-package.json` (stage 11, status draft)
- `content/posts/christmas-new-year-celebrity-engagement-watchlist/11-body.md` (08-final.md round 3 wording with final-check edit F01, unchanged; front matter and 41 fact markers removed; H1 and the 6 IMAGE SLOT comments kept; no CTA marker comments; 4 tracked links exactly as in 08-final.md, each once; internal links relative)
- `content/posts/christmas-new-year-celebrity-engagement-watchlist/booking-checklist.md` (proposal and holiday wedding ideas, questions only)
- Type: **NEW** trending article.
- Title and H1: Christmas and New Year Celebrity Engagement Watchlist
- URL: https://weddedwonderland.com/trending/christmas-new-year-celebrity-engagement-watchlist. Slug: christmas-new-year-celebrity-engagement-watchlist.
- Categories: Trending (primary, set explicitly), Celebrity (secondary). **Flag:** the person's "celebrity news" mapped to these existing categories; no category invented. Person to confirm.
- Tags: celebrity engagements (live), celebrity couples, christmas engagements, proposal ideas, destination weddings (confirm or create)
- Author/byline: **not given**; confirm before saving. Schema author set to the Organization Wedded Wonderland.
- Meta title: Celebrity Engagements to Watch This Christmas and New Year (from 02-seo.json)
- Meta description: Celebrity engagements of 2026 and the couples fans are watching this Christmas and New Year, with dated, sourced reports and the weddings still to come. (from 02-seo.json)
- Focus keyword: celebrity engagements. OG image: featured slot.
- Key takeaways: 4. FAQ: 5 pairs.
- Schema: Article (publisher Wedded Wonderland, articleSection Trending, Celebrity), BreadcrumbList (Home > Blog > Trending > post), FAQPage with the 5 FAQs. **FAQPage @id is https://weddedwonderland.com/trending/christmas-new-year-celebrity-engagement-watchlist#faq and its url is this URL.** datePublished and dateModified left empty.
- CTAs (from 09-cro.json, already inline, once each, relative): primary after the Mika Abdalla and Josh Heuston entry, secondary after the Pattinson and Waterhouse ideas, magazine at the end of "Couples who married in 2026", closing in "Plan your own celebration". All `utm_source=blog&utm_medium=content&utm_campaign=christmas-new-year-celebrity-engagement-watchlist`.

## Time sensitivity (blocking)
- **Re-check the news before publishing.** Every couple fact is as at 7 December 2026. Check each couple for new engagements, weddings, splits or statements; update or remove anything that has changed, including the "neither has announced" lines and the Kardashian FAQ ("as at 7 December 2026").
- **Re-check after New Year** (early January 2027): holiday engagements and weddings, the dating list, the "as at" dates, then set dateModified.

## Elle Fanning date mismatch
- Our live story /trending/elle-fanning-is-engaged-to-gus-wenner-and-her-proposal-photos-are-a-romantic-little-dream gives **3 December 2026** for the announcement. **Vogue and People give 2 December 2026**, and this post says 2 December (People's article is dated 3 December). Correct the older story, or confirm, before publishing this one, since this post links to it.

## Images
- All 6 slots **needed**: featured, section_1, section_2, section_3, section_4, section_5. Nothing sourced; stock sites unreachable from this session.
- **Licensed generic stock only** (image library, Pexels or Unsplash chosen by a human with photographer, page URL and licence date recorded, or purchased). No celebrity photos (reference only), no identifiable people, no branding or landmarks, **never AI images of real people**.
- Each caption carries `[[VERIFY credit]]`; replace each IMAGE SLOT comment with the image, alt and caption with credit.

## Checklist (publish-checklist.md)
- [x] `11-publish-package.json` validates; primary_category equals categories[0] (Trending)
- [ ] field-map.md CONFIRMED: no (NOT YET MAPPED); not needed for a package-only run
- [ ] Images uploaded with alt and caption: not done (all 6 needed)
- [ ] Featured image: not done (needed)
- [ ] Title, slug, excerpt, author: in package, not entered (byline to confirm)
- [ ] Body: in package, not entered
- [ ] Key Takeaways block: in package, not entered
- [ ] CTA blocks: in package (already inline in the body), not entered
- [ ] FAQ: in package, not entered
- [ ] Categories, then primary category set explicitly to Trending: in package; method unknown until the field map is confirmed
- [ ] Tags, SEO fields, schema, internal draft note: in package, not entered
- [ ] Save Draft: not done (package-only run)
- [ ] Preview screenshots (desktop, mobile): none taken

## Before publish
- **URL-move warning: after saving, check the URL is exactly /trending/christmas-new-year-celebrity-engagement-watchlist.** If the CMS moved it (a default path, another category, or a slug suffix such as `-2`), do not publish; fix it first.
- **Prices:** none in the post (no ring values), so no price sign-off. Nic to approve the Wedded Concierge lines, the Wedded Advisor line and the magazine link.
- **[[VERIFY]]:** only the 6 image slot credits in the body; plus the news re-check and the Elle Fanning date above.
- If the CMS renders the title field as the H1, delete the body H1.
- After publishing: request indexing; add the backlinks in 02-seo.json `backlinks_to_add`.

## Mismatches
- None checked on screen: package-only run, and the CMS field map is still not mapped. To upload through the browser later, run `/wedded-cms-discovery` in a logged-in Chrome tab, then `/wedded-blog resume=christmas-new-year-celebrity-engagement-watchlist`.
