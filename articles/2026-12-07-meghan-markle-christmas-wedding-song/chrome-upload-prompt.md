# Claude in Chrome: CMS upload prompt (Meghan Markle Christmas wedding song, trending)

Filled from `publish-package.json` (7 Dec 2026). Paste everything below the line
into the Claude side panel in Chrome. The user logs in to the CMS first, in
their own browser; this prompt never handles a password.

---

You are creating a **NEW post as a DRAFT** in our CMS. Follow these rules for
the whole task:

- **Never click Publish, Schedule or Update, or any button that makes the post
  public or sets a future publish date.** Only use "Save draft".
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
2. In the posts list, search for `meghan-markle-christmas-wedding-song` and for
   "Meghan Markle Christmas". Check all statuses: published, drafts, pending,
   scheduled, private and trash.
3. In a separate tab, open https://weddedwonderland.com/trending/meghan-markle-christmas-wedding-song
4. **If any post (in any status, including trash) already uses the slug
   `meghan-markle-christmas-wedding-song`, or the live URL loads a post rather
   than a 404 page, STOP. Do not create anything.** Report what you found
   (title, status, edit link) and wait for instructions.
5. Only if the slug is free, continue.

## Step 1: create the draft

1. **Add new post.**
2. **Title:** Meghan Markle Christmas Radio Show With Archie and Lilibet and Her Wedding Song
3. **Slug / permalink:** meghan-markle-christmas-wedding-song. The final URL
   must be `/trending/meghan-markle-christmas-wedding-song`. If the CMS adds
   `-2` or any suffix to the slug, stop and report: that means the slug is
   taken.
4. **Body:** paste the article from "Article body" below (the H1 is the title
   field, so the body starts at the first paragraph). Convert the two `##`
   lines to Heading 2 blocks. Keep every link with its anchor text exactly as
   written. Set the three outside links (two to people.com, one to
   bbc.co.uk) to open in a new tab with `rel="noopener"`. Internal links need
   no rel value. Replace each `[IMAGE: slot]` line as described in step 2.
5. **Key Takeaways:** none. Do not add a Key Takeaways block.
6. **CTA:** none. Do not add any CTA, Concierge, Advisor, Discovery Call or
   newsletter block, and no "see our guide" line. The story ends on the
   Montecito line.
7. **FAQ:** none. Do not add an FAQ block or FAQ schema.

## Step 2: images (note any unlicensed image and carry on)

Insert images only where their slot marker is, in this order. Set alt text and
caption exactly as given.

**Licence rule:** an agency photo may be inserted only if the file is already
in the media library with a confirmed licence (a licence note, Getty or PA
licence ID or a written OK from the user). **If an image has no confirmed
licence, do not download, upload or insert it.** Leave its slot empty, put a
short placeholder paragraph in its place reading
`IMAGE PENDING LICENCE: <slot>` (so the editor can find it), add it to your
report, and carry on with the next image. Never pull images from Getty, PA,
Google, Instagram or any other website.

**Embed rule:** the two Instagram slots go in as Instagram embed blocks only,
never downloaded or re-uploaded. Their post URLs have not been found yet. If
no URL is given in the table, leave the slot empty with a placeholder
paragraph reading `IMAGE PENDING URL: <slot>`, add it to your report, and
carry on. Do not search Instagram for the post yourself.

| Order | Slot | How to insert | Alt text | Caption (credit included) | Licence |
|---|---|---|---|---|---|
| 1 | p01-magic-fm-studio | Instagram embed block of Magic FM's own post (URL not yet supplied) | Meghan Markle in the Magic FM studio for her Christmas Perfect Playlist show | Meghan hosted a festive edition of Magic FM's Perfect Playlist, which aired on Monday 7 December (UK time). Magic FM/Instagram | Embed only; URL missing: leave `IMAGE PENDING URL: p01-magic-fm-studio` |
| 2 | p02-kingdom-choir | Licensed media library file (Getty or PA pool) | Karen Gibson and The Kingdom Choir singing at St George's Chapel during the 2018 royal wedding | Karen Gibson and The Kingdom Choir sing Stand By Me at St George's Chapel, Windsor Castle, on 19 May 2018. Photo: Getty Images | Not confirmed: leave `IMAGE PENDING LICENCE: p02-kingdom-choir` |
| 3 | p03-altar-2018 | Licensed media library file (Getty pool) | Prince Harry and Meghan Markle at the altar of St George's Chapel during their 2018 wedding | Harry and Meghan at the altar during their wedding ceremony at St George's Chapel on 19 May 2018. Photo: Getty Images | Not confirmed: leave `IMAGE PENDING LICENCE: p03-altar-2018` |
| 4 | p05-family-card | Instagram embed block of the Meghan, Duchess of Sussex post (URL not yet supplied) | Official Sussex family holiday image of Prince Harry, Meghan, Archie and Lilibet | The Sussex family's official holiday image. Meghan, Duchess of Sussex/Instagram | Embed only; URL missing: leave `IMAGE PENDING URL: p05-family-card` |
| 5 | p04-chapel-steps-2018 | Licensed media library file (Getty) | Prince Harry and Meghan Markle on the steps of St George's Chapel after their 2018 wedding ceremony | Harry and Meghan on the steps of St George's Chapel after their wedding ceremony on 19 May 2018. Photo: Getty Images | Not confirmed: leave `IMAGE PENDING LICENCE: p04-chapel-steps-2018` |
| 6 | p06-meghan-2026 | Licensed media library file (Getty) | Meghan Markle at a public appearance in 2026 | Meghan at a public appearance in 2026 (event and date to confirm). Photo: Getty Images | Not confirmed: leave `IMAGE PENDING LICENCE: p06-meghan-2026` |

