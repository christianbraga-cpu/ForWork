# Template: Trending news story (celebrity engagements, rings, weddings)

Built from `articles/2026-12-07-elle-fanning-engagement-ring/` (trending-guide.md, user rules of 7 Dec 2026; final 7 Dec 2026). Use for every fast-turnaround trending story. These rules override the standard outline in `style-guide.md` (intro length, Key Takeaways, mid-article CTA, FAQ and closing CTA do not apply). House mechanics still apply: Australian spelling, no em or en dashes, banned words, sentence-case headings, brand names exact.

Trending pieces are news stories, not guides: short, lead with the news, carry quotes and plenty of photos, end on what someone said or what happens next.

## URL, title and category
- URL: `/trending/<slug>`. Check the live URL first (404 = free) and repeat the slug check in the CMS before upload. If the URL exists, it is an update, not a new post: stop and ask.
- Zoho task: record the task ID (website_category "Trending (/trending/)") in the brief, front matter and publish package.
- **H1 and SEO title (title rule, 19 Nov 2026):** keyword first, not a question, 60 characters or fewer, no colons, no dashes. Pattern: `<Name> <Topic Keyword> and the <Hook>` (for example "Elle Fanning Engagement Ring and the 2027 Ring Trend", 52). Log any alternative as SEO-TITLE-ALT.
- Meta description: 140 to 155 characters, names the people and the news, no claim that rests on an open item unless that item is closed.
- Excerpt: one or two sentences, the news plus who says what.
- Categories: **Trending** first (primary), **Celebrity** second. Set the primary with "Make primary" in the CMS. Tags: 3 to 6, lower case (names, ring cut, trend year).
- No CTA block, no Key Takeaways, no FAQ, no FAQPage schema. `cta: null`, `key_takeaways: []`, `faq: []`.

## Length and structure
- **350 to 650 reader words** by `build_docx.py --check`; never past 700.
- **Subheadings:** none, or two at most (sentence case, H2 only).
- **Paragraphs:** one to three sentences.
- **Sentence 1:** the names and the news, under 30 words. No scene, question or background.
- **Sentence 2:** who said it and when, naming the source and the day ("told People on Thursday"; "made the call late on Wednesday 2 December (US time) in a Who What Wear story"). Say "(US time)" when the date differs from Australian time.
- **Quotes:** someone's own words in the first three paragraphs, then about every other paragraph, with one line of context after each quote. Quotes stay verbatim (including US spelling inside the quote).
- **Our point of view:** one or two lines on what it means for couples, after the news, labelled "Our view:". Any technical premise is attributed to a named source.
- **Ending:** a last quote or what happens next. No Concierge or Advisor plug, no "see our guide", no summary, no sales line.

### Body skeleton
1. Lead paragraph (sentences 1 and 2, outside link to the original report).
2. First quote, plus the original post or interview (outside link) and the first internal link (to our earlier story on the same people, if one exists).
3. `[IMAGE: <slot>]` (the original post embed, first near the top).
4. What is and is not confirmed (one or two sentences).
5. Optional H2 1: the disputed or detailed point, each side attributed by name. Say plainly when sources disagree. Estimates (carat, value) only as attributed estimates; two independent sources for any figure or leave it out.
6. Optional H2 2: why it matters or what it could start (trend, forecast), quote-led, with "Our view:" for couples.
7. Related links paragraph (celebrity hub, trending or celebrity weddings page, one or two recent related stories).
8. What happens next (wedding date, next project).
9. Closing quote.

Spread image slots through the body, one after every one or two paragraphs.

