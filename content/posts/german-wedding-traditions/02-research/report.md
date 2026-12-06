# 02 SEO research: german-wedding-traditions (refresh, FAST MODE)

Run: 2026-12-06. Cities: Sydney, Melbourne, New York. Source: DataForSEO (SERP live advanced, Labs ranked keywords, on-page instant pages) plus Apify web-fetch. Firecrawl not used (out of credits). Builds on archive-2026-11/02-seo.json.

## 1. Core update impact

DataForSEO Labs only. No GSC export was read (no Drive search tool in this session; `content-system/seo/gsc-exports/` holds only a README). So the "#27 to #31" figure the person gave for "german pre wedding traditions" could not be confirmed. DataForSEO has no ranking for that phrase in AU or US.

| Snapshot | URL | AU | US |
|---|---|---|---|
| Labs, Aug to Oct 2026 (before the core update) | /7-german-wedding-traditions-you-didnt-know-about | "german wedding traditions" #2 (abs 4); also "german wedding customs" #2, "traditional german wedding" #2, "wedding traditions germany" #2, 12 keywords in all | (Nov run) "german wedding traditions" #5, "wedding traditions in germany" #4, 74 keywords |
| Labs, 15 to 28 Nov 2026 (after the update) | /expert-advice/german-wedding-traditions | 1 keyword: "wedding germany" #46 | 21 keywords, all flagged new, #13 to #29: "german marriage traditions" #13, "german wedding" #14, "wedding traditions germany" #15, "german traditional wedding" #16, "german wedding traditions" #22, "german weddings" #28, "germany marriage customs" #29, "polterabend" #47 |
| Live SERP 2026-12-06, "german wedding traditions" | weddedwonderland.com | not in top 10 in Sydney or Melbourne | not in top 10 in New York |
| Live SERP 2026-12-06, "german wedding customs", Sydney | weddedwonderland.com | not in top 10 (it was #2 in Oct) | |

What this shows: the US snapshot dates from after the move, so we can't separate the move from the core update there. In AU the page went from #2 on page one to nowhere in the top 10. The only place our content appears in Sydney is Sydney #1, which is a **Pinterest pin of our page** (pin by "linkacrosstime" using our title and meta). That is not our domain. The pages holding the top spots now open with a reader situation or a planner's point of view (see section 2).

**Legacy URL.** /7-german-wedding-traditions-you-didnt-know-about now resolves to /expert-advice/german-wedding-traditions (final 200, canonical is the new URL). DataForSEO and Apify both follow redirects, and curl from this container is blocked, so the exact code (301, 302 or 308) was not seen. [[VERIFY: redirect status code of the legacy URL, e.g. in Chrome DevTools or Search Console URL inspection]]

## 2. SERP top 10 for "german wedding traditions" (2026-12-06)

| # | Sydney | Melbourne | New York |
|---|---|---|---|
| 1 | Pinterest pin of OUR page | YouTube "15 Old Wedding Traditions in Germany" (Alltagsgeschichte, 9 Nov 2026) | farcofogel.com |
| 2 | Roberts Centre (Ohio venue blog) | traditions.wedding | weddingetc.co.za |
| 3 | The Local Germany | classyknot.wordpress.com | YouTube (same video) |
| 4 | fasol-events.com | weddingetc.co.za | realwedding.co.uk |
| 5 | Pinterest board | GermanPod101 | traditions.wedding |
| 6 | fasol-events.com part 1 | yeahweddings.com | idealbride.com.au |
| 7 | talkpal.ai | Facebook (DW Travel) | GermanPod101 |
| 8 | | talkpal.ai | Reddit r/weddingplanning |

Only 7 or 8 organic results appear (AI overview, video and images take the rest). An AI overview shows in all 3 cities. Its sources are hamburg.com, Reddit, iamexpat.de, YouTube, DW, Germanfoods and Angara. We are not cited.

**What the leaders do in their opening that ours doesn't** (pages read: The Local, Roberts Centre, traditions.wedding; reference only, not for copying):
- **The Local** (Sydney #3): a named author (Emma Anderson) with a byline and published and updated dates. It opens with the reader's situation ("If you're invited to a German wedding...") and admits straight away that customs vary by region. It writes as an insider, in the second person. Its own photo captions describe real couples. Note: the article is marked "Members only" (paywalled).
- **Roberts Centre** (Sydney #2): a planner's point of view in the first lines: "how you can bring your German heritage into your wedding". Each custom then gets a practical way to adapt it (clear the Polterabend with your venue, turn the kidnapping into a scavenger hunt). That is the "which customs travel" judgement the person wants, though it is shallow and unsourced.
- **traditions.wedding** (Melbourne #2, NY #5): anonymous and generic ("long and proud history"). It ranks on topical fit, not on expertise.
- **Our live page** opens with "Wedded Wonderland groups German wedding traditions according to when it happens". That is a site-voice summary with no point of view and no judgement. The byline is Ayrton Christian Braga, and the schema author is the same. No first-person expertise appears until the closing paragraph.
- **The gap we can own:** no page-one result cites sources at the claim, and none gives a planner's clear verdict on which customs work at a destination wedding, which only make sense in a German village, and which are worth keeping. Open with that verdict.

## 3. People Also Ask and related searches

PAA collected: "How do you congratulate someone on their wedding in German?" (Sydney, NY, and Sydney for "customs"); "What are typical German traditions?" (Sydney, NY); "What to wear to a German wedding as a guest?" (Sydney, NY, already in the live FAQ); "What finger do Germans wear a wedding ring?" (Melbourne, already in the live FAQ); "Who traditionally pays for the wedding?" (Melbourne, Sydney); "Who does the bride sleep with the night before the wedding?" (Sydney expanded); "What does an American need to get married in Germany?" (Melbourne, legal, sends to the Germany legal guide); "What is the average cash wedding gift in 2026?" (statistics wording, skip). DataForSEO returned no related searches block. The AI overview ends by offering tips on "German-themed wedding, attending as a guest, or regional customs like Bavaria".

## 4. Live status (2026-12-06)

robots.txt: `User-Agent: *` allows all of these paths. The only blocks touching posts are `/*?utm_`, `/category/` and `/search`. Every page below reports `follow`, and none was flagged noindex.

| URL | HTTP | Notes |
|---|---|---|
| /destination-weddings/getting-married-in-germany | 200 | Title "Getting Married in Germany: A Legal Guide for Foreigners"; already links back to the German traditions page |
| /expert-advice/wedding-traditions | **404** | The live German page links to it twice (intro and close). Broken today. |
| /expert-advice/do-you-have-to-register-an-overseas-marriage-at-home | 200 | |
| /expert-advice/greek-wedding-traditions | 200 | |
| /culture/8-turkish-wedding-traditions-you-didnt-know | 200 | Live title "8 Turkish Wedding Traditions and What Each One Means" |
| /culture/armenian-wedding-traditions | 200 | The link map still lists /expert-advice/armenian-wedding-traditions as a draft; the live URL is /culture/... |
| /cultural-wedding-traditions-around-the-world | 200 | Site-nav traditions hub, 721 words, no Germany section; the only live alternative to the 404 pillar |
| /7-german-wedding-traditions-you-didnt-know-about | resolves to new URL | code not seen (see section 1) |

## 5. Real weddings on our site

Sources searched: link map, site search (/search/all?q=german renders on the client side and returned no results), DataForSEO ranked keywords (domain, AU, "german"/"bavaria") and the post sitemaps (post-0 to post-3). post-0 to post-2 come close to the fetch tool's 262 KB cap, so the scan may be incomplete.
- **/a-cross-cultural-destination-wedding-in-germany** (200): "Carlie and Markus" (published as "Carlie and Markus’"). The wedding was in Markus's home country, Germany. It was a Catholic ceremony where "the priest skillfully incorporated both English and German", with just under 50 guests. **No named German custom** (no Polterabend, log sawing and so on). The venue is named on that page, but the brief bans venue names.
- **/a-boho-chic-wedding-in-germany** (200): "Annie and Kazuma", a wedding in Düsseldorf. No German customs described.
- Not real weddings: /trending/67-year-old-bride-german-castle-wedding and /prince-johannes-oettingen-wallerstein-germany (news and celebrity).

Neither real wedding shows German customs. Carlie and Markus's bilingual ceremony is the closest. Person to decide whether that counts as an opening; otherwise the opening is point of view only.

## 6. Meta and outline

- Meta title: "German Wedding Traditions and What Each Custom Means" (52 chars). Kept: it matches the H1 and the Turkish sibling's pattern.
- Meta description (141): "German wedding traditions from the Polterabend to the veil dance, what each custom means, and which ones travel to a wedding outside Germany."
- The outline (in 02-seo.json) is in sentence case, with no colons, dashes or questions outside the FAQ.

## Cross-region summary
- Guest counts: The Local says "around 100 people or less" (already cited on the live page).
- Pricing shown: none on page one.
- Top concern: what happens at each custom, and whether to adopt it.
- Gap we can own: a sourced, first-person planner's verdict on which customs travel.
- recommended_scope: au_focus (AU lost the most; US positions #13 to #29 can be recovered with the same page).