**Featured image:** p04-chapel-steps-2018, only if its licence is confirmed.
Otherwise leave the featured image empty and report it. Never use an Instagram
embed as the featured image.

## Step 3: settings

1. **Categories:** tick **Trending** and **Celebrity**. Then set **Trending**
   as the primary category using the "Make primary" control (Yoast or
   RankMath). Ticking order does not set the primary. If either category does
   not exist, do not create it: report it. Do not add Royals unless the user
   says so.
2. **Tags:** meghan markle, prince harry, archie and lilibet, royal wedding,
   wedding songs
3. **Excerpt:** Meghan Markle picked Stand By Me, the song the Kingdom Choir sang at her 2018 wedding, for her Magic FM Christmas playlist. Archie and Lilibet sent their own message.
4. **SEO fields:** SEO title "Meghan Markle Christmas Playlist Has Her Wedding Song". Meta description "Meghan Markle played Stand By Me, her 2018 wedding song, on her Magic FM Christmas show, as Archie and Lilibet sent listeners a Christmas message." Focus keyword "Meghan Markle".
5. **Author:** leave as the default and report it; the named author is still
   to be confirmed.
6. **Save draft.** Do not publish. Do not schedule. Do not click Update.

## Step 4: check the preview and report

Open the draft preview (not the live URL) and check:

- the title and the two Heading 2 subheadings show correctly;
- every inserted image or embed has its alt text and caption with credit, and
  every empty slot carries its `IMAGE PENDING LICENCE` or `IMAGE PENDING URL`
  note;
- every link works and goes to the URL listed in `publish-package.json` (five
  internal, three outside);
- there is no CTA, Key Takeaways or FAQ block, and the story ends on "As for
  this Christmas, People reports the Sussexes are currently planning to return
  to Montecito, California, where they still maintain a home.";
- the breadcrumb shows **Trending**;
- the SEO title and meta description are filled.

Take a desktop and a mobile screenshot of the preview. Then report: the draft's
edit link and slug, each image slot left empty (licence or URL), anything
missing or changed by the CMS, and confirmation that the post status is
**Draft**.

---

## Article body

Meghan Markle played Stand By Me, the song from her 2018 wedding, on her Magic FM Christmas show. She told listeners why on Monday (UK time), [as People reported](https://people.com/meghan-markle-christmas-playlist-includes-song-from-wedding-prince-harry-12337823).

"So, on our wedding day, we had the Kingdom Choir cover this song for us," she said. "And tonight, I wanted to share the original with you. 'Stand by Me' by Ben E. King." The day itself is captured in our [unseen photos from their 2018 wedding](/trending/meghan-markle-unseen-wedding-photos).

She began with the season: "When I think of Christmas, I always feel sentimental, and, um, I'm sure you do, too. I think of the moments where you feel just absolutely surrounded by love." People called the song the "wild card" of her 15-song festive playlist.

[IMAGE: p01-magic-fm-studio]

## The song from St George's Chapel

Karen Gibson and The Kingdom Choir sang Stand By Me during the ceremony at St George's Chapel, Windsor Castle, on 19 May 2018, from the west end of the chapel. ABC News reported that the couple chose it for their ceremony.

[IMAGE: p02-kingdom-choir]

[The BBC wrote at the time](https://www.bbc.co.uk/news/entertainment-arts-44200577) that the song grew from a 1905 hymn by Charles Albert Tindley and that the choir re-infused it "with the defiance as well as the devotion of gospel".

"It just reminds all of us to stand by the ones you love and who share their love with you," she said. On the playlist it sits between Ella Fitzgerald's Sleigh Ride and James Taylor's Have Yourself a Merry Little Christmas.

[IMAGE: p03-altar-2018]

## Archie and Lilibet's Christmas message

Her family sent a message too, in a clip released the day before the broadcast. "Because Christmas is all about family, I thought it'd be nice to ask my family to send you their Christmas wishes as well," Meghan said, according to [People's story on the message](https://people.com/prince-archie-priness-lilibet-record-holiday-message-for-meghan-markle-radio-show-with-american-accents-12337824).

Archie, 7, spoke first: "Merry Christmas! Ho, ho, ho!" Then Lilibet, 5, said, "Hello, Mama. Merry Christmas, everybody!" before handing over: "Now, my brother is gonna do it. Then, my dad will do it by himself."

Archie went on, "Hello, everyone. I just want to wish you a Merry Christmas," and Harry, 42, added, "Hi, Mama. Merry Christmas to everybody that's listening."

[IMAGE: p05-family-card]

The clip ends with Lilibet singing the Magic Radio jingle, and Meghan's reply: "Oh, I can't!" People's headline noted the children's American accents.

Meghan told listeners Lilibet is the "biggest, biggest fan of Christmas music" and starts on festive songs in spring. "So we hear quite a bit of holiday cheer all year long, especially on the school run," she said.

[IMAGE: p04-chapel-steps-2018]

Our view: a ceremony song chosen with care can keep meaning something years after the day. Choose your [ceremony music](/expert-advice/instrumental-wedding-songs) for the memory behind it as much as the sound, and give the same thought to [a song that means something to you both](/how-to-find-your-wedding-first-dance-song).

The rest of that day is in our story on [the royal wedding reception](/everything-that-happened-at-the-royal-wedding-reception-and-the-after-after-party), alongside [more trending wedding news](/blog/trending).

[IMAGE: p06-meghan-2026]

As for this Christmas, People reports the Sussexes are currently planning to return to Montecito, California, where they still maintain a home.
