# Claude in Chrome: CMS upload prompt (Elle Fanning engagement ring, trending)

Filled from `publish-package.json` (7 Dec 2026). Paste everything below the line
into the Claude side panel in Chrome. The user logs in to the CMS first, in
their own browser; this prompt never handles a password.

---

You are creating a **NEW post as a DRAFT** in our CMS. Follow these rules for
the whole task:

- **Never click Publish, Schedule, Update (on a live post) or any button that
  makes the post public or sets a future publish date.** Only use "Save draft".
- **Never ask for, type, paste or store a password, code or login detail.** If
  you reach a login screen, stop and ask the user to log in themselves, then
  wait for them to tell you to continue.
- **Do not edit any existing post.** This is a new post only.
- **Do not change the publish date** field. Never backdate.
- If anything below cannot be done exactly as written, do not improvise: note it
  and carry on, then report it at the end.

## Step 0: check the slug is free (stop if not)

1. Open [[NEEDS: CMS admin URL]] in a new tab. If you see a login screen, stop
   and ask the user to log in.
2. In the posts list, search for `elle-fanning-engagement-ring` and for
   "Elle Fanning Engagement Ring". Check all statuses: published, drafts,
   pending, scheduled and trash.
3. In a separate tab, open https://weddedwonderland.com/trending/elle-fanning-engagement-ring
4. **If any post (in any status) already uses the slug
   `elle-fanning-engagement-ring`, or the live URL loads a post rather than a
   404 page, STOP. Do not create anything.** Report what you found (title,
   status, edit link) and wait for instructions.
5. Only if the slug is free, continue.

## Step 1: create the draft

1. **Add new post.**
2. **Title:** Elle Fanning Engagement Ring and the 2027 Ring Trend
3. **Slug / permalink:** elle-fanning-engagement-ring. The final URL must be
   `/trending/elle-fanning-engagement-ring`. If the CMS adds `-2` or any suffix
   to the slug, stop and report: that means the slug is taken.
4. **Body:** paste the article from "Article body" below (the H1 is the title
   field, so the body starts at the first paragraph). Convert the two `##`
   lines to Heading 2 blocks. Keep every link with its anchor text exactly as
   written. Set the three outside links (whowhatwear.com, instagram.com,
   graziamagazine.com) to open in a new tab with `rel="noopener"`. Internal
   links need no rel value. Replace each `[IMAGE: slot]` line as described in
   step 2.
5. **Key Takeaways:** none. Do not add a Key Takeaways block.
6. **CTA:** none. Do not add any CTA, Concierge, Advisor, Discovery Call or
   newsletter block, and no "see our guide" line. The story ends on Elle
   Fanning's quote.
7. **FAQ:** none. Do not add an FAQ block or FAQ schema.

## Step 2: images (stop and report on any unlicensed image)

Insert images only where their slot marker is, in this order. Set alt text and
caption exactly as given.

**Licence rule:** an agency photo may be inserted only if the file is already
in the media library with a confirmed licence (a licence note, Getty licence
ID or a written OK from the user). **If an image has no confirmed licence, do
not download, upload or insert it.** Leave its slot empty, put a short
placeholder paragraph in its place reading `IMAGE PENDING LICENCE: <slot>`
(so the editor can find it), add it to your report, and move on to the next
step. Never pull images from Getty, Google, Instagram or any other website.

| Order | Slot | How to insert | Alt text | Caption (credit included) | Licence |
|---|---|---|---|---|---|
| 1 | p01-instagram-embed | Instagram embed block with URL https://www.instagram.com/p/DgduDDEGDfz/ (embed only, never download or re-upload) | Elle Fanning and Gus Wenner's joint Instagram engagement post captioned Forever | Fanning and Wenner's joint engagement post, shared on 2 December 2026 (US time). Instagram/@ellefanning | Embed only, allowed |
| 2 | p03-golden-globes-2026 | Licensed media library file (Getty 2255296912) | Elle Fanning and Gus Wenner at the 83rd Golden Globe Awards in January 2026 | Fanning and Wenner at the 83rd Golden Globe Awards at the Beverly Hilton on 11 January 2026, before their engagement. Photo: Michael Tran/AFP via Getty Images | Not confirmed: leave empty |
| 3 | p05-moma-2025 | Licensed media library file (Getty 2246452096) | Elle Fanning in Chanel with Gus Wenner at the MoMA Film Benefit in November 2025 | Fanning, wearing Chanel, with Wenner at the Museum of Modern Art Film Benefit presented by Chanel on 12 November 2025. Photo: Dimitrios Kambouris/Getty Images for The Museum of Modern Art | Not confirmed: leave empty |
| 4 | p07-us-open-2025 | Licensed media library file (Getty 2234536010) | Elle Fanning and Gus Wenner at the US Open men's final in September 2025 | Fanning and Wenner at the US Open men's final on 7 September 2025. Photo: Jean Catuffe/GC Images | Not confirmed: leave empty |
| 5 | p04-met-gala-2024 | Licensed media library file (Getty 2151260020) | Elle Fanning and Gus Wenner arriving at the 2024 Met Gala | Fanning and Wenner arrive at the Met Gala on 6 May 2024. Photo: Angela Weiss/AFP via Getty Images | Not confirmed: leave empty |
| 6 | p06-wimbledon-2026 | Licensed media library file (Getty 2285231966) | Gus Wenner and Elle Fanning at Wimbledon in July 2026 | Wenner and Fanning at Wimbledon on 8 July 2026. Photo: Getty Images | Not confirmed: leave empty |

**Featured image:** p03-golden-globes-2026, only if its licence is confirmed.
Otherwise leave the featured image empty and report it. Never use the
Instagram images as the featured image.

