# Robey B2B portal: handover

This document describes what is improved and worked out further in the B2B portal since the handover of
21 September 2026 (<https://d-odijk.github.io/robey-b2b-handover/>). It describes the end state only: what the portal has to look
like and do. Everything this document does not mention stays as in that handover.

## What is authoritative

1. **[The improved prototype](https://d-odijk.github.io/robey-b2b-fase1-v2/)**. One file, every screen at every
   width. The prototype as it opens is the design. Each item below names its screen. On the site every
   screen name is a link that opens that screen. It is the source for sizes, colours, spacing, copy and behaviour.
2. **This document**: per screen what changes, with the exact copy and a check per item.
3. **The handover of 21 September**: tokens, breakpoints and every component this document does not mention.

If the prototype and this document disagree, the prototype wins for look and copy and this document for rules and
behaviour. Tell us, so we can correct the one that is wrong.

## How to read an item

Every item has the same shape.

- **Kind** says where the item comes from:
  - **Change**: the September handover specified it differently.
  - **Worked out**: the September handover showed a control or a page but left open what it does; this item says what it does.
  - **As in current B2B**: it exists in Robey's current B2B and was missing in the September handover.
  - **Fix**: an error in the September prototype.
  - **Accessibility**: needed for keyboard and screen reader use.
- **Group** says when it is visible:
  - **Launch**: part of the portal at launch.
  - **With clublogin**: built now, switched off until the Clublogin portal goes live. See "Club orders in the dealer's account".
- **Was** is what the September prototype or handover had. We looked at the dev site on 12 and 14 December 2026; where it differed, the line says so.
- **Becomes** is the end state. **Copy** is the on-screen text, exact and Dutch. **Done when** is the check.
- **Data** only appears when an item shows a field that the September handover did not show.

## Starting point

- **You apply this to the dev build, not to our prototype.** Where your build already matches "Becomes", there is
  nothing to do.
- **Existing data bindings stay.** Most items change presentation, copy or behaviour around data you already load.
- **Adopt** values (colours, sizes, spacing), structure, behaviour and copy. **Do not adopt** the prototype's code or
  its example data; see "Prototype only: do not adopt".
- **Three errors of the September prototype are not on the dev site**: F1, F2 and F3. They are listed for completeness;
  there is nothing to build as long as the dev site behaves as we saw it.
- Breakpoints are those of the September handover: 768, 900, 1200 and 1340 px. A few places also use 1024 px; the items
  name it.

## Global

**In short.** The order type Voorverkoop is now called Productie, and a status is a filled label in which each colour has one meaning. The header shows which company you order for, and the number of pieces stands in a black badge on the cart icon. The search field is a real search field that suggests articles while typing. The switch Prijzen verbergen now works, so a dealer can use the portal with a customer next to them.

Breakpoints used below are 768, 900, 1200 and 1340 px, as in the September handover, and 1024 px where an item names it. "Gray-1" is `#F3F3F3`, "gray-2" `#E4E4E4`,
"gray-3" `#C4C4C4`, "gray-6" `#5C5C5C`, black `#121212`.

### Global rules (prototype screen: all)

#### NAME-1 The order type "Voorverkoop" is called "Productie"
- **Kind:** Change
- **Group:** Launch
- **Was:** The second order type was called "Voorverkoop" everywhere.
- **Becomes:** The order type is named `Productie` in every place the name is shown: the order-type label, the switch on the product page, the minicart line, the cart label and cart switch button, notices, order lists and order detail, e-mails and translations. The other order type stays `Voorraad`. Internal keys may keep their name. Free text typed by the dealer (for example an order reference that contains the word "Voorverkoop") is not renamed.
- **Copy:** `Productie`, `Voorraad`
- **Done when:** No screen, notice, aria-label or e-mail shows "Voorverkoop" as the name of the order type.

#### NAME-2 "Orders en facturen" is called "Orders"
- **Kind:** Change
- **Group:** Launch
- **Was:** The order list was named "Orders en facturen" in the account panel, footer, home page links, tabs, heading and breadcrumb.
- **Becomes:** The page is named `Orders` in all those places; invoices have their own page `Facturen`.
- **Copy:** `Orders`, `Facturen`
- **Done when:** The text "Orders en facturen" occurs nowhere.

#### NAME-3 "Verzonden" instead of "Geleverd"
- **Kind:** Change
- **Group:** Launch
- **Was:** Statuses read "Geleverd" and "Deels geleverd"; the last-order block on the home page said "onderweg".
- **Becomes:** The statuses are `Verzonden` and `Deels verzonden`; a shipment reads `verzonden 30 aug 2026` in its line (OD-4); lower-case use in running text is `verzonden`. The colours of the statuses are in K13.
- **Copy:** `Verzonden`, `Deels verzonden`, `verzonden 30 aug 2026`, `verzonden`
- **Done when:** The words "Geleverd", "geleverd", "verstuurd" and "onderweg" do not appear as a status anywhere.

#### NAME-4 "Klantnr." instead of "Accountnr."
- **Kind:** Change
- **Group:** Launch
- **Was:** The account panel and the mobile menu showed "Accountnr. 10428".
- **Becomes:** The number is labelled `Klantnr.` in the account panel and the mobile menu (and `Klantnummer` where it is written out in full on account pages).
- **Copy:** `Klantnr. 10428`
- **Done when:** "Accountnr." and "Accountnummer" occur nowhere.

#### K22 A comma instead of the middle dot
- **Kind:** Change
- **Group:** Launch
- **Was:** A middle dot separated values in running text and meta lines in more than twenty places (home page blocks, minicart, size panel heading, download meta lines, footer company line, notices).
- **Becomes:** The middle dot is not used as a separator anywhere. Values in one line are separated by a comma and a space. This holds for static copy, copy set by script, and CSS generated content.
  A count of one is singular everywhere: `1 stuk`, `1 order`, `1 document`, `1 orderregel`, `1 klant`, `+1 maat`.
- **Copy:** `3 september, in behandeling`, `900 Black, M` (size panel heading), `2 pdf’s, bijgewerkt 4 aug 2026`, `1 bestand, 2,1 MB, bijgewerkt 1 sep 2026`, `9 collecties, 274 artikelen, bijgewerkt 28 aug 2026`, `RS1030, Performance 2.0`, `11 kleuren, 44 beelden, 1,2 GB`, `© 2026 Robey Sportswear BV, KvK 64958736, btw NL855921614B01`
- **Done when:** A search for the middle dot character and for `&middot;` in templates, scripts, styles and translation files returns nothing.

#### GLOB-1 One hover rule for buttons, menu rows and links
- **Kind:** Change
- **Group:** Launch
- **Was:** Hover differed per element: white toolbar buttons that were links got gold text, black buttons had no hover colour.
- **Becomes:** Four rules, everywhere. (1) White buttons with a border (toolbar buttons such as Filters and Sorteren, outline buttons, PDF and small buttons): border becomes black, text stays black. (2) Black buttons: background and border `#33373A`, text stays white. (3) Rows in a dropdown menu: background gray-1 with black text; a destructive row keeps its red text. (4) Only plain text links turn gold (`#B58521`).
- **Done when:** No button text turns gold on hover. A black button shows `#33373A` on hover.

#### F3 Label on a filled button stays white on hover
- **Kind:** Fix
- **Group:** Launch
- **Was:** In the prototype the white label of a gold or black button turned black on hover when the button was a link. On the dev site: already correct, the label stays white.
- **Becomes:** The label of a black (or other filled) button is white in every state, also when the button is an `<a>`.
- **Done when:** Hovering a black button that is a link keeps the label white. Nothing to change if the dev site still behaves this way.

#### F4 Reserve the scrollbar gutter
- **Kind:** Fix
- **Group:** Launch
- **Was:** No gutter was reserved, so a page shifted a few pixels sideways when going from a long page to a short one. On the dev site: missing.
- **Becomes:** `html { scrollbar-gutter: stable; }`. A short page keeps an empty strip where the scrollbar would be.
- **Done when:** Switching between a long list and an empty list does not move the header or the content horizontally.

#### T4 Green and orange with enough contrast on white
- **Kind:** Accessibility
- **Group:** Launch
- **Was:** Green `#46973A` with tint `#E4FDE1`, orange `#FD7E14` with tint `#FFEDDD`.
- **Becomes:** Change the four token values, so every indicator line, dot, tint and label follows: green `#379552`, green tint `#DBF0E1`, orange `#DE6A12`, orange tint `#FCE9D9`.
- **Done when:** The four tokens carry the new values and no hard-coded old value is left.

### Labels (component)

#### B2 Order-type label
- **Kind:** Change
- **Group:** Launch
- **Was:** A label with a coloured dot in front of the name, radius 3 px, black text on the tint; blue `#1155CC` with tint `#E3ECFB`.
- **Becomes:** No dot. Height 26 px, padding 0 10 px, radius 6 px, 13 px weight 600. Voorraad: background `#DBF0E1`, text `#103A24`. Productie: background `#D6E3F8`, text `#0B2A5C`. The blue tokens change with it: blue `#0D4AB3`, blue tint `#D6E3F8` (also used by the Productie cell line and filled Productie cell). The dot keeps one meaning only: the status of a size.
- **Copy:** `Voorraad`, `Productie`
- **Done when:** No order-type label contains a dot. Label colours and radius match the values above.

#### K13 Status label
- **Kind:** Change
- **Group:** Launch
- **Was:** The status of an order or shipment was an 8 px coloured dot (9 px from 1200) followed by the status text.
- **Becomes:** The status is a filled label without a dot, in the shape of the order-type label: inline, height 24 px, padding 0 9 px, radius 6 px, 12 px weight 600, line-height 1, no wrapping. Six colours, each with one meaning:
  - yellow, the dealer has to act: background `#FFE9A8`, text `#4D3A00`. Status `Open` (invoice).
  - purple, it is on its way and the dealer does nothing: background `#E7E0F4`, text `#3A2768`. Statuses `In behandeling`, `Deels verzonden`.
  - blue, production, as the order-type label Productie: background `#D6E3F8`, text `#0B2A5C`. Status `In productie`.
  - green, done: background `#DBF0E1`, text `#103A24`. Statuses `Verzonden`, `Betaald`.
  - red, something is wrong: background `#FBE1E1`, text `#8A0B0B`. Status `Te laat`.
  - gray, stopped or neutral: background `#DCDCDC`, text `#333333`. Status `Geannuleerd`, the label `Creditnota` in the list Facturen, and the fallback for any status not listed here.
  
  A shipment has no label: it has a dot with text (OD-4). Variant next to the title of an order: height 28 px, padding 0 11 px, 13 px, raised 3 px (4 px from 1200) so its middle lines up with the capitals of the title. Where a line of text needs a dot that matches a yellow label, the dot is `#C99A00`.
- **Copy:** `Open`, `In behandeling`, `In productie`, `Deels verzonden`, `Verzonden`, `Betaald`, `Te laat`, `Geannuleerd`
- **Done when:** No status is shown as dot plus text. Each status listed has the colour above. An unknown status renders gray.

#### K13-CLUB Status labels for club orders
- **Kind:** Change
- **Group:** With clublogin
- **Was:** These statuses did not exist.
- **Becomes:** Three extra statuses use the same component: `Ter goedkeuring` in yellow (`#FFE9A8` with `#4D3A00`), `Afgekeurd` in red (`#FBE1E1` with `#8A0B0B`) and `Verlopen` in gray (`#DCDCDC` with `#333333`): the dealer did not decide in time. A club order that is cancelled, by the club while it waited or after approval, has the existing status `Geannuleerd`, also gray. `Verlopen` and `Geannuleerd` have the same name and colour in the Clublogin portal. The order stays in the dealer's list.
- **Copy:** `Ter goedkeuring`, `Afgekeurd`, `Verlopen`, `Geannuleerd`
- **Done when:** The statuses render with the colours above once club orders are switched on.

### Header (prototype screen: all)

#### HDR-1 Account button shows the company, without a border
- **Kind:** Change
- **Group:** Launch
- **Was:** A white button with a gray-2 border showing the person icon, the user's first name and an arrow.
- **Becomes:** The button shows the name of the company (shop) the user is ordering for. No border and a transparent background; on hover, while pressed and while the account panel is open: background gray-1, still no border. Text 13 px weight 600 (14 px from 900), at most 170 px wide, cut off with an ellipsis; the full name is in the account panel. Up to 767 px only the icon is visible and the name stays in the markup for screen readers. The person icon draws smaller within its box than the cart icon, so its box is larger and its stroke thinner, to look as large and as heavy as the cart next to it: 22 px with stroke-width 1.36 (cart 20 px, 1.5), from 900 px 24 px with stroke-width 1.375 (cart 22 px, 1.5). Both strokes then draw equally thick. The arrow shows from 900 px as before. The gap between the account button and the cart button is 4 px from 900 px and 8 px below that. For a sales agent it is the agent's own name after logging in and the name of the customer after choosing one (SALES-3). The first name stays in the home page greeting only.
- **Copy:** `Voetbalshop Amersfoort` (example of a company name)
- **Done when:** The button shows the company name, not the first name. At 375 px only the icon shows. At every width the person looks as large as the cart next to it. A long name ends in an ellipsis at 170 px.

#### K19 Cart button is an icon with a black badge
- **Kind:** Change
- **Group:** Launch
- **Was:** A gold button with the cart icon, the number of pieces in brackets and an arrow.
- **Becomes:** An icon button 44 px wide (height unchanged: 40 px, 48 px from 900) with a transparent background and no border; the cart icon is black. Hover and while the minicart is open: background gray-1. No brackets, no arrow. The total number of pieces of both carts sits in a badge: positioned 3 px from the top and starting 6 px right of the button's centre, height 18 px, min-width 18 px, padding 0 5 px, radius 6 px, black background, white text 11 px weight 700 with tabular figures, and a 2 px ring in the colour behind it (white, gray-1 on hover or open). Up to 899 px the button has 14 px margin on the right. Gold is not used in the header. With both carts empty the badge stays and shows `0`. The button's accessible name includes the count.
- **Copy:** `Winkelwagens, 45 stuks` (aria-label; `1 stuk` for one; `Winkelwagen` when one cart is filled, as the heading in K11)
- **Done when:** No gold is left in the header. The badge shows the total pieces and updates on every change. Between 768 and 899 px the badge does not overlap the menu icon.

#### HDR-2 A click on the cart button does not close a minicart that hover opened
- **Kind:** Fix
- **Group:** Launch
- **Was:** A click always toggled the minicart, so from 1200 px (where hover already opened it) a click closed it again.
- **Becomes:** From 1200 px on a device with hover, a click on the cart button leaves the minicart open. Below 1200 px, and on touch devices, a click toggles it as before.
- **Done when:** At 1280 px with a mouse: hover the cart button, click it, and the minicart is still open.

#### K15 Account panel and minicart close when the pointer leaves the card
- **Kind:** Fix
- **Group:** Launch
- **Was:** The handover asked that only the card catches the pointer; in the prototype the invisible full-width container of the panel caught it, so the panel stayed open while the pointer was beside the card.
- **Becomes:** For the account panel and the minicart, the full-width container and its inner wrapper ignore the pointer (`pointer-events: none`); only the card itself receives it (`pointer-events: auto`). The panel closes 220 ms after the pointer has left both the button and the card.
- **Done when:** With the panel open, moving the pointer sideways off the card at the same height closes the panel.

#### HDR-3 Black bar: no language choice, no Retourneren, no check mark
- **Kind:** Change
- **Group:** Launch
- **Was:** The black bar ended with a language choice (flag, "NL", arrow) and the mobile menu had a language row.
- **Becomes:** The black bar shows on the left the text `Gratis levering in Nederland vanaf € 150` without the check mark in front of it, and on the right only Downloads and Klantenservice. Retourneren is not in the bar and not in the mobile menu. The footer keeps its link. The mobile menu has no language row. The language choice exists only in the footer.
- **Copy:** `Gratis levering in Nederland vanaf € 150`, `Downloads`, `Klantenservice`, `Nederlands` (footer)
- **Done when:** The bar has no check mark and no Retourneren. There is no language control in the black bar or in the mobile menu; the footer still has one.

#### HDR-4 Catalogus is a plain link, without a submenu
- **Kind:** Change
- **Group:** Launch
- **Was:** Catalogus opened a panel with four columns of links, on hover from 1200 px and on click from 900 to 1200 px.
- **Becomes:** No panel. Catalogus goes straight to the catalogue at every width, like Custom Made and Outlet.
- **Done when:** Hovering Catalogus opens nothing, and one click opens the catalogue at 1000 px and at 1440 px. The account panel and the minicart still open as before.

#### T3-HDR Visible focus on the header buttons and the search field
- **Kind:** Accessibility
- **Group:** Launch
- **Was:** No focus style of its own on the header buttons; the search field had `outline: none` and only showed a ring from 1200 px while its panel was open.
- **Becomes:** Account and cart button on `:focus-visible`: outline 2 px black, offset 2 px. Search field below 1200 px while it holds focus: outline 2 px black, offset 2 px, around the rounded field. Search field from 1200 px while it holds focus: white background with a 2 px black ring inside the field (`box-shadow: 0 0 0 2px #121212 inset`), and no second outline around it.
- **Done when:** Tabbing through the header shows where focus is at every width, including on an empty search field.

### Search field and suggestions (prototype screen: all, results on `zoek`)

#### K16 The search field is a real search field
- **Kind:** Change
- **Group:** Launch
- **Was:** A plain text input without type or name.
- **Becomes:** The input (both the one in the bar and the one in the search row) has `type="search"`, `name="q"`, `autocorrect="off"`, `autocapitalize="off"`, `spellcheck="false"`, `enterkeyhint="search"` and keeps `autocomplete="off"`. The browser's own search styling and clear button are switched off (`appearance: none`, and the same on `::-webkit-search-cancel-button` and `::-webkit-search-decoration`).
- **Copy:** `Zoek op product of artikelnummer` (placeholder, unchanged)
- **Done when:** A phone keyboard shows a search key on Enter and does not autocorrect an article number. No native clear cross appears in the field.

#### K17 Magnifier on the left, wider suggestion panel
- **Kind:** Change
- **Group:** Launch
- **Was:** The magnifier sat at the right end of the field; the panel was exactly as wide as the field.
- **Becomes:** The magnifier is the first element in the field, left of the text. Field below 1200 px: gap 8 px, padding 0 16 px. From 1200 px: gap 10 px, padding 0 20 px. From 1200 px the suggestion panel is centred under the field and is as wide as the field with a minimum of 440 px.
- **Done when:** The icon is left of the placeholder at every width. At 1200 px the panel is at least 440 px wide and centred on the field.

#### K18 Group heading in the suggestion panel in menu style
- **Kind:** Change
- **Group:** Launch
- **Was:** Group headings were 11 px, weight 700, uppercase, letter-spaced, gray.
- **Becomes:** 14 px, weight 600, black, no uppercase, letter-spacing 0, like the main menu.
- **Copy:** `Artikelen`
- **Done when:** The heading renders as written above; no small gray uppercase heading is left in the panel.

#### SEARCH-1 The panel opens only when there is text
- **Kind:** Change
- **Group:** Launch
- **Was:** Focus on the field opened the panel with a "Populair" list of four articles.
- **Becomes:** Focus on an empty field opens nothing. The panel opens at the first typed character and closes as soon as the field is empty again. Focus on a field that still holds text reopens the panel with its results. There is no "Populair" list. Closing with Escape, a click outside, or 220 ms after the pointer leaves stays as it was.
- **Copy:** `Geen artikelen gevonden voor “term”. Probeer een artikelnummer.` (no article matches)
- **Done when:** Clicking in the empty field shows no panel. Typing one character shows it; deleting that character hides it.

#### SEARCH-2 Matching from the start of a word
- **Kind:** Change
- **Group:** Launch
- **Was:** A match was any substring of name plus article number, so "o" matched "Socks".
- **Becomes:** Name and query are lower-cased and every character that is not a letter or digit counts as a space (so "Half-Zip" and "2.0" are separate words). An article matches when every word of the query is the beginning of a word in its name ("cross sh" finds Crossbar Shirt and Crossbar Short; "o" does not find Socks), or when its article number starts with the query, or, if the query contains a digit, when the query occurs anywhere in the article number ("1016" finds RS1016). An article number with a colour code matches too (SEARCH-6). Order of the suggestions: first articles whose name starts with the first query word, whose article number starts with the query or whose article number with colour code matches, then other word-start matches, then digit matches inside the article number. Collections match on their name by the same word-start rule. The search results page uses the same rule, so its count equals the count in the panel. Other fields the September prototype searched on are unchanged.
- **Done when:** "cross sh" returns both Crossbar articles. "o" returns no socks. "1016" returns RS1016. The count in the panel equals the count on the results page for the same query.

#### SEARCH-5 An article number finds the article
- **Kind:** Fix
- **Group:** Launch
- **Was:** On the dev site "crossbar" returns five articles, but "RS1016" and "1016" return "Geen artikelen gevonden voor RS1016. Probeer een artikelnummer.", in the panel and on the results page.
- **Becomes:** The article number is searched as SEARCH-2 describes, in the panel and on the results page.
- **Done when:** "RS1016" and "1016" both return Crossbar Shirt.

#### SEARCH-6 An article number with a colour code finds the article in that colour
- **Kind:** Change
- **Group:** Launch
- **Was:** "RS1030-900" gave no result; only the article number without a colour code was searched.
- **Becomes:** An article matches when the query is its article number followed by a colour code it has, such as `RS1030-900`. This holds in the panel and on the results page.
  - The letters may be left out and a space may stand in place of the hyphen: `1030-900`, `rs1030 900`.
  - While typing, a part of the colour code is enough: `RS1030-` and `RS1030-9` keep the article in the panel.
  - As soon as one colour is left, the suggestion shows the photo of that colour and the article number with the colour code, and opens the product page with that colour selected. On the results page the tile shows that colour with its swatch marked (when that swatch is among the ones the tile shows, not behind `+2`) and opens the product page in it; the number on the tile stays without the code.
  - A colour code the article does not have gives no result. A colour code on its own (`900`) finds nothing.
- **Copy:** `RS1030-900` (under the article name), `1 artikel` (count on the results page, plural `artikelen`)
- **Data:** The colour codes of each article in the search index, with the photo per colour.
- **Done when:** "RS1030-900" returns Performance 2.0 Shirt with the black photo, and a click opens it with `900 Black` selected. "RS1030-302" returns nothing. After a new search for "RS1030" the tile is back in its first colour.

#### SEARCH-3 At most four articles and two collections
- **Kind:** Change
- **Group:** Launch
- **Was:** At most five articles and every matching collection; "Alle N resultaten" counted the matches of the panel.
- **Becomes:** The panel shows at most 4 articles, then at most 2 collections (row: `Collectie <name>` with the article count below it), then the row `Alle N resultaten voor “term”`, where N is the number of results the search results page shows. That row is hidden when no article matches. From 1200 px the panel is at most `calc(100vh - 120px)` high and scrolls inside itself, with the "Alle resultaten" row fixed to its bottom edge on a white background.
- **Copy:** `Alle 9 resultaten voor “crossbar”`, `Alle 1 resultaat voor “…”`, `Collectie Crossbar`, `9 artikelen`
- **Done when:** Never more than 4 article rows and 2 collection rows. On a low window the last row stays visible.

#### SEARCH-4 The query stays in the field only on the results page
- **Kind:** Change
- **Group:** Launch
- **Was:** The query was kept in the search field.
- **Becomes:** On the search results page the field holds the query. On every other page the field starts empty.
- **Done when:** Search, open a product from the results, and the field on the product page is empty.

### Account panel in the header (prototype screen: all)

#### PANEL-1 Company and customer number at the top, no gray block
- **Kind:** Change
- **Group:** Launch
- **Was:** The panel started with the user's full name and had a gray block near the bottom with the shop name, "Accountnr." and a link Wisselen.
- **Becomes:** Top of the card: the company name (16 px weight 700, one line, ellipsis, 4 px below it), then `Klantnr. <number>` in 13 px gray-6 with 12 px padding below, a 1 px gray-2 line under it and 8 px margin to the links. No person name. No gray block, no shop name at the bottom and no Wisselen link in the panel. No bold marking of the current page. Then the links, with `Log uit` as the last one, in the same style as the other links and without an icon; then a line and Prijzen verbergen with its switch, which ends the card. There is no line and no row under Prijzen verbergen. Card width stays 300 px.
- **Copy:** `Klantnr. 10428`, `Log uit`, `Prijzen verbergen`
- **Done when:** The panel shows company and customer number first and has no gray block and no Wisselen link. `Log uit` is the last link, above the line, styled as the others; nothing follows Prijzen verbergen.

#### PANEL-2 Links and their order
- **Kind:** Change
- **Group:** Launch
- **Was:** Orders en facturen, Zendingen, Conceptorders, Creditnota's, Mijn gegevens.
- **Becomes:** The same order in the account panel, the footer column Account and the account navigation: Orders, Conceptorders, Open orderregels, Facturen, Mijn gegevens, Clubinstellingen, Mijn klanten. Clubinstellingen only shows for a dealer with a linked club and never for a sales agent (CLUB-13), Mijn klanten only for a sales agent. Open orderregels and Facturen are new pages; Zendingen is gone (ZEN-1) and the credit notes are in Facturen (CN-1).
- **Copy:** `Orders`, `Conceptorders`, `Open orderregels`, `Facturen`, `Mijn gegevens`, `Clubinstellingen`, `Mijn klanten`
- **Done when:** Panel and footer list these links in this order and each opens its page.

#### PANEL-3 Mijn klanten and Wisselen only for sales agents
- **Kind:** Worked out
- **Group:** Launch
- **Was:** A link Wisselen was drawn in the account panel and the mobile menu without a destination.
- **Becomes:** `Mijn klanten` (account panel, footer) and `Wisselen` (mobile menu) are rendered only for a user with the sales agent role; both open the page Mijn klanten. In the mobile menu `Mijn klanten` also stands under `Mijn account` (MENU-1). A dealer never sees them. After a sales agent picks a customer, the company name and customer number in the account button, the account panel and the mobile menu show that customer.
- **Copy:** `Mijn klanten`, `Wisselen`
- **Data:** The role of the signed-in user (sales agent or dealer).
- **Done when:** Signed in as a dealer, neither link is in the DOM. Signed in as a sales agent, both open Mijn klanten.

### Mobile menu (prototype screen: all, below 900 px)

#### MENU-1 Lower part of the menu
- **Kind:** Change
- **Group:** Launch
- **Was:** Below the main links: Mijn account, Klantenservice, Retourneren, Downloads, Prijzen verbergen (switch without behaviour), a language row, and a gray block with shop name, "Accountnr." and Wisselen. Mijn account did not open. On the dev site it already opens, with the old account links and `Uitloggen`.
- **Becomes:** Mijn account, Klantenservice, Downloads, Prijzen verbergen (working switch, see PRICE-1), then the gray block with the company name (14 px weight 600), `Klantnr. <number>` (12 px gray-6) and, for a sales agent only, the link Wisselen on the right. No language row.
  - `Mijn account` is a button (`aria-expanded`) with a down arrow that turns up while open. It opens and closes, under it, the links of PANEL-2 in the same order and with the same rules for Clubinstellingen and Mijn klanten, then `Log uit` as the last link, in the same style and without an icon. Links 15 px gray-6, 32 px from the left, 7 px above and below each, 10 px under the last. A link opens its page and closes the menu.
- **Copy:** `Mijn account`, `Orders`, `Conceptorders`, `Open orderregels`, `Facturen`, `Mijn gegevens`, `Clubinstellingen`, `Mijn klanten`, `Log uit`, `Klantenservice`, `Downloads`, `Prijzen verbergen`, `Klantnr. 10428`, `Wisselen`
- **Done when:** The menu has no language row; the switch works; a dealer sees no Wisselen. `Mijn account` opens and shows the same links as the account panel, `Log uit` last, as in the panel.

### Prijzen verbergen (prototype screen: all)

#### PRICE-1 The switch works and remembers its state
- **Kind:** Worked out
- **Group:** Launch
- **Was:** A switch "Prijzen verbergen" was drawn in the account panel and in the mobile menu, without behaviour.
- **Becomes:** Both controls are one setting. Each is a control with `role="switch"` and `aria-checked`. Off (default): track gray-3. On: track black and the knob moved to the right (14 px in the account panel, where the switch is 34 x 20 px; 16 px in the mobile menu, where it is 38 x 22 px). Track colour and knob move in 0.15 s; no animation with `prefers-reduced-motion: reduce`. On hides the dealer's purchase price everywhere it is listed in PRICE-2, PRICE-3 and PRICE-4 (and in the cart and minicart, PV-1); the recommended retail price (Adviesprijs) always stays. Amounts on the account pages are not hidden. The setting lasts for the session only: it survives a reload and moving between pages, and it is off again after logging out and in and in a new browser window. It is not a stored preference of the user.
- **Copy:** `Prijzen verbergen`
- **Done when:** Toggling either switch changes both. After a reload the state is the same; after logging in again the prices show. Account pages keep their amounts.

#### PRICE-2 On product tiles the retail price takes the place of the price
- **Kind:** Worked out
- **Group:** Launch
- **Was:** No behaviour.
- **Becomes:** With the setting on, on every product tile (catalogue, Custom Made, Outlet, search results, home page slider, "Vaak samen besteld"): the price line is not shown, including the red outlet price and its struck-through old price. The line `Adviesprijs € …` moves up into its place and is shown in black, 13 px; from 1200 px 15 px with line-height 1.35 and 9 px above it. It is also shown in the small tiles, which otherwise hide it below 768 px. Labels, name, article number and swatches do not change.
- **Copy:** `Adviesprijs € 24,95 – € 25,95`
- **Done when:** With the setting on, no tile shows a purchase price and every tile shows the Adviesprijs in black.

#### PRICE-3 On the product page the purchase prices are hidden
- **Kind:** Worked out
- **Group:** Launch
- **Was:** No behaviour.
- **Becomes:** With the setting on, the product page does not show: the specification row `Stukprijs` (for outlet including the struck-through old price), the price under each colour name in the matrix (for outlet also the old price), and the row `Prijs` with its amount in the totals of each colour row. It keeps: `Adviesprijs`, the row `Aantal`, the Outlet label per colour, and everything else.
- **Copy:** `Stukprijs`, `Adviesprijs`, `Aantal`, `Prijs`
- **Done when:** With the setting on, the product page shows no purchase price or amount, and quantities can still be entered.

#### PRICE-4 Search suggestions
- **Kind:** Worked out
- **Group:** Launch
- **Was:** No behaviour.
- **Becomes:** With the setting on, the article rows in the search suggestion panel show no price on the right; photo, name and article number stay.
- **Done when:** With the setting on, typing in the search field shows suggestions without a price.

### Footer (prototype screen: all)

#### FOOT-1 Account column
- **Kind:** Change
- **Group:** Launch
- **Was:** Orders en facturen, Conceptorders, Zendingen, Creditnota's, Mijn gegevens. Below 768 px the rows did not open; on the dev site they already do.
- **Becomes:** The column Account lists the links of PANEL-2 in the same order; `Clubinstellingen` only with a linked club and not for a sales agent (CLUB-13), `Mijn klanten` only for a sales agent (PANEL-3). The company line at the bottom uses commas (K22). The language choice stays in the footer and is now the only one (HDR-3). Below 768 px the columns Account, Service and Downloads are rows that open and close (a button with `aria-expanded`, the arrow turns up while open), each with the links of its column.
- **Copy:** `Account`, `Orders`, `Conceptorders`, `Open orderregels`, `Facturen`, `Mijn gegevens`, `Clubinstellingen`, `Mijn klanten`
- **Done when:** The column matches the account panel. At 375 px each of the three rows opens and closes and shows the links of its column.

## Home, catalogue and product page

**In short.** The homepage leads to the last order, the open order lines and the draft orders. The filters Kleur and Maat have the colours and sizes of the B2C webshop's filters. On the product page the size cells are calmer, and a Productie cell has no stock line. Ordering more than is in stock is possible: the cell turns orange and a line under the colour says how many pieces follow later. A sold-out size that is coming back can be ordered too.

### Home page (prototype screen: `home`)

#### HOME-1 No links next to the greeting
- **Kind:** Change
- **Group:** Launch
- **Was:** Two links with a divider, "Orders en facturen" and "Zendingen".
- **Becomes:** The greeting stands alone; the two links and the divider are gone. The greeting keeps the user's first name.
- **Copy:** `Welkom terug,` followed by the first name
- **Done when:** Nothing stands next to or under the greeting except the three blocks.

#### HOME-6 The three blocks and their order
- **Kind:** Change
- **Group:** Launch
- **Was:** First the cart, then the open order lines, then the last order.
- **Becomes:** From left to right, and from top to bottom below 768 px:
  1. The last order (B7), or the club orders that wait for approval (CLUB-14).
  2. The open order lines (HOME-2).
  3. The draft orders (HOME-3).
  - The block with the cart is gone; the cart is in the header. The form of a block does not change.
  - The order is the same for every customer and for a sales agent. A customer who has never ordered sees other content in the first two blocks (HOME-5).
- **Done when:** At 375 px the last order, or the waiting club orders, is the top block and the draft orders are the bottom one. No block on the homepage shows the cart.

#### HOME-2 The second block is "open orderregels"
- **Kind:** Change
- **Group:** Launch
- **Was:** The second personal block read "3 regels in nalevering" and opened the order list with the Nalevering switch on.
- **Becomes:** Title `N open orderregels`, where N is the number of open order lines of this customer (one line per size); below it `Bekijk de verwachte leverdata`. The block opens the page Open orderregels. The Nalevering switch on the order list no longer exists.
  - With one line the title is `1 open orderregel`; the line below it stays the same.
  - Without open order lines: title `Geen open orderregels`, below it `Al je bestellingen zijn verzonden`, no images. The arrow stays and the block opens Orders. This replaces `Niets in nalevering`.
  - The images are the articles of the open order lines, each colour once, in the order of that page: at most three, then `+N`.
  - A customer who has never ordered sees HOME-5 here.
- **Copy:** `38 open orderregels`, `1 open orderregel`, `Bekijk de verwachte leverdata`, `Geen open orderregels`, `Al je bestellingen zijn verzonden`
- **Data:** The count of open order lines, from the same source as the page Open orderregels.
- **Done when:** The number equals the number of rows on Open orderregels and the block opens that page. For a customer whose orders are all shipped the block reads `Geen open orderregels`, has no images and opens Orders.

#### B7 The block "Je laatste bestelling"
- **Kind:** Change
- **Group:** Launch
- **Was:** The block showed the date followed by "onderweg", and opened an order with another date and status.
- **Becomes:** Title `Je laatste bestelling`, unchanged. The block opens the customer's most recent order. An approved club order counts as an order of the dealer; one that waits, or that was never approved (rejected, expired, cancelled by the club), does not. The line under the title is that order's date (day and month written out, and the year only when it is not the current year), a comma, and its status in lower case, exactly as the status label on the order. The small images are the colours of that order's articles, in the order of the detail page: at most three, then `+N` for the rest. While a club order waits for approval, CLUB-14 takes the place of this block; a customer who has never ordered sees HOME-5.
- **Copy:** `Je laatste bestelling`, `3 september, in behandeling`, `12 december 2025, verzonden`, `+1`
- **Done when:** The status in the block equals the status label on the order it opens, and its images are articles of that order. An order from an earlier year shows its year.

#### HOME-3 The third block is "conceptorders"
- **Kind:** Change
- **Group:** Launch
- **Was:** The first block showed the cart: `243 stuks in je winkelwagen`, with an amount and "verder bestellen".
- **Becomes:** A block with the draft orders of the customer, in the third place. It counts every draft in the list Conceptorders: the user's own, those of colleagues and those of a sales agent (CONCEPT-3, CONCEPT-7). For a sales agent these are the drafts of the chosen customer (SALES-8).
  - Title `N conceptorders`; with one draft `1 conceptorder`. Below it `Laatst gewijzigd op`, then the changed date of the draft that was changed last, day and month written out. The year follows only when it is not the current year: `12 december 2025`.
  - Images: the colours of the articles of that draft, in the order of its detail page: at most three, then `+N`.
  - The block opens the list Conceptorders, also with one draft.
  - Without drafts: title `Geen conceptorders`, below it `Bewaar een winkelwagen om later af te maken`, no images. The arrow stays and the block opens the cart, where the save button is (CART-6); with only Productie filled, that cart.
  - The block shows no amount. An old draft stays in the count and is not hidden.
- **Copy:** `4 conceptorders`, `1 conceptorder`, `Laatst gewijzigd op 9 september`, `Laatst gewijzigd op 12 december 2025`, `Geen conceptorders`, `Bewaar een winkelwagen om later af te maken`, `+1`
- **Data:** The draft orders of the customer, with their changed date and articles, from the same source as the list Conceptorders.
- **Done when:** The number equals the number of drafts in the list Conceptorders, and date and images are those of the first row. Saving, overwriting or deleting a draft changes the block. After deleting the last draft it reads `Geen conceptorders` and opens the cart.

#### HOME-4 Hover on the banner button
- **Kind:** Change
- **Group:** Launch
- **Was:** The black button in the home banner had no hover state.
- **Becomes:** On hover the background turns `#33373A` and the text stays white, as on the other black buttons.
- **Done when:** Hovering the banner button shows the dark gray background.

#### HOME-5 A customer who has never ordered
- **Kind:** Change
- **Group:** Launch
- **Was:** A reference to the stock list in the block of the last order, and a welcome block `Welkom bij Robey B2B` when everything was empty.
- **Becomes:** The same page with the same three blocks, so no separate welcome block and no reference to the stock list. This applies until the customer has a first order. An approved club order counts as one; a club order that waits, or that was never approved, does not.
  - Greeting: `Welkom,` followed by the first name, instead of `Welkom terug,`.
  - First block: title `Klantenservice`, below it `Vragen over bestellen of leveren`. It opens the same page as `Klantenservice` in the bar at the top. While a club order waits for approval, CLUB-14 takes its place.
  - Second block: title `Downloads`, below it `Catalogus, Pricat en productfoto’s`. It opens Downloads.
  - Third block: the draft orders, as in HOME-3; without drafts its empty text.
  - The first and second block have no images; the arrow stays.
  - The row with articles is called `Meest besteld` and shows the articles ordered most by all dealers, as in the September handover.
- **Copy:** `Welkom,` followed by the first name, `Downloads`, `Catalogus, Pricat en productfoto’s`, `Klantenservice`, `Vragen over bestellen of leveren`, `Meest besteld`
- **Data:** Whether the customer has an order that counts for B7.
- **Done when:** A new customer sees `Welkom, Jesper`, then `Klantenservice`, `Downloads` and `Geen conceptorders`, each opening its own page. After the first order the page shows `Welkom terug,`, `Je laatste bestelling` and the open order lines.

Also on this page: the tiles in "Meest besteld door jou" follow PRICE-2. Banner, Collecties and Categorieën are unchanged.

### Catalogue, Custom Made, Outlet, search results (prototype screens: `plp`, `custom`, `outlet`, `zoek`)

Layout, tiles, sorting, pagination, the other filters (among them Seizoen and Collectie) and the switch between grid view and list view stay as they are. The switch does nothing in the prototype; the list view of the dev build stays. What applies: CAT-1 (filter Kleur), CAT-2 (filter Maat), PRICE-2 (tiles), GLOB-1 (hover of Filters, Sorteren and the black buttons), SEARCH-2 and SEARCH-4 (results page), T4 and B2 (colours).

#### CAT-1 The filter Kleur has a fixed list of filter colours
- **Kind:** Change
- **Group:** Launch
- **Was:** One dot for every colour name of the articles, so Sky Blue and Artic blue each had their own.
- **Becomes:** The filter `Kleur` has a fixed list of filter colours, the same as in the B2C webshop (robeysportswear.com), in the order under Copy.
  - Only filter colours that occur in the list on screen are shown, each as one dot.
  - Every article colour belongs to one or more filter colours: Royal Blue to `Blauw`; Sky Blue and Artic blue to `Lichtblauw`; Green and Spring Bouquet to `Groen`; Black/Gold to `Zwart` and to `Goud`.
  - A filter colour shows all articles with a colour in that group. The tile shows the photo in that colour; with several matching colours a plain colour goes before a two-colour one, then the first one with stock, as in the September handover.
  - Each dot has the name of its filter colour as accessible label and as tooltip.
  - The swatches on the tiles and on the product page keep the exact colour and its own name.
- **Copy:** `Wit`, `Zwart`, `Grijs`, `Navy`, `Blauw`, `Lichtblauw`, `Groen`, `Geel`, `Oranje`, `Rood`, `Roze`, `Paars`, `Goud`
- **Data:** The B2C webshop keeps the filter colour in the product metafield `custom.filter_kleur`: a list of references to the metaobject `filter_kleur` (fields `kleur` and `hexcode`, 13 entries), with one product per colour. In the B2B portal a colour is an option within one product, so the filter colour has to be kept per colour. A new colour without a filter colour does not get a dot of its own.
- **Done when:** Artic blue and Sky Blue together give one dot, `Lichtblauw`. A Black/Gold article is found under `Zwart` and under `Goud`. No filter colour has two dots.

#### CAT-2 The filter Maat has the sizes of the B2C webshop
- **Kind:** Change
- **Group:** Launch
- **Was:** The filter Maat had twelve sizes: 116 to 164 and S to 4XL.
- **Becomes:** The filter `Maat` shows the same sizes as the B2C webshop, in the order under Copy, as one list without subheadings.
  - Only sizes that occur in the list on screen are shown.
  - Sizes are not merged: every button is one size.
  - Robey decides which sizes are left out, such as 92, 104, Mini, Kids, Senior+, 36/40, O/S and Ball 5. In Shopify they are in a filter group named `hidden`; the portal never shows that group.
  - The sizes that are left out stay on the product page and can be ordered as usual.
  - Form and size of the buttons stay as in the September handover.
- **Copy:** `116`, `128`, `140`, `152`, `164`, `XS`, `S`, `M`, `L`, `XL`, `2XL`, `3XL`, `4XL`, `5XL`, `Junior`, `Senior`
- **Data:** The filter on the option Maat from the Search & Discovery app, in the order set in the app. In the B2C webshop its values include one group with the label `hidden` (the value is a `gid://shopify/FilterSettingGroup/...` id). If the portal receives that group, it skips it.
- **Done when:** No button `hidden` is shown at any width. A size that Robey moves into that group disappears from the filter without a change in the code. `XS`, `5XL`, `Junior` and `Senior` are there when articles with those sizes are in the list.

### Product page (prototype screens: `pdp`, `pdpsok`, `pdpcm`, `pdpcmprod`, `pdpuit`)

#### K21 Article code is the first specification row
- **Kind:** Change
- **Group:** Launch
- **Was:** The article number was a black label under the product title.
- **Becomes:** No black label. The specifications start with a row with label `Artikelcode` and the code as value, in the same form as the other rows, followed by Stukprijs, Adviesprijs, Eenheid and the rest.
- **Copy:** `Artikelcode`, `RS1030`
- **Done when:** There is no black code label under the title and Artikelcode is the first row.

#### PDP-2 A colour swatch marks the row of that colour for a moment
- **Kind:** Change
- **Group:** Launch
- **Was:** From 1200 px a click on a colour swatch scrolled the page to the row of that colour; nothing marked the row.
- **Becomes:** The scroll stays. The row also gets a black line of 1 px just inside its edge (`outline:1px`, `outline-offset:-1px`, so nothing moves): it stands for 1.2 s and fades out in 0.8 s. Nothing stays marked. A second click on the same swatch plays it again. Below 1200 px the page does not scroll and the row is marked in place.
- **Done when:** A click on the last swatch scrolls to its row, the row has a black line around it, and after about 2 seconds the line is gone.

#### PDP-1 No outlet sentence under the prices
- **Kind:** Change
- **Group:** Launch
- **Was:** On an outlet article a sentence under the specifications explained that outlet lasts while stock lasts and that sold-out sizes do not return.
- **Becomes:** That sentence is not shown. The red Outlet label per colour row and the red price with the struck-through old price stay.
- **Done when:** The outlet product page has no paragraph between the specifications and the colour choice.

#### B1 Order-type switch without dots
- **Kind:** Change
- **Group:** Launch
- **Was:** On a Custom Made article: heading "ORDERTYPE" in 11 px uppercase gray; two buttons each with a coloured dot, the name, and a round counter in the colour of the order type ("N stuks" from 900 px, the number alone below that).
- **Becomes:** Heading `Ordertype` in menu style: 14 px, weight 600, line-height 1.4, black, 8 px below it. Buttons without a dot, name centred; an inactive button's text turns black on hover. The counter is the number only at every width, in a badge: background `#33373A`, white text 11 px weight 700, padding 4 px 7 px, radius 6 px; hidden at 0. Below 768 px the buttons are 44 px high with 6 px gap and 0 8 px padding; from 768 px 36 px high as before. Each button's accessible name says what it holds. Under the switch one line of explanation for the order type in view (13 px `#5C5C5C`, as in the September handover), with new text: for Voorraad `Levering uit huidige voorraad en aanvullingen die onderweg zijn.` and, on a second line (`<br>`), `Oranje maten worden nageleverd zodra ze binnen zijn.`, for Productie `Wordt voor jou nieuw geproduceerd. Levertijd ongeveer 12 tot 14 weken. Vanaf 15 stuks.` (15 is the Productie minimum; keep "15 stuks" on one line).
- **Copy:** `Ordertype`, `Voorraad`, `Productie`, `Levering uit huidige voorraad en aanvullingen die onderweg zijn.`, `Oranje maten worden nageleverd zodra ze binnen zijn.`, `Wordt voor jou nieuw geproduceerd. Levertijd ongeveer 12 tot 14 weken. Vanaf 15 stuks.`; aria-label `Voorraad`, `Voorraad, 12 stuks`, `Voorraad, 12 stuks, waarvan 3 in nalevering`, `Productie, 15 stuks` (`1 stuk` for one)
- **Done when:** No dots in the switch. The badge shows only a number and is absent at 0. A screen reader reads the pieces and the backorder count of each order type. Switching the order type switches the line under it.

#### B1-PROD A Custom Made article that only exists in production has no switch
- **Kind:** Change
- **Group:** Launch
- **Was:** Every Custom Made article had the order-type switch, also when Voorraad had nothing to offer.
- **Becomes:** When every size in every colour of a Custom Made article has 0 in stock and 0 incoming, the page has no heading `Ordertype` and no switch. It shows the Productie matrix at once (blue line, quantities go to the Productie cart), with only the explanation line of Productie above it, in the style and place of B1: 20 px above the matrix from 1200 px. The link `Bekijk winkelwagen` opens the Productie cart. As soon as one size has stock or an incoming delivery, the switch of B1 is there, with Voorraad selected. Prototype: `pdpcmprod`, the tile BSC 68 Home Socks on Custom Made.
- **Copy:** `Wordt voor jou nieuw geproduceerd. Levertijd ongeveer 12 tot 14 weken. Vanaf 15 stuks.`
- **Data:** Per size the stock and the incoming quantity, the same two values the size panel shows.
- **Done when:** On CM78501 there is no switch; filling a size adds the pieces to the Productie cart. On CM78500 the switch is unchanged.

#### K9 Rounded corners on the matrix block
- **Kind:** Change
- **Group:** Launch
- **Was:** From 768 px the matrix block had a 1 px border with square corners.
- **Becomes:** From 768 px the matrix block has radius 5 px (the cell radius token), so the gray surface and the white cells in it share the same corners; the gray body of a row follows with the radius minus 1 px at its lower corners.
- **Done when:** The outer corners of the matrix are rounded from 768 px.


#### PDP-3 White behind the size cells below 768 px
- **Kind:** Change
- **Group:** Launch
- **Was:** Below 768 px an opened colour row had a gray-1 surface behind the size cells, almost the colour of the cell heads (`#F0F0F0`).
- **Becomes:** The surface behind the size cells is white, as from 768 px. The 1 px gray-2 line between the colour header and the cells stays.
- **Done when:** At 375 px an opened colour row shows its cells on white, and the cell heads stand out from it.

### Size cell (component, shown on the product page screens)

These items hold wherever the editable size cell is used (product page and cart). Cart-only details are in the cart part.

#### K10 Cell without shadow, with a line around the input
- **Kind:** Change
- **Group:** Launch
- **Was:** The cell had a shadow (`0 1px 2px rgba(0,0,0,.16)`), a gray-1 head and stock line, and an input without side or bottom borders.
- **Becomes:** No shadow. Head and stock line have background `#F0F0F0` at every width. The input keeps its 2 px indicator line on top and gets a 1 px gray-2 border left, right and bottom, with the cell's bottom corner radius. A cell in Productie has no stock line: the head holds the size and the info symbol, as in a Voorraad cell, and is as high as the input below it: 44 px, from 1340 px 45 px. Size and symbol stay at the top of the head, at the same height as in a Voorraad cell (centre of the symbol 13 px below the top edge). The cell is 90 px high at 1440 px; a Voorraad cell is 97 px. A Voorraad cell keeps its stock line. For Productie the size panel behind the symbol shows, on the product page and in the cart, the heading, a row `Levertijd` with `ongeveer 12 tot 14 weken` in bold, in the form of the row `Nu beschikbaar` but without a dot, and the row `EAN` with `Kopieer`: no stock, no deliveries and no expected date. On an order of type Productie the row `Levertijd` is not there (OD-7).
- **Done when:** No cell has a shadow and every input is outlined on three sides in gray-2. In Productie the cells have no empty line between size and input, head and input have the same height, they do have the info symbol, and the panel it opens shows heading, `Levertijd` and EAN.

#### T1 Tap area of the info symbol
- **Kind:** Accessibility
- **Group:** Launch
- **Was:** The info symbol was a 12 px icon with no extra hit area. On the dev site: 13 x 13 px, no padding.
- **Becomes:** The icon stays 12 px. Its button gets an invisible hit area 44 px wide and 52 px high that covers the cell head and the stock line: anchored to the icon, starting 7 px above it and extending 6 px to its right. In a cell without a stock line (Productie, K10) it has the same size and place, and covers the whole head. The input is not covered: it is stacked above the hit area (`position: relative; z-index: 1`), so a tap on the input always edits the quantity.
- **Done when:** A tap anywhere in the right part of the cell head or stock line opens the size panel, also in a Productie cell. A tap on the input never opens it.

#### T2 Accessible names with article and colour
- **Kind:** Accessibility
- **Group:** Launch
- **Was:** The info symbol was labelled "Voorraad en levering van maat S" and the input "Aantal maat S". On the dev site: the info symbol reads "Voorraad en levering van maat 116"; the input reads "Aantal 100 White maat 116" (colour, no article).
- **Becomes:** Both names contain article name, colour code with colour name, and size, separated by commas. Info symbol: `Voorraad en levering van <article>, <code> <colour>, maat <size>`, in Productie `Levertijd en EAN van <article>, <code> <colour>, maat <size>`. Input: `Aantal <article>, <code> <colour>, maat <size>`.
- **Copy:** `Voorraad en levering van Performance 2.0 Shirt, 100 White, maat S`, `Levertijd en EAN van Performance 2.0 Shirt, 100 White, maat S`, `Aantal Performance 2.0 Shirt, 100 White, maat S`
- **Done when:** Every size cell on the product page and in the cart has both labels in this form.

#### T3 Visible focus on the size input
- **Kind:** Accessibility
- **Group:** Launch
- **Was:** The handover asked for a focus border in the indicator colour; the prototype had `outline: none` without a replacement. On the dev site: the input has `outline: none`.
- **Becomes:** On `:focus-visible` the input shows a 1 px outline on all four sides, `outline-offset: -1px`, in the colour of its indicator line: green `#379552` for a stock size, orange `#DE6A12` for a backorder size and for a stock size filled above its stock (B4), blue `#0D4AB3` for Productie, gray-6 for any other cell.
- **Done when:** Tabbing through the matrix shows which cell has focus, in the colour of that cell's line.

#### T5 Tab skips the info symbol
- **Kind:** Accessibility
- **Group:** Launch
- **Was:** The info symbol was in the tab order, so Tab stopped twice per size. On the dev site: the same.
- **Becomes:** The info symbol button has `tabindex="-1"`: Tab moves from input to input. The symbol stays clickable and tappable.
- **Done when:** Pressing Tab in a cell moves focus to the input of the next size.

#### B3 A sold-out size that is coming back says "nalevering"
- **Kind:** Change
- **Group:** Launch
- **Was:** The stock line of an orange (backorder) cell was empty.
- **Becomes:** The stock line of an orange cell reads `nalevering`, in the style of the stock figure. The cell's maximum is the sum of the incoming deliveries, and the size panel shows `Nu beschikbaar` with 0 and one row per incoming delivery under `Beschikbaar vanaf`, as in the September handover.
- **Copy:** `nalevering`, `Nu beschikbaar`, `Beschikbaar vanaf`
- **Done when:** Every orange cell shows the word and its panel's deliveries add up to the cell's maximum.

#### B4 Ordering more than is in stock counts as backorder
- **Kind:** Change
- **Group:** Launch
- **Was:** Only quantities in orange cells counted as backorder; a green cell stayed green whatever was typed.
- **Becomes:** For a green cell with stock N and quantity Q above N, the excess Q minus N counts as backorder, in the backorder line (B5), in the order-type switch's accessible name (B1) and in every backorder total. While Q is above N the input shows the orange tint `#FCE9D9` as background and the orange `#DE6A12` indicator line (and orange focus, T3); at N or below it is green again. Quantities in an orange cell count in full, as before.
- **Done when:** Typing 25 in a size with stock 19 turns the input orange and adds 6 to the backorder count; changing it to 19 turns it green and removes them.

#### B5 Backorder line per colour, under the sizes of that colour
- **Kind:** Change
- **Group:** Launch
- **Was:** One line for the whole page under the matrix: orange dot, "N van de M stuks in nalevering", a middle dot and "volgen zodra ze binnen zijn", gray text without a background.
- **Becomes:** No page-level line. Each colour row that has backorder pieces gets its own line directly under its cells, spanning the full width of the cell grid: 6 px above it, padding 8 px 12 px, 13 px, line-height 1.5, background orange tint `#FCE9D9`, an 8 px orange dot, 8 px gap, then the text. N is the backorder count of that colour (B4), M the total pieces of that colour. The first sentence is weight 600. An inline 12 px info symbol stands in the second sentence. The line disappears when N is 0. Not for Productie and not for outlet (which has no backorder).
- **Copy:** `6 van de 25 stuks in nalevering.`, with one piece in that colour `1 stuk in nalevering.`, then `De verwachte datum zie je via` + info symbol (accessible name `het infosymbool`) + `bij de maat.`
- **Done when:** Two colours with backorder show two lines, each with its own counts. There is no backorder line outside the colour rows.

#### B6 No notice at the maximum
- **Kind:** Change
- **Group:** Launch
- **Was:** Typing more than the maximum reset the quantity and showed a yellow notice in the colour row ("Maat 164: maximaal 60 leverbaar …").
- **Becomes:** The quantity resets to the maximum without any notice. The maximum itself is unchanged: stock plus incoming for a stock size, incoming for a backorder size, stock only for outlet, none for Productie. The only text that can follow is PDP-MAX.
- **Done when:** Typing 9999 in a size shows the maximum in the field and no yellow notice.

#### PDP-MAX "Meer nodig?" points to Productie
- **Kind:** Change
- **Group:** Launch
- **Was:** The link "Meer nodig? Bestel de rest via Voorverkoop" was part of the yellow maximum notice.
- **Becomes:** Only on the product page, and only for an article that can also be ordered as Productie. A size "is at its maximum" when its quantity is above 0 and equal to its maximum.
  - If that colour row has a backorder line (B5): the sentence ` Meer nodig? Bestel de rest als Productie` is added at the end of that line.
  - If it has no backorder pieces: a line in the same form but with background gray-1 and no dot names the sizes at their maximum, first sentence weight 600, followed by the same link. Several sizes are joined with commas and `en` before the last, with the plural verb.
  
  The link is underlined (offset 2 px) and switches the page to the Productie matrix. The line goes away when no size is at its maximum. An article without Productie gets no such line. In the cart this link does not exist.
- **Copy:** `Maat 164 staat op het maximum.`, `Maat 152 en 164 staan op het maximum.`, `Meer nodig?`, `Bestel de rest als Productie`
- **Done when:** On a Custom Made article, filling a size to its maximum shows the link, and clicking it opens the Productie matrix. On a catalogue article no such line appears.

#### B5-MIN Minimum for Productie, per colour
- **Kind:** Change
- **Group:** Launch
- **Was:** A yellow line with a top border in the colour row: "Minimaal 15 stuks per product in Voorverkoop: nog 7 stuks nodig."
- **Becomes:** Same rule (at least 15 pieces per colour of an article in Productie, nothing is blocked), new form and text. While a colour row in Productie holds 1 to 14 pieces, a line in the form of B5 sits under its cells: background `#FCF5D9`, no border, an 8 px blue dot, first sentence weight 600. The line is gone at 0 and from 15.
- **Copy:** `Nog 7 stuks nodig.` then `Productie is vanaf 15 stuks per product.`; for one: `Nog 1 stuk nodig.`
- **Done when:** 8 pieces in a Productie colour shows "Nog 7 stuks nodig"; 15 pieces shows no line.

### Downloads (prototype screens: `downloads`, `dlfoto`, `dllogo`, `dlcampagne`)

No changes other than K22: every meta line and sub line uses commas (examples under K22).

## Cart, minicart and draft orders

**In short.** Voorraad and Productie each have their own cart, with a link to switch between them. The costs stand in one bar that stays at the bottom of the screen from tablet width. A cart can be saved as a draft order, and a draft order or an earlier order can be put back into the cart. A draft order can also be mailed, downloaded and deleted.

### Cart page (prototype screen: `cart`)

#### CART-1 Order type "Productie" in the cart
- **Kind:** Change
- **Group:** Launch
- **Was:** The second order type was called "Voorverkoop" on screen.
- **Becomes:** Everywhere in cart and minicart the second order type is called "Productie": the label next to the cart title, the switch link, the name in the empty-cart confirmation, the minicart row. The internal key may stay as it is.
- **Copy:** `Productie`, `Wissel naar Productie`, `Winkelwagen (Productie)`
- **Done when:** The word "Voorverkoop" appears nowhere in cart, minicart or their dialogs.

#### K3 Label position next to the cart title
- **Kind:** Change
- **Group:** Launch
- **Was:** The label sat 2 px (below 768) or 3 px (from 768) above its natural position.
- **Becomes:** `position:relative; top:-3px` below 768 px, `top:-4px` from 768 px, so its middle lines up with the capitals of the title.
- **Done when:** The middle of the label is level with the middle of the capitals of "WINKELWAGEN" at 375 and 1280 px.

#### CART-2 Title with the number of pieces
- **Kind:** Change
- **Group:** Launch
- **Was:** The title was "Winkelwagen" without a count.
- **Becomes:** The h1 reads "Winkelwagen (28)": the number of pieces in the cart in view, in parentheses, in the style of the title. Updates on every change of a quantity. At 0 pieces no parentheses at all. Inside the parentheses the word "stuks" ("stuk" at 1) is present for screen readers only. The group "(28)" does not break (`white-space:nowrap`) and uses `font-variant-numeric:tabular-nums`.
- **Copy:** `Winkelwagen`, `(28)`, screen-reader only: `stuks`, `stuk`
- **Done when:** Typing a quantity changes the number in the title at once. An emptied cart shows "Winkelwagen" without parentheses.

#### CART-3 Switch link with the count of the other cart
- **Kind:** Change
- **Group:** Launch
- **Was:** "Wissel naar Voorverkoop" without a count, shown only when both carts are filled.
- **Becomes:** The link reads "Wissel naar Productie (17)" or "Wissel naar Voorraad (28)": the number of pieces in the other cart. `aria-label`: "Wissel naar Productie, 17 stuks" ("1 stuk" at one). Shown when both carts are filled, and also on a cart that was just emptied while the other still holds articles (see CART-8). Style unchanged: 13 px, `#5C5C5C`, underlined, hover `#121212`.
- **Copy:** `Wissel naar Productie (17)`, `Wissel naar Voorraad (28)`
- **Done when:** The count in the link equals the title count of the other cart.

#### CART-4 Search in the cart works
- **Kind:** Worked out
- **Group:** Launch
- **Was:** A search field in the toolbar ("Zoek") without behaviour.
- **Becomes:** A real `input type="search"` with placeholder and `aria-label` "Zoek in winkelwagen". Filters the article cards of the cart in view while typing, case-insensitive substring match on article name, article number, colour name and colour code. An article number with a colour code (`RS1016-900`) matches as in SEARCH-6, on the colours in the card. A card with a match stays complete, with all its colours; cards without a match are hidden. Quantities, title count and cost summary do not change. No match: the line "Geen artikelen gevonden voor “<zoekterm>”." (14 px, `#5C5C5C`, margin 18 px 0) in place of the cards. Emptying the field shows everything again. Focus: outline 2 px `#121212`, offset 2 px, on the field container. Emptying the cart clears the field.
- **Copy:** `Zoek in winkelwagen`, `Geen artikelen gevonden voor “<zoekterm>”.`
- **Done when:** "navy" leaves only the cards that have a Navy colour. "RS1016-300" leaves only Crossbar Shirt. The totals in the cost summary stay the same while searching.

#### CART-5 Weergave shows which options are on
- **Kind:** Fix
- **Group:** Launch
- **Was:** The Weergave menu had three options that worked but showed no visible tick.
- **Becomes:** Each option has a 15 px checkbox. On: box `#121212` with a white tick (10 px); off: white with a 1.5 px `#C4C4C4` border. Default per cart: "Verberg lege kleuren" on, the other two off. The options themselves are unchanged.
- **Copy:** `Weergave`, `Verberg lege maten`, `Verberg lege kleuren`, `Alles inklappen`
- **Done when:** Opening Weergave on a fresh cart shows one ticked option, "Verberg lege kleuren".

#### CART-6 Download afbeeldingen
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** Not present.
- **Becomes:** A toolbar button between "Weergave" and "Bewaar als conceptorder", which is the last button of the toolbar; same style as the other toolbar buttons (white, border `#C4C4C4`, radius 3 px), with a download icon (14 px). It downloads the product images of the articles in the cart in view. From 1024 px icon and text. From 768 to 1023 px icon only (padding 0 14 px), text for screen readers and as `title`. Below 768 px the button is not shown: the search field takes the full width, and on the row below it Weergave and the save button each take half (8 px between them). The save button then reads `Bewaar concept`, because the full text does not fit; from 768 px it reads `Bewaar als conceptorder`. Hidden with the rest of the toolbar when the cart is empty.
- **Copy:** `Download afbeeldingen`, `Bewaar als conceptorder`, below 768 px `Bewaar concept`
- **Data:** A download with the product images of the colours that have a quantity in this cart.
- **Done when:** At 1280 px the order is search field, Weergave, Download afbeeldingen, Bewaar als conceptorder, and Winkelwagen legen at the far right. The button is an icon at 800 px. At 375 px it is not there, and Weergave and `Bewaar concept` are equally wide on one row.

#### CART-7 Confirmations as modal dialogs
- **Kind:** Change
- **Group:** Launch
- **Was:** The confirmations for "Winkelwagen legen" and "Artikel verwijderen" were a custom overlay without focus handling.
- **Becomes:** Both use a native modal `<dialog>`: focus moves into the dialog and returns afterwards, Esc closes, a click on the backdrop closes. Backdrop `rgba(18,18,18,.45)`. Card unchanged: 420 px wide (max `100vw - 32px`), white, radius 10 px, padding 22/20/20 px (26/28/24 px from 768), title 18 px / 800, text 14 px `#5C5C5C`, two buttons of equal width. Initial focus on "Annuleren". The confirm button is red (`#D90606`, white text). The dialog is labelled by its title (`aria-labelledby`).
- **Copy:** `Winkelwagen leegmaken?`, `Alle artikelen in Winkelwagen (Voorraad) worden verwijderd. De andere winkelwagen blijft staan.`, `Annuleren`, `Ja, leegmaken`, `Artikel verwijderen?`, `Alle aantallen van <artikel> in deze winkelwagen gaan op 0.`, `Ja, verwijderen`
- **Done when:** With the dialog open, Tab stays inside it and Esc closes it. After closing, focus is back on the control that opened it.

#### CART-8 An emptied cart stays in view
- **Kind:** Change
- **Group:** Launch
- **Was:** After "Ja, leegmaken" the page jumped to the other cart when that one still had articles.
- **Becomes:** After emptying the cart, or removing its last article with `Artikel verwijderen`, the same cart stays in view, empty: title "Winkelwagen" with its order-type label and no count, toolbar and any message above it removed, the empty-state text and the button "Naar de catalogus", no cost summary. When the other cart still holds articles, the switch link "Wissel naar … (N)" is shown. This state lasts until the user leaves the page; on the next visit the page opens on a filled cart as before. When both carts are empty the general empty state shows (title without label, text, button).
- **Copy:** `Je winkelwagen is leeg. Aantallen die je op een productpagina invult, verschijnen automatisch hier.`, `Naar de catalogus`
- **Done when:** Emptying Voorraad while Productie holds 17 pieces shows the empty Voorraad cart with "Wissel naar Productie (17)". Removing its articles one by one ends the same way.

#### CART-9 Empty-state text
- **Kind:** Change
- **Group:** Launch
- **Was:** "Je winkelwagen is leeg. Artikelen die je op een productpagina invult, verschijnen hier.", max 520 px wide, 8 px below the title.
- **Becomes:** No maximum width; the text sits on one line from 768 px. 24 px below the title, 20 px above the button. 14 px, `#5C5C5C`, line-height 1.6. Button "Naar de catalogus" black.
- **Copy:** `Je winkelwagen is leeg. Aantallen die je op een productpagina invult, verschijnen automatisch hier.`, `Naar de catalogus`
- **Done when:** The text is on one line at 768 px and reads as above.

#### CART-11 A cart belongs to one user
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Not stated whose cart it is when a customer has more than one user.
- **Becomes:** Every logged-in user has two carts of his own, Voorraad and Productie. Colleagues of the same customer do not see each other's carts; they share draft orders (CONCEPT-3). A sales agent has two carts of his own for each customer he chooses (SALES-8). The counter in the header and the minicart count the carts of the logged-in user.
- **Data:** Cart per user and per customer.
- **Done when:** Two users of the same customer fill their carts with different articles and each sees only his own. A draft order saved by one is in the list of the other.

### Cart cards (prototype screen: `cart`)

#### F1 Info symbol in a cart cell opens the size panel
- **Kind:** Fix
- **Group:** Launch
- **Was:** In the prototype the info symbol in a size cell did nothing in the cart. On the dev site: it works, the panel opens with stock, deliveries and EAN.
- **Becomes:** The info symbol in every size cell of a cart card opens the same size panel as on the product page (heading "<kleurcode> <kleur>, <maat>", Nu beschikbaar, Beschikbaar vanaf, EAN; for Productie heading, `Levertijd` and EAN, K10).
- **Done when:** Clicking the symbol in a cart cell opens the panel for that colour and size.

#### CART-10 Article photo links to the product page
- **Kind:** Change
- **Group:** Launch
- **Was:** The photo of a colour row in the cart was only an image. On the order detail it already was a link.
- **Becomes:** The photo of every colour row is a link to the product page of that article, with that colour selected. The same on every page with article cards: cart (Voorraad and Productie), draft order, order in every status, club order and credit note. On hover the photo gets opacity .85. Below 768 px the photo opens the product page and the rest of the row still opens and closes the sizes. The quantities in the cart stay as they are.
- **Copy:** aria-label `Naar productpagina Crossbar Shirt, White` (article, colour)
- **Done when:** Clicking a photo opens the product page on the colour of that row, from each of these pages. Going back to the cart shows the same quantities.

#### K1-CART "N stuks" in the card header
- **Kind:** Change
- **Group:** Launch
- **Was:** "Aantal: 15" above the amount in the header of an article card.
- **Becomes:** "15 stuks", "1 stuk" at one. 12 px / 700, `#121212`. The same in the collapsed mobile colour row ("1 stuk", "10 stuks") and in the article cards of the draft order detail.
- **Copy:** `15 stuks`, `1 stuk`
- **Done when:** No card header shows "Aantal:". A card with one piece reads "1 stuk".

#### CART-12 Count and amount at the right of the card header
- **Kind:** Change
- **Group:** Launch
- **Was:** Below 768 px the header of an article card spread name, count with amount, and the menu button evenly, so count and amount stood in the middle with white space on their right.
- **Becomes:** Count and amount stand on the right, directly before the menu button (14 px between them), as from 768 px. The name keeps the rest of the width.
- **Done when:** At 375 px count and amount of every card sit next to the menu button, under each other right-aligned.

#### K6 Filled colours on top
- **Kind:** Change
- **Group:** Launch
- **Was:** Colour rows sorted by colour code; with "Toon de overige N kleuren" a filled colour ended up between empty ones.
- **Becomes:** When the page opens, the colours with a quantity come first (among themselves by colour code), then the colours without. "Toon de overige N kleuren" and "Toon alle kleuren" reveal the empty colours below them; the filled rows do not move. The order is set on opening the page, not while typing. The link toggles to "Verberg de lege kleuren"; the menu entry toggles to "Verberg lege kleuren".
- **Copy:** `Toon de overige 6 kleuren`, `Toon de overige 1 kleur`, `Verberg de lege kleuren`, `Toon alle kleuren`, `Verberg lege kleuren`
- **Done when:** With White and Red filled, "Toon de overige N kleuren" leaves White and Red as the first two rows.

#### K7 More room in the article card from 900 px
- **Kind:** Change
- **Group:** Launch
- **Was:** From 900 px: header padding 18/20/8 px, body 12/20/4 px, colour row 14/20 px.
- **Becomes:** From 900 px: header `padding:18px 24px 8px`, body `padding:12px 24px 4px`, colour row `padding:18px 20px`. Below 900 px unchanged.
- **Done when:** At 1280 px a colour row has 18 px padding top and bottom and the card body 24 px left and right.

#### K8 Product name 17 px
- **Kind:** Change
- **Group:** Launch
- **Was:** Product name in the card header 17 px from 768 and 18 px from 900.
- **Becomes:** 17 px / 700 from 768 px at every width above it. Below 768 px 15 px / 700 (unchanged).
- **Done when:** The product name measures 17 px at 800 and at 1280 px.

#### K9-CART Rounded corners on the article card
- **Kind:** Change
- **Group:** Launch
- **Was:** From 768 px the gray article card had square corners around the rounded white colour rows.
- **Becomes:** From 768 px the card has `border-radius:5px`; its header and body take 4 px on their outer corners (header top, body bottom; a collapsed card: header all four). Below 768 px the card keeps radius 10 px.
- **Done when:** At 1280 px all four corners of an article card are rounded.

#### B4-CART Orange when a quantity exceeds the stock
- **Kind:** Change
- **Group:** Launch
- **Was:** A green (in stock) size stayed green whatever the quantity, and only quantities in orange sizes counted as backorder.
- **Becomes:** In a size with stock, a quantity above the stock figure shown in the cell makes the input orange: top line `#DE6A12`, fill `#FCE9D9`. Back at or below the stock it is green again. The pieces above the stock count as backorder in the line of B5. A size without stock (orange cell) counts in full.
- **Done when:** Stock (44), quantity 50: the field is orange and the colour row reports 6 pieces in backorder.

#### B5-CART Backorder line and Productie minimum per colour
- **Kind:** Change
- **Group:** Launch
- **Was:** The cart had no backorder line; the Voorverkoop minimum showed per colour row as a yellow notice "Minimaal 15 stuks per product in Voorverkoop: nog 7 stuks nodig."
- **Becomes:** Both lines sit under the size cells of their colour row, across the full width of the cells, in one form: 13 px, line-height 1.5, padding 8 px 12 px, 6 px above, an 8 px dot, the first part in 600, no border.
  - Backorder (Voorraad cart): shown while the colour has pieces in backorder. Background `#FCE9D9`, orange dot. Text: "**N van de M stuks in nalevering**. De verwachte datum zie je via [info symbol, 12 px] bij de maat." N is the backorder count of that colour, M its total; with M = 1 it reads **1 stuk in nalevering**. The symbol has the text alternative "het infosymbool".
  - Minimum (Productie cart): shown while the colour holds 1 to 14 pieces. Background `#FCF5D9`, blue dot. Text: "**Nog 7 stuks nodig**. Productie is vanaf 15 stuks per product." ("Nog 1 stuk nodig").
  - Nothing is blocked; the cost summary says nothing about either.
  - Below 768 px the lines are part of the expanded colour row.
  - The cart has no link "Meer nodig? Bestel de rest als Productie"; that exists only on the product page.
- **Copy:** `2 van de 10 stuks in nalevering`, `1 stuk in nalevering`, `. De verwachte datum zie je via`, `bij de maat.`, `het infosymbool`, `Nog 7 stuks nodig`, `Nog 1 stuk nodig`, `. Productie is vanaf 15 stuks per product.`
- **Done when:** A colour with 2 of 10 pieces in backorder shows the orange line under its cells. A Productie colour with 8 pieces shows "Nog 7 stuks nodig"; at 15 the line is gone.

#### B6-CART No notice at the maximum
- **Kind:** Change
- **Group:** Launch
- **Was:** Typing more than the deliverable maximum reset the quantity and showed a yellow line "Maat 164: maximaal 60 leverbaar (…)" in the colour row, also in the cart.
- **Becomes:** The quantity goes back to the maximum without any message. No yellow line in the cart.
- **Done when:** Typing 999 in a size with maximum 60 leaves 60 and shows no notice.

#### K22-CART Article number and prices without a separator
- **Kind:** Change
- **Group:** Launch
- **Was:** A middle dot separated the parts of the card line (article number, stukprijs, adviesprijs) and of the minicart line.
- **Becomes:** The article number stands on its own line under the name. The prices stand on the next line, `Stukprijs …` and `Adviesprijs …`, about 10 px apart; below 768 px each on its own line. No comma between them. Every size has its own price. Where the sizes of an article or of a colour row differ in price, the place that shows one price shows the range, lowest to highest: `€ 7,48 – € 7,98`. The amounts are calculated per size with the price of that size. Same size and colour as in the September handover (12 px, `#5C5C5C`, line-height 1.5). The same lines stand on the article cards of an order, a draft, a club order and a credit note. Other enumerations use a comma and a space (K22): "<naam>, <datum>" and "Voorraad, 2 artikelen, 142 stuks" on the mobile cards of the draft pages.
- **Copy:** `RS1016`, `Stukprijs € 7,48 – € 7,98`, `Adviesprijs € 19,95 – € 20,95`
- **Done when:** The number and the prices are on separate lines, without a comma, at 375 px and at 1440 px. No middle dot is left in cart, minicart or the draft pages.

### Cost summary bar (prototype screen: `cart`)

#### K4 White bar across the page, pinned to the bottom
- **Kind:** Change
- **Group:** Launch
- **Was:** A floating gray card inside the column (`#F3F3F3`, border `#5C5C5C`, radius 10 px, shadow, `bottom:24px`), 100 px high on one line from 1240 px, two columns from 768 to 1239 px.
- **Becomes:** From 768 px the summary is a white bar without border, radius or shadow. `position:sticky; bottom:0; z-index:5`, 12 px above it, padding `20px 0 max(20px, env(safe-area-inset-bottom))`. The content keeps the width of the page content; the white background runs to both edges of the viewport. While the bar floats over the article cards it has a 1 px `#E4E4E4` line on top, also edge to edge; once it rests at its own place at the end of the list the line is gone.
  - From 1024 px: one row, 86 px high: the five amount blocks, then the button. Vertically centred.
  - 768 to 1023 px: 148 px high: the five blocks on one row, the button below at full width (16 px between).
  - Below 768 px: not sticky, a gray block at the end of the list (see K5).
  - Under the bar 44 px of page (64 px from 1200) before the footer; the footer itself has no top margin on this page.
  - Hidden when the cart in view is empty.
- **Done when:** At 1280 px the bar is 86 px high, white to both viewport edges, and shows the top line only while cards scroll underneath. At 800 px it is 148 px with the button on its own row.

#### K5 Amounts as one sum
- **Kind:** Change
- **Group:** Launch
- **Was:** Three groups: Subtotaal, Aanvullende korting 30% and Na korting (13 px, with colons, amounts 700); Verzendkosten with a gray label "Nog € 20,12 tot gratis levering"; Totaal stuks and Totaal excl. btw (20 px / 800) with a gold button; a visible heading "Kostenoverzicht".
- **Becomes:** Five blocks in this order, no colons: "Totaal aantal", "Subtotaal", "Aanvullende korting (30%)", "Verzendkosten", then a divider, then "Totaal excl. btw". No block "Na korting". No label "Nog € … tot gratis levering". The heading "Kostenoverzicht" stays as an h2 for screen readers only.
  - Values: Totaal aantal is the number only ("28", "1" at one piece); Subtotaal at list prices; korting as a negative amount with a minus sign and a space ("− € 59,79"); Verzendkosten "Gratis" or the amount; Totaal is subtotal minus discount plus shipping. All amounts black, also the discount and "Gratis". `font-variant-numeric:tabular-nums`.
  - From 768 px: each block is a column with the label on top and the amount below (gap 2 px, line-height 1.3). Labels 13 px / 400 `#5C5C5C`; the label "Totaal excl. btw" 13 px / 600 `#121212`. Amounts 18 px / 600; the total 24 px / 800, letter-spacing −0.01em, line-height 1.15. All blocks are as high as the total block: labels share one top line, amounts one bottom line. The blocks spread over the width up to the button with equal gaps (minimum 24 px); the divider is a 1 px `#C4C4C4` vertical line in the middle of the last gap, as high as the blocks.
  - Below 768 px: a block with background `#F3F3F3`, radius 10 px, padding 14/16/16 px, 28 px above. One line per block: label left (13 px `#5C5C5C`), amount right (13 px / 600), line-height 2. The total: 6 px margin and 10 px padding above a 1 px `#C4C4C4` line, label 15 px / 600 black, amount 18 px / 800. The button below at full width.
- **Copy:** `Kostenoverzicht`, `Totaal aantal`, `Subtotaal`, `Aanvullende korting (30%)`, `Verzendkosten`, `Gratis`, `Totaal excl. btw`
- **Done when:** The bar shows exactly these five blocks. With 28 pieces, € 199,30 subtotal and 30%: 28, € 199,30, − € 59,79, € 5,00, € 144,51.

#### KO-1 Info symbol at Verzendkosten
- **Kind:** Change
- **Group:** Launch
- **Was:** A gray label under Verzendkosten that appeared and disappeared: "Nog € 20,12 tot gratis levering".
- **Becomes:** Directly behind the label "Verzendkosten" an info button: a 12 px symbol (circle `#898989`, white i) in a 24 × 24 px tap area that does not change the line height. `aria-label` "Wanneer is de levering gratis?", `aria-expanded`. A click toggles an explanation that opens above the block (8 px above it, left-aligned with the block): white, border 1 px `#E4E4E4`, radius 3 px, shadow `0 4px 12px rgba(18,18,18,.12)`, padding 12 px 14 px, width `min(320px, 100vw - 64px)`, 13 px / 400, line-height 1.45, the amounts in 600. `role="status"`. A click anywhere else closes it; Esc closes it and puts focus back on the button. Works the same below 768 px.
  - Text below the threshold: "Gratis levering in Nederland vanaf **€ 150** na korting. Nog **€ 10,49**." The amount is € 150 minus the subtotal after the discount.
  - Text at or above the threshold: "Gratis levering in Nederland vanaf **€ 150** na korting. Je bestelling komt erboven."
- **Copy:** `Wanneer is de levering gratis?`, `Gratis levering in Nederland vanaf € 150 na korting.`, `Nog € 10,49.`, `Je bestelling komt erboven.`
- **Done when:** With € 139,51 after the discount the explanation ends with "Nog € 10,49." Esc closes it and focus is on the info button.

#### KO-2 Afrekenen button black with a chevron
- **Kind:** Change
- **Group:** Launch
- **Was:** A gold button "Afrekenen" (min. 170 px, 46 px high) after the totals. On the dev site: the text stays white on hover, which is correct.
- **Becomes:** Black (`#121212`), white text 15 px / 700, followed by a chevron right (14 px, stroke 2.5, 9 px from the text). The button opens the checkout; it does not place the order. Hover: background `#33373A`, text stays white. Height 46 px from 768 px, 48 px below. Width: 176 px from 1024 px with 32 px left margin; its left edge lines up with the column Aantal and Prijs of the cards above; full width from 768 to 1023 px and below 768 px (14 px above it there). There is no gold button left in the cart.
- **Copy:** `Afrekenen`
- **Done when:** At 1280 px the left edge of the button lines up with the left edge of the Aantal/Prijs column of the colour rows. Hover gives `#33373A` with white text.

### Minicart (header panel, every screen)

#### K11 One row per cart
- **Kind:** Change
- **Group:** Launch
- **Was:** Per cart a card with "Winkelwagen", a gray line with pieces and amount separated by a middle dot, and the order-type label on the right; subtitle "Twee winkelwagens, elk apart af te rekenen"; both cards always shown.
- **Becomes:** Panel 360 px wide (max. the viewport) below 900 px, 380 px from 900 px. Heading 16 px / 700: "Mijn winkelwagen" when one cart is filled, "Mijn winkelwagens" when two rows are shown (both filled or both empty).
  - Subtitle "Voorraad- en productieorders reken je apart af", 13 px `#5C5C5C`, 6 px under the heading, only when both carts are filled. Otherwise no subtitle.
  - One row per filled cart (white, border 1 px `#E4E4E4`, radius 5 px, padding 12 px 14 px, min-height 56 px, hover `#FAFAFA` with border `#C4C4C4`): the name of the order type ("Voorraad" or "Productie") 14 px / 700 on the left, no label; then the number of pieces as a badge (background `#33373A`, white, 11 px / 700, padding 4 px 7 px, radius 6 px, tabular figures; the word "stuks" for screen readers only); then the subtotal of that cart at list prices, 14 px / 700, right-aligned (min-width 5.5em); then a chevron. The row opens the cart page on that cart.
  - An empty cart is not shown next to a filled one.
  - Both carts empty: both rows are shown with "Nog leeg" (14 px `#5C5C5C`) in place of badge and amount, no chevron, no hover, not clickable (`aria-disabled="true"`, out of the tab order).
  - No checkout button and no separate one-cart layout.
- **Copy:** `Mijn winkelwagen`, `Mijn winkelwagens`, `Voorraad- en productieorders reken je apart af`, `Voorraad`, `Productie`, `Nog leeg`, screen-reader only: `stuks` (`stuk` for one piece)
- **Done when:** With only Voorraad filled the panel has the heading "Mijn winkelwagen" and shows one row "Voorraad", badge 28, € 199,30 and no subtitle. When one of two filled carts is emptied, the heading changes at once. With both empty neither row can be clicked.

#### K15-MINI Panel closes when the mouse leaves the card
- **Kind:** Fix
- **Group:** Launch
- **Was:** The panel container ran invisibly across the full page width and caught the mouse, so the minicart stayed open while the pointer was beside the card; a click on the cart button closed a panel that hover had just opened.
- **Becomes:** Only the visible card catches the pointer (`pointer-events:none` on the full-width container, `auto` on the card). From 1200 px on a device with hover: the panel opens on hover of the cart button and closes 220 ms after the pointer has left both the button and the card, also when it leaves sideways; a click on the cart button keeps it open. Below 1200 px or without hover: a click on the button toggles the panel, a click outside closes it.
- **Done when:** At 1280 px, moving the pointer from the card sideways onto the page closes the panel. Clicking the cart button while the panel is open through hover does not close it.

### Prijzen verbergen in cart and minicart (prototype screen: `cart`)

#### PV-1 What the switch hides in cart and minicart
- **Kind:** Worked out
- **Group:** Launch
- **Was:** The switch "Prijzen verbergen" existed in the account panel and the mobile menu but did nothing.
- **Becomes:** With the switch on, the purchase prices disappear; the recommended retail price stays.
  - Cart card header: `Stukprijs € 7,48 – € 7,98` is hidden; the article number and `Adviesprijs € 19,95 – € 20,95` stay (K22-CART). The amount of the article is hidden; "N stuks" stays.
  - Colour row: the price under the colour name is hidden; in the totals on the right the line "Prijs" is hidden, "Aantal" stays. Below 768 px the amount in the collapsed row is hidden, "N stuks" stays.
  - Cost summary: all five amount blocks are hidden. The button "Afrekenen" stays and keeps its place on the right (`margin-left:auto`).
  - Minicart: the amount per cart is hidden; name and pieces badge stay.
  - Not affected: the draft order pages and the other account pages keep their amounts.
  - The state lasts for the session, as in PRICE-1.
- **Copy:** `Prijzen verbergen`
- **Done when:** With the switch on, the cart shows no purchase price or amount and still shows "adviesprijs", "N stuks" and Afrekenen. After a reload the prices are still hidden.

### Draft orders: saving from the cart (prototype screen: `cart`)

#### CONCEPT-1 Save dialog
- **Kind:** Worked out
- **Group:** Launch
- **Was:** "Bewaar als conceptorder" was a toolbar control without behaviour.
- **Becomes:** A button that opens a modal dialog (same card and `<dialog>` behaviour as CART-7), with a close cross top-right (44 × 44 px, `aria-label` "Sluiten"). Title "Bewaren als conceptorder", 16 px below it:
  - Two radio options, always both shown (group label for screen readers "Hoe wil je bewaren?"): "Bewaar als nieuwe conceptorder" and "Bestaande conceptorder overschrijven". Rows of min. 40 px, 14 px; radio 18 px, selected with a 5.5 px black ring.
  - With the first option: text field "Naam", placeholder "Bijv. aanvulling voorjaar", max. 60 characters, optional.
  - With the second option: a select "Conceptorder" in place of the name field. It lists all drafts of this customer of the same order type as this cart, also those of colleagues and of a sales agent. If there is none, the second option is disabled (text `#898989`).
  - Checkbox "Winkelwagen daarna legen", ticked by default.
  - Buttons "Annuleren" (outline) and "Bewaren" (black).
  - Fields: label 14 px / 600, 6 px above the field; field 44 px high, border 1 px `#C4C4C4`, radius 3 px, text 16 px; focus outline 2 px `#121212`.
  - Default choice: always "Bewaar als nieuwe conceptorder" with focus in Naam. The cart does not remember which draft filled it; nothing is preselected for overwriting.
  - No explanatory line in the dialog.
- **Copy:** `Bewaar als conceptorder`, `Bewaren als conceptorder`, `Hoe wil je bewaren?`, `Bewaar als nieuwe conceptorder`, `Bestaande conceptorder overschrijven`, `Naam`, `Bijv. aanvulling voorjaar`, `Conceptorder`, `Winkelwagen daarna legen`, `Annuleren`, `Bewaren`, `Sluiten`
- **Done when:** In a Voorraad cart the select lists every Voorraad draft of this customer, also those of colleagues and of a sales agent. Without such a draft the second option cannot be chosen.

#### CONCEPT-2 What saving does
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Not specified beyond "saves the cart as a draft order".
- **Becomes:**
  - New: a draft is created with the quantities per article, colour and size of this cart, its order type, the current user as creator and today as created and changed date. An empty name becomes "Concept <datum>" (e.g. "Concept 13 dec 2026"). A name that already exists gets " (2)", " (3)" and so on; a new draft never overwrites an existing one.
  - Overwrite: the chosen draft gets the quantities of the cart and today as changed date; name, creator and created date stay.
  - With "Winkelwagen daarna legen" ticked: the cart is emptied and the user goes to the Conceptorders list, without a search term, with the draft at the top and a green message above the toolbar: "<naam> bewaard als conceptorder" or "<naam> overschreven".
  - Not ticked: the user stays in the cart, with a green message above the toolbar: "<naam> bewaard bij Conceptorders" or "<naam> overschreven bij Conceptorders", where "Conceptorders" links to the list.
  - Green message: background `#DBF0E1`, radius 3 px, padding 11 px 16 px, 14 px / 600, a 20 px green (`#379552`) check icon on the left, a 32 px close button on the right (`aria-label` "Melding sluiten"). `role="status"`. In the cart 12 px above and 8 px below; on the list 4 px above and 20 px below. A message belongs to the page it appeared on: it is gone as soon as the user opens another page, also when he comes back.
- **Copy:** `Concept <datum>`, `<naam> bewaard als conceptorder`, `<naam> overschreven`, `<naam> bewaard bij Conceptorders`, `<naam> overschreven bij Conceptorders`, `Melding sluiten`
- **Done when:** Saving with the tick on lands on Conceptorders with the new draft as first row and the cart empty, also when the list was searched before. Saving twice under the same name gives "<naam>" and "<naam> (2)".

### Draft orders: list (prototype screen: `conceptorders`)

#### CONCEPT-3 Columns
- **Kind:** Change
- **Group:** Launch
- **Was:** Columns name, created by, order type as a coloured cart label, created, articles, pieces, "Bedrag", Acties.
- **Becomes:** Columns: Naam (600), Aangemaakt door, Ordertype, Aangemaakt, Artikelen, Stuks, Excl. btw, and a last column without a heading for the button Acties.
  - Ordertype is plain text, "Voorraad" or "Productie", no label.
  - Aangemaakt shows the created date; from 1340 px a second small line "gewijzigd <datum>" (11 px `#5C5C5C`). The column Artikelen also shows only from 1340 px.
  - Excl. btw is the total of the draft as the cart would calculate it: subtotal minus the additional discount plus shipping, in 600. Headers of Artikelen, Stuks and Excl. btw right-aligned above their figures.
  - Colleagues of the same customer see each other's drafts; the column Aangemaakt door tells them apart. A draft of a sales agent shows the name of the sales agent (CONCEPT-7).
  - Order: last changed first.
  - The whole row opens the draft; the Acties button does not.
  - Below 768 px cards: name (bold) with "<aangemaakt door>, <datum>" below it, the amount on the right; second line "<ordertype>, N artikelen, N stuks" ("1 artikel", "1 stuk") and an arrow. No Acties on a card.
- **Copy:** `Conceptorders`, `Naam`, `Aangemaakt door`, `Ordertype`, `Aangemaakt`, `Artikelen`, `Stuks`, `Excl. btw`, `gewijzigd`, `Voorraad`, `Productie`, `2 artikelen`, `1 artikel`
- **Data:** Per draft: name, order type, creator, created date, changed date, and the quantities per article, colour and size.
- **Done when:** The order type is text, the amount column is headed "Excl. btw" and equals the total in the cost summary of that draft's detail page.

#### CONCEPT-4 Toolbar and pager
- **Kind:** Worked out
- **Group:** Launch
- **Was:** A search field and two filter buttons "Aangemaakt door" and "Periode" without behaviour; no export and no pager.
- **Becomes:** No filters. The toolbar holds:
  - A search field "Zoek op naam" that filters the rows and cards while typing, case-insensitive, on the name of the draft only. The counter under the list follows (ACC-8); with no match the table is replaced by "Geen resultaten." From 768 px the field is 36 px high, max. 320 px wide, text 13 px; focus outline 2 px `#121212`, offset 2 px.
  - From 768 px under the list: on the left "1–4 van 4 conceptorders" and "Toon [10, 25, 50, 100] per pagina" (default 25; select 36 px high, border `#C4C4C4`, radius 3 px), on the right the buttons Vorige and Volgende (inactive: text `#B0B0B0`, border `#E4E4E4`).
- **Copy:** `Zoek op naam`, `1–4 van 4 conceptorders`, `Toon`, `per pagina`, `Vorige`, `Volgende`, `Geen resultaten.`
- **Done when:** Typing part of a draft name leaves only matching rows and the counter counts them. The toolbar holds only the search field.

#### CONCEPT-5 Acties per row
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Menu In winkelwagen, Exporteren naar csv, Exporteren naar pdf, Verwijderen; "In winkelwagen" only navigated to the cart and the rest did nothing.
- **Becomes:** Menu behind "Acties" (opens on click, closes on a click outside; white, border `#E4E4E4`, radius 5 px, entries 13 px, hover background `#F3F3F3` with black text, the red entry stays red): In winkelwagen, Mailen, line, Download pdf, Download csv, line, Verwijderen (red `#D90606`). Each entry acts on the draft of that row without opening it: see CONCEPT-9, CONCEPT-12, CONCEPT-13 and CONCEPT-10.
- **Copy:** `Acties`, `In winkelwagen`, `Mailen`, `Download pdf`, `Download csv`, `Verwijderen`
- **Done when:** "In winkelwagen" from the row menu puts that draft in the cart without first opening the detail page.

#### CONCEPT-6 Empty state
- **Kind:** Worked out
- **Group:** Launch
- **Was:** No empty state for the list.
- **Becomes:** Without drafts the toolbar, the table with its column headings and the line under them, the cards and the pager are not shown, whichever link opens the page. Under the title one line, 8 px below it, 14 px, line-height 1.6, `#5C5C5C`.
- **Copy:** `Je hebt geen conceptorders. Vul je winkelwagen en klik op “Bewaar als conceptorder”.`, below 768 px `“Bewaar concept”`, the name of the button there (CART-6)
- **Done when:** Deleting the last draft shows only the title and the line: no toolbar, no column headings, no pager. Opening Conceptorders again from the footer, the panel or the side navigation shows the same.

#### CONCEPT-7 Drafts of a sales agent are ordinary drafts
- **Kind:** Worked out
- **Group:** Launch
- **Was:** The September prototype had a label "Voorstel van sales" and "(Robey)" after the creator.
- **Becomes:** A draft that a sales agent saves for a customer is an ordinary draft of that customer. `Aangemaakt door` shows the name of the sales agent, without an addition; the label next to the title is `Concept`. Everyone at the customer can open it, put it in the cart, mail it, download it, overwrite it and delete it, and the sales agent can do the same with the drafts of the customer. A sales agent who means it as a proposal says so in the name of the draft.
- **Copy:** `Concept`
- **Done when:** A draft saved by a sales agent stands in the list of that customer with the name of the sales agent and can be chosen under "Bestaande conceptorder overschrijven". The texts "Voorstel van sales" and "(Robey)" appear nowhere.

### Draft order detail (prototype screen: `conceptorder`)

#### CONCEPT-8 Heading and buttons
- **Kind:** Change
- **Group:** Launch
- **Was:** Title with the cart label of the order type; three buttons: Exporteren, Verwijderen (red text) and In winkelwagen, all white.
- **Becomes:** Back link "Conceptorders". Title: the name of the draft, with the gray status label "Concept" next to it: background `#DCDCDC`, text `#333333`, 28 px high, padding 0 11 px, radius 6 px, 13 px / 600. No order-type label in the title. Under the title the line of OD-1, for example `€ 798,98 excl. btw 55 stuks`. Two buttons:
  - "Acties" (white, 600) with the menu: Mailen, line, Download pdf, Download csv, Download afbeeldingen, line, Verwijderen (red).
  - "In winkelwagen": the one black button (`#121212`, white text, 600, hover `#33373A`), with the repeat icon (14 px).
  - Heights: 44 px below 768 px (both on one row), 36 px from 768 to 1339 px (under the title, left-aligned; the menu opens left-aligned), 44 px with 18 px side padding from 1340 px (to the right of the title).
- **Copy:** `Conceptorders`, `Concept`, `Acties`, `Mailen`, `Download pdf`, `Download csv`, `Download afbeeldingen`, `Verwijderen`, `In winkelwagen`
- **Done when:** The page has exactly one black button, "In winkelwagen", and delete sits in the Acties menu.

#### CONCEPT-9 In winkelwagen: Toevoegen or Vervangen
- **Kind:** Worked out
- **Group:** Launch
- **Was:** "In winkelwagen" put the saved quantities in the cart of that order type, on top of what was there, without asking.
- **Becomes:** A draft remembers its order type and goes back to that cart (Voorraad or Productie). The draft itself stays in the list.
  - Cart of that type empty: the quantities are placed at once.
  - Cart of that type not empty: a modal dialog (as CART-7, with a close cross, which has the focus when it opens; closing does nothing). Title "Er ligt al iets in je winkelwagen". Text: "In je winkelwagen Voorraad liggen **28 stuks**. Voeg **<naam>** eraan toe, of vervang de winkelwagen ermee." Buttons "Toevoegen" (outline) and "Vervangen" (black). Toevoegen adds the saved quantity to the quantity per size; Vervangen makes the cart equal to the draft. With one piece in the cart the text reads `ligt **1 stuk**`.
  - In both cases the stock is fetched again first. A quantity above what can be ordered of that size at that moment goes down to that maximum: the same limit as in the size cells of the product page, backorder included. With Toevoegen the limit holds for the sum. A size that cannot be ordered any more stays empty. A Productie cart has no limit.
  - Afterwards the user is on the cart page, on that cart, scrolled to the top, with a gray message above the toolbar (background `#F3F3F3`, radius 3 px, padding 14 px 16 px, 14 px, first line 600, close button 32 px, `role="status"`): "<naam> staat in je winkelwagen" (placed or replaced) or "<naam> is toegevoegd aan je winkelwagen" (added). For a Voorraad draft a second line: "Controleer de aantallen, want de voorraad kan inmiddels veranderd zijn." It disappears on another page, as the green message (CONCEPT-2).
- **Copy:** `In winkelwagen`, `Er ligt al iets in je winkelwagen`, `In je winkelwagen Voorraad liggen 28 stuks. Voeg <naam> eraan toe, of vervang de winkelwagen ermee.`, `Toevoegen`, `Vervangen`, `<naam> staat in je winkelwagen`, `<naam> is toegevoegd aan je winkelwagen`, `Controleer de aantallen, want de voorraad kan inmiddels veranderd zijn.`, `Sluiten`, `Melding sluiten`
- **Done when:** A Productie draft lands in the Productie cart. With 28 pieces in the cart, Toevoegen gives 28 plus the draft and Vervangen gives exactly the draft, as far as the stock allows. A draft with 50 pieces of a size of which 20 can be ordered puts 20 in the cart. After opening another page and coming back to the cart, the message is gone.

#### CONCEPT-10 Delete with confirmation
- **Kind:** Worked out
- **Group:** Launch
- **Was:** "Verwijderen" was shown on list and detail without behaviour.
- **Becomes:** Verwijderen (row menu and detail Acties) opens a modal dialog (as CART-7). Title "Conceptorder verwijderen?". Text: "**<naam>** wordt verwijderd. Dit kun je niet ongedaan maken." Buttons "Terug" (outline, initial focus) and "Ja, verwijderen" (red). After confirming, the draft is gone for everyone of that customer and the user is on the Conceptorders list. The carts do not change, also when this draft was put in one: a cart does not remember a draft (CONCEPT-1).
- **Copy:** `Conceptorder verwijderen?`, `wordt verwijderd. Dit kun je niet ongedaan maken.`, `Terug`, `Ja, verwijderen`
- **Done when:** Nothing is deleted without the confirmation. After deleting from the detail page the user is on the list and the draft is not in it.

#### CONCEPT-11 Detail content
- **Kind:** Change
- **Group:** Launch
- **Was:** A meta block with Referentie, Aangemaakt, Gewijzigd, Klantnummer, Afleveradres and Toelichting; an explanatory sentence under "Artikelen"; cells with a green indicator line; a cost summary with Subtotaal, Aanvullende korting, Verzendkosten, Totaal stuks and Totaal excl. btw.
- **Becomes:** Top to bottom, under the heading:
  - An information line without background: an info symbol (16 px) and the text "Aanpassen of bestellen? Zet hem dan in je winkelwagen." in 14 px `#5C5C5C`. For a Voorraad draft it continues with " De voorraad kan inmiddels veranderd zijn."; for a Productie draft it does not. `role="status"`. 20 px below it (28 px from 1200).
  - The gray data block with two fields: Aangemaakt (date, and below it "door <naam>" in `#5C5C5C`) and Gewijzigd (date). From 768 px they stand in the first two of three equal columns, below that under each other. Field labels 14 px / 600 black. No Referentie, Klantnummer, Afleveradres, Toelichting, order type or total in this block. A draft has no field for a note; the name is the only text the user gives it.
  - Heading "Artikelen (Voorraad)" or "Artikelen (Productie)", as on an order (OD-6). 10 px under the heading (12 px from 1340), no explanatory sentence.
  - Article cards built from the draft: per article a card as on the order detail (header with name, the article number and the prices under it (K22-CART), "N stuks" and the amount; no menu), per colour a row with only the saved sizes. Each size cell is static: size and quantity, without a status line (OD-9); the indicator line above the quantity has the colour of the order type (OD-9): green for Voorraad, blue for Productie. The colour photo links to the product page with that colour selected. Row totals Aantal and Prijs on the right. Below 768 px each colour is a collapsed card with at most four size chips and "+N maten".
  - The cost summary of the cart without button and without the info symbol: Totaal aantal, Subtotaal, Aanvullende korting (30%), Verzendkosten, divider, Totaal excl. btw, with the sizes of K5. From 768 px in a white box, border 1 px `#E4E4E4`, radius 10 px, padding 20 px 24 px, not sticky; 28 px above. Below 768 px the gray list of K5.
- **Copy:** `Aanpassen of bestellen? Zet hem dan in je winkelwagen.`, `De voorraad kan inmiddels veranderd zijn.`, `Aangemaakt`, `door`, `Gewijzigd`, `Artikelen (Productie)`, `Aantal`, `Prijs`, `+2 maten`, `Kostenoverzicht`, `Totaal aantal`, `Subtotaal`, `Aanvullende korting (30%)`, `Verzendkosten`, `Gratis`, `Totaal excl. btw`
- **Done when:** The page shows every saved size with its quantity and a line in the colour of the order type, and the total of the cost summary equals the amount of that draft in the list.

#### CONCEPT-12 Mailen
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** Not present.
- **Becomes:** "Mailen" in the row menu and in the detail Acties opens a modal dialog (as CART-7, with a close cross). Title "Conceptorder mailen". Text: "**<naam>** gaat als pdf mee." Fields: "Aan" (e-mail, required, placeholder "naam@winkel.nl") and "Bericht (optioneel)" (textarea, three lines, min. 88 px, resizable; "(optioneel)" in 400 `#5C5C5C`). Buttons "Annuleren" and "Versturen" (black). On submit with an empty or invalid address: the dialog stays open, the field gets a `#B3261E` border and `aria-invalid`, focus goes to it, and under it appears "Vul een geldig e-mailadres in." (13 px, `#B3261E`, linked with `aria-describedby`); the error goes as soon as the address is valid. On success the dialog closes, the draft is sent as a pdf to that address with the message, and a green message (as in CONCEPT-2) appears: on the list above the toolbar, on the detail page above the information line.
- **Copy:** `Mailen`, `Conceptorder mailen`, `gaat als pdf mee.`, `Aan`, `naam@winkel.nl`, `Vul een geldig e-mailadres in.`, `Bericht`, `(optioneel)`, `Annuleren`, `Versturen`, `<naam> gemaild naar <adres>`
- **Data:** A mail with the draft as pdf to one address, with an optional message. With platform draft orders this could be the invoice mail (`draftOrderInvoiceSend`, a mail with a link to the checkout); which route is used is open.
- **Done when:** An invalid address shows the error and sends nothing. A valid address closes the dialog and shows "<naam> gemaild naar <adres>".

#### CONCEPT-13 Downloads of a draft
- **Kind:** Worked out
- **Group:** Launch
- **Was:** "Exporteren naar csv" and "Exporteren naar pdf" in the row menu and an "Exporteren" button on the detail page, without behaviour.
- **Becomes:** Row menu: "Download pdf" and "Download csv". Detail Acties: the same two plus "Download afbeeldingen" (the product images of the articles in the draft). Each downloads a file of that one draft; the page does not change.
- **Copy:** `Download pdf`, `Download csv`, `Download afbeeldingen`
- **Data:** A pdf and a csv per draft (articles, colours, sizes, quantities, prices, totals) and the product images of its articles.
- **Done when:** Each of the three entries delivers a file for the chosen draft.

### Reorder from an order (prototype screens: `order`, `orderbeh`, `orderprod`, `orderz1`, `ordergel`, `orderann`)

#### ORDER-1 Opnieuw in winkelwagen
- **Kind:** Change
- **Group:** Launch
- **Was:** A white button "Opnieuw bestellen" that put only the stock articles in the cart and went there.
- **Becomes:** On the order detail the one black button "Opnieuw in winkelwagen" (repeat icon 14 px; same button as "In winkelwagen" in CONCEPT-8), next to "Acties". Shown on a regular order in every status, `Geannuleerd` included. Not on a club order and not on a credit note. It puts all quantities of the order in the cart of the order's type (Voorraad or Productie) and follows CONCEPT-9 exactly: straight in when that cart is empty, otherwise the dialog "Er ligt al iets in je winkelwagen" with Toevoegen or Vervangen; then the cart page with the gray message. The stock is fetched again and the quantities are limited as in CONCEPT-9. Wording for an order:
  - Dialog: "In je winkelwagen Voorraad liggen **28 stuks**. Voeg order **B2B98702** eraan toe, of vervang de winkelwagen ermee."
  - Message: "Order B2B98702 staat in je winkelwagen" or "Order B2B98702 is toegevoegd aan je winkelwagen", for a Voorraad order followed by "Controleer de aantallen, want de voorraad kan inmiddels veranderd zijn." It disappears on another page, as in CONCEPT-9.
- **Copy:** `Opnieuw in winkelwagen`, `Er ligt al iets in je winkelwagen`, `Voeg order B2B98702 eraan toe, of vervang de winkelwagen ermee.`, `Toevoegen`, `Vervangen`, `Order B2B98702 staat in je winkelwagen`, `Order B2B98702 is toegevoegd aan je winkelwagen`, `Controleer de aantallen, want de voorraad kan inmiddels veranderd zijn.`
- **Done when:** Reordering a Productie order fills the Productie cart. With articles already in that cart the dialog offers Toevoegen and Vervangen.

## Account pages

**In short.** The account has a page for orders, draft orders, open order lines, invoices and company data. Search, filters and paging work on the lists. Credit notes stand between the invoices, and shipments stand on the order they belong to. Every order opens a page that fits its status, with the costs excl. btw.

### Account pages, shared (prototype screens: `account`, `orderregels`, `facturen`, `gegevens`)

#### ACC-1 Account pages: which, in what order
- **Kind:** Change
- **Group:** Launch
- **Was:** Five pages in the order Orders en facturen, Zendingen, Conceptorders, Creditnota's, Mijn gegevens.
- **Becomes:** Five pages for a dealer, in this order everywhere the account pages are listed (tab row, side navigation, account panel in the header, footer column Account): Orders, Conceptorders, Open orderregels, Facturen, Mijn gegevens. There is no page Zendingen (ZEN-1) and no page Creditnota's (CN-1). Two links show only in some cases: `Clubinstellingen`, after Mijn gegevens, for a dealer with at least one linked club and never for a sales agent (CLUB-13), and `Mijn klanten`, always last, for sales agents (SALES-1).
- **Copy:** `Orders`, `Conceptorders`, `Open orderregels`, `Facturen`, `Mijn gegevens`, `Clubinstellingen`
- **Done when:** Tab row, side navigation, account panel and footer show the same links in this order: five for a dealer without a linked club, six with one. A dealer does not see `Mijn klanten`.

#### ACC-2 "Orders en facturen" is called "Orders"
- **Kind:** Change
- **Group:** Launch
- **Was:** The page was called "Orders en facturen" in the menu, tabs, page title, breadcrumb, back link, account panel, homepage and footer.
- **Becomes:** The name is `Orders` in all those places. Breadcrumb `Home / Account / Orders`; below 1340 px every account page shows only `Home / Account`. Back link on the order detail `Orders` with the chevron in front.
- **Copy:** `Orders`
- **Done when:** The text "Orders en facturen" appears nowhere in the portal.

#### ACC-3 Side navigation on desktop
- **Kind:** Change
- **Group:** Launch
- **Was:** From 1340 px a 220 px column with 32 px gap; links with a 2 px left border (black on the active page) and 12 px left padding; below the list a block with shop name, account number, user name and the small buttons Wisselen and Uitloggen.
- **Becomes:** From 1340 px the column is 168 px wide with a 40 px gap to the content (the content gains 44 px). Links: 14 px, colour #5C5C5C, line-height 1.6, padding 5px 0, no left border and no left padding, so the link text starts on the same vertical line as the breadcrumb. Active page: black (#121212), weight 600. Hover: black. The block with shop name, number, Wisselen and the logout link below the list is removed; those live in the account panel in the header. Below 1340 px nothing changes: a horizontally scrolling tab row under the breadcrumb (14 px, gap 22 px, active black 600 with a 2 px black underline). When a page opens, the row is scrolled so that the active tab is in view, centred where the row allows it. Detail pages (order, credit note) have no tab row, only the back link; from 1340 px they show the side navigation with the parent page active.
- **Done when:** At 1440 px the navigation column measures 168 px and has no stripe. No shop name, customer number, Wisselen or logout link under the list.

#### ACC-4 Toolbar above a list: compact
- **Kind:** Change
- **Group:** Launch
- **Was:** Search field 420 × 40 px, filter buttons 40 px high.
- **Becomes:** One row from 768 px, in this order: search field, filter buttons; all left-aligned, the rest of the row stays empty. Search field and all buttons are 36 px high from 768 px. Search field: flexible, at most 320 px wide, white, border 1px #C4C4C4, radius 3 px, magnifier 16 px on the left, text 13 px. Buttons: white, border 1px #C4C4C4, radius 3 px, weight 500, chevron 11 px after the label; 13 px with padding 0 12px from 768 px, 14 px with padding 0 14px from 1340 px. Gap 8 px, 10 px from 1340 px. Below 768 px: search field full width and 40 px high (text 14 px), under it the filter buttons, 40 px high, two per row and equally wide (a last one on its own fills the row), label left and chevron right.
- **Done when:** At 1024 px and 1440 px every toolbar control is 36 px high and the search field is never wider than 320 px.

#### ACC-5 Search works on every list
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Every list page had a search field with a placeholder; typing did nothing.
- **Becomes:** Typing filters the list immediately (no submit), case-insensitive, on the fields the placeholder names and only those. On Orders "product" means the articles in the order: an order matches on the article name, the article number or the article number with colour code of any of its lines, so `RS1016`, `RS1016-302` or `crossbar shirt` finds every order with that article. Open orderregels matches the same way on its line's article (`RS2008-302`). On Facturen the term is matched on the number of the invoice or credit note, the order number and the reference. With a linked club the club name is matched too, on Orders and on Facturen. Search combines with the filters (a row must pass all of them). The list goes back to its first page, the range text under it counts the matches (ACC-8) and the same empty state applies.
- **Copy:** Orders `Zoek op order, referentie of product`; Open orderregels `Zoek op order, referentie of artikel`; Facturen `Zoek op nummer, order of referentie`
- **Data:** Per order the article numbers, colour codes and names of its lines, for the search on Orders.
- **Done when:** Typing part of a reference on Orders leaves only matching orders. Typing an article number on Orders leaves only orders that contain that article; `RS5005-502` leaves only orders with Grip Socks in colour 502. Search plus a Periode filter shows only rows that match both.

#### ACC-6 Filters in the toolbar work
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Buttons Status and Periode without a menu; the handover said a chosen value appears as a chip below.
- **Becomes:** Each filter button opens a menu under the button, left-aligned (white, border 1px #E4E4E4, radius 5 px, padding 6 px, min-width 210 px, shadow; items 13 px, padding 8px 10px, hover background #F3F3F3). The first option clears the filter. The chosen option is weight 600 in the menu. With a value chosen the button shows that value in place of its name and gets a black border and weight 600; no chips below the toolbar. The menu closes on choosing and on a click outside. It never leaves the viewport: a menu that would, lines up with the right side of its button (below 768 px the right button of each row, from 768 to 1023 px the last two). At most 360 px high, so the nine options of `Status` fit; a longer menu scrolls.
  - **Status**: only on Orders. Options: `Alle statussen`, `In behandeling`, `In productie`, `Deels verzonden`, `Verzonden`, `Geannuleerd`. (The options `Ter goedkeuring`, `Afgekeurd` and `Verlopen` belong to the club orders, group With clublogin: CLUB-3.)
  - **Status** on Facturen: `Alle statussen` (clears the filter), `Openstaand` (the labels `Open` and `Te laat` together), `Te laat`, `Betaald`, `Creditnota` (FAC-3).
  - **Soort** (Orders) and **Club** (Orders and Facturen): only for a dealer with a linked club, group With clublogin (CLUB-2).
  - **Periode**: on Orders and Facturen. Options: `Alle periodes`, `Laatste 3 maanden`, `Seizoen 26/27`, `Seizoen 25/26`. It filters on the date column of the list. There is no separate Seizoen filter: the seasons are options of Periode.
  - Not present: any filter on Open orderregels.
  - A link to a list (account navigation, account panel, homepage, footer) opens it without filters and with an empty search field, also when a filter was on before. The line above Orders (CLUB-1), the line above Facturen (FAC-2) and the block on the homepage (CLUB-14) set their own filter. The back link on an order keeps the filters and the search, so the dealer returns to the list he came from.
  - Choosing a filter goes back to the first page, and the range text under the list counts what is left: with `Verzonden` `1–25 van 35 orders`, with one order `1–1 van 1 order` (ACC-8). With nothing left the table is hidden, column headings included, and the line `Geen resultaten.` (14 px, #5C5C5C) takes its place.
- **Copy:** `Status`, `Alle statussen`, `In behandeling`, `In productie`, `Deels verzonden`, `Verzonden`, `Geannuleerd`, `Openstaand`, `Te laat`, `Betaald`, `Creditnota`, `Periode`, `Alle periodes`, `Laatste 3 maanden`, `Seizoen 26/27`, `Seizoen 25/26`, `Geen resultaten.`
- **Done when:** Choosing `Verzonden` shows only shipped orders and the button reads `Verzonden` with a black border. Choosing `Alle statussen` restores the list and the button name. A filter that matches nothing shows `Geen resultaten.` After filtering on `Verzonden`, opening another page and clicking `Orders` in the navigation, the full list shows.

#### ACC-7 No Exporteer on the lists
- **Kind:** Change
- **Group:** Launch
- **Was:** A button Exporteer on Orders, Zendingen and Creditnota's without a menu; the handover named csv, Excel and pdf.
- **Becomes:** No list in the account has an `Exporteer` button: not Orders, Conceptorders, Open orderregels or Facturen. Downloading stays on the detail pages (`Acties` on an order and a draft order, `Download pdf` on a credit note) and per invoice with the PDF chip.
- **Done when:** None of the four lists shows an export button, at any width. The downloads on the detail pages and the PDF chips are still there.

#### ACC-8 Pager with a page size, 25 per page
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** Under Orders "1–8 van 38 orders" with Vorige and Volgende; Zendingen had no pager.
- **Becomes:** Under every list (Orders, Conceptorders, Open orderregels, Facturen), from 768 px: on the left the range and total, and next to it (24 px gap) `Toon [25] per pagina` with a select offering 10, 25, 50, 100, default 25; on the right `Vorige` and `Volgende` (36 px high, 8 px gap; disabled: text #B0B0B0, border #E4E4E4). Text 13 px, #5C5C5C; 16 px above the row (18 px from 1340 px). Select: 36 px high, border 1px #C4C4C4, radius 3 px, padding 0 30px 0 10px, own chevron on the right. Below 768 px there is no pager: the list shows ten cards and a button `Toon meer (33 over)` (48 px high, border 1px black, radius 3 px, 14 px weight 600, the count in #5C5C5C weight 500) that adds the next ten and disappears when all are shown. The range text counts the rows that are left after search and filters, so paging also works in a filtered list. `Vorige` is disabled on the first page and `Volgende` on the last; both scroll to the top. Another page size, a filter or a search term goes back to the first page. The prototype does all of this.
- **Copy:** `1–25 van 43 orders`, `26–43 van 43 orders`, `1–25 van 38 orderregels`, `1–25 van 41 documenten`, `1–1 van 1 order`, `1–1 van 1 document`, `Toon`, `per pagina`, `Vorige`, `Volgende`, `Toon meer`, `(33 over)`
- **Done when:** Every list loads 25 rows by default. `Volgende` on Orders shows `26–43 van 43 orders` and is then disabled. Choosing 50 shows 50 rows and the range text follows. With `Verzonden` chosen the total is the number of shipped orders. At 375 px ten cards and `Toon meer` show, and no pager.

#### ACC-9 List inset: 12 px inside the line
- **Kind:** Change
- **Group:** Launch
- **Was:** First and last cell of a table row had the same padding as the other cells (8 px, 12 px from 1340 px).
- **Becomes:** From 768 px the first cell (header and body) has 12 px left padding and the last cell 12 px right padding at every width, so the gray hover surface of a row (#F3F3F3) ends exactly on the ends of the row line and the text sits 12 px inside. Other cell padding unchanged: 11px 8px (768 to 1339 px), 13px 12px (from 1340 px). From 768 to 899 px every other cell edge has 5 px padding instead of 8 px, and the widest lists (Facturen, Mijn klanten) fit next to a 15 px scrollbar.
- **Done when:** At 1024 px the order number starts 12 px right of the left end of the header line. At 768 px with a visible scrollbar no account page scrolls sideways.

#### K12 Column titles and block headings without uppercase
- **Kind:** Change
- **Group:** Launch
- **Was:** Table headers and the headings in the order block and on Mijn gegevens were 11 px, weight 700, uppercase, letter-spacing .07em, #5C5C5C. On the dev site: still 11 px uppercase.
- **Becomes:** The block headings on the order detail (`Factuuradres`, `Afleveradres`, `Ordergegevens`) are 14 px, weight 600, black, no uppercase, letter-spacing 0. The column titles (`th`) of every account list (Orders, Conceptorders, Open orderregels, Facturen, Mijn klanten) are quieter than the filters above them: 13 px, weight 500, `#5C5C5C`, no uppercase, letter-spacing 0, no background. Padding 0 above and 10 px below the text; the line under the titles is 1px `#E4E4E4`, the same as the lines between the rows. Between the toolbar and the table is 28 px at every width. The titles are not links and have no hover. This holds wherever the table shows, so from 768 px; the cards below that have no header.
- **Done when:** No 11 px uppercase gray heading remains on any account page. At 800 px and at 1440 px the column titles of all five lists are 13 px / 500 in `#5C5C5C` on white, 28 px below the toolbar, and the line under them has the same color as the row lines.

#### F2 Headers Stuks and Bedrag right-aligned
- **Kind:** Fix
- **Group:** Launch
- **Was:** In the prototype the headers of right-aligned columns stood left above their numbers. On the dev site: already built correctly, right-aligned.
- **Becomes:** The header of every right-aligned column (`Stuks`, `Bedrag`, `Aantal`, `Stukprijs`) is right-aligned, above its numbers.
- **Done when:** Nothing to change if the dev site is still as seen; check the new lists (Open orderregels, Facturen) too.

#### K14 Status label next to the order title
- **Kind:** Change
- **Group:** Launch
- **Was:** The status next to the title was a dot with 14 px text, weight 600.
- **Becomes:** Next to the order title the label is larger: height 28 px, padding 0 11px, 13 px. It is shifted up 3 px (4 px from 1200 px) so its middle lines up with the capitals of the title. The title has margin 0 inside this row; gap between title and label 12 px (14 px from 768 px, 16 px from 1340 px).
- **Done when:** The label is vertically centred on the capital letters of `ORDER B2B98702` at 375, 1024 and 1440 px.

#### ACC-10 Shipped, not delivered
- **Kind:** Change
- **Group:** Launch
- **Was:** Statuses Geleverd and Deels geleverd; shipments "verstuurd" or "Geleverd 30 aug"; size cells "geleverd".
- **Becomes:** The portal only says when goods left the warehouse. Order status `Verzonden` and `Deels verzonden`; shipment line on the order detail `verzonden 30 aug 2026`; size cell `verzonden`; mobile colour row `verzonden 30 aug`. The words "geleverd" and "verstuurd" are not used for a status anywhere.
- **Copy:** `Verzonden`, `Deels verzonden`, `verzonden 30 aug 2026`, `verzonden`, `verzonden 30 aug`
- **Done when:** A search of the account pages finds no "Geleverd", "geleverd" or "verstuurd".

#### K22-ACC Comma instead of the middle dot on the account pages
- **Kind:** Change
- **Group:** Launch
- **Was:** Enumerations on the account pages were joined with a middle dot.
- **Becomes:** A comma and a space join the parts, in shipment lines, invoice lines, the mobile cards and the track and trace link. The article number and the prices of an order card stand on separate lines (K22-CART).
- **Copy:** `Zending 1, 118 stuks, verzonden 30 aug 2026`, `Zending 2, 24 stuks, verwacht ± week 38`, `RS1016`, `Stukprijs € 7,48`, `Adviesprijs € 19,95`, `Order B2B98702, Jeugd najaar`, `JVGL0612345678, Track & trace`
- **Done when:** No middle dot is used as a separator on any account page.

#### T3-ACC Visible focus on the account search field
- **Kind:** Accessibility
- **Group:** Launch
- **Was:** The search field on the account pages removed the outline of its input and showed nothing on focus.
- **Becomes:** When the input has focus the whole field (the bordered box with the magnifier) shows an outline of 2px solid #121212 with 2 px offset.
- **Done when:** Tabbing into the search field of each list shows the black outline around the field.

#### ACC-11 Account pages keep their amounts with Prijzen verbergen on
- **Kind:** Worked out
- **Group:** Launch
- **Was:** The switch Prijzen verbergen existed without any effect.
- **Becomes:** The switch hides purchase prices in the catalogue, product page, cart and minicart only. Orders, order detail, Open orderregels, Facturen and the credit note keep showing all prices and amounts.
- **Done when:** With the switch on, the order detail still shows the piece price, the amounts per colour and the cost summary.

#### ACC-12 Orders, Open orderregels and Facturen without anything to show
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Not described. `Geen resultaten.` only fits after a search or a filter.
- **Becomes:** When the customer has no orders, no open order lines or no invoices at all, that page shows only its title and one line, as CONCEPT-6: 8 px below the title, 14 px, line-height 1.6, `#5C5C5C`. The line above the list, the toolbar, the table with its headings, the cards and the pager are not shown. The pages stay in the navigation. A customer whose orders have all shipped sees the line on Open orderregels too. A search or filter without a match keeps the toolbar and its own text (ACC-6, OR-1).
- **Copy:** `Je hebt nog geen orders.`, `Je hebt geen open orderregels.`, `Je hebt nog geen facturen.`
- **Data:** Whether the customer has any order, open order line or invoice, apart from search and filters.
- **Done when:** A new customer sees a title and one line on each of the three pages. An existing customer who searches for something that does not exist still sees the search field, with `Geen resultaten.` or `Geen orderregels gevonden.`

#### ACC-13 Text in a row can be selected with the mouse
- **Kind:** Worked out
- **Group:** Launch
- **Was:** The whole row opens the order. Dragging over an order number to copy it opened the order as well.
- **Becomes:** The whole row stays clickable, on all five account lists. When the mouse moved more than 5 px sideways between pressing and releasing, it counts as selecting text: the row does not open and the selection stays, ready to copy. Up to 5 px it is a click. A click on text that is still selected opens the row. The button `Acties` keeps working as before. The text of a row is not wrapped in a link, because the browser then drags the link instead of selecting the text; if the row needs a link, for the keyboard or a new tab, it sits on the arrow. Nothing changes for the cards below 768 px.
- **Done when:** Dragging over `B2B98871` selects the number and the list stays open; a click anywhere on that row opens the order. The same works for the name of a draft order and the number of an invoice.

### Orders (prototype screen: `account`)

#### ORD-1 Columns of the order list
- **Kind:** Change
- **Group:** Launch
- **Was:** Columns Order, Datum, Referentie, Status, Stuks, Bedrag, arrow.
- **Becomes:** The order number starts with `B2B` for an order of type Voorraad and with `VO` for an order of type Productie, directly followed by the digits: `B2B98702`, `VO97980`. The order type decides, not who ordered. Shopify gives the number at the moment the order is placed; for a club order that is when the club sends it. It never changes after that. The number is the same everywhere it stands: Orders, order detail, Open orderregels, Facturen, credit notes, notices, dialogs, downloads and e-mails. Search finds an order by the full number and by the digits alone.

  Columns from 768 px: `Order` (number, weight 600), `Datum`, `Referentie` (the dealer's own text; without a reference the cell is empty, no dash; long text wraps; 34% of the table from 1340 px), `Status` (label, see K13), `Stuks` (right), `Bedrag` (right, weight 600, the order total excl. btw: the same figure as under the title of the order detail), arrow. No column for the order type: it stands on the order detail, in the heading `Artikelen (Voorraad)` (OD-6). The whole row opens the order detail. No invoice column. A dealer with a linked club also has the column `Club` (CLUB-3).
- **Copy:** `Order`, `B2B98702`, `VO97980`, `Datum`, `Referentie`, `Status`, `Stuks`, `Bedrag`
- **Done when:** Every order of type Productie has a number with `VO`, every other order one with `B2B`; searching `97980` and `VO97980` both find the order. The list has no column `Ordertype`. The order B2B98588 has an empty cell `Referentie`. The amount in the row equals `Totaal excl. btw` on the order detail.

#### ORD-2 No switch Nalevering
- **Kind:** Change
- **Group:** Launch
- **Was:** A switch Nalevering with a counter in the toolbar showed only orders with sizes still to come.
- **Becomes:** The switch is removed. The toolbar of Orders is: search, `Status`, `Periode`. Lines still to be delivered have their own page, Open orderregels.
- **Done when:** No Nalevering control on Orders; links that opened Orders with that switch on now open Open orderregels.

#### ORD-3 Search placeholder on Orders
- **Kind:** Change
- **Group:** Launch
- **Was:** "Zoek op order, factuur, referentie of product".
- **Becomes:** The field searches order number, reference and product; not invoices.
- **Copy:** `Zoek op order, referentie of product`
- **Done when:** The placeholder reads exactly this and fits in the 320 px field without being cut off.

#### ORD-4 Order card on mobile
- **Kind:** Change
- **Group:** Launch
- **Was:** The card showed "Order B2B98811" with the date below it, amount on the right, reference, status with dot and pieces.
- **Becomes:** Below 768 px each order is a card (border 1px #E4E4E4, radius 5 px, padding 12px 14px, 8 px between cards): first line `Order B2B98702` (15 px, 700) with the amount on the right (15 px, 800); below the number the date `27 aug 2026` (12 px, #5C5C5C), without the order type; then the reference (14 px; without a reference this line is left out); last line the status label, `142 stuks` (13 px, #5C5C5C) and the arrow on the right. The whole card opens the order detail.
- **Copy:** `Order B2B98702`, `27 aug 2026`, `142 stuks`
- **Done when:** At 375 px each card shows only the date under the order number; for a club order the club name follows it (CLUB-3).

### Order detail (prototype screens: `order`, `orderbeh`, `orderprod`, `orderz1`, `ordergel`, `orderann`)

#### OD-1 Amount and pieces under the title
- **Kind:** Change
- **Group:** Launch
- **Was:** Nothing under the title; the total stood only in the cost summary, incl. btw.
- **Becomes:** Directly under the title row (6 px), one line of 14 px: the order total in bold, `excl. btw` in normal weight, then about 10 px space and the number of pieces in bold. No comma in between. `1 stuk` for one. The same line stands on a draft order, a club order and a credit note.
- **Copy:** `€ 760,31 excl. btw 142 stuks`
- **Done when:** The line under the title shows the same amount as `Totaal excl. btw` and the same number as `Totaal aantal` at the bottom, and as the columns Bedrag and Stuks in Orders.

#### OD-2 Buttons: Acties and Opnieuw in winkelwagen
- **Kind:** Change
- **Group:** Launch
- **Was:** Two white buttons: "Exporteren" (csv, pdf, EAN list, product photos) and "Opnieuw bestellen", which went straight to the cart.
- **Becomes:** Two buttons, in this order: `Acties` (white, border 1px #C4C4C4, weight 600, chevron) and the primary button `Opnieuw in winkelwagen` (background and border #121212, white text, weight 600, repeat icon 14 px in front; hover #33373A). `Acties` opens a menu with `Download pdf`, `Download csv`, `Download afbeeldingen` (menu style as in ACC-6). `Opnieuw in winkelwagen` opens its dialog (ORDER-1). Both buttons show on every status. There is no button to cancel an order: an order is processed at once. A dealer who wants to cancel contacts Robey, and Robey cancels the order in its back office. The status is then `Geannuleerd` everywhere the order stands. Placement: from 1340 px right of the title, 44 px high, padding 0 18px, 14 px, gap 10 px, menu right-aligned; 768 to 1339 px on their own row under the title and amount, 36 px high, menu left-aligned; below 768 px one row, 44 px high, menu left-aligned.
- **Copy:** `Acties`, `Download pdf`, `Download csv`, `Download afbeeldingen`, `Opnieuw in winkelwagen`
- **Data:** The order pdf is the record of the whole order, also before anything is sent: title `Order B2B98702`, order date, reference, addresses, all articles with sizes and quantities, prices and the cost summary excl. btw, and the line `Dit is geen factuur.` under the title. No invoice number, due date, btw or payment details: those are only on the invoice, which covers one shipment.
- **Done when:** There is exactly one black button on the page. The three downloads deliver the order as pdf, as csv and the product images of the ordered articles. The order pdf cannot be mistaken for an invoice.

#### OD-3 Block with Ordergegevens, Factuuradres and Afleveradres
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** A gray block of six cells in three equal columns: Referentie, Besteld (date, by whom), Klantnummer, Factuuradres, Afleveradres, Betaling with due date; addresses on two lines.
- **Becomes:** One gray block (background #F3F3F3, radius 10 px; padding `18px 32px 22px 20px` from 768 px, `20px 48px 24px 22px` from 1340 px; 34 px below it from 1340 px) with three blocks side by side from 768 px. Grid columns `minmax(max-content,3fr) minmax(0,2fr) minmax(0,3fr)`, column gap 48 px. The data block comes first, also in the HTML; below 768 px it stands at the top. Long words such as an e-mail address break inside their column (`overflow-wrap:anywhere`).
  1. `Ordergegevens`: a heading, and under it a short list in two columns (label column as wide as the longest label, 14 px gap, then the value): `Ordernummer`, `Referentie` (the row is left out when there is no reference), `Club` (the club of the order; only for a dealer with a linked club, and left out when the order has no club), `Klantnummer`, `Orderdatum`, in this order. An order from the Clublogin portal has the block `Club` instead of the row (CLUB-6). Labels and values have the same weight (400) and the same black; no gray labels.
  2. `Factuuradres`: legal company name, contact name, street and number, postcode and city, country; one per line.
  3. `Afleveradres`: same five lines.
  Block headings: 14 px, weight 600, black, 3 px above the content. Text 13 px (768 to 1339 px) or 14 px (from 1340 px and below 768 px), line-height 1.5. Below 768 px the three blocks stack, padding `14px 16px 6px`, 12 px between blocks. Not shown: payment term, due date, ordered by, order type, total.
- **Copy:** `Ordergegevens`, `Ordernummer`, `Referentie`, `Club`, `Klantnummer`, `Orderdatum`, `Factuuradres`, `Afleveradres`, `Nederland`
- **Data:** Contact name and country per address. The club of the order, when it has one.
- **Done when:** B2B98702 has the row `Club` with `SV Hooglanderveen` under `Referentie`; B2B98588 has neither row. On every order Ordergegevens is the first block, at 1440 px in the left column and at 375 px at the top. No row for Betaling or "door".

#### OD-4 Zendingen block: wording
- **Kind:** Change
- **Group:** Launch
- **Was:** Same rows, with the word "verstuurd" for a sent shipment and the parts of each line joined by a middle dot.
- **Becomes:** Layout unchanged (one white row per shipment, border 1px #E4E4E4, radius 5 px, status dot left, link right). Text: a sent shipment has a green dot (#379552), the line `Zending 1, 118 stuks, verzonden 30 aug 2026` (14 px, 600), below it the articles and the carrier (12 px, #5C5C5C), and on the right the link `Track & trace`, from 1340 px preceded by the tracking number and a comma. A shipment that does not exist yet has an orange dot (#DE6A12), the line `Zending 2, 24 stuks, verwacht ± week 38`, below it the articles and `nalevering, geen actie nodig`, and on the right the gray text `Track & trace volgt` instead of a link. No info line above or below the block.
  - **One shipment (the usual case):** one row without a number: `142 stuks, verzonden 3 jul 2026`, below it `Alle artikelen, DHL`. The numbers appear as soon as an order has more than one row, including a row for what still follows.
  - **Nothing to show yet:** no block and no heading. The status decides: the block is there on `In productie`, `Deels verzonden` and `Verzonden`. An order with status `In behandeling` never has it, also when its expected week is known; that week stands on Open orderregels (OR-1).
  - **In production, nothing sent yet:** one row with a blue dot (#0D4AB3, the colour of Productie), the line `142 stuks, verwacht ± week 42`, below it `Alle artikelen, in productie`, on the right the gray `Track & trace volgt`.
- **Copy:** `Zendingen`, `Zending 1, 118 stuks, verzonden 30 aug 2026`, `Zending 2, 24 stuks, verwacht ± week 38`, `nalevering, geen actie nodig`, `Track & trace`, `Track & trace volgt`, `142 stuks, verzonden 3 jul 2026`, `Alle artikelen, DHL`, `142 stuks, verwacht ± week 42`, `Alle artikelen, in productie`
- **Data:** The expected week of a production order.
- **Done when:** A partly shipped order shows one row per sent shipment and one row for what still follows. An order sent in one shipment shows one row with all its pieces and without "Zending 1". An order in productie shows one row with the expected week and no link. An order in behandeling shows no Zendingen heading.

#### OD-5 Facturen block: payment status per invoice
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** Per invoice number, date, shipment, amount and a PDF chip, with an explanation line under the heading; the invoice that still follows also had a PDF chip.
- **Becomes:** No explanation line. A card (border 1px #E4E4E4, radius 5 px, padding 2px 18px; 2px 14px below 768 px) with one row per invoice, rows separated by a 1px #E4E4E4 line, row padding 12px 0. From 768 px a grid with columns 96px, 104px, flexible, 96px, 96px, 64px and 14 px gap: invoice number (600), date (13 px, #5C5C5C), description `Zending 1, 118 stuks` (13 px, #5C5C5C), payment status label right-aligned (`Open` yellow, `Te laat` red, `Betaald` green; same as on Facturen), amount (600, right), PDF chip (11 px, 700, border 1px #C4C4C4, radius 3 px, padding 3px 7px, download icon). Below 768 px three lines: number and amount; date and PDF chip; description and status. Only issued invoices are listed. An invoice is added once its shipment has left; until then there is no row for it, and without any invoice there is no block and no heading.
  - **One shipment:** one row for all pieces, with the description `142 stuks` (no shipment number, as in OD-4). The amount equals `Totaal excl. btw` of the order.
  - **Partly sent:** only the invoice of what was sent. That amount is lower than the order total; the row `Zending 2` with its expected week in Zendingen says what still comes.
- **Copy:** `Facturen`, `Zending 1, 118 stuks`, `Zending 2, 24 stuks`, `Open`, `Te laat`, `Betaald`, `PDF`, `€ 617,85`, `€ 142,46` (invoice amounts after the additional discount; together the order total once everything is sent), `142 stuks`, `€ 760,31`
- **Data:** Payment status per invoice from the ERP (same source as the Facturen page).
- **Done when:** Each issued invoice shows the same status as on the Facturen page. Every row has a number, a date, a status label and a PDF chip. An order in behandeling or in productie shows no Facturen heading. An order with one shipment shows one invoice, for all pieces and the full order total.

#### OD-6 Artikelen heading with the order type
- **Kind:** Change
- **Group:** Launch
- **Was:** Heading "Artikelen" with an explanation line below it; the order type was not shown.
- **Becomes:** The heading reads `Artikelen (Voorraad)` or `Artikelen (Productie)`: the order type in parentheses, in the same size and weight as the heading. No order-type label and no piece count here (the pieces stand under the title, OD-1). No explanation line under the heading. On a credit note the heading is `Artikelen`.
- **Copy:** `Artikelen (Voorraad)`, `Artikelen (Productie)`, `Artikelen`
- **Done when:** The heading names the order type of the order and no order detail has an order-type label.

#### K1-ORDER Piece count in the article header
- **Kind:** Change
- **Group:** Launch
- **Was:** The header of an article card on the order detail read "Aantal: 118".
- **Becomes:** `118 stuks` in bold 12 px; `1 stuk` for one. Same on the credit note.
- **Copy:** `118 stuks`, `1 stuk` (the singular is not on the example order; the cart uses the same rule)
- **Done when:** No "Aantal:" in the header of an article card on the order detail.

#### K2 Same space under Zendingen, Facturen and Artikelen
- **Kind:** Change
- **Group:** Launch
- **Was:** 2 px (4 px from 1340 px) between the heading Artikelen and the first card; 4 px under Facturen plus the explanation line.
- **Becomes:** Under each of the three section headings (18 px, weight 700) the same space as under Zendingen: 10 px, and 12 px from 1340 px. The first article card has no extra top margin. Without a Facturen block the space between Zendingen and Artikelen is the same as under Facturen: 34 px from 1340 px.
- **Done when:** The distance from each heading to its first row or card is 10 px at 1024 px and 12 px at 1440 px.

#### OD-7 Info symbol in each size header
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** The size cells on the order detail had no info symbol.
- **Becomes:** In the header of every size cell the size stands left and the info symbol (12 px icon) right. The symbol is a button with a click area of 44 × 44 px (anchored 7 px above and 7 px right of the icon, also in a cell without a status line) that does not cover the quantity or the next cell. It opens the size panel of the product page for that colour and size: title `302 Royal Blue, 140`, the row `Nu beschikbaar` with the stock dot and `N stuks`, the row `Beschikbaar vanaf` with the incoming deliveries (date, running total, `(+N)`) when there are any, and the row `EAN` with the number and the link `Kopieer`. On an order of type Productie it has only the title and the row `EAN`, without `Levertijd`. The panel shows the stock of now, not of the order date. It opens above the cell with a caret (below when there is no room), is at most 420 px wide, and closes on Esc, on a click outside and on scroll. Also on the credit note.
- **Copy:** `Nu beschikbaar`, `Beschikbaar vanaf`, `EAN`, `Kopieer`; aria-label `Voorraad en EAN van Crossbar Shirt, 100 White, maat S` (article, colour code and colour, size), for Productie `EAN van Crossbar Shirt, 100 White, maat S`
- **Done when:** Every size cell on the order detail has the symbol, and it opens the panel with current stock and EAN for that size, or only the EAN for Productie.

#### OD-8 Cost summary excl. btw
- **Kind:** Change
- **Group:** Launch
- **Was:** Groups Subtotaal and Btw 21%, Verzendkosten, Totaal stuks and Totaal (incl. btw), in a box with a dark top border.
- **Becomes:** The cost summary has the form of the cart's cost bar, without a button and not sticky: a white card with border 1px #E4E4E4, radius 10 px, padding 20px 24px, 28 px above it. The blocks of the cart (K5), on one row from 768 px: `Totaal aantal` (`142`), `Subtotaal` (the article lines at their stukprijs, so the article cards add up to it), `Aanvullende korting (30%)` as a negative amount, `Verzendkosten` (`Gratis` when free), a vertical line of 1px #C4C4C4, and `Totaal excl. btw`. Labels 13 px #5C5C5C; amounts 18 px weight 600, tabular figures; the total 24 px weight 800. No btw line. Below 768 px a list with the label left and the amount right, and a 1px #C4C4C4 line above the total (label 15 px 600 black, amount 18 px 800); the card is then a gray block, as in the cart (K5): background `#F3F3F3`, no border, padding 14px 16px 16px. The heading `Kostenoverzicht` is only there for screen readers.
- **Copy:** `Kostenoverzicht`, `Totaal aantal`, `142`, `Subtotaal`, `€ 1.086,16`, `Aanvullende korting (30%)`, `− € 325,85`, `Verzendkosten`, `Gratis`, `Totaal excl. btw`, `€ 760,31`
- **Done when:** No amount incl. btw appears on the order detail. Subtotaal minus the discount plus shipping equals `Totaal excl. btw`, which equals the amount under the title and the amount in the Orders list. Once everything is shipped it also equals the invoices of the order added up (OD-5).

#### OD-9 What each status shows
- **Kind:** Worked out
- **Group:** Launch
- **Was:** One order detail was designed, for a partly delivered order; every order opened it.
- **Becomes:** Every order opens its own detail. Title, status label, amount, buttons, the three-column block, Artikelen and the cost summary are the same for every status. What differs:
  - `In behandeling`, `Geannuleerd`: no Zendingen block and no Facturen block. A production order is also in behandeling first, until production starts.
  - `In productie`: Zendingen with one row, the expected week (OD-4). No Facturen block.
  - On every status: the quantity in a size cell stands on gray (`#E4E4E4`); white is only used for a size cell you can fill in (product page and cart). Sizes that follow keep the orange tint. The same on a draft order, a club order and a credit note.
  - On every status: the 2 px line above the quantity has the colour of the order type, as on the product page: green #379552 for Voorraad, blue #0D4AB3 for Productie, orange #DE6A12 for a size that follows. Gray #C4C4C4 only when nothing is delivered: a cancelled order, a rejected or expired club order and a credit note. The line says nothing about the status; `verzonden` and `volgt` do that in words.
  - `In behandeling`, `In productie` and `Geannuleerd`: size cells show no delivery status and have no status line: the cell is the size and the quantity. The head is then as high as the quantity: 44 px, from 1340 px 45 px, with size and symbol at the top, where they stand in a cell with a status line; the cell is 90 px high at 1440 px, a cell with a status line 97 px. The same on a draft order, a club order and a credit note; a draft order has no info symbol. Rule: a size cell has the status line only when a cell in its colour row has a status text. On mobile the colour rows have no status line and plain chips.
  - `Deels verzonden`: Zendingen with the sent shipments and one row for what follows (OD-4); Facturen with the issued invoices only (OD-5). Size cells: shipped sizes say `verzonden` and keep the line in the colour of the order type (green for Voorraad, blue for Productie); sizes that follow say `volgt ± wk 38` in orange with an orange line (#DE6A12) and tint (#FCE9D9). On mobile the colour row says `verzonden 30 aug` (green) or `volgt nog` (orange), and the chips of sizes that follow have the orange tint.
  - `Verzonden`: usually one shipment and one invoice (screen `orderz1`); an order sent in parts has a numbered row per shipment and per invoice (screen `ordergel`). Every shipment has track and trace; every invoice with status and PDF; all size cells say `verzonden`, with the line in the colour of the order type.
  The heading Artikelen names the order type (OD-6).
- **Copy:** `verzonden`, `volgt ± wk 38`, `verzonden 30 aug`, `volgt nog`
- **Done when:** An order in behandeling and a cancelled order show no Zendingen or Facturen heading; an order in productie shows Zendingen only. None of the three has an empty line in its size cells. An order in behandeling has green lines when it comes from stock (club order B2B98871) and blue ones when it is a production order (VO98811), an order in productie blue ones, a cancelled order gray ones. No size cell outside the product page and the cart has a white quantity. A shipped order shows no orange anywhere.

### Open orderregels (prototype screen: `orderregels`)

#### OR-1 Page Open orderregels
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** No such page; lines still to be delivered were reached through the switch Nalevering on Orders and the order detail.
- **Becomes:** A page in the account navigation after Conceptorders. One row per size that has not shipped yet, the newest order first and within an order in the order of its articles, colours and sizes. The rows come from every order with status `In behandeling`, `In productie` or `Deels verzonden` (there only the sizes that still have to come), approved club orders included. Orders with status `Ter goedkeuring`, `Afgekeurd`, `Verlopen`, `Verzonden` or `Geannuleerd` have no rows here. Columns: `Order` (weight 600), `Referentie`, `Artikelnr.`, `Artikel` (the wide column), `Kleur` (code and name, `302 Royal Blue`), `Maat`, `Aantal` (right), `Stukprijs` (right), `Verwacht` (`± week 38` or a date such as `12 okt 2026`, or `–` when no date is known yet; never wraps), arrow. From 768 to 1339 px without Referentie and Stukprijs. A row opens the order detail of that order. Below 768 px cards: `Crossbar Short, maat 116` with `2 stuks` on the right (`1 stuk` for one), below it `RS2008, 302 Royal Blue`, then `Order B2B98702, Jeugd najaar`, then `Verwacht ± week 38` and the arrow. Without a reference the cell `Referentie` is empty and the card shows only `Order B2B98702`. Not on this page: copy, column visibility, customer number and customer name.
- **Copy:** `Open orderregels`, `Order`, `Referentie`, `Artikelnr.`, `Artikel`, `Kleur`, `Maat`, `Aantal`, `Stukprijs`, `Verwacht`, `± week 38`, `Crossbar Short, maat 116`, `2 stuks`, `Verwacht ± week 38`
- **Data:** Per open order line: order, reference, article number, article, colour, size, quantity, piece price and the expected week or date.
- **Done when:** An order with five sizes still to come adds five rows. After a club order is approved its sizes are in the list; while it waits they are not. The number of rows equals the count in the homepage block `38 open orderregels`, which links to this page.

#### OR-2 Toolbar and empty search on Open orderregels
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** Not present.
- **Becomes:** Toolbar with only the search field; no Status and no Periode. Search filters the rows as you type. When nothing matches, the table is hidden and the line `Geen orderregels gevonden.` (14 px, #5C5C5C) shows. Pager as in ACC-8.
- **Copy:** `Zoek op order, referentie of artikel`, `Geen orderregels gevonden.`
- **Done when:** Searching an article name leaves only its lines; a term without a match shows the empty line.

### Zendingen

#### ZEN-1 No page Zendingen
- **Kind:** Change
- **Group:** Launch
- **Was:** A page Zendingen with one row per shipment (Zending, Verzonden, Order, Referentie, Stuks, Track & trace, Status), linked from the tab row, the side navigation, the account panel and the footer.
- **Becomes:** The page is removed, with every link to it. The shipments of an order stay on the order detail, in the block Zendingen with track and trace (OD-4).
- **Done when:** No link in the portal opens a page Zendingen, and the order detail still shows its shipments.

### Facturen (prototype screen: `facturen`)

#### FAC-1 Page Facturen
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** No such page; invoices were only on the order detail and found through the search on Orders en facturen. Credit notes had a page of their own.
- **Becomes:** A page in the account navigation after Open orderregels, with the invoices and the credit notes (CN-1) in one list, newest first. Toolbar: search, `Status` (FAC-3), `Club` (only with a linked club, CLUB-2), `Periode` (on the date). Columns: `Nummer` (weight 600), `Datum`, `Club` (the club of the order, only with a linked club, CLUB-3), `Order` (order number in 600, with the reference small below it, 11 px #5C5C5C; nothing below when there is no reference), `Stuks` (right), `Bedrag` (right, weight 600, excl. btw, as on Orders), `Vervaldatum`, `Status` (label `Open` yellow, `Te laat` red, `Betaald` green; without the number of days), `PDF` (PDF chip that downloads the invoice), arrow. From 768 to 1339 px without Stuks and PDF. A row opens the order detail of that order. Below 768 px cards: invoice number (15 px, 700) with the date below it and the amount on the right; `Order B2B98702, Jeugd najaar`, without a reference only `Order B2B98588`; the status label with `Vervalt 29 sep 2026` and the arrow. Pager as in ACC-8.
- **Copy:** `Facturen`, `Zoek op nummer, order of referentie`, `Nummer`, `Datum`, `Order`, `Stuks`, `Bedrag`, `Vervaldatum`, `Status`, `PDF`, `Open`, `Te laat`, `Betaald`, `Vervalt 29 sep 2026`
- **Data:** Per invoice: number, date, order and reference, pieces, amount excl. btw, due date and payment status (open, overdue, paid) from the ERP, and the PDF.
- **Done when:** Every invoice of the dealer is listed with a due date and one of the three statuses. Clicking a row opens the order; clicking the PDF chip downloads the PDF without opening the order.

#### FAC-2 Strip with the outstanding amount
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** Not present.
- **Becomes:** Between the page title and the toolbar one line: a yellow dot (9 px, #C99A00), then the total of all invoices that are not paid in bold with the word `openstaand`, then the number of those invoices and how many of them are overdue. The part about overdue invoices is left out when there are none; without an unpaid invoice there is no line. Text 12 px (13 px from 768 px), #5C5C5C, 9 px between dot and text; 12 px above the line, and from 1340 px margin -6px 0 16px. The text is a button in the form of a link: no line under it, underlined (offset 2 px) on hover, in the same colour, focus outline 2 px `#121212` with offset 2 px, hit area at least 44 px high. It sets the filter `Status` to `Openstaand` (FAC-3) and clears the search field and the filters `Club` and `Periode`.
- **Copy:** `€ 1.600,04 openstaand` `in 3 facturen, waarvan 1 te laat`; `in 3 facturen` when none is overdue; `in 1 factuur`, or `in 1 factuur, te laat`, for one
- **Done when:** The amount equals the sum of the rows with status Open or Te laat, and the two counts match the list. With a search term and a chosen period, a click on the line empties both and shows exactly the unpaid invoices: 3 in the prototype, one of them `Te laat`.

#### FAC-3 Filter Status on Facturen
- **Kind:** Change
- **Group:** Launch
- **Was:** Not present.
- **Becomes:** One filter `Status` in the form of ACC-6, first after the search field, with five options: `Alle statussen` (clears the filter), `Openstaand` (every invoice that is not paid: the labels `Open` and `Te laat`), `Te laat`, `Betaald` and `Creditnota`. It combines with search, `Club` and `Periode`. There is no separate switch for unpaid invoices and no counter in the toolbar; the line of FAC-2 gives the number, and `Openstaand` shows exactly those invoices. A click on that line chooses `Openstaand`.
- **Copy:** `Status`, `Alle statussen`, `Openstaand`, `Te laat`, `Betaald`, `Creditnota`
- **Done when:** `Openstaand` leaves as many rows as the number in the line above the toolbar (3 in the prototype), `Te laat` only the overdue ones, `Creditnota` only credit notes.

### Credit notes (prototype screens: `facturen`, `creditnota`)

#### CN-1 Credit notes in the list Facturen
- **Kind:** Change
- **Group:** Launch
- **Was:** A page Creditnota's with the columns Creditnotanr., Datum, Reden, Order, Stuks, Bedrag, Status (Te verrekenen, Verrekend, Uitbetaald), PDF; a strip "1 creditnota nog te verrekenen"; a Status filter; rows that opened nothing.
- **Becomes:** There is no page Creditnota's and no link to one. Every credit note is a row in the list of Facturen (FAC-1), in date order between the invoices. Three differences with an invoice row: `Bedrag` is negative, with a minus sign and a space in front (`− € 62,83`); `Vervaldatum` is `–`; `Status` shows the gray label `Creditnota` (background `#DCDCDC`, text `#333333`). `Stuks` is `–` when the credit note has no pieces. Reference and club are those of the order it belongs to, as on an invoice row: the club stands in the column `Club` and on the mobile card after the date (CLUB-3). No reason and no settlement status. A row opens the credit note (CN-2). On the mobile card the label `Creditnota` stands where an invoice has its status, followed by `12 stuks`, or `Prijscorrectie` without pieces. The strip with the outstanding amount (FAC-2) counts invoices only.
- **Copy:** `Creditnota`, `− € 62,83`, `12 stuks`, `Prijscorrectie`
- **Data:** The order (with its reference and club) that a credit note belongs to.
- **Done when:** `Status` on `Creditnota` leaves only rows with a negative amount and the label `Creditnota`, and every one of them opens its credit note. No link in the portal opens a page Creditnota's.

#### CN-2 Credit note detail page
- **Kind:** Worked out
- **Group:** Launch
- **Was:** A credit note row did not open anything.
- **Becomes:** A page in the layout of the order detail. Breadcrumb `Home / Account / Creditnota`; back link `Facturen`; side navigation with Facturen active. Title `Creditnota 26014418`, no status label. Under the title amount and pieces as on an order (OD-1): `− € 62,83 excl. btw 12 stuks`. One white button `Download pdf` with a download icon after the text (placement and sizes as the buttons in OD-2); no Acties menu and no black button. The gray block of OD-3 with two blocks: `Creditnotagegevens` in the first column, with the list `Creditnotanummer`, `Datum`, `Order`, `Referentie` (left out when there is none), `Club` (the club of the order, under the rule of OD-3), `Klantnummer`, and `Factuuradres` in the second; the third column stays empty. Then the heading `Artikelen`, without an order type, and the credited articles as on the order detail: article header with `12 stuks` and the amount, per colour the size cells with the info symbol (OD-7), without a status line and with the gray line (OD-9): a credit note has no delivery status. Pieces are positive; every amount carries the minus. No Zendingen and no Facturen block. Cost summary in the form of OD-8 with four blocks: `Totaal aantal` (`12`), `Subtotaal` (the article lines at their stukprijs, negative), `Aanvullende korting (30%)` (positive: the discount on what is credited), and after the vertical line `Totaal excl. btw` (negative). From 768 px the grid of a four-block summary: `auto minmax(24px, 2fr) auto minmax(24px, 2fr) auto minmax(12px, 1fr) 1px minmax(12px, 1fr) auto`. No Verzendkosten and no btw line.
- **Copy:** `Creditnota 26014418`, `− € 62,83 excl. btw 12 stuks`, `Download pdf`, `Creditnotagegevens`, `Creditnotanummer`, `Datum`, `Order`, `Referentie`, `Club`, `Klantnummer`, `Factuuradres`, `Artikelen`, `12 stuks`, `− € 89,76`, `Totaal aantal`, `12`, `Subtotaal`, `Aanvullende korting (30%)`, `+ € 26,93`, `Totaal excl. btw`, `− € 62,83`
- **Data:** The lines of a credit note per article, colour and size, with quantity and price.
- **Done when:** The amount under the title equals `Totaal excl. btw` and the amount in the list. Credit note 26014418 has the row `Club` with `SV Hooglanderveen`, as its order B2B97812. The page has a working pdf download.

### Mijn gegevens (prototype screen: `gegevens`)

#### MG-1 Three blocks as short lists
- **Kind:** As in current B2B
- **Group:** Launch
- **Was:** Five cards (Account, Contactpersoon, Adressen, Inloggen, Voorkeuren) with definition lists in three columns and uppercase gray headings.
- **Becomes:** Three cards under each other, full width (border 1px #E4E4E4; radius 10 px from 768 px, 5 px below; padding 20px 22px 22px and 16 px between cards from 1340 px, 16px 18px from 768 px, 14px below). Card heading 15 px weight 700 (16 px from 1340 px), without a link or button. In each card a list of label and value on one line: label column fixed at 160 px (120 px below 768 px), 24 px gap, 6 px between rows; label 14 px weight 400 #5C5C5C; value 14 px black, line-height 1.45 (1.55 from 1340 px), long values wrap.
  1. `Bedrijf`: `Klantnummer`, `Naam` (legal company name), `Contactpersoon`, `E-mail`, `Telefoon`, `Btw-nummer`, `Betaalconditie`.
  2. `Adressen`: `Factuuradres` and `Afleveradres`, one of each; each value is company name, street and number, postcode and city, country, one per line. No tag `Standaard`. 10 px extra between the two.
  3. `Accountmanager`: `Naam`, `E-mail`, `Telefoon`.
  Removed: the cards Inloggen and Voorkeuren, the KvK number, and the account manager inside the first card.
- **Copy:** `Mijn gegevens`, `Bedrijf`, `Klantnummer`, `Naam`, `Contactpersoon`, `E-mail`, `Telefoon`, `Btw-nummer`, `Betaalconditie`, `Adressen`, `Factuuradres`, `Afleveradres`, `Accountmanager`
- **Data:** Phone number and e-mail of the account manager; contact person, phone and payment term of the company.
- **Done when:** The page shows exactly these three cards, and all labels in a card start at the same x-position with the values 160 px + 24 px further.

#### MG-2 Mijn gegevens is read-only
- **Kind:** Change
- **Group:** Launch
- **Was:** A button "Verzoek tot wijziging" top-right of the page, and "Wijzigen" links on some cards.
- **Becomes:** The page only shows data. No button next to the page title and no link in or next to a card: no `Verzoek tot wijziging`, `Wijziging aanvragen`, `Wijzigen` or `Adres toevoegen`. Company data, addresses and contact persons come from Salesforce and cannot be changed in the portal or in Shopify. A dealer who sees a mistake contacts the account manager, whose name, e-mail and phone number are in the third card.
- **Done when:** Mijn gegevens has no link or button of its own inside the page content.

#### MG-3 Klantnummer instead of Accountnummer
- **Kind:** Change
- **Group:** Launch
- **Was:** "Accountnummer" on Mijn gegevens and "Accountnr." elsewhere.
- **Becomes:** The number is called `Klantnummer` on Mijn gegevens, the order detail and the credit note, and `Klantnr.` where it is abbreviated.
- **Copy:** `Klantnummer`, `Klantnr.`
- **Done when:** "Accountnummer" and "Accountnr." appear nowhere in the portal.

#### MG-4 One billing and one delivery address
- **Kind:** Change
- **Group:** Launch
- **Was:** On the dev site the card Adressen shows Factuuradres and Afleveradres with a tag Standaard, and "Adres toevoegen" opens the page /account/addresses with a form. That page reads "Je hebt nog geen adressen opgeslagen" while Mijn gegevens shows two.
- **Becomes:** A company location in Shopify holds one billing address and one shipping address. The card Adressen and the checkout show those two and no others. There is no list of delivery addresses: the page /account/addresses, its form, `Adres toevoegen` and the tag Standaard are gone. A delivery to another address is entered per order in the checkout, with the Shopify setting "Allow customers to ship to any one-time address"; that address is not saved.
- **Data:** Both addresses of the company location, as sent by Salesforce. The agency confirms: whether the one-time address is on, and how a dealer with more than one location chooses between them.
- **Done when:** The card Adressen and the checkout show the same two addresses. An order can be sent to another address, and that address is not in the portal afterwards. No link opens /account/addresses.

## Sales agents: Mijn klanten

**In short.** A sales agent logs in on their own account and lands on Mijn klanten. Choosing a customer there switches the whole portal to that customer, and the header shows whose account is active. The own account is always at the top of the list, so a sales agent can also order for themselves.

The screen `accounts` opens the prototype as a sales agent; every other screen opens as a dealer.

Three things exist only for a sales agent (an internal user who orders or prepares a draft order on behalf of a
customer): the page Mijn klanten, switching to another customer and an account of his own. A dealer never sees them. Two things a sales agent cannot do for a customer: approve or reject a club order
(CLUB-9, CLUB-10) and open the page Clubinstellingen, where a dealer sets the print prices (CLUB-13). He does see the club orders themselves, with the print and its amounts (CLUB-7). New customers are not
registered in the portal: they are created in Salesforce, which sends them to Shopify.

### Sales-only elements (all screens)

#### SALES-1 Sales-only links, hidden for dealers
- **Kind:** Change
- **Group:** Launch
- **Was:** A link `Wisselen` in the gray block of the account panel, in the mobile menu and in the account side menu, meant for sales staff, with no page behind it.
- **Becomes:** The link `Mijn klanten` is the last item, after `Mijn gegevens`, in four places: the account panel in the header, the account side menu (from 1340 px), the account tabs (below 1340 px) and the footer column Account. The mobile menu keeps its closing block (gray-1 `#F3F3F3`: customer name 14 px 600, below it `Klantnr. 10428` 12 px `#5C5C5C`) and shows the link `Wisselen` (13 px 600, underlined) on the right of that block; `Mijn klanten` also stands there under `Mijn account` (MENU-1). All six links open Mijn klanten. All six are rendered only when the logged-in user has the role sales agent; the prototype marks them with the attribute `data-sales` and hides them with `body:not(.is-sales) [data-sales] { display:none }`. The page Mijn klanten itself is also refused for a dealer (redirect to Orders). The account panel no longer has a gray block with `Wisselen`, and the side menu no longer has a block with shop, number, `Wisselen` and the logout link.
- **Copy:** `Mijn klanten`, `Wisselen`, `Klantnr. 10428`
- **Data:** the role of the logged-in user (dealer or sales agent).
- **Done when:** A dealer sees none of the six links and cannot open the page by URL. A sales agent sees `Mijn klanten` as the last account link in panel, side menu, tabs, footer and mobile menu, and `Wisselen` in the mobile menu.

#### SALES-2 A sales agent lands on Mijn klanten after logging in
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Every user landed on the homepage; choosing a customer was not worked out.
- **Becomes:** After logging in, a sales agent is sent to Mijn klanten instead of the homepage, with the agent's own account already active (SALES-13). A dealer still lands on the homepage.
- **Done when:** Logging in as a sales agent opens Mijn klanten, with `Huidig` on the top row; logging in as a dealer opens the homepage.

#### SALES-3 The header shows the active customer
- **Kind:** Worked out
- **Group:** Launch
- **Was:** The account button showed the first name of the user; shop and `Accountnr. 10428` stood in a gray block at the bottom of the account panel.
- **Becomes:** Three places always show the customer the user is ordering for, and all three change at once when a sales agent chooses another customer: (1) the account button in the header shows the customer name, at most 170 px wide with an ellipsis, and below 768 px only the icon (the name stays available to screen readers); (2) the account panel opens with the customer name (16 px 700, one line with an ellipsis) and below it `Klantnr. 10428` (13 px `#5C5C5C`, with a 1 px `#E4E4E4` line under it); (3) the closing block of the mobile menu shows name and `Klantnr. 10428`. The number is labelled `Klantnr.` everywhere, never `Accountnr.`. After logging in, a sales agent sees the name and number of the own account there (SALES-13), until another customer is chosen.
- **Copy:** `Klantnr. 10428`
- **Done when:** After choosing another customer the button, the panel and the mobile menu show the new name and number without a reload. The text `Accountnr.` appears nowhere.

### Mijn klanten (prototype screen: `accounts`)

#### SALES-4 Mijn klanten is a page of its own
- **Kind:** Worked out
- **Group:** Launch
- **Was:** `Wisselen` was a link without a target; there was no page to choose a customer.
- **Becomes:** A page in the account shell (same layout as Orders): breadcrumb `Home / Account / Mijn klanten`, `Mijn klanten` active in side menu and tabs, title `Mijn klanten`, no explanatory sentence. Below the title a toolbar with only a search field (no button to add a customer), then the list (SALES-5), then the pager (SALES-7).
- **Copy:** `Mijn klanten`, `Home`, `Account`
- **Done when:** The page opens from every link in SALES-1 and shows title, toolbar, list and pager in that order.

#### SALES-5 Customer list: columns, cards, branches with the same name
- **Kind:** Worked out
- **Group:** Launch
- **Was:** No list of customers existed.
- **Becomes:** From 768 px a table in the style of the Orders table, columns in this order: `Naam` (600, the wide column), `Adres`, `Postcode` (never wraps), `Plaats`, `Klantnummer`, `Laatste bestelling` (date as `3 sep 2026`; this column is hidden from 768 to 1023 px), a narrow column for the label `Huidig`, and the arrow. The whole row is clickable, hover background `#F3F3F3`. From 768 to 899 px a long address wraps. Below 768 px one card per customer: line 1 the name (15 px 700) with the label `Huidig` on the right, line 2 `Leusderweg 12, 3817 KA Amersfoort` (12 px `#5C5C5C`), line 3 `Klantnr. 10428, laatste bestelling 3 sep 2026` (13 px `#5C5C5C`) with the arrow. For a customer without orders the column `Laatste bestelling` is empty and the card reads `Klantnr. 11027, nog geen bestelling`. Two branches of one shop have the same name; street and postcode are always shown, in the table as columns and on the card as line 2. The active customer carries the label `Huidig`: outlined, white background, black text, 1 px black inner line, 24 px high, radius 6 px, 12 px 600.
- **Copy:** `Naam`, `Adres`, `Postcode`, `Plaats`, `Klantnummer`, `Laatste bestelling`, `Huidig`, `Klantnr. 10428, laatste bestelling 3 sep 2026`, `nog geen bestelling`
- **Data:** per customer: name, street and number, postcode, city, customer number, date of the last order.
- **Done when:** Two customers with the same name are shown as two rows with different address and postcode. Exactly one row has the label `Huidig`; right after logging in that is the agent's own account (SALES-13). At 800 px the column `Laatste bestelling` is hidden; at 375 px the cards show.

#### SALES-6 Searching customers
- **Kind:** Worked out
- **Group:** Launch
- **Was:** No search existed.
- **Becomes:** A search field in the toolbar (36 px high and at most 320 px wide from 768 px; full width and 40 px high below that) that searches all customers of the sales agent, not only the page on screen, on name, address and customer number, while typing. Without a match the table and cards make way for one line of text (14 px `#5C5C5C`).
- **Copy:** `Zoek op naam, adres of klantnummer`, `Geen klant gevonden.`
- **Done when:** Typing part of a street name or a customer number narrows the list to matching customers from the whole set. A term without a match shows `Geen klant gevonden.`.

#### SALES-7 Count and pages
- **Kind:** Worked out
- **Group:** Launch
- **Was:** No list existed.
- **Becomes:** Under the list, from 768 px, the same pager as the other account lists: on the left the count `1–25 van 35 klanten` (thousands with a dot, `1.340`; the own account of SALES-13 counts as a row) and `Toon [25] per pagina` with the choices 10, 25, 50 and 100 (default 25); on the right `Vorige` and `Volgende`, disabled on the first and last page. Below 768 px no pager but a link `Toon meer (25 over)` that adds the next set of cards.
- **Copy:** `1–25 van 35 klanten`, `Toon`, `per pagina`, `Vorige`, `Volgende`, `Toon meer`, `(25 over)`
- **Done when:** The count matches the number of customers of the sales agent. Changing the page size reloads the list with that many rows.

#### SALES-8 Choosing a customer
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Switching was not worked out.
- **Becomes:** Clicking a row or card makes that customer the active one and opens the homepage. From then on everything the sales agent sees and does belongs to that customer: prices, draft orders, orders, shipments, invoices, credit notes and Mijn gegevens. An order he places is an order of that customer. The sales agent has two carts of his own (Voorraad and Productie) per customer; the carts of the customer's own users stay as they are, and he does not see them (CART-11). He does not decide on club orders (CLUB-9) and has no page Clubinstellingen (CLUB-13); on a club order he sees the print and its amounts as the dealer does. The header shows the new customer (SALES-3) and on Mijn klanten the label `Huidig` moves to that row. There is no confirmation step and no separate switch button; the row is the control.
- **Done when:** After choosing a customer the homepage opens, the header shows that customer, Orders shows that customer's orders and the cart is the one this sales agent filled for that customer. What he puts in it does not show in the cart of the customer's own users, and after he orders, the order stands in the customer's list Orders. Opening Mijn klanten again shows `Huidig` on the chosen row.

#### SALES-13 A sales agent orders for himself
- **Kind:** Worked out
- **Group:** Launch
- **Was:** Not worked out; a sales agent only ordered for customers.
- **Becomes:** Each sales agent has an account of his own. It is always the first row (and the first card) of Mijn klanten on the first page, whatever the order of the customers below it, and has the small text `Eigen account` under the name: own line, 11 px 500, `#5C5C5C`, 2 px above it. On the card it stands in line 2 before the address: `Eigen account, Parkweg 3, 3603 AB Maarssen`. Everything else is the same as for a customer: the same columns, the label `Huidig`, choosing it (SALES-8), its own carts, draft orders, orders and invoices. Search finds it by name, address, number and `Eigen account`; without a match it is hidden like any other row. After logging in this own account is the active one: the account button shows the agent's own name, the top row of Mijn klanten (SALES-2) has the label `Huidig`, and prices and carts are those of the own account. Choosing a customer changes all of that to the customer (SALES-3, SALES-8).
- **Copy:** `Eigen account`
- **Data:** No new function: the account is an ordinary company with one location in Shopify, with the sales agent as its contact, and a debtor of its own in the ERP, so his orders never appear under a customer. Robey creates one per sales agent. Price list, payment term and delivery address are set on that location. The page needs to know which account is the agent's own.
- **Done when:** A sales agent sees his own name with `Eigen account` as the first row, finds it active after logging in and can choose it again later, and an order placed then carries his own customer number. A dealer never sees the row.

## Club orders in the dealer's account

**In short.** Orders that a club places in the Clublogin portal arrive in the dealer's own list, with the name of the club and a label. The dealer approves or rejects them on the order page, within 72 hours. That page also shows the print per article, what to invoice to the club and what the order costs the dealer. The dealer sets the print prices on a page of their own, Clubinstellingen. All of this stays switched off until the Clublogin portal goes live.

These items are built together with the rest of the B2B portal but stay switched off until the Clublogin portal goes live. Switched off means
not rendered at all, also not as an empty or disabled control. Switched on, they show only for a dealer that has at
least one club linked. The following must be absent while the switch is off:

- on Orders: the line above the toolbar that says how many club orders wait (`.rb-ostrip`), the filters `Soort` and `Club`, the options `Ter goedkeuring`, `Afgekeurd` and `Verlopen` in the filter `Status`, the column `Club` and the label `Clublogin` in the column `Referentie`;
- on Facturen: the filter `Club`, the column `Club` and the label `Clublogin` in the column `Order`;
- on the mobile cards of Orders and Facturen: the club name after the date and the label in front of the reference or the order number (CLUB-3);
- on a credit note: the row `Club` (CN-2);
- in the search on Orders and Facturen: matching on the club name (ACC-5);
- on the homepage: the block with waiting club orders (CLUB-14); the first block then always follows B7 or HOME-5;
- the order statuses `Ter goedkeuring`, `Afgekeurd` and `Verlopen`;
- the page Clubinstellingen and its link in the account panel, the account navigation, the tab row and the footer;
- on the order detail: the buttons `Afwijzen` and `Goedkeuren` with their two dialogs, the label `Clublogin` in the line under the title, the message line, the blocks `Club` and `Opmerkingen`, the rows `Club`, `Besteld`, `Vervalt op`, `Goedgekeurd`, `Afgekeurd`, `Verlopen`, `Geannuleerd` and `Gewenste levering` in `Ordergegevens`, the box with `Bedrukking` and the names row (such as `Nummers`) in an article card, the cost lines `Clubprijs`, `Ingezet saldo`, `Bedrukking`, `Servicekosten`, `Te factureren aan club` and `Jouw inkoop excl. btw`, and the block with the reason of a rejection.

Everything else on Orders, Facturen and the order detail is unchanged by the switch.

Who may use the Clublogin portal is managed by Robey sales in Salesforce, with the checkbox B2B access; a dealer does not
manage it here. Later a second source of club orders follows, the shop for members (`Ledenshop`). It is not part of
the launch, but it uses the same places, and the prototype shows one example (B2B97690): the option `Ledenshop` in
`Soort` and the label `Ledenshop` instead of `Clublogin`. An option stands in `Soort` only when the dealer has such
orders. The detail page of such an order (prototype screen `ledenverz`) is the ordinary order detail with the label
`Ledenshop` under the title. Store the source of an order as a value, not as a yes/no field.

### Orders (prototype screen: `account`)

#### CLUB-1 Line above Orders: club orders waiting for approval
- **Kind:** Change
- **Group:** With clublogin
- **Was:** Orders had no line above the toolbar and no club orders.
- **Becomes:** Between the title `Orders` and the toolbar one line: a yellow dot (9 px round, `#C99A00`), 9 px gap (10 px from 1340 px), then the text with the count and the word `cluborders` in bold. Text 12 px, 13 px from 768 px, colour `#5C5C5C`. The count is the number of club orders with status `Ter goedkeuring`; an expired, cancelled or rejected order no longer counts. With one club order the line is singular; without a waiting club order there is no line. The text is a button in the form of a link: no line under it, underlined (offset 2 px) on hover, in the same colour, focus outline 2 px `#121212` with offset 2 px, hit area at least 44 px high. It sets the filter `Status` to `Ter goedkeuring` and clears the search field and the filters `Soort`, `Club` and `Periode`; the list then shows as many orders as the line says. The line shows no expiry date. A sales agent sees the same line without `je`: `2 cluborders wachten op goedkeuring`. Same button as the line above Facturen (FAC-2).
- **Copy:** `2 cluborders wachten op je goedkeuring`, `1 cluborder wacht op je goedkeuring`; for a sales agent `2 cluborders wachten op goedkeuring`, `1 cluborder wacht op goedkeuring`
- **Data:** the number of club orders of this dealer with status `Ter goedkeuring`.
- **Done when:** With two waiting club orders the line reads `2 cluborders wachten op je goedkeuring`. With a search term and a chosen club, a click on the line empties both and shows the two waiting orders. After approving one, the line reads `1 cluborder wacht op je goedkeuring` on the next visit to Orders; after the last one it is gone.

#### CLUB-2 Filters Soort and Club
- **Kind:** Change
- **Group:** With clublogin
- **Was:** The toolbar had search and filters only.
- **Becomes:** Two filters in the form of ACC-6. On Orders the order is `Status`, `Soort`, `Club`, `Periode`; on Facturen `Club` stands between `Status` and `Periode`, without `Soort`.
  - `Soort` (who placed the order; not the order type Voorraad or Productie): `Alle orders` (clears the filter), `Eigen orders` (ordered by the dealer himself), `Clublogin` (ordered by a club in the Clublogin portal), `Ledenshop` (only once the dealer has orders from the shop for members).
  - `Club`: `Alle clubs` (clears the filter), then every club that stands on an order of this dealer, alphabetically: the clubs with a clublogin and the clubs named on his own orders.
  They combine with each other, with search, `Status` and `Periode`: `Eigen orders` with a club shows the dealer's own orders for that club. Without a filter club orders are mixed in by date.
- **Copy:** `Soort`, `Alle orders`, `Eigen orders`, `Clublogin`, `Ledenshop`, `Club`, `Alle clubs`
- **Data:** Per order its source (own, Clublogin portal or shop for members) and its club, two separate values: an own order can have a club too. Per invoice the club of its order.
- **Done when:** With `Clublogin` every row has the label `Clublogin`; with `Eigen orders` none has. Choosing a club leaves only the orders of that club. With `Eigen orders` and `BSC 68` together the list shows five orders, B2B98417 first, none with a label. The filter `Club` has `BSC 68`, `FC Eemdal`, `SV Hooglanderveen` and `VVZA`. A dealer without a linked club sees neither filter.

#### CLUB-3 A club order in the list
- **Kind:** Change
- **Group:** With clublogin
- **Was:** The list had no club orders.
- **Becomes:** A club order is a row in the same list. Three differences. (1) You see which club it is for and where it came from:
  - A column `Club` between `Datum` and `Referentie` with the club name in normal weight, for club orders and for the dealer's own orders that have a club; empty without a club, no dash.
  - The small label `Clublogin`, or `Ledenshop` once that exists, at the right side of the cell `Referentie`, so the labels stand under each other. It follows the source of the order, not the club: an own order with a club has no label. It has no heading of its own. The cell is a grid `minmax(0,1fr) auto` with 12 px between reference and label and 28 px from the label to the status label. Label: 11 px 600 `#121212`, no fill, a line of 1 px `#C4C4C4` on the inside (`box-shadow: inset 0 0 0 1px`), padding 1px 5px, radius 3 px. No fill. The same form on Orders, Facturen, the mobile cards and the order detail. It is not clickable: no hover and no pointer of its own.
  - Facturen has the same column `Club`, between `Datum` and `Order`, and the label at the right side of the cell `Order`. From 900 px it stands on the line of the order number, and the reference stands below over the full width of the cell.
  - The column and the label are there only for a dealer who has a linked club, like the filters of CLUB-2.
  - A club name that does not fit gets an ellipsis; the full name is in `title`. Maximum width on Orders 120 px from 768 px, 130 px from 1024 px, 200 px from 1340 px; on Facturen 72 px from 768 px, 96 px from 900 px, 130 px from 1024 px, 160 px from 1340 px.
  - From 768 to 899 px the label stands under the reference, 3 px below it, on both pages, and Orders has no column `Stuks` (the pieces stand on the order detail). For a dealer without a linked club `Stuks` stays.
  - Mobile cards: the club name follows the date, `12 sep 2026, BSC 68`, also on an own order with a club, and the label stands in front of the reference, 8 px before it, on Facturen in front of `Order B2B98301, …`. A text that does not fit gets an ellipsis, the label is never cut.

  (2) A club order that waits has the status label `Ter goedkeuring` in yellow (background `#FFE9A8`, text `#4D3A00`); a rejected one `Afgekeurd` in red (background `#FBE1E1`, text `#8A0B0B`). (3) The row opens the club order detail (CLUB-4). `Bedrag` is the dealer's purchase amount excl. btw, as for every order. An expired order has `Verlopen` and a cancelled one `Geannuleerd`, both in gray (K13-CLUB). For a dealer with a linked club the filter `Status` has three more options: `Alle statussen`, `Ter goedkeuring`, `In behandeling`, `In productie`, `Deels verzonden`, `Verzonden`, `Afgekeurd`, `Geannuleerd`, `Verlopen`, in this order. Without a linked club the options are those of ACC-6.
- **Copy:** `Club`, `Ter goedkeuring`, `Afgekeurd`, `Verlopen`, `Geannuleerd`, `Clublogin`
- **Data:** per order and per invoice: its source and the name of its club.
- **Done when:** A waiting club order shows its club in the column `Club`, the label `Clublogin` at the right of its reference and a yellow label `Ter goedkeuring`; an own order has no label, and its club in the column when it has one (B2B98702 `SV Hooglanderveen`), otherwise an empty cell. From 900 px every row on Orders has the same height, also with the club name v.v. Hooglanderveen. At 768 px nothing runs over the edge with that name, on Orders and on Facturen, and on Facturen the label never covers the reference. Choosing `Ter goedkeuring` in `Status` leaves only waiting club orders; `Verlopen` only expired ones.

### Club order detail (prototype screens: `cluborder`, `clubbeh`, `clubverz`, `clubann`)

#### CLUB-4 Club order detail: header and actions
- **Kind:** Change
- **Group:** With clublogin
- **Was:** The order detail had no club variant.
- **Becomes:** The order detail page with the same shell, back link `Orders`, title `Order B2B98912`, status label next to the title and under the title the dealer's purchase amount and the pieces (OD-1), and 10 px behind the pieces on the same line the label `Clublogin` of CLUB-3, without the club name (that is in the block `Club`). It stands on every club order, whatever its status, not next to the status label. On the right the menu `Acties` with `Download pdf` and `Download csv`, on every status, so also while the order waits. There is no `Opnieuw in winkelwagen` and no `Download afbeeldingen`. While the status is `Ter goedkeuring`, two buttons follow `Acties`, for the dealer only, not for a sales agent: `Afwijzen` (white, 1 px border) and `Goedkeuren` (black `#121212`, white text 600, hover `#33373A`), in that order. Heights: 44 px below 768 px (the three controls share one row), 36 px from 768 px, 44 px with `padding:0 18px` and 14 px 600 from 1340 px.
- **Copy:** `Order B2B98912`, `Ter goedkeuring`, `€ 760,31 excl. btw 142 stuks`, `Clublogin`, `Acties`, `Download pdf`, `Download csv`, `Afwijzen`, `Goedkeuren`
- **Data:** the pdf is the work order for the printer, the csv has one row per piece. Both contain:
  - of the order: club, order type, reference, date, remark;
  - per article and colour: article number, name, colour, and per print position the print option, the price incl. btw (or `Prijs in overleg`, CLUB-7) and the name of the sponsor;
  - per piece: size, name, number and initials, each in a field of its own (a piece has one number, used for both Rugnummer and Klein nummer, CLUB-7);
  - totals: the pieces per size and the print costs incl. btw. In the csv these follow from the rows.
- **Done when:** `Acties` on a waiting club order offers a pdf and a csv, and the csv of B2B98912 has 142 rows below its header. A waiting club order shows `Acties`, `Afwijzen` and `Goedkeuren`; for a sales agent only `Acties`. A club order with any other status, `Verlopen` and `Geannuleerd` included, shows only `Acties`.

#### CLUB-5 Message line under the header
- **Kind:** Change
- **Group:** With clublogin
- **Was:** No such line.
- **Becomes:** One line directly under the header, above the gray block: an info icon (16 px) and text, 14 px `#5C5C5C`, no background, `role="status"`. While waiting it names the club and the deadline (day, month, time); a sales agent, who does not decide, sees a text of his own. After approval it is replaced by the approval line (right after approving first by a green message, CLUB-11), which stays as long as the order is `In behandeling` or `In productie`. After a rejection the block with the reason takes its place (CLUB-11). An expired order says so, with the number of hours of the setting (CLUB-6). An order that the club cancelled while it waited says that the club did it. With the status `Deels verzonden` or `Verzonden`, and on an order that was cancelled after approval, there is no message line.
- **Copy:** `BSC 68 wacht op je beslissing. Beslis vóór 14 sep, 15:00.`, for a sales agent `BSC 68 wacht op goedkeuring. De order vervalt op 14 sep, 15:00.`, `Goedgekeurd. BSC 68 heeft bericht gekregen.`, `Verlopen. Je hebt niet binnen 72 uur beslist.`, `BSC 68 heeft deze bestelling geannuleerd.`
- **Done when:** A waiting order shows the first line with the same date and time as `Vervalt op`. An approved order in behandeling shows the second line, an expired order the third, an order cancelled by the club the fourth. A shipped order, and one cancelled after approval, shows no line.

#### CLUB-6 Gray block: Ordergegevens, Club, Opmerkingen
- **Kind:** Change
- **Group:** With clublogin
- **Was:** The gray block of an order held the addresses and the order data.
- **Becomes:** The same gray block and the same grid as on an ordinary order (OD-3), but with other content. There is no Factuuradres and no Afleveradres. Column 1 `Ordergegevens`: a short list with label and value side by side, both 400 and black, in this order: `Ordernummer`, `Referentie` (left out when there is none), `Besteld` (date and time), then one row that depends on the status, then `Gewenste levering` (date; left out when the club gave none). The status row is `Vervalt op` with date and time while the order waits, `Goedgekeurd` with the date after approval, `Afgekeurd` with the date after rejection, `Verlopen` with date and time once that moment has passed, and `Geannuleerd` with the date on a cancelled order (after approval it replaces the row `Goedgekeurd`, as in the Clublogin portal). `Vervalt op` is 72 hours after `Besteld`; weekends and public holidays count as well. The number of hours is a setting that Robey can change without a release. Column 2 `Club`: the club name, the name of who placed the order and the e-mail address (a `mailto:` link), each on its own line. They come from the club and from the account that was logged in. No phone number. Column 3 `Opmerkingen`: the remark the club typed with the order, as plain text. Without a remark the heading stays and the text `Geen opmerking` stands under it (not in the prototype). Headings 14 px 600 black.
- **Copy:** `Ordergegevens`, `Club`, `Opmerkingen`, `Ordernummer`, `Referentie`, `Besteld`, `11 sep 2026, 15:00`, `Vervalt op`, `14 sep 2026, 15:00`, `Goedgekeurd`, `Afgekeurd`, `Verlopen`, `Geannuleerd`, `Gewenste levering`, `25 sep 2026`, `Geen opmerking`
- **Data:** club name; name and e-mail of the account that placed the order; the remark; ordered at (date and time); expires at (date and time); decided at (date); cancelled at (date); desired delivery date.
- **Done when:** A waiting order placed on Friday 11 sep at 15:00 shows `Vervalt op 14 sep 2026, 15:00`. The e-mail address is clickable and there is no phone number in the block `Club`. After a decision the row `Vervalt op` is replaced by `Goedgekeurd` or `Afgekeurd` with the date. Without a decision it becomes `Verlopen 14 sep 2026, 15:00`.

#### CLUB-7 Print per article and player numbers
- **Kind:** Change
- **Group:** With clublogin
- **Was:** Article cards on an order showed sizes and amounts only.
- **Becomes:** The heading reads `Artikelen (Voorraad)` or `Artikelen (Productie)`, by the order type, as on every order (OD-6). Each article card is the ordinary order card (article number and under it `Stukprijs` and `Adviesprijs`, K22-CART; the amounts on the card are the dealer's purchase amounts). The size cells have the line of the order type, no delivery status and no status line (OD-9) while the order waits or is `In behandeling`; after a rejection, an expiry or a cancellation the line is gray. Inside the card, under the last colour row, a white box (1 px `#E4E4E4` border, radius 5 px, 10 px above and below) with one or two rows; a row has its label on the left (13 px `#5C5C5C`, a fixed 96 px column from 768 px) and its content on the right; rows are separated by a 1 px `#E4E4E4` line; padding 16 px, from 768 px `18px 20px`.
  The print prices and amounts are incl. btw and equal to those the club sees on its own order; the other amounts on the card are excl. btw. So the closing line reads `Totaal bedrukking incl. btw`. With one print option there is no closing line, and the calculation of that line ends with `incl. btw`: `118 × € 2,50 incl. btw`. `incl. btw` does not break over two lines.
  Row `Bedrukking`: one line per print position with a choice, in letter order, 8 px apart: the letter of the print position in a square (20 × 20 px, 1.2 px black border, radius 2 px, 12 px 700), the name of the option, the calculation `118 × € 2,50` (13 px `#5C5C5C`) and the amount right-aligned. A text that belongs to the option (a sponsor name) stands on its own line under the name, 13 px `#5C5C5C`. With more than one option, of which at least one has a price, a closing line `Totaal bedrukking incl. btw` in 600 with a 1 px line above it. Each line is at most 400 px wide. Below 768 px the calculation moves under the name.
  The same option can stand on several positions of one article, for example `Clublogo` on A and on C. Each position has its own line with its own price and counts in the total. An option that is filled in per piece (Naam, Rugnummer, Klein nummer, Initialen) counts only the pieces for which something is filled in.
  A club can also choose a print option for which there is no price, not for this club and not as standard (CLUB-13; for a sponsor: no price for that size). Such a line shows `Prijs in overleg` right-aligned in place of the calculation and the amount, and does not count in `Totaal bedrukking incl. btw` or in the cost summary (CLUB-8). A price of € 0,00 means free and is a price like any other: `118 × € 0,00` and `€ 0,00`. Keep "no price" and "zero" apart in the data. Approving works as usual. Prototype: `cluborder`, position H of the shirt.
  An article that can be printed but has no print shows the text `Geen`; an article that cannot be printed shows `Niet mogelijk` (not in the prototype).
  Names row, only when a chosen option is filled in per piece (Naam, Rugnummer, Klein nummer, Initialen). The label names what was chosen. One option gives its own word: `Namen`, `Rugnummers`, `Nummers` (for Klein nummer) or `Initialen`. Rugnummer and Klein nummer together give `Nummers`, Naam and Initialen together give `Namen`, and a text and a number are joined with `en`: `Namen en rugnummers`, `Namen en nummers`. Content: a link `Bekijken` that opens a table in place and then reads `Verbergen` (a `details` element; tap area 44 px high). The table has the column `Maat`, then a column for the name, the number and the initials, always in that order and only for what was chosen, and one row per piece in size order; 13 px, tabular figures. A column is named after the option: `Naam`, `Rugnummer`, `Klein nummer`, `Initialen`. A piece has one number, wherever it is printed: with both Rugnummer and Klein nummer chosen there is one column, `Nummer`. The same row as on the club's own order.
- **Copy:** `Artikelen (Voorraad)`, `Artikelen (Productie)`, `Bedrukking`, `Clublogo`, `Sponsor één kleur`, `Sponsor multicolor`, `118 × € 2,50`, `€ 295,00`, `118 × € 2,50 incl. btw`, `Prijs in overleg`, `Totaal bedrukking incl. btw`, `Geen`, `Niet mogelijk`, `Namen`, `Rugnummers`, `Nummers`, `Initialen`, `Namen en rugnummers`, `Namen en nummers`, `Bekijken`, `Verbergen`, `Maat`, `Naam`, `Rugnummer`, `Klein nummer`, `Nummer`
- **Data:** per article: the print options (position letter, name, optional text, price per piece incl. btw or no price) and, for an option that differs per piece, the size of each piece with its name, number and initials. Position letter, name and price are stored with the order when it is sent and are not read from the print setup again, so an option that is switched off later stays readable here.
- **Done when:** An article with two print options shows two lines and `Totaal bedrukking incl. btw`; one with a single print option has no total and shows `incl. btw` in its calculation. The amounts are those on the order of the club. A line without a price shows `Prijs in overleg`, and the totals are the same as without that line. An article with a number print shows `Nummers` with `Bekijken`, one with name and back number shows `Namen en rugnummers` and a table with three columns. One with only Klein nummer has the columns `Maat` and `Klein nummer`; one with Rugnummer and Klein nummer has `Maat` and `Nummer`. `Clublogo` on two positions gives two lines that both count. The opened table has as many rows as the article has pieces.

#### CLUB-8 Cost summary of a club order
- **Kind:** Change
- **Group:** With clublogin
- **Was:** The order cost summary showed the dealer's totals only.
- **Becomes:** A cost summary of its own for club orders (heading `Kostenoverzicht`, for screen readers), in the card of OD-8 (white, below 768 px gray). It tells the dealer what to invoice to the club and what the order costs him. Blocks, in this order:
  - `Clubprijs (142 stuks)`: per article the club price per piece, rounded to cents as the club sees it in its portal, times the pieces; added up. Do not take the discount over the total; that gives another amount.
  - `Ingezet saldo`: the balance the club used for this order, as a negative amount. The block is left out when the club used none.
  - `Bedrukking`: the sum of the print lines that have a price; lines with `Prijs in overleg` do not count, here and in the amounts below. When none of the print has a price, `In overleg` stands in place of the amount. Like every amount in this summary it is excl. btw, so it is the print of the article cards (CLUB-7, incl. btw) divided by 1.21: € 993,00 there, € 820,66 here.
  - `Servicekosten`: always shown, also when it is `€ 0,00`.
  - `Te factureren aan club`: the sum of the blocks before it, with `excl. btw` directly behind the amount and the amount incl. btw on a line under it.
  - `Jouw inkoop excl. btw`: what the dealer buys from Robey for this order, that is what he would pay if he ordered the same articles himself: his purchase prices with his additional discount applied (K5).

  Calculation: articles, balance, print and service costs are all known incl. btw. Incl. btw: articles − balance + print + service costs. Excl. btw: that amount ÷ 1.21. Each block is its own amount ÷ 1.21. Round only the amounts that are shown. The separate amounts can therefore differ 1 cent from the total together; do not correct that. Example with articles € 1.933,34, balance € 700,00 and print € 993,00, all incl. btw: € 1.933,34 − € 700,00 + € 993,00 = € 2.226,34 incl. btw, and € 1.839,95 excl. btw (€ 1.597,80 − € 578,51 + € 820,66). Without balance: € 2.926,34 incl. btw and € 2.418,46 excl. btw.

  From 1024 px one row: equal space between the blocks (`justify-content:space-between`), a 1 px `#C4C4C4` line as the left edge of the last block with 24 px padding. Labels 13 px 400 `#5C5C5C`, also `Te factureren aan club`; only `Jouw inkoop excl. btw` is 600 black. Amounts 18 px 600, the last one 24 px 800, all on the same height under the label, so the line incl. btw moves nothing. `excl. btw` behind the amount is 13 px 600 black, on the baseline of the amount, and never wraps. The line incl. btw is 13 px 400 `#5C5C5C`. The row fits at 1024 px with amounts over € 10.000. Below 1024 px, so on tablet too, a list: label left, amount right, `€ 1.839,95 excl. btw` with the line incl. btw close under it, both right-aligned so the two amounts stand under each other, and a 1 px line above `Jouw inkoop excl. btw`. In the list the amounts are 14 px 600 (13 px below 768 px) and the purchase amount is 18 px 800. The bar of an ordinary order stays one row from 768 px.

  In the prototype B2B98912 (`cluborder`) uses a balance of € 700,00; `clubbeh`, `clubverz` and `clubann` show the bar without balance.
- **Copy:** `Kostenoverzicht`, `Clubprijs`, `(142 stuks)`, `Ingezet saldo`, `− € 578,51`, `Bedrukking`, `€ 820,66`, `In overleg`, `Servicekosten`, `€ 0,00`, `Te factureren aan club`, `€ 1.839,95 excl. btw`, `€ 2.226,34 incl. btw`, `Jouw inkoop excl. btw`
- **Data:** per article the club price per piece incl. btw; the balance used, the print total and the service costs of the order, incl. btw; the dealer's purchase amount.
- **Done when:** The amount incl. btw equals what the club has to pay on its own order. The amount excl. btw is that amount divided by 1.21. `Bedrukking` equals the print totals of the article cards added up and divided by 1.21. Without balance there is no block `Ingezet saldo`. `Jouw inkoop excl. btw` equals the amount under the title and the amount in the Orders list. At 1024 px the bar is one row inside its card, at 900 px a list.

#### CLUB-9 Goedkeuren with a confirmation
- **Kind:** Change
- **Group:** With clublogin
- **Was:** Not present.
- **Becomes:** `Goedkeuren` opens a dialog (`<dialog>`, focus trapped, Esc and a click next to the card close it; backdrop `rgba(18,18,18,.45)`; white card 420 px wide, at most the viewport minus 32 px, radius 10 px). Heading 18 px 800 with the order number; one sentence in 14 px `#5C5C5C` with the purchase amount (`Jouw inkoop excl. btw` from CLUB-8) in bold. Two equal-width buttons: `Terug` (outline, has focus on opening) and `Goedkeuren` (black). 16 px under the buttons, centred, 12 px `#5C5C5C`: a line with a link to the terms and conditions of Robey, which opens in a new tab so the dialog stays; no checkbox. A screen reader reads that line with the button `Goedkeuren` (`aria-describedby`). Confirming approves the whole order: it becomes a purchase order with Robey and the club is notified. Only a user of the dealer can approve. A sales agent sees the club order but has no buttons, and the server refuses his approval. There is no partial approval, no editing and no message field. The dialog closes and the page shows the approved state (CLUB-11).
- **Copy:** `Order B2B98912 goedkeuren?`, `Je bestelt hiermee voor € 760,31 excl. btw bij Robey.`, `Terug`, `Goedkeuren`, `Voor deze order gelden de algemene voorwaarden van Robey.`
- **Done when:** The dialog shows the same amount as under the title. The link opens the terms and the dialog is still open. `Terug` and Esc change nothing. `Goedkeuren` in the dialog sets the status to `In behandeling` and the club receives a notification. A sales agent who opens the same waiting order sees no `Goedkeuren`.

#### CLUB-10 Afwijzen with a required reason
- **Kind:** Change
- **Group:** With clublogin
- **Was:** Not present.
- **Becomes:** `Afwijzen` opens a dialog of the same build, with a close cross top right (44 × 44 px, label `Sluiten`). Heading with the order number, one explanatory sentence, a field `Reden` (textarea, 3 rows, required, receives focus on opening), and two equal-width buttons: `Terug` (outline) and `Afwijzen` (red: background `#D90606`, white text). `Afwijzen` is disabled until the reason contains at least one character that is not white space. Only a user of the dealer can reject, not a sales agent, as with approving (CLUB-9). Sending rejects the whole order and stores the reason; the club sees the reason with its order and can change the order and send it again. The dialog closes and the page shows the rejected state (CLUB-11).
- **Copy:** `Order B2B98912 afwijzen?`, `BSC 68 ziet je reden bij de bestelling en kan hem aanpassen en opnieuw versturen.`, `Reden`, `Terug`, `Afwijzen`, `Sluiten`
- **Data:** the reason of the rejection, stored with the order and shown to the club.
- **Done when:** With an empty reason or only spaces the red button is disabled. After sending, the status is `Afgekeurd` and the club sees the reason with its order.

#### CLUB-11 States after approving, rejecting, expiring and cancelling
- **Kind:** Change
- **Group:** With clublogin
- **Was:** Not present.
- **Becomes:** The same page shows the result at once, without leaving it.
  Approved: the status label becomes `In behandeling` (purple: background `#E7E0F4`, text `#3A2768`); the buttons `Afwijzen` and `Goedkeuren` disappear and `Acties` stays; in place of the message line the green message of CONCEPT-2 appears, at the same spot (22 px above it below 1340 px, 20 px below it), with its close button. When it is closed, or when the page is opened again later, the approval line of CLUB-5 stands there. In `Ordergegevens` the row `Vervalt op` is replaced by `Goedgekeurd` with the date.
  Rejected: the status label becomes `Afgekeurd` (red: background `#FBE1E1`, text `#8A0B0B`); the buttons disappear; the message line is replaced by a gray block (background `#F3F3F3`, radius 3 px, padding `14px 16px`, 14 px, 16 px below it) with a heading in 600 naming the club and under it the reason between curly quotes; in `Ordergegevens` the row `Vervalt op` is replaced by `Afgekeurd` with the date.
  Expired: when the moment of `Vervalt op` passes without a decision, the status becomes `Verlopen` (gray: background `#DCDCDC`, text `#333333`); the buttons `Afwijzen` and `Goedkeuren` are gone and `Acties` stays; the message line is the one for expired (CLUB-5); the row `Vervalt op` becomes `Verlopen` with the same date and time; no blocks Zendingen and Facturen; the line in the size cells is gray `#C4C4C4`. The dealer can no longer approve it; the club can order again.
  Cancelled by the club while it waited: the same, with the status `Geannuleerd` (same gray), the message line for cancelled and the row `Geannuleerd` with the date. An order that expires or is cancelled while the dealer has the page open cannot be approved or rejected any more: the server refuses and the page shows the new state.
  A decision cannot be undone from this page. The Orders list and the count in the line above it reflect the decision.
- **Copy:** `In behandeling`, `Goedgekeurd. Robey neemt de order in behandeling.` (green message), `Goedgekeurd. BSC 68 heeft bericht gekregen.` (approval line), `Melding sluiten`, `Goedgekeurd`, `12 sep 2026`, `Afgekeurd`, `Jouw reden voor BSC 68`, `“De maten 140 zijn niet meer leverbaar.”` (pattern: the reason between `“` and `”`)
- **Done when:** After approval the page shows `In behandeling`, the green message, no decision buttons and the row `Goedgekeurd`. After closing the message, or after leaving the page and coming back, the approval line is there instead; the two are never shown together. After rejection it shows `Afgekeurd`, the reason block and the row `Afgekeurd`. An expired order shows `Verlopen` and one cancelled by the club `Geannuleerd`, both without decision buttons and with gray size lines. In every case the row in Orders has the new status.

#### CLUB-12 An approved club order continues as a normal order
- **Kind:** Change
- **Group:** With clublogin
- **Was:** Not present.
- **Becomes:** After approval the club order is an order like any other: it stays in the Orders list among the other orders, keeps the label `Clublogin`, keeps the order number it got when the club sent it (no prefix of its own for a club; the order type decides: `B2B` for Voorraad, `VO` for Productie, ORD-1), and follows the normal statuses (`In behandeling`, `In productie`, `Deels verzonden`, `Verzonden`, `Geannuleerd`). There is no status for handing over to the club or for closing an order. Its detail page keeps the club variant: the approval line, the blocks `Club`, `Opmerkingen` and `Ordergegevens` with the row `Goedgekeurd`, the print per article and the club cost summary, with `Acties` holding `Download pdf` and `Download csv` and no decision buttons. The blocks Zendingen and Facturen appear between the gray block and Artikelen under the same rules as on a normal order (OD-4, OD-5, OD-9): not while it waits or is in behandeling, and not when it is rejected, expired or cancelled. The invoices are Robey's invoices to the dealer, so together they equal `Jouw inkoop excl. btw`. Prototype: `clubverz`, order B2B98301; its size cells have the status `verzonden`, and it has no approval line any more (CLUB-5). After approval neither the dealer nor the club can cancel in the portal; the dealer contacts Robey, as with any order (OD-2). A club order that is cancelled after approval (prototype: `clubann`) is `Geannuleerd` for the club too. It has the row `Geannuleerd` with the date in place of `Goedgekeurd`, no message line, no blocks Zendingen and Facturen, and gray size lines.
- **Copy:** `In behandeling`, `Goedgekeurd. BSC 68 heeft bericht gekregen.`, `Goedgekeurd`, `4 sep 2026`
- **Done when:** An approved club order is listed with status `In behandeling` and the label `Clublogin`, is found with `Soort` on `Alle orders` and on `Clublogin`, and its detail page shows the print and the club cost summary without `Afwijzen` and `Goedkeuren`. A club order with status `Verzonden` shows its shipment with track and trace and its invoice with status and PDF; one in behandeling shows neither block.

### Clubinstellingen, the page with the print prices (prototype screen: `clubinstellingen`)

#### CLUB-13 Page Clubinstellingen with the card Bedrukkingsprijzen
- **Kind:** Change
- **Group:** With clublogin
- **Was:** No such page.
- **Becomes:** An account page with the title `Clubinstellingen` and one card, `Bedrukkingsprijzen`, where the dealer sets what a club pays per piece for each print option. These prices are incl. btw, unlike the other prices in the B2B portal, and the explanation on the card says so. The link `Clubinstellingen` stands after `Mijn gegevens` wherever the account pages are listed (ACC-1), only for a dealer with at least one linked club. A sales agent has no link and no access, also not with a customer that has a linked club. If the platform cannot tell a sales agent apart here, the page may stay visible for him. It opens this page, not the Clublogin portal. Frame and padding of the card are those of MG-1.

  Rule: the price for a club is the own price of that club; without one the standard price; without that one `Prijs in overleg` (CLUB-7). A change of a standard price therefore applies to every club without an own price. A change applies to new orders only; an order keeps the price it was sent with. Known limit: when an option has a standard price, it cannot be set to `Prijs in overleg` for one club.

  Heading: `Bedrukkingsprijzen` as on the other cards (MG-1), alone on its line.

  Choice: a menu button in the form of the filters on Orders (ACC-6), weight 600, 36 px high (40 px below 768 px) and as wide as its text, with the name of the choice, the arrow behind it and no label in front of it. At every width it stands under the heading, 16 px below it, at the left edge of the labels. It is at most 280 px wide and never wider than the card; a name that does not fit is cut off with an ellipsis and stands in full in the menu, on two lines when needed. The menu has `Standaard`, chosen on opening, then the clubs with a clublogin in alphabetical order, not the clubs that are only named on own orders; the chosen one has weight 600. It opens under the button, lined up with its left edge, at least as wide as the button and at most 280 px.

  Explanation: a short text between the button and the first field, 14 px `#5C5C5C`, line-height 1.45, over the full width of the card, 20 px above it and 20 px below it. It follows the choice.
  - On `Standaard`: `De standaardprijs is incl. btw en geldt voor clubs zonder eigen prijs. Laat je het veld leeg, dan is het in overleg.`
  - On a club, with the name of the chosen club: `Deze prijs is incl. btw en geldt alleen voor BSC 68. Laat je het veld leeg, dan wordt de standaardprijs gebruikt.`

  Fields: one field for every print option that is switched on, and two (`klein` and `groot`, for a small and a large print position) for an option whose price differs by size, in the order of the options. Robey manages which options there are, what they are called, their order and whether the price differs by size (C-PRINT-13 of the Clublogin portal). The card follows that data without a code change; a new option starts without a price. The seven options to start with give the nine fields under Copy. Label left (14 px `#5C5C5C`), field right, 8 px between rows. From 768 px the label column is 200 px, then 24 px, then the field of 104 px, from 1200 px 96 px; below 768 px the field is 96 px wide at the right edge, with 8 px instead of 12 px padding left and right, so `In overleg` fits. A field is 44 px high with 16 px text, from 1200 px 40 px and 14 px; 1 px `#C4C4C4` border, focus outline 2 px `#121212`.
  - An empty field shows what applies instead, as a placeholder in `#5C5C5C`: `In overleg` on `Standaard`, and on a club the standard price, or `In overleg` when there is none. An entered price is black.
  - On a club, a filled field also shows the standard price in `#5C5C5C`: `standaard € 4,00`, or `standaard in overleg`. From 768 px 12 px behind the field (14 px); below 768 px under the label (12 px), within the height of the field, so the row does not grow while typing. It appears and goes as the field is filled or emptied.
  - Emptying a field of a club brings the standard price back. An own price stays an own price, also when it equals the standard price.
  - Input: `inputmode="decimal"`. Comma or point, at most two decimals, not negative, with or without `€`. On leaving the field it is formatted as `€ 2,50`. Anything else gives a `#B3261E` border, `aria-invalid` and the error under the field (13 px `#B3261E`; below 768 px right-aligned over the width of the card); the error goes as soon as the value is valid.

  Under the fields, 20 px lower, the black button `Opslaan`, left; full width below 768 px.

  Saving: `Opslaan` or Enter saves all fields of the chosen club or of the standard prices. With an invalid field nothing is saved and the focus goes to the first one. After saving the green message of CONCEPT-2 appears inside the card, under the button, so the fields do not move; it goes at the next change and when the dealer chooses another club or leaves the page.

  Unsaved changes: choosing another club, or leaving the page through a link or the search field, first opens a dialog as in CART-7 with a close cross. `Niet opslaan` drops the changes and goes on. `Opslaan` saves and goes on, when choosing another club with the same green message; with an invalid field it stays and shows the error. The cross or Esc stays without losing anything. When the dealer closes or reloads the browser tab, the browser's own question is enough (`beforeunload`).

  Accessibility: the menu button has the `aria-label` `Kies club: Standaard`, which follows the choice. Each field has its own `label`; on a club `aria-describedby` gives the standard price, also while the field is empty, and the error when there is one. The message has `role="status"`.
- **Copy:** `Clubinstellingen`, `Bedrukkingsprijzen`, `De standaardprijs is incl. btw en geldt voor clubs zonder eigen prijs. Laat je het veld leeg, dan is het in overleg.`, `Deze prijs is incl. btw en geldt alleen voor BSC 68. Laat je het veld leeg, dan wordt de standaardprijs gebruikt.`, `Standaard`, `BSC 68`, `In overleg`, `standaard € 4,00`, `standaard in overleg`, `Opslaan`; `aria-label` of the menu button `Kies club: Standaard`, `Kies club: BSC 68`
  - rows: `Clublogo`, `Sponsor één kleur, klein`, `Sponsor één kleur, groot`, `Sponsor multicolor, klein`, `Sponsor multicolor, groot`, `Naam`, `Rugnummer`, `Klein nummer`, `Initialen`
  - error `Vul een bedrag in, bijvoorbeeld 2,50.`; message `Opgeslagen.` with `De prijzen gelden voor nieuwe orders.`
  - dialog: `Wijzigingen opslaan?`, `Je hebt de prijzen voor BSC 68 aangepast, maar nog niet opgeslagen.` (on the standard prices: `Je hebt de standaardprijzen aangepast, maar nog niet opgeslagen.`), `Niet opslaan`, `Opslaan`
- **Data:** the print options that are switched on, in their order, with their name and whether the price differs by size: the same data as in the Clublogin portal. Per dealer one standard price per field and per linked club the same fields; each is empty or an amount of 0 or more, incl. btw. Empty and zero are different values. Readable and writable only through the server, by the dealer they belong to, not by a sales agent. On the order: the price at the moment of sending, or that there was none.
- **Done when:** A dealer without a linked club has no link and cannot open the page, and neither can a sales agent. With `Clublogo` € 2,50 as standard price and nothing on FC Eemdal, FC Eemdal pays € 2,50; after changing the standard price to € 3,00 a new order of FC Eemdal has € 3,00 and an existing one still € 2,50. An own price on BSC 68 stays the same when the standard price changes; after emptying it BSC 68 follows the standard price. `2.5` becomes `€ 2,50`; `abc` and `2,505` are refused. The menu button stands under the heading at every width. After choosing FC Eemdal the explanation names FC Eemdal; back on `Standaard` it is the text about the standard price. Filling a field on a club does not change the height of its row. `In overleg` is fully visible in the field at 375 px. With an unsaved price, choosing another club or a link in the account navigation opens the dialog; the cross leaves everything as it was. The card can be used with the keyboard only. The seven options to start with give nine fields. After Robey adds an option whose price differs by size, the card shows two more fields with `In overleg`; after Robey switches an option off, its field is gone.

### Home page (prototype screen: `home`)

#### CLUB-14 The first block shows waiting club orders
- **Kind:** Change
- **Group:** With clublogin
- **Was:** That block always showed `Je laatste bestelling`.
- **Becomes:** As long as at least one club order of this dealer has status `Ter goedkeuring`, the first block on the homepage shows those orders instead of B7 or HOME-5. Same block, same form.
  - Title: `N cluborders wachten op goedkeuring`, with the same count as the line above Orders (CLUB-1). Below it `Eerste vervalt op`, then the day, the short month and the time at which the first of them expires.
  - With one waiting order: `1 cluborder wacht op goedkeuring`, below it `Vervalt op` with that moment.
  - Images: the colours of the articles of the order that expires first, in the order of its detail page, at most three, then `+N`.
  - The block opens Orders with the filter `Status` on `Ter goedkeuring` and the search field and other filters empty, as the line above Orders does.
  - When no club order waits any more (approved, rejected, cancelled or expired), the block is B7 again, or HOME-5 for a customer who has never ordered. A dealer without a linked club never sees it.
- **Copy:** `2 cluborders wachten op goedkeuring`, `Eerste vervalt op 14 sep, 15:00`, `1 cluborder wacht op goedkeuring`, `Vervalt op 14 sep, 15:00`
- **Data:** The club orders of this dealer with status `Ter goedkeuring`, with their expiry time and articles.
- **Done when:** With two waiting club orders the block names two, with the expiry time that stands behind `Vervalt op` on the order that expires first, and a click shows exactly those two orders. After deciding on both, the block shows `Je laatste bestelling`.

## Prototype only: do not adopt

The prototype is one HTML file with invented data. The list below says what it does and what the real portal does
instead. It covers the whole prototype. None of the values named here (numbers, names, amounts, dates) is a
specification.

**Prototype tooling**

- **Bar with all screens.** The key `S` opens and closes a bar at the bottom with every screen and the choice `Retailer`, `Salesagent` or `Nieuwe klant`. The last one shows Sportpoint Nijkerk, a customer without orders (HOME-5, ACC-12), with the example draft orders and carts of the other customers. Not part of the portal.
- **One file, no URLs.** All screens are in one document and a click only shows another screen (attribute `data-ga`); links are `href="#"` and the back button does not work. Only a screen name behind the address opens that screen directly (`#cart`); the address does not change after that. Real: every page has its own route.
- **Images inside the file.** All photos are embedded and assigned by script. Real: images come from the product data, in the right sizes.

**State**

- **sessionStorage.** Only the switch `Prijzen verbergen` is kept there (key `rb-zonderprijs`), so it holds per browser tab. Real: a value for the session that ends with logging out (PRICE-1); do not copy the key.
- **Everything else lives in memory.** Cart quantities, saved and deleted draft orders, the chosen customer and a club order decision are gone after a reload, and the cart always starts filled with the same example (45 pieces). Real: all of it is stored on the server.
- **Fixed dates.** "Today" is hard-coded, and not even consistently: the period filters count from 12 sep 2026, a new draft order is dated 13 dec 2026, a club order decision 12 sep 2026. Real: the current date and the real timestamps.

**Navigation that points to the same example**

- **Product pages.** There are five: one stock article, the socks, two Custom Made articles (one with the order-type switch, one only in production) and one outlet article. Every catalogue tile opens the stock article (except the socks tile), every Custom Made tile the one with the switch (except BSC 68 Home Socks), every outlet tile the outlet article; the same holds for homepage tiles, search results and search suggestions (the socks suggestion even opens the shirt page). Real: each tile opens its own product.
- **Article photos on an order, club order and credit note** open the catalogue, and so do articles in the cart and in a draft order that have no product page of their own. Real: they open the product page of that article in that colour.
- **Order detail.** There is one example per status, and two for `Verzonden` (six ordinary ones, four club ones and one from the shop for members). B2B97812 opens the one with two shipments, the club order B2B98301 and the order from the shop for members B2B97690 open their own; every other shipped order opens the one with a single shipment and invoice (B2B98588). A row opens the example of its status, so order number, reference, date, pieces and amount of the row often differ from the page it opens. All examples contain the same two articles and 142 pieces, and a shipped order of type Productie opens an example labelled Voorraad. Real: each row opens its own order.
- **Invoices.** The invoices of B2B98702, B2B98588, B2B98301, B2B97812 and B2B97690 open their own order; every other invoice opens the example with one shipment. Real: the row opens the order of that invoice.
- **Credit notes.** Every row opens the same credit note. Real: its own credit note.
- **Open order lines.** The rows belong to three orders (B2B98702, VO97980 and VO98811) and open the example of that order. The lines of B2B98702 and VO98811 do not match the articles and sizes on that order detail. The approved club order B2B98871 is missing from the list. Real: every order of OR-1.
- **Homepage.** "Je laatste bestelling" opens the example detail of its status, so its images are the articles of that example. Real: the articles of the customer's last order. It shows only for a customer without a linked club: for Voetbalshop Amersfoort two club orders always wait, so the first block is CLUB-14. An existing customer without open order lines (HOME-2) cannot be called up. A customer who has never ordered (HOME-5) can: choose `Nieuwe klant` under the key `S`.

**Example data that is invented or does not add up**

- **Names, addresses, numbers.** Shops, customers, clubs, persons, customer numbers, order, invoice and credit note numbers, e-mail addresses, phone numbers and VAT numbers are all made up.
- **Prices, discounts and amounts.** Purchase and recommended prices are examples; the additional discount of 30% and the club discount of 30% are fixed numbers in the script. Real: prices and discounts come from the customer's and the club's terms. (The rule itself, shipping € 5,00 under € 150 after discount, is specified in the cart items, not here.) The cart calculates with one price per article: Crossbar Shirt Navy shows € 7,98 under the colour while its pieces count for € 7,48. Real: the price of each size (K22-CART).
- **Stock.** The numbers in the size cells are invented. The size panel invents more: on an order detail the stock is derived from a hash of colour and size, the two incoming deliveries always have the same two dates, and the EAN is generated from a hash. Real: stock, incoming deliveries and EAN come from the product data.
- **Order amounts.** The example order per status was given the same pieces and amount as the detail page it opens; other rows have free numbers.
- **Articles per order.** For the search on Orders the example orders that rows open contain Crossbar Shirt and Crossbar Short; the other rows were given a few catalogue articles and colours. A search can therefore find an order whose detail page shows other articles. Real: the articles of that order.
- **Invoices against orders.** The invoices of an order add up to its pieces and amount; of B2B98702 only the first shipment is invoiced. The line above Facturen is fixed text. Real: it follows from the data.
- **Counts.** "Catalogus (210)" stands above 12 tiles, the counts in the catalogue filters, in the search suggestions ("9 artikelen") and on Downloads are fixed text. Real: counted.
- **Draft orders.** The examples only use articles that are in the example cart; the prototype can only put back what the cart already contains. Real: a draft order can hold any article.
- **Print prices.** Saved prices are gone after a reload and do not change the example orders. Reloading the page or changing the role does not ask about unsaved prices. Real: CLUB-13.
- **Club orders.** There is no example of a rejected or expired club order or of one the club cancelled while it waited: `Afgekeurd` and `Verlopen` in the filter `Status` give `Geen resultaten.`, and a rejection can be seen by using `Afwijzen`. Both waiting club orders open the same detail; print options, print prices, the sponsor text and the player numbers (1 to 24 in size order) are generated; the expiry date and the texts of both dialogs contain a fixed order number, amount and club name. Real: all of it comes from the order.

**Search, filters and paging that only touch the rows in the file**

- **Account lists.** Search and the filters hide and show the example rows in the page; the period limits are fixed dates. Real: they query all rows of the customer.
- **Mijn klanten.** Search only looks through the 35 example rows. Real: through all customers of the sales agent.
- **Paging.** The account lists page through rows that are all in the page; catalogue paging does nothing. Real: the server loads a page, and search and filters run over all rows, not only those on screen.
- **Catalogue filters.** The dots under `Kleur` are separate colour names; the list of CAT-1 applies. The twelve sizes under `Maat` are fixed text; the list of CAT-2 applies. Only the colour filter filters, and it drops every tile that has no photo in that colour; the other groups only add a chip, and `Sorteren` does nothing. Real: every filter and the sort order work on the whole catalogue.
- **Header search.** Suggestions come from a fixed list of about forty articles and nine collections hidden in the page; the results page filters fixed tiles and starts with the term "crossbar". Real: the search service.
- **Downloads search.** Filters fixed rows. Real: searches the files.

**Controls that do nothing or take a shortcut**

- **Downloads.** `Download pdf`, `Download csv` and `Download afbeeldingen` (order, draft order, credit note, club order, cart) and every download link on Downloads do nothing. Real: they deliver the file.
- **PDF chips.** The `PDF` chip on an invoice or credit note row has no action of its own; a click opens the row. Real: it downloads that pdf and does not open the row.
- **Track & trace.** The link on the order detail does nothing. Real: the tracking page of the carrier.
- **Afrekenen.** Does nothing. Real: opens the checkout.
- **Opnieuw in winkelwagen.** Every order detail puts back the same articles, and only the shirts (118 of 142 pieces); the shorts are not in the example cart. They always land in the Voorraad cart, also from the Productie example. The dialog and the message name the order that is open. Real: all lines of that order, in the cart of its type.
- **Mailing a draft order.** Shows the confirmation, sends nothing. Real: sends the mail with the pdf.
- **Open orderregels.** The example rows are not sorted by order date. Real: OR-1.
- **Choosing a customer.** Changes the name and number in the header and moves the label `Huidig`. Only Voetbalshop Amersfoort has linked clubs; with any other customer, the sales agent's own account included, everything that belongs to club orders is hidden: the orders and invoices themselves, the block with waiting club orders on the homepage, the line above Orders, the filters `Soort` and `Club`, the column `Club`, the club name on cards and in `Ordergegevens`, three options in `Status` and the link `Clubinstellingen`. For the rest cart, draft orders, orders, invoices and Mijn gegevens stay those of the first customer, and the homepage keeps greeting the same person, also for the sales agent's own account. Real: SALES-8.
- **Approving or rejecting a club order.** Changes only the open detail page: the row in Orders, the count above it and the block on the homepage stay as they were, nothing is sent to the club, and after a reload the order waits again. Real: CLUB-9 to CLUB-11.
- **Terms and conditions.** The link in the dialog of Goedkeuren does nothing. Real: opens Robey's terms for dealers; Robey supplies the page.
- **Size panel.** `Kopieer` next to the EAN does nothing. Real: copies the EAN.
- **Header and footer.** `Log uit`, the language choice, the newsletter button, the social icons and the service links in the footer do nothing. `Klantenservice` in the bar at the top and in the mobile menu opens Downloads. Real: the page Klantenservice.

## Open decisions at Robey

These points are open. Build what the item says until Robey answers.

- **Print prices.** Whether the dealer enters them excl. or incl. btw. Build incl. btw (CLUB-7, CLUB-8, CLUB-13).
- **Club on an own order.** The dealer can name a club at checkout. How he chooses it is open. Build the places that show the club (OD-3, CLUB-2, CLUB-3, FAC-1); an order without a club shows nothing there.
- **Order statuses.** Which statuses the ERP supplies; the label component falls back to gray for any other.

## To check on the platform

The agency checks these points in Shopify and tells Robey when something is not possible.

- **Number of a waiting club order.** Whether an order that waits for approval (a draft order in Shopify) already has its final number, and keeps it after approval (ORD-1, CLUB-12).
- **Two prefixes in one shop.** Whether order numbers can start with `B2B` and with `VO` in the same shop, depending on the order type (ORD-1).
- **Addresses.** The two points under Data in MG-4.
- **Filter colours.** How the values of the option Kleur are grouped for the filter: in the Search & Discovery app, or with a filter colour per colour in the data. And whether one option value can be in two groups, for two-colour articles (CAT-1).
- **Filter settings.** Whether the B2B portal gets the filter settings of the B2C webshop or has its own, for colour and for size (CAT-1, CAT-2). And whether the Storefront API returns the group `hidden` as a value (CAT-2).

## Not designed

Present in Robey's current B2B and not part of this handover.

- Sales agent: sending a draft order to several customers and seeing per customer whether it was put in the cart; one list of orders, invoices, credit notes, shipments and open order lines across all customers; notes per customer; a closed catalogue until a customer is chosen.
- Dealer: the returns form; cart statistics and sorting; the filters Merken and Productgroepen.
- Checkout: own reference, order notes, preferred delivery date, a comment per line. These belong to the checkout as already built. Another delivery address per order is part of this handover (MG-4).