## Links
- **Internal: 3 to 8**, the first in the first two paragraphs, on names or topics (never "click here"). Exactly one link to the trending page (`/blog/trending`) or the celebrity weddings page. Do not link a redirecting URL; use its target. Do not use an anchor another page owns (check the brief's cannibalisation notes).
- **Outside: 1 to 3**, the original post, interview or report, `rel="noopener"`, new tab. Any domain not in `domains.md` is linked only with DOMAINS-ADD open and needs human approval before publish. Other sources (for example Us Weekly, ABC, GIA) can be credited in words without a link to stay within three.
- Propose a retro-link from our earlier story on the same people.

## Photos
- **5 or more**, of the real people and moment. No stock. Never images listed as reference only.
- Every caption credits the photographer and agency ("Photo: Name/Agency via Getty Images") or the couple's Instagram ("Instagram/@handle").
- The couple's own post goes in as an **oEmbed only**: never download or re-upload it.
- Agency photos need a licence before upload (IMAGE-RIGHTS). Unconfirmed photographer credits stay open (IMG-CREDIT-<id>).
- Photos that predate the news must not imply the ring or news is visible (say "before their engagement" where useful).
- Each slot in front matter: slot, photo_id, after, source, type, place, season_time, moment, culture, scale, mood, must_not_show, alt_text, caption, credit, fallback (if any).
- Featured image: a licensed agency photo of the couple, never the Instagram embed.

## Facts and claims
- Every factual statement maps to a claim ID and a research fact or quote. Single-source figures are flagged (for example CARAT-SINGLE-SOURCE) or left out.
- A claim resting only on SERP listings (no article read) is flagged and must close before publish, or the line goes (and any meta or excerpt wording that repeats it).
- No prices or valuations unless attributed, dated and in their original currency; any price goes to Nic.
- No retelling of an earlier story beyond one clause; link it instead.

## Front matter (final.md)
title, slug, url, stage, status, seo_title (+ chars), meta_description (+ chars), excerpt, primary_keyword, story_type, categories, primary_category, tags, zoho_task, `cta: null`, `key_takeaways: []`, `faq: []`, word_count_body and method, image_slots, claims_register, links_register, link_counts, open_items, changes_from_previous, copy_edit_changes. Quote every value that contains a colon.

## Publish package and upload
- `publish-package.json`: `status: "draft"`, `cta: null` with a note, `faq: []`, `schema_jsonld` with `Article` only (no FAQPage; no datePublished, the CMS sets it on publish), images with alt text, caption, credit and licence status, links with rel values and domain status, retro_links, Zoho task ID, every open item in `needs`, `nic_signoff` empty unless a price appears.
- `chrome-upload-prompt.md` for Claude in Chrome must:
  - create a **new post as a draft only**; never click Publish or Schedule, never edit an existing post, never change the publish date;
  - first check the slug is free in the CMS (all statuses, including trash) and on the live URL, and **stop if it exists** or if the CMS adds a suffix;
  - **never ask for, type or store passwords**; the user logs in;
  - insert the Instagram post as an embed only;
  - **stop and report on any image without a confirmed licence**: leave the slot empty with an `IMAGE PENDING LICENCE: <slot>` note and list it in the report;
  - add no CTA, Key Takeaways or FAQ block; set Trending as primary; end with a preview check, screenshots and a report.
- `article.docx`: `python3 blog-team/scripts/build_docx.py articles/<folder>`.

## Speed
Publish as soon as ready (after human sign-off). Never backdate or reset the publish date.

## Open-item checklist (copy into each story and close what does not apply)
- DOMAINS-ADD (outside domains not in domains.md)
- Disputed or single-source facts (for example CUT-OUTLET, CARAT-SINGLE-SOURCE, release dates from one outlet)
- IMAGE-RIGHTS (licences), IMG-CREDIT-<id> (photographer credits), NO-RING-PHOTO or equivalent
- IMAGE-TEAM (earlier stories with downloaded social images)
- EARLIER-STORY-DATE (date conflicts with our earlier coverage)
- SEO-TITLE-ALT
- RETRO-LINK
- LINK-CHECK (every link on publish day)
- FEATURED-IMAGE
- AUTHOR
- CMS-URL
- CATEGORIES-MD (until Trending and Celebrity are listed in categories.md)

## Pre-publish checklist
- [ ] 350 to 650 reader words by `build_docx.py --check` (never past 700)
- [ ] At most two subheadings, sentence case; no FAQ
- [ ] Names and news in sentence 1 (under 30 words)
- [ ] Source and day in sentence 2
- [ ] Quote in the first three paragraphs, then about every other paragraph
- [ ] Paragraphs one to three sentences
- [ ] First internal link in the first two paragraphs; 3 to 8 internal links
- [ ] One link to the trending or celebrity weddings page
- [ ] 1 to 3 outside links to the original post, interview or report; new domains approved
- [ ] 5 or more credited photos of the real people, licensed or embedded; no stock
- [ ] "Our view" in one or two lines, after the news
- [ ] Ends on a quote or what happens next, with no sales line
- [ ] No CTA, Key Takeaways or FAQ block or schema
- [ ] H1 and SEO title: keyword first, not a question, 60 characters or fewer, no colons, no dashes
- [ ] 0 em dashes, 0 en dashes, 0 visible placeholders, no blocked domains (`--check`)
- [ ] Australian spelling outside quotes; banned words absent
- [ ] Flagged facts confirmed or removed (body, meta and excerpt)
- [ ] Real publish date; never backdated
