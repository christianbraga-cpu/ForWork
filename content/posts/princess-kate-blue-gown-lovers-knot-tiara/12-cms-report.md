# Stage 12 CMS report: princess-kate-blue-gown-lovers-knot-tiara

**Draft URL/ID:** not uploaded. Package only, as instructed: no browser was opened and the CMS was not touched. `content-system/cms/field-map.md` also says `Status: NOT YET MAPPED` (not confirmed). Nothing was saved, published or scheduled in the CMS.

**Status:** Draft only. Never publish; a human clicks Publish.

## Package
- `content/posts/princess-kate-blue-gown-lovers-knot-tiara/11-publish-package.json` (stage 11, status draft, content_type Trending)
- `content/posts/princess-kate-blue-gown-lovers-knot-tiara/11-body.md` (08-final.md round 3 wording; front matter and 28 fact markers removed; H1, the embed-1 EMBED comment and 6 IMAGE SLOT comments kept; internal links relative)
- Type: **NEW** trending news story, written under `content-system/rubrics/trending-news.md`. **Publish promptly** once approved.
- Title and H1: Princess Kate Blue Gown and Lover's Knot Tiara at Windsor
- URL: https://weddedwonderland.com/trending/princess-kate-blue-gown-lovers-knot-tiara. Slug: princess-kate-blue-gown-lovers-knot-tiara.
- Categories: Trending (primary, set explicitly), Celebrity. **Flag:** mapping to confirm; no category invented.
- Tags: Princess Kate, lover's knot tiara, royal style, bridal tiaras, something blue (proposed; confirm or create)
- Author/byline: **not given**; confirm before saving. Schema author left unset.
- Meta title: Princess Kate Wears the Lover's Knot Tiara at Windsor (from 08-final.md front matter)
- Meta description: Princess Kate wore a blue sequin Jenny Packham gown and Queen Mary's Lover's Knot Tiara to the Diplomatic Corps Reception at Windsor Castle on 1 December. (from 08-final.md front matter)
- Focus keyword: lover's knot tiara. OG image: featured slot (needed).
- Key takeaways, FAQ, CTAs: **none**, by the trending rubric (schema allows this for Trending). No booking checklist for news stories.
- Schema: NewsArticle (headline, description, publisher Wedded Wonderland, articleSection Trending), BreadcrumbList (Home > Blog > Trending > post). datePublished and dateModified left empty for the team to set to the **real** publish date. No author until the byline is confirmed; no image URL until the featured image is licensed.

## Images
- **embed-1 approved:** Instagram embed code for https://www.instagram.com/p/Dga2eF4BbVx/, credited The Royal Family (@theroyalfamily). Platform embed only, never a downloaded copy.
- **featured needed:** licensed photo (agency licence confirmed by the person) or the person's decision for the CMS card. Never an AI image of real people.
- **embed-2 to embed-6 needed:** official Royal Family or Prince and Princess of Wales posts from 1 December 2026, embedded and credited.
- **Rubric shortfall:** 1 of the 5 required photos or embeds; **4 short**.

## Checklist (publish-checklist.md)
- [x] `11-publish-package.json` validates; primary_category equals categories[0] (Trending)
- [ ] field-map.md CONFIRMED: no (NOT YET MAPPED); not needed for a package-only run
- [ ] Images uploaded with alt and caption: not done (featured and 5 embeds needed; embed-1 ready as embed code)
- [ ] Featured image: not done (needed)
- [ ] Title, slug, excerpt, author: in package, not entered (byline to confirm)
- [ ] Body: in package, not entered
- [x] Key Takeaways block: not applicable (Trending)
- [x] CTA blocks: not applicable (Trending)
- [x] FAQ: not applicable (Trending)
- [ ] Categories, then primary category set explicitly to Trending: in package; method unknown until the field map is confirmed
- [ ] Tags, SEO fields, schema, internal draft note: in package, not entered
- [ ] Save Draft: not done (package-only run)
- [ ] Preview screenshots (desktop, mobile): none taken

## Before publish
- **[[VERIFY]] items:** byline; category mapping; featured image licence; 4 more official embeds to reach the rubric's 5; publish as soon as approved with the real date (never backdate or reset it on update).
- **Prices:** none in the story, so no price sign-off.
- **URL-move warning: after saving, check the URL is exactly /trending/princess-kate-blue-gown-lovers-knot-tiara.** If the CMS moved it, do not publish; fix it first.
- If the CMS renders the title field as the H1, delete the body H1.

## Mismatches
- None checked on screen: package-only run, and the CMS field map is still not mapped. To upload through the browser later, run `/wedded-cms-discovery` in a logged-in Chrome tab, then `/wedded-blog resume=princess-kate-blue-gown-lovers-knot-tiara`.
