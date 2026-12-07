# Stage 12 CMS report: father-daughter-dance-songs

**Draft URL/ID:** not uploaded. Package only, as instructed: no browser was opened and the CMS was not touched. `content-system/cms/field-map.md` also says `Status: NOT YET MAPPED` (not confirmed). Nothing was saved, published or scheduled in the CMS.

**Status:** Draft only. Never publish; a human clicks Publish.

## Package
- `content/posts/father-daughter-dance-songs/11-publish-package.json` (stage 11, status draft)
- `content/posts/father-daughter-dance-songs/11-body.md` (08-final.md round 3 wording unchanged; front matter and 93 fact markers removed; H1, byline line, the 2 META comments and the featured IMAGE SLOT comment kept; 10 inline images already placed with alt and caption; no CTA marker comments; 4 tracked links exactly as in 08-final.md, each once; internal links relative; no [[VERIFY]] markers)
- `content/posts/father-daughter-dance-songs/booking-checklist.md` (dance planning checklist, questions only)
- Type: **REFRESH** of the live page, in place.
- Title and H1: Unique Father-Daughter Dance Songs for 2026 Weddings (exactly as given, hyphens and year included; Article headline matches)
- URL: https://weddedwonderland.com/expert-advice/father-daughter-dance-songs (**do not change**). Slug: father-daughter-dance-songs (**do not change**). **No new redirect.**
- Categories: Expert Advice (primary, set explicitly), Planning (secondary)
- Tags: father daughter dance, wedding music, first dance, reception
- Author/byline: Joseph Joshua Ngushual
- Meta title: Unique Father-Daughter Dance Songs | Upbeat, Country, Fun (from 02-seo.json)
- Meta description: Unique father-daughter dance songs for 2026 weddings: upbeat, country and gentle picks with artist and year, plus how to choose, cut and cue the dance. (from 02-seo.json, 151 chars)
- Focus keyword: unique father daughter dance songs. OG image: featured slot.
- Excerpt: 178 chars, no figures.
- Key takeaways: 4. FAQ: 6 pairs (replaces the live FAQ).
- Schema: Article (author Joseph Joshua Ngushual, publisher Wedded Wonderland, articleSection Expert Advice), BreadcrumbList (Home > Expert Advice > post), FAQPage with the 6 FAQs. **FAQPage @id is https://weddedwonderland.com/expert-advice/father-daughter-dance-songs#faq and its url is this URL.** datePublished and dateModified left empty.
- CTAs (from 09-cro.json, already inline in the body, once each, relative links): primary after the Key takeaways (`utm_content=primary`), secondary at the end of the country group (`utm_content=secondary`), magazine at the end of the song length section (`utm_content=magnet`), closing in "Settle the song early and brief the band" (`utm_content=closing`). All `utm_source=blog&utm_medium=content&utm_campaign=father-daughter-dance-songs`. These replace the three untracked "Join Wedded Concierge" boxes.

## Draft note for the editor (in the package `draft_note`)
- **Replace the whole body** with 11-body.md; do not merge. Remove the three untracked "Join Wedded Concierge" boxes and the apracticalwedding.com and weddingwire.com links.
- **Update the United Spinal link** to https://unitedspinal.org/father-daughter-dance/ (the live page links ?p=85408; 11-body.md already has the canonical URL).
- Headings in sentence case exactly as in the copy.
- datePublished still shows 2016-09-03: show an updated date and set dateModified on the day it is published.

## Joseph's sign-off: kept first-person planner lines
1. Songs with a story: "When a bride asks me where to start, I ask her what was playing in her father's car when she was small..."
2. Upbeat: "If the ceremony was long and the speeches ran over, I'll nearly always steer a couple towards something upbeat here..."
3. Gentle songs: "Before anyone commits to a love song, I like the bride to play it with her dad in the room and listen to the second verse together..."
4. Country (reworded without "best" and "many"): "In my experience the country songs that land are the ones sung from the father's side of the story..."
5. How long: "When a father tells me he isn't a dancer, I take him at his word..."
6. How long (reworded without "best"): "The band leaders I trust mark the fade on their set list..."
7. When it happens: "At a destination wedding I like the edited track and the exact second of the fade to reach the venue's events team weeks ahead..."

## Checklist (publish-checklist.md)
- [x] `11-publish-package.json` validates; primary_category equals categories[0] (Expert Advice)
- [ ] field-map.md CONFIRMED: no (NOT YET MAPPED); not needed for a package-only run
- [ ] Images uploaded with alt and caption: not done (10 inline approved, featured needed)
- [ ] Featured image: not done (licence to confirm)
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
- `featured`: **licence to confirm.** The live hero YL_01302.jpg has no recorded photographer, source or licence. Keep it only once cleared; otherwise replace with a licensed real photo and rewrite the alt to match. Never AI.
- 10 inline images (intro, story-songs, upbeat-songs, family-songs, country-songs, classic-songs, choosing-song, song-length, reception-timing, brief-band): approved Pexels images, credits in each caption (Luis Becerra Fotógrafo, Caleb Oquendo x2, Andrea Prochilo, Stephen Leonardi, Sergey Zharov, Ketut Subiyanto, Elviss Railijs Bitāns, Jonathan Nenemann, Antoni Shkraba). Confirm each Pexels photo page URL; model release status not recorded (distribution flags this as blocking for social use).

## Before publish
- **URL-move warning: after saving, check the URL is still exactly /expert-advice/father-daughter-dance-songs.** If the CMS moved it (a default path, another category, or a slug suffix such as `-2`), do not publish; fix it first.
- **Schema:** only the new FAQPage may be output; remove the old one.
- **Prices:** none in the post, so no price sign-off. Nic to approve the Wedded Concierge lines and the magazine link.
- **[[VERIFY]]: none in the body**; featured image licence and Pexels page URLs only.
- If the CMS renders the title field as the H1, delete the body H1; if the author field shows the byline, delete the byline line.

## Redirects and index checks
- No new redirect.
- The old address /23-not-corny-father-daughter-dance-songs and the merged URLs (/the-30-best-father-daughter-wedding-dance-songs, /30-father-daughter-dance-songs-every-bride-should-hear, /trending/30-father-daughter-dance-songs-every-bride-should-hear) all resolve to this URL. **Hop count unverified**: developer to confirm each is a single 301.
- **Stale "Top 10 songs for a beautiful father-daughter dance" index entry** (New York SERP #11, old title and snippet): inspect in Search Console URL Inspection and request recrawl.
- Request indexing for the URL after publishing; check GSC Pages for the old URLs.
- Add the backlinks in 02-seo.json `backlinks_to_add` from /expert-advice/first-dance-songs, /16-must-have-songs-to-play-at-your-wedding-reception and /the-modern-wedding-its-all-about-family.

## Mismatches
- None checked on screen: package-only run, and the CMS field map is still not mapped. To upload through the browser later, run `/wedded-cms-discovery` in a logged-in Chrome tab, then `/wedded-blog resume=father-daughter-dance-songs`.