## Step 3: settings

1. **Categories:** tick **Trending** and **Celebrity**. Then set **Trending**
   as the primary category using the "Make primary" control (Yoast or
   RankMath). Ticking order does not set the primary. If either category does
   not exist, do not create it: report it.
2. **Tags:** elle fanning, gus wenner, celebrity engagement rings, asscher cut,
   engagement ring trends 2027
3. **Excerpt:** Elle Fanning's ring from Gus Wenner looks like a square Asscher cut, and a Who What Wear editor predicts the shape will be a major 2027 trend. Here is who says what.
4. **SEO fields:** SEO title "Elle Fanning Engagement Ring and the 2027 Ring Trend". Meta description "Elle Fanning's engagement ring from Gus Wenner looks like an Asscher cut to experts, though some outlets say cushion. Why it could shape 2027 rings." Focus keyword "Elle Fanning engagement ring".
5. **Author:** leave as the default and report it; the named author is still
   to be confirmed.
6. **Save draft.** Do not publish. Do not schedule.

## Step 4: check the preview and report

Open the draft preview (not the live URL) and check:

- the title and the two Heading 2 subheadings show correctly;
- the Instagram embed loads, and every inserted image has its alt text and
  caption with credit;
- every link works and goes to the URL listed in `publish-package.json` (six
  internal, three outside);
- there is no CTA, Key Takeaways or FAQ block, and the story ends on "I don't
  know exactly where I'll end up," she said.;
- the breadcrumb shows **Trending**;
- the SEO title and meta description are filled.

Take a desktop and a mobile screenshot of the preview. Then report: the draft's
edit link and slug, each image slot left empty for licence, anything missing
or changed by the CMS, and confirmation that the post status is **Draft**.

---

## Article body

Elle Fanning's engagement ring from Gus Wenner looks like a square Asscher cut, and a Who What Wear fashion editor predicts the shape will be a major 2027 trend. Erin Fitzpatrick, the site's associate director of fashion news, made the call late on Wednesday 2 December (US time) in a [Who What Wear story](https://www.whowhatwear.com/living/wedding/elle-fanning-engagement-ring-shape).

"Her Asscher-cut ring is square with beveled corners, a silhouette I predict will grow in popularity next year," Fitzpatrick wrote. Fanning showed the ring in a joint [Instagram post](https://www.instagram.com/p/DgduDDEGDfz/) with media executive Wenner on 2 December (US time), captioned "Forever", and we covered [Elle Fanning's engagement to Gus Wenner](/trending/elle-fanning-is-engaged-to-gus-wenner-and-her-proposal-photos-are-a-romantic-little-dream) at the time.

[IMAGE: p01-instagram-embed]

Fanning, 28, and Wenner, 36, have not confirmed the cut, the carat weight or who made the ring.

## Asscher or cushion cut

[Grazia](https://graziamagazine.com/us/articles/elle-fanning-engaged-gus-wenner-ring/) wrote that the stone "appears to be a square Asscher-cut diamond", and Katie Liappas, vice president of merchandising at Blue Nile, told Us Weekly the ring appeared to feature the same cut. Liappas also estimated the stone at five to eight carats, a jeweller's estimate rather than a confirmed weight.

[IMAGE: p03-golden-globes-2026]

Some outlets have described the same stone as a cushion cut. None of the jewellers quoted here has called it that, and until the couple say more, the cut is an educated guess.

## Why the square cut could lead 2027

Fitzpatrick's case rests on a change in taste: "lately, I've noticed a shift away from the oval diamonds that have dominated Hollywood for years". It is an editor's forecast rather than sales data, and jewellers who spoke to Us Weekly are making a similar call.

"We're seeing renewed interest in the Asscher cut, particularly among those drawn to vintage-inspired designs," Liappas told Us Weekly. Lisa Ingram, vice president of merchandising at Kay Jewelers, told the magazine she anticipates "continued interest in fancy-shaped diamonds and vintage-inspired engagement ring designs".

[IMAGE: p05-moma-2025]

The cut itself is not new. The Gemological Institute of America (GIA) says it was "first developed in 1902 by Joseph Asscher" and became popular in the Art Deco era.

"What is most remarkable is how its distinctive beauty has endured for 125 years, remaining relevant across generations and changing styles," Lita Asscher, co-president of the Royal Asscher Diamond Company, told Us Weekly of the cut. Fitzpatrick makes the same point more plainly: the shape "will definitely appeal to vintage lovers".

Our view: if a square Asscher cut engagement ring appeals, put your budget into the quality of the stone before its size, because the Asscher's broad, stepped facets leave little to hide. The GIA says inclusions are "much more noticeable in step cut diamonds because they have larger and fewer facets". Treat any 2027 forecast as a mood rather than a rule as you weigh [how much to spend on an engagement ring](/expert-advice/how-much-should-you-spend-on-an-engagement-ring).

[IMAGE: p07-us-open-2025]

Fanning's ring joins the [celebrity engagement rings](/style-advice/celebrity-engagement-rings) we have followed in [our trending stories](/blog/trending), including [Zoë Kravitz's ring from Harry Styles](/trending/harry-styles-and-zo-kravitz-engagement-confirmed-after-ring-sighting) and [our favourites from recently engaged celebrities](/expert-advice/our-favourite-engagement-rings-from-recently-engaged-celebrities).

[IMAGE: p04-met-gala-2024]

No wedding date or venue has been reported. Her film The Nightingale, in which she stars with her sister Dakota Fanning, is due out in the US on 19 March 2027.

[IMAGE: p06-wimbledon-2026]

Earlier this year, before the engagement, Fanning told Elle UK that half her things were with Wenner and half were in a rental. "I don't know exactly where I'll end up," she said.
