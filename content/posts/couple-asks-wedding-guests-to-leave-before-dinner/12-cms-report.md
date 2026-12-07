# Stage 12 CMS report: couple-asks-wedding-guests-to-leave-before-dinner

**Draft URL/ID:** not uploaded. Package only, as instructed: no browser was opened and the CMS was not touched. `content-system/cms/field-map.md` also says `Status: NOT YET MAPPED` (not confirmed). Nothing was saved, published or scheduled in the CMS.

**Status:** Draft only. Never publish; a human clicks Publish.

## Package
- `content/posts/couple-asks-wedding-guests-to-leave-before-dinner/11-publish-package.json` (stage 11, status draft)
- `content/posts/couple-asks-wedding-guests-to-leave-before-dinner/11-body.md` (08-final.md round 3 wording, final check passed with no edits; front matter and 18 fact markers removed; H1 and the 5 IMAGE SLOT comments kept; no CTA marker comments; 4 tracked links exactly as in 08-final.md, each once; internal links relative)
- `content/posts/couple-asks-wedding-guests-to-leave-before-dinner/booking-checklist.md` (planning a celebration in tiers, questions only)
- Type: **NEW** trending article.
- Title and H1: Couple Asks 70 Wedding Guests to Leave Before Dinner
- URL: https://weddedwonderland.com/trending/couple-asks-wedding-guests-to-leave-before-dinner. Slug: couple-asks-wedding-guests-to-leave-before-dinner.
- Categories: Trending (primary, set explicitly). **Flag:** the person's "trending topics" mapped to this existing category; no category invented. Person to confirm.
- Tags: wedding etiquette, wedding guests, wedding reception, destination weddings, welcome party (proposed; confirm or create)
- Author/byline: **not given**; confirm before saving. Schema author set to the Organization Wedded Wonderland.
- Meta title: Couple Asks 70 Wedding Guests to Leave Before Dinner (from 08-final.md front matter)
- Meta description: A couple served cake, then asked around 70 guests to leave before dinner. Both sides of the Reddit debate and the wedding guest etiquette that avoids it. (from 08-final.md front matter; says "around 70" as the source does, where 02-seo.json said "70")
- Focus keyword: wedding guest etiquette. OG image: featured slot.
- Key takeaways: 4. FAQ: 6 pairs.
- Schema: Article (publisher Wedded Wonderland, articleSection Trending), BreadcrumbList (Home > Blog > Trending > post), FAQPage with the 6 FAQs. **FAQPage @id is https://weddedwonderland.com/trending/couple-asks-wedding-guests-to-leave-before-dinner#faq and its url is this URL.** datePublished and dateModified left empty.
- CTAs (from 09-cro.json, already inline, once each, relative, anchor "Wedded Concierge"): primary at the end of "Wedding guest etiquette for couples planning two tiers", magazine and secondary at the end of "How a destination wedding handles a tiered celebration", closing in "Plan a weekend where every guest knows the way". All `utm_source=blog&utm_medium=content&utm_campaign=couple-asks-wedding-guests-to-leave-before-dinner`.

## Story and sources
- **The story is unverified.** The Daily Dot says it could not independently verify the events; the body states this caveat and attributes every story fact to the Daily Dot report or the post. Re-check the Daily Dot report for any update or correction before publishing.
- The poster and couple are private people and are not named or identified. The Reddit thread was not opened or quoted directly.
- **Debrett's and Emily Post facts unused** (03-source-pack fact_12 to fact_16): only search-result text was read, as their sites were unreachable from this session. The etiquette advice stands as our own guidance. They could be added as sourced lines once the full pages are read.

## Business details
- No room blocks, Wedded Privileges or other business claims, by the person's rule (business details deferred). The Advisor and Concierge lines use brand-facts "Claims we can make" only.

## Images
- All 5 slots **needed**: featured, section_1, section_2, section_3, section_4. Nothing sourced.
- **Image credits to fill.** Licensed generic stock only (image library, Pexels or Unsplash chosen by a human with photographer, page URL and licence date recorded, or purchased). No images from the Daily Dot, Yahoo, Reddit or competitors (reference only), no identifiable people, **never AI images of real people or weddings**.
- Each caption carries `[[VERIFY credit]]`; replace each IMAGE SLOT comment with the image, alt and caption with credit.

## Checklist (publish-checklist.md)
- [x] `11-publish-package.json` validates; primary_category equals categories[0] (Trending)
- [ ] field-map.md CONFIRMED: no (NOT YET MAPPED); not needed for a package-only run
- [ ] Images uploaded with alt and caption: not done (all 5 needed)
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
- **URL-move warning: after saving, check the URL is exactly /trending/couple-asks-wedding-guests-to-leave-before-dinner.** If the CMS moved it (a default path, another category, or a slug suffix such as `-2`), do not publish; fix it first.
- **Prices:** none in the post, so no price sign-off. Nic to approve the Wedded Concierge lines, the Wedded Advisor line and the magazine link.
- **[[VERIFY]]:** only the 5 image slot credits in the body; plus the story re-check and the byline above.
- If the CMS renders the title field as the H1, delete the body H1.
- After publishing: request indexing; add the 3 backlinks in 02-seo.json `backlinks_to_add`.

## Mismatches
- None checked on screen: package-only run, and the CMS field map is still not mapped. To upload through the browser later, run `/wedded-cms-discovery` in a logged-in Chrome tab, then `/wedded-blog resume=couple-asks-wedding-guests-to-leave-before-dinner`.
