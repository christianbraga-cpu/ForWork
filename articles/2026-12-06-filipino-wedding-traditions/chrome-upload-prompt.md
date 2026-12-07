# Claude in Chrome: CMS update prompt (existing post, draft revision)

Filled from `publish-package.json` for the REFRESH of /expert-advice/filipino-wedding-traditions. Paste it into the Claude side panel in Chrome while already logged in to the CMS. The images are already in the post and the media library; nothing new is uploaded.

---

Open [[NEEDS: CMS admin URL]] in a new tab. This is an UPDATE of an existing post, not a new post. Work carefully and do not click Publish.

**Ground rules (apply to every step):**
- Never create a new post. Find the existing post by its slug `filipino-wedding-traditions` (live URL https://weddedwonderland.com/expert-advice/filipino-wedding-traditions) in the posts list or search, and open that post for editing. If you cannot find exactly one post with that slug, stop and report back; do not create one.
- Never change the slug, the URL (permalink) or the primary category.
- Save as a draft revision only (for example "Save draft", "Save as revision" or "Update" on a post that is switched to draft or pending review, whichever keeps the live version unchanged). Never click Publish, Schedule, or Update on the live post if that would push changes live; if the CMS offers no way to save a draft revision of a published post, stop and report back before saving.
- Never ask for, type, read out or store a password, one-time code or any other credential. If you reach a login screen, a two-factor prompt or a session-expired page, stop there and tell me; I will log in myself.

1. **Find the post:** search for slug `filipino-wedding-traditions` and open the existing post. Note the current title, author, categories and featured image before you change anything.
2. **Title (H1):** Filipino Wedding Traditions and What They Mean
3. **Slug / permalink:** filipino-wedding-traditions (check only; it must stay exactly as it is, do not edit).
4. **Body:** replace the post body with the article below. Convert headings to Heading blocks (H2, H3), bullet lists to List blocks, the table to a Table block, and the FAQ to the FAQ block if the site has one. Keep the existing images: move each existing image block to the line marked `[IMAGE: slot ...]` for its slot (see step 7), and delete the marker text. Remove any typed CTA text left over from the old body.
5. **Key Takeaways:** insert the reusable "Key Takeaways" block right after the intro paragraph, with these bullets:
   - Sukob is the belief that siblings should not marry in the same calendar year; raise it at the family meeting, before you lock a date or pay a deposit.
   - There is no single rule for who pays for a Filipino wedding: the families agree it, ideally at or soon after the pamamanhikan.
   - The ninong and ninang are principal sponsors and ritual kin, a relationship that lasts beyond the wedding day; secondary sponsors handle the candles, veil and cord.
   - Philippine law requires no religious rite, so a civil or non-religious ceremony can keep the veil, cord, coins and candles as cultural moments.
   - Abroad, solve the officiant, the sponsors' travel, relatives' visas and the venue rules on candles, rice and food first, then explain each rite to every guest.
6. **CTA:** insert the reusable CTA block "discovery_call" at the end of the article (before the "Sources current as at December 2026." line is fine, or directly after it, matching other posts). Heading: "Not sure where to start? Book a free Discovery Call". Body: "A free, no-obligation call with a Wedded Wonderland advisor to talk through your wedding and point you toward the right next step." Button: "Book a free call" linking to /wonderland-concierge. If no shared CTA block exists, do not type the CTA into the body; note it in your report.
7. **Images:** keep the existing images already in the post and media library; do not upload or swap any. Place each where its slot marker is. Keep each image's current alt text and caption; only if the alt text is empty, use the fallback below. Keep the current featured image (hero) as the featured image, unless it does not show a Filipino wedding, in which case leave it and note it in your report.

   | Slot | File | Alt text (fallback if empty) | Caption / credit |
   |---|---|---|---|
   | hero (featured) | existing live featured image | Filipino couple with their sponsors and family at their wedding ceremony | Keep existing caption and credit |
   | arras | existing live arras image | The 13 arras coins held during a Filipino wedding ceremony | Keep existing caption; credit The Blue Leaf |
   | candles | existing live candles image | Candle sponsors lighting the ceremony candles at a Filipino wedding | Keep existing caption; credit The Blue Leaf |
   | veil | existing live veil image | Veil sponsors placing the veil over a Filipino couple during the ceremony | Keep existing caption; credit Lisa Blume Photography |
   | cord | existing live cord image | Cord sponsors draping the figure-eight yugal cord over a Filipino couple | Keep existing caption; credit Christina Richards Weddings |
   | barong | existing live barong image | Embroidered barong tagalog worn at a Filipino wedding | Keep existing caption; credit Paulo Ordoveza, CC BY 2.0, via Wikimedia Commons (attribution required) |

8. **Categories:** check that Expert Advice and Culture are ticked. Expert Advice must remain the primary category (Yoast or RankMath "Make primary"). Do not change the primary category; if it is not Expert Advice now, stop and report rather than changing it.
9. **Links:** after pasting, set these rel values on the external links: folklore.usc.edu (both links) and gmanetwork.com get `nofollow noopener`; every other external link (archium.ateneo.edu, officialgazette.gov.ph, newsinfo.inquirer.net, psa.gov.ph, home-affairs.ec.europa.eu, smartraveller.gov.au) gets `noopener`. Internal links get no rel. Make sure none of these old links remain: /expert-advice/wedding-traditions, /expert-advice/do-you-have-to-register-an-overseas-marriage-at-home, /expert-advice/destination-wedding-checklist, /magazine, https://philippines.embassy.gov.au/.
10. **Tags:** filipino wedding traditions, filipino weddings, cultural weddings, wedding traditions, philippines
11. **Excerpt:** What each Filipino wedding tradition means, the superstitions families still raise, who the ninong and ninang are, who pays, and how to keep the rites in a civil ceremony or a wedding abroad.
12. **SEO fields:** SEO title "Filipino Wedding Traditions, Superstitions and Who Pays". Meta description "Filipino wedding traditions explained: sukob and other superstitions, ninong and ninang, who pays, and modern, civil or non-religious ceremonies." Leave the canonical URL as it is.
13. **Author:** look in the author list for Joseph (Joseph Joshua Ngushual, author page /blog/authors/joseph-joshua-ngushual). If he exists as a CMS author, set him as the author in place of Ayrton Christian Braga. If he does not exist, leave the author unchanged, do not create a user, and note it in your report. If the SEO plugin has a separate article author field reading "Christian Baga", note it in your report (do not edit user accounts).
14. **Save as a draft revision. Do not publish.**

Then open the preview of the draft revision (not the live page) and check: every image loaded and has alt text; every link works; the Key Takeaways and CTA blocks are present; the breadcrumb shows Expert Advice; the slug and URL are unchanged; the SEO fields are filled; the live page at https://weddedwonderland.com/expert-advice/filipino-wedding-traditions still shows the old version. Take a desktop and a mobile screenshot. List anything that did not work, including whether Joseph was found as an author.

---

## Article body

# Filipino Wedding Traditions and What They Mean

[IMAGE: hero (existing live featured image)]

Filipino wedding traditions travel well. When Andy and Erika, a Filipino couple from Manila, married at La Foce in Tuscany in front of 60 guests, they brought a piece of home with them: a Catholic Mass celebrated by a Filipino priest based in Rome, and Filipino customs chosen to put family at the centre. We featured their [autumn wedding at La Foce](/this-filipino-couple-had-a-cozy-fall-theme-destination-wedding-in-tuscany-italy) because it shows the view behind this guide. You do not need to stage every custom. Keep the few rites that mean something to both families, explain each one to every guest, and let the rest go with grace. Here is what each tradition means, the superstitions your lola (grandmother) may raise, who the sponsors are, who pays, and how it all works in a civil ceremony or abroad.

## Filipino wedding traditions at a glance

At a traditional Filipino wedding, the families often meet first at the pamamanhikan, the ceremony may include the arras, candle, veil and cord rites with sponsors, and the reception often includes a money dance. Customs vary by family, faith and region, so treat this as a map rather than a checklist.

| Tradition | When | Who takes part | In a civil or non-church ceremony |
|---|---|---|---|
| Pamamanhikan | Before the wedding, often when the date is agreed | Both families | Unchanged: it happens at home or over a meal |
| Sukob and other superstitions | Throughout the planning | Parents and elders | Unchanged: beliefs, not rules |
| Principal sponsors (ninong and ninang) | Ceremony and long after | Honoured guests and advisers | They can still stand with you; agree witnesses with the officiant |
| Candle, veil and cord sponsors | Ceremony | Pairs of secondary sponsors | Cultural moments; ask your officiant |
| Arras (13 coins) | Ceremony | The couple | Cultural moment; ask your officiant |
| Money dance | Reception | Guests and family | Unchanged |
| Barong tagalog and Filipiniana | Wedding day | Couple, family, guests if invited | Unchanged |

## Filipino wedding superstitions

Superstitions are beliefs, not rules, and families keep them to different degrees. If one comes up in the family chat, hear it out before you answer.

### Sukob and siblings marrying in the same year

Sukob is the belief that siblings should not marry in the same calendar year, and that the older sibling should marry first. One informant told the [USC Digital Folklore Archives](https://folklore.usc.edu/tag/wedding/) that the worry is that the two couples' blessings would compete for the rest of their marriages. The archive's collector notes that a Filipino film of the same name also brought the belief to a wider audience.

If sukob touches your plans, raise it at the family meeting before you lock a date. Ask the elders what would put their minds at rest, and decide together. A date is far easier to move before a venue deposit than after.

### Sharp objects as gifts

Knives and other sharp objects are often said to be poor wedding gifts. If you are the couple, a gentle note with your registry spares relatives the worry; if you are a guest, choose something else.

## Before the wedding day

### Pamamanhikan

At the pamamanhikan (also spelt pamanhikan), the two families meet, and it is often where the wedding date is agreed. In the one a [GMA News writer described at her niece's pamanhikan](https://www.gmanetwork.com/news/topstories/opinion/253563/the-pamanhikan-tradition/story/), the groom came with his parents to formally ask for the bride's hand, though the couple were already engaged. Each family welcomed the other partner, and the couple shared their plans, from the venue and date to the ninongs and ninangs.

### Despedida de soltera

The despedida de soltera is a farewell party before the wedding. For a wedding abroad, hold it at home before you fly, so relatives who cannot travel still share in it.

## Sponsors at a Filipino wedding: ninong and ninang

Sponsors are more than a wedding-day role. In the Philippines, sponsorship at the Catholic rites of baptism, confirmation and matrimony creates ritual kinship, as [a review in the Ateneo de Manila journal Philippine Studies](https://archium.ateneo.edu/cgi/viewcontent.cgi?article=3972&context=phstudies) explains: at a baptism, for example, the sponsor becomes the child's ritual parent and the parents' ritual co-parent. It is a bond meant to outlast the wedding, so choose people you expect to turn to for years.

### Principal sponsors (ninong and ninang)

The ninong and ninang are the principal sponsors, often described as honoured guests and advisers to the couple. The choice carries weight on both sides of the family, so talk it through with your parents before you ask anyone.

For a wedding in the Philippines, the law asks for at least two witnesses of legal age, under [Article 6 of the Family Code](https://www.officialgazette.gov.ph/1987/07/06/executive-order-no-209-s-1987/). Who signs as a witness and who stands as a sponsor are separate decisions, so agree both with your officiant.

### Secondary sponsors: candle, veil and cord

Secondary sponsors are often pairs with one task each: lighting the candles, placing the veil or placing the cord.

The invisible work sits around them. Sponsors who fly in need dates early, rooms near yours and a place at the rehearsal, because an unpractised rite can stall a ceremony. Decide who carries the veil, cord and arras to the venue, and who takes them home afterwards.

### How families split the costs

There is no single rule for who pays for a Filipino wedding; it depends on the families. Agree it early, ideally at or soon after the pamamanhikan, and write down what each side has offered.

Parents and sponsors may give too. One Davao newlywed [told INQUIRER.net](https://newsinfo.inquirer.net/1220262/davao-city-newlyweds-receive-p629600-cash-during-prosperity-dance) that in their family's tradition both sets of parents give the same amount during the money dance, with the rest coming from guests, and that their wedding godparents gave cash gifts. That is one family's custom, not a rule, so treat any contribution as a gift until someone offers it. For the wider picture, see [how couples split costs today](/expert-advice/who-pays-for-the-wedding).

## The ceremony rites: coins, candles, veil and cord

The veil, cord and coins rites sit side by side in a Filipino Catholic ceremony, as one Filipino American bride described them (more on her below). Ask your officiant how they handle each rite and in what order, then walk through it at the rehearsal. For the wider order of service, see [how a wedding ceremony runs from start to finish](/expert-advice/what-happens-in-a-wedding-ceremony).

### The arras (13 coins)

The arras is a set of 13 coins, often said to stand for provision and a shared household; how they pass between the couple differs by parish and family. Give the coins to one named person to carry: small, precious and easy to misplace is a poor combination on a wedding morning.

[IMAGE: arras (existing live image)]

### Lighting the candles

Candle sponsors light the candles during the ceremony. Ask the church, chapel or venue early whether open flames are allowed and where; an outdoor terrace in the wind may need lanterns or a sheltered spot.

[IMAGE: candles (existing live image)]

### The veil

Veil sponsors place the veil during the ceremony. Agree in advance who brings it, how it will be secured, and who keeps it afterwards as a keepsake.

[IMAGE: veil (existing live image)]

### The cord (yugal)

The cord, or yugal, is typically a large decorative loop, usually silk or a rosary, shaped into a figure eight. One Filipino American bride [told the USC Digital Folklore Archives](https://folklore.usc.edu/tag/wedding/) that two cord sponsors, usually a married couple chosen by the bride and groom, drape it over the couple's shoulders after the vows and rings. The collector noted that the cord is not a universal church practice but is deeply embedded in Filipino culture. She also added a note to her programme and asked the officiant to explain the rite for non-Filipino guests, a step worth copying.

[IMAGE: cord (existing live image)]

## The reception and what to wear

If you want Filipino dishes on the menu, ask early whether the venue allows outside caterers or will cook from your family's recipes.

### The money dance

In the Philippines, the money dance is also known as sayaw ng pera, and [INQUIRER.net reports](https://newsinfo.inquirer.net/1220262/davao-city-newlyweds-receive-p629600-cash-during-prosperity-dance) that it is believed to attract good luck for the couple's future. Guests pin notes to the couple's clothes or hand over envelopes of cash; in some provinces, the couple dance in a wide basin and guests throw their cash gifts in. There is no expected amount.

For first-time guests, use your wedding website to explain the dance, say that envelopes are welcome and pinning is optional, and ask a sponsor to look after the envelopes.

### Rice or petals

Some families shower the couple with rice or petals as they leave. Ask the venue what may be thrown, where, and who clears it, before anyone buys supplies.

### Barong tagalog and Filipiniana

Grooms often wear a barong tagalog, an embroidered shirt, and brides often choose Filipiniana, a broad name for traditional Filipino dress. If you would like fathers, sponsors or guests to wear them too, say so on the invitation so they have time to find a piece.

[IMAGE: barong (existing live image)]

## Modern Filipino wedding traditions in civil and non-religious ceremonies

Modern Filipino wedding traditions do not need a church. In 2025, civil ceremonies were the most common form of marriage registered in the Philippines, at 40.1 per cent (134,280 marriages), according to the [Philippine Statistics Authority](https://psa.gov.ph/content/2025-registered-marriages-philippines).

The law leaves room for this. Under the [Family Code](https://www.officialgazette.gov.ph/1987/07/06/executive-order-no-209-s-1987/), no prescribed form or religious rite is required: the couple appear in person before the officiant and declare, before at least two witnesses of legal age, that they take each other as husband and wife. A civil wedding in the Philippines is led by a judge or another authorised civil officiant (see our guide to [marrying legally in the Philippines](/destination-weddings/getting-married-in-philippines)), and a ceremony anywhere other than a church, chapel, temple, consul's office, judge's chambers or open court needs a sworn written request from both partners naming the place. Confirm the requirements for your own passports with the local civil registrar where you marry and, for Australians, the Australian Embassy in Manila.

Without a church there is no Mass, and the veil, cord, coins and candles become cultural moments you choose rather than legal requirements. Ask your officiant (in the Philippines, the judge or mayor; abroad, your celebrant) whether they will make room for them; if not, a sponsor or family elder can lead them just before or after the legal declaration.

### Regional and faith differences

The law itself recognises that customs differ. The [Family Code](https://www.officialgazette.gov.ph/1987/07/06/executive-order-no-209-s-1987/) accepts marriages among Muslims, and among members of what it calls ethnic cultural communities, when they are solemnised under their own customs, rites or practices, without a marriage licence. Muslim Filipino marriages also follow the [Code of Muslim Personal Laws](https://psa.gov.ph/content/presidential-decree-no-1083): the bride's wali (guardian) solemnises the marriage or authorises someone competent to do so, or in some cases a Shari'a court judge does, and the marriage certificate records the dower agreed.

In 2025, Muslim traditions accounted for [1.7 per cent](https://psa.gov.ph/content/2025-registered-marriages-philippines) of registered marriages and tribal ceremonies for 0.5 per cent. If your family's customs come from a particular region or faith, let the people who keep them lead.

## Bringing Filipino traditions to a wedding abroad

The rites travel; the planning around them is the work. Andy and Erika's Mass was celebrated by a Filipino priest based in Rome, and that is the first thing to solve abroad: an officiant who knows the order of the veil, cord and arras, or who will learn it with you.

- **Officiant first.** Ask early whether your priest or celebrant will include the rites, and book a rehearsal slot.
- **Sponsors' travel.** Confirm your sponsors before you send save-the-dates, and hold rooms for them near yours.
- **Visas for family.** Relatives travelling on Philippine passports may need a visa for the country you marry in; check the embassy's requirements early, since appointments and supporting documents take time. For Italy and the rest of the Schengen area, [the European Commission](https://home-affairs.ec.europa.eu/policies/schengen/schengen-visas/applying-schengen-visa_en) says to apply between six months and 15 days before travel, and processing can take up to 45 days.
- **Venue rules, checked up front.** Ask about candles, rice or petals, church or chapel rules and the rehearsal time before you sign.
- **A guest explainer.** A [free Wonderland Studio wedding website](/wonderland-studio) can explain each rite and the money dance alongside your RSVPs.
- **Both families' customs.** If your partner's family brings its own traditions, our guides to [Greek wedding customs](/expert-advice/greek-wedding-traditions) and [Palestinian wedding customs](/expert-advice/palestinian-wedding-traditions) explain theirs in the same way.

This is the work Wedded Wonderland's team of editors, planners and destination specialists does for multicultural celebrations, across 800+ weddings and celebrations in 54 countries: one point of contact, vendors managed across countries and guest travel handled alongside the wedding. When contributions come from relatives in more than one country, the Wedded Wonderland Concierge also handles deposits, payments and currency across borders. A [free Discovery Call with a Wedded Wonderland advisor](/wonderland-concierge) is a quick way to test your shortlist, whether it holds Tuscany or [weddings across Asia](/destinations/asia).

If you marry in the Philippines itself, our [guide to marrying in the Philippines](/destination-weddings/getting-married-in-philippines) sets out each legal step, from the certificate of legal capacity from your embassy to the licence from a local civil registrar.

Before you pay deposits, recheck [Smartraveller's advice for the Philippines](https://www.smartraveller.gov.au/destinations/asia/philippines), which, as updated on 4 December 2026, was to exercise a high degree of caution overall, with higher levels in some areas.

## Frequently asked questions

### Who pays for a Filipino wedding?

There is no single rule; it depends on the families. Agree it openly and early, ideally at or soon after the pamamanhikan.

### What is the traditional gift for a Filipino wedding?

Cash gifts are often given, in an envelope or by pinning notes to the couple's clothes during the money dance. There is no expected amount. Knives and other sharp objects are often said to be poor gifts.

### What should guests wear to a Filipino wedding?

Follow the dress code on the invitation. If the couple invite guests to wear Filipino dress, a barong tagalog or a Filipiniana piece suits.

### Can you have a Filipino wedding without a church ceremony?

Yes. Philippine law requires no religious rite, and civil ceremonies were the most common form of registered marriage there in 2025. The veil, cord, coins and candles can stay as cultural moments.

### Can a non-Filipino partner take part in Filipino wedding traditions?

Yes. The rites involve both partners: the cord, for example, is draped over both your shoulders. For a church wedding in the Philippines, the officiant must be authorised by their church and at least one partner must belong to it.

### Can same-sex couples marry in the Philippines?

No. [Article 1 of the Family Code](https://www.officialgazette.gov.ph/1987/07/06/executive-order-no-209-s-1987/) defines marriage as a union between a man and a woman, so same-sex couples cannot marry there. Couples can still bring Filipino customs into a wedding in a country where they can marry; see [where same-sex couples can legally marry abroad](/expert-advice/where-can-same-sex-couples-legally-marry-abroad).

*Sources current as at December 2026.*
