# Robey Clublogin portal: handover

The Clublogin portal is the B2B portal in club mode. The board of an amateur club logs in, sees its club
collection, orders on behalf of the club at its linked dealer, and the dealer approves or rejects the order. This
document describes the end state of the Clublogin portal, and only where it differs from the B2B portal.

## What is authoritative

1. **[The prototype of the Clublogin portal](https://d-odijk.github.io/robey-b2b-clublogin/voorraad.html)**. One file, every screen at
   every width. The prototype as it opens is the design; code in the file that never shows is not part of it. Each item below names its screen.
   On the site every screen name is a link that opens that screen. It is the source for sizes, colours, spacing, copy and behaviour.
2. **This document**: per screen what differs from the B2B portal, with the exact copy and a check per item.
3. **The handover of the B2B portal** (`HANDOVER-B2B`), and below it the handover of 21 September 2026
   (<https://d-odijk.github.io/robey-b2b-handover/>): everything this document does not mention.

If the prototype and this document disagree, the prototype wins for look and copy and this document for rules and
behaviour. Tell us, so we can correct the one that is wrong.

## How to read an item

Every item has the same shape.

- **Kind**:
  - **Different from B2B**: the same screen or component with other content or behaviour.
  - **Club only**: does not exist in the B2B portal.
  - **Same as B2B**: no difference; the item only points to the one in `HANDOVER-B2B`.
  - **Not in the Clublogin portal**: an element of the B2B portal that a club does not get.
- **B2B** is what the B2B portal has, with the ID of its item in `HANDOVER-B2B` where there is one.
- **Club** is the end state in the Clublogin portal. **Copy** is the on-screen text, exact and Dutch. **Done when** is the check.
- **Data** only appears when an item needs a field or source the B2B portal does not have.

## Starting point

- **Build the Clublogin portal on the B2B portal.** Where a screen has no item here, it is the same as in
  the B2B portal. Where the prototype of the Clublogin portal is behind on a detail, the B2B portal wins; the items say so.
- **The dealer's side of a club order** is in `HANDOVER-B2B`, chapter "Club orders in the dealer's account" (CLUB-1 to
  CLUB-14). It is built with the B2B portal and switched on when the Clublogin portal goes live. The club and the
  dealer look at the same order: dates and amounts must match on both sides, and status names too until the dealer approves (C-ORD-1).
- **Adopt** values, structure, behaviour and copy. **Do not adopt** the prototype's code or its example data; see
  "Prototype only: do not adopt".
- Breakpoints are those of the B2B portal: 768, 900, 1200 and 1340 px.

## Throughout, header, home, catalogue and product page

**In short.** The club sees one price everywhere: its own club price incl. btw, with the retail price struck through. Next to the full catalogue it has a page of its own with its club articles, the Clubcollectie. There is no black bar; the header shows the saldo of the club and the button Account. The home page, the footer and the account panel name the linked dealer. Downloads, shipments, invoices and everything for sales agents are not in the Clublogin portal.

Placeholders in Copy lines: `<club>` is the club's name, `<retailer>` the name of the linked dealer, `<first name>` the first name of the person who is logged in. Fixed strings are literal.

### Throughout (prototype screen: all)

#### C-GEN-1 The user is a club with one linked dealer
- **Kind:** Different from B2B
- **B2B:** The user is a dealer (company with `Klantnr.`, HDR-1, PANEL-1); a sales agent can switch between customers (PANEL-3).
- **Club:** The logged-in customer is a club. In Shopify an amateur club is a location under the company of its dealer. A club is linked to exactly one dealer, who delivers and approves its orders. A person of the club has access to the location of that club only, not to the dealer or to another club. There is no switching between companies or locations and no customer number on screen. The club's name is shown in the account panel, the mobile menu and the home banner; the first name of the logged-in person only in the home greeting.
- **Copy:** `Welkom terug,` followed by `<first name>`
- **Data:** The first name of the logged-in person (C-DATA-6). Per club: name and the linked dealer (name, address, phone, e-mail).
- **Done when:** A club login shows the club's name in the account panel and never a `Klantnr.`. No control anywhere switches to another company.

#### C-GEN-2 One price everywhere: the club price incl. btw
- **Kind:** Different from B2B
- **B2B:** The purchase price is the price; the retail price stands beside it as `Adviesprijs € …` on tiles and as its own row on the product page.
- **Club:** Every price is the club price: the retail price (adviesprijs) incl. btw minus the discount percentage of this club, rounded to cents per piece. Behind it stands the retail price, struck through, gray-6 `#5C5C5C`: product tiles, search suggestions, the product page specification row, the colour rows of the size matrix, and the cart (there gray-5 `#898989`, C-CART-7). Amounts are the quantity times the rounded price per piece. No purchase price exists anywhere in the Clublogin portal and the words `Clubkorting` and `Adviesprijs` appear on no tile, product page or cart. An article without club discount shows one price and nothing struck through.
- **Copy:** `Clubprijs`, sample `€ 38,47` with `€ 54,95` struck through
- **Data:** Per variant the retail price incl. btw and the club price. On the platform: a price list per discount percentage, with the retail price as compare-at price.
- **Done when:** No screen shows `Stukprijs` or a purchase price. A tile, the product page, the search panel and the cart show the same club price for the same article: € 54,95 at 30% is € 38,47 everywhere.

#### C-GEN-3 Outlet prices: no club discount on top
- **Kind:** Different from B2B
- **B2B:** An outlet article shows the reduced purchase price in red with the old purchase price struck through.
- **Club:** The outlet price is the retail price minus the outlet percentage (60% off € 28,95 gives € 11,58). The club discount is not applied to it: no discount on a discount. It is shown in the B2B's reduced-price style (red `#D90606`, weight 700) with the retail price struck through behind it (gray-6 `#5C5C5C`). Applies to tiles, search suggestions, the outlet product page and the cart. The filter `Korting` on the Outlet page therefore names the same percentage as the prices.
- **Copy:** `Outlet`, sample `€ 11,58 – € 11,98` with `€ 28,95 – € 29,95` struck through
- **Data:** The outlet reduction as a percentage of the retail price; a way to keep outlet articles out of the club's price list percentage.
- **Done when:** An outlet tile of an article of € 28,95 with 60% off shows € 11,58 in red for every club, whatever its discount percentage.

#### C-GEN-4 No "Prijzen verbergen"
- **Kind:** Not in the Clublogin portal
- **B2B:** A switch in the account panel and the mobile menu hides purchase prices (PRICE-1, PRICE-2, PRICE-3).
- **Club:** The switch does not exist, in neither place, and there is no hidden-prices state.
- **Copy:** None.
- **Done when:** `Prijzen verbergen` appears nowhere in the Clublogin portal.

#### C-GEN-5 Names: Clubcollectie, Clubgegevens, Account
- **Kind:** Different from B2B
- **B2B:** The club-article catalogue is called `Custom Made`, the company page `Mijn gegevens`, and the account button shows the company name (HDR-1).
- **Club:** `Custom Made` is called `Clubcollectie` everywhere (navigation, mobile menu, breadcrumb, page title, banner button). `Mijn gegevens` is called `Clubgegevens` everywhere (account panel, footer, account side menu). The account button reads `Account`. `Productie` and `Orders` as in the B2B (NAME-1, NAME-2).
- **Copy:** `Clubcollectie`, `Clubgegevens`, `Account`
- **Done when:** `Custom Made` and `Mijn gegevens` appear in no navigation, title, button or breadcrumb. A product text may still mention the Custom Made programme.

#### C-GEN-6 What a club can see: its own club articles, the catalogue and the outlet
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** A club sees three catalogues. `Clubcollectie` holds the club's own club articles (article codes starting with CM) plus a small selection of catalogue articles, each in a chosen colour, that the club uses or reorders often. `Catalogus` and `Outlet` show the full range in all colours, as in the B2B. A club never sees the club articles of another club: not in Clubcollectie, not in search, not in "Meest besteld", not by URL. Club articles carry the club's design in their own product photos; no club logo is laid over photos of catalogue articles anywhere before the cart.
  - How the portal knows which articles to show: the person who logs in is linked in Shopify to the location of the club. That location has a field with the list of its Clubcollectie. The page reads the list of the logged-in club and makes one tile of every entry, in the order of the list. It is one page for all clubs; only the list differs.
  - An entry is a club article (`CM78500`) or a catalogue article with a colour (`RS1016-502`). Photo, name, colour name, stock and price are not in the list; they come from the product. Example for BSC 68: `CM78500` becomes the tile BSC 68 Home LS, `RS1016-502` the Crossbar Shirt in green, `RS1016-100` the same shirt in white.
  - The list decides what stands on the Clubcollectie page. What the club may see, open and order, and at which price, is decided by the B2B catalogue that is assigned to the location of that club in Shopify. A new club article has to be in both. An entry that the club may not order shows no tile.
  - Robey fills the list by hand in the Shopify admin. The field is set up so that it can later be filled automatically, from Salesforce or from a file with article codes.
- **Copy:** None.
- **Data:** Per club: the list that forms its Clubcollectie, as a field on the company location in Shopify (a metafield). A Shopify collection is not enough, because it holds whole products and not one colour. Robey fills and changes the list.
- **Done when:** Two clubs open the same page and each sees its own list. Adding `RS1016-100` to the list of one club adds one tile for that club and nothing for the other; removing it takes the tile away. Searching the article code of another club's article gives no result. Opening that article's URL as this club gives no product page.

#### C-GEN-7 The linked dealer is named in five fixed places
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** The dealer is shown in: the home banner (`Levering via <retailer>`, C-HOME-1), home block 3 (C-HOME-4), the account panel (`via <retailer>`, C-HDR-5), the mobile menu (C-HDR-6) and the first footer column (`Leveringen via`, C-FOOT-1). Always the name as text, never a logo. The dealer is never a link to a dealer page; only phone (`tel:`) and e-mail (`mailto:`) are links.
- **Copy:** `Levering via`, `Levering via <retailer>`, `via <retailer>`, `Leveringen via`
- **Data:** See C-GEN-1.
- **Done when:** All five places show the same dealer name, taken from the club's link to its dealer.

#### C-GEN-9 No Downloads
- **Kind:** Not in the Clublogin portal
- **B2B:** Downloads has its own screens (`downloads`, `dlfoto`, `dllogo`, `dlcampagne`), a link in the black bar (HDR-3), a row in the mobile menu and a footer column.
- **Club:** None of these exist: no screens, no link in the header, no row in the mobile menu, no footer column.
- **Copy:** None.
- **Done when:** `Downloads` appears nowhere in the Clublogin portal and the download URLs are not reachable for a club.

#### C-GEN-10 No Open orderregels, Zendingen, Facturen, Creditnota's
- **Kind:** Not in the Clublogin portal
- **B2B:** Open orderregels and Facturen (with the credit notes in it) are pages with links in the account panel (PANEL-2), the footer (FOOT-1) and the account side menu; home block 2 links to open orderregels (HOME-2). Zendingen and Creditnota's are no pages there either (ZEN-1, CN-1).
- **Club:** The pages and all links to them do not exist. The club's account links are, in this order: `Orders`, `Conceptorders`, `Clubgegevens`.
- **Copy:** `Orders`, `Conceptorders`, `Clubgegevens`
- **Done when:** The account panel, the footer column Account and the account side menu each list exactly these three links.

#### C-GEN-11 Nothing for sales agents
- **Kind:** Not in the Clublogin portal
- **B2B:** A sales agent has `Mijn klanten` and `Wisselen` (PANEL-3, SALES-1 to SALES-8, SALES-13).
- **Club:** None of it exists.
- **Copy:** None.
- **Done when:** `Mijn klanten` and `Wisselen` appear nowhere in the Clublogin portal.

Everything else as in the B2B: tokens, order-type labels, status labels, hover rules, the comma as separator, focus rings.

### Header (prototype screen: all)

#### C-HDR-1 No black top bar
- **Kind:** Not in the Clublogin portal
- **B2B:** A 36 px black bar above the header with the delivery text and the links `Downloads` and `Klantenservice` (HDR-3).
- **Club:** The bar does not exist at any width. The page starts with the white header row (86 px high from 900 px, 76 px below). `Klantenservice` and `Retourneren` remain reachable in the footer and the mobile menu.
- **Copy:** None.
- **Done when:** The first element of the page is the header row at every width.

#### C-HDR-2 Navigation: Clubcollectie first
- **Kind:** Different from B2B
- **B2B:** `Catalogus`, `Custom Made`, `Outlet`.
- **Club:** `Clubcollectie`, `Catalogus`, `Outlet`, in this order, in the header navigation (from 900 px) and in the mobile menu. All three are plain links: no submenu or panel opens, on hover or on tap, at any width. `Outlet` stays red `#D90606`. `Clubcollectie` opens the Clubcollectie page (C-CAT-2).
- **Copy:** `Clubcollectie`, `Catalogus`, `Outlet`
- **Done when:** The first navigation item is `Clubcollectie` on desktop and in the mobile menu. `Catalogus` opens the catalogue with one click or tap at every width.

#### C-HDR-3 Saldo button left of the Account button
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Order of the buttons on the right: saldo, Account, cart, with 4 px between them; below 900 px 8 px between Account and cart (HDR-1). The saldo button is a link to Clubgegevens: a coin-stack icon with a euro sign: 21 px with stroke-width 1.43 (the euro coin 2.1), from 900 px 22 px with stroke-width 1.5 (the euro coin 2.2). It draws as high as the person icon and with the line of the cart icon next to it (HDR-1) and the saldo without decimals, 14 px (13 px below 900 px), weight 700, colour `#387B2E`. No border, transparent background; background gray-1 `#F3F3F3` on hover, on tap and while its panel is open; focus ring 2 px black, offset 2 px. Padding 0 10 px and 6 px between icon and amount from 768 px; below 768 px padding 0 11 px 0 9 px. From 1200 px hover opens the saldo panel; below 1200 px there is no panel. A click or tap always opens Clubgegevens (C-SALDO-1). The panel itself is described with the saldo.
- **Copy:** sample `€ 2.744`; `aria-label` `Saldo € 2.744,00, naar Clubgegevens`
- **Data:** The club's saldo (see the saldo section).
- **Done when:** A club without saldo has no button (C-SALDO-1). The amount in the button equals the saldo on Clubgegevens, rounded display without decimals. A click or tap goes to Clubgegevens at every width.

#### C-HDR-4 Account button reads "Account"
- **Kind:** Different from B2B
- **B2B:** The button shows the company name, at most 170 px wide, and only the icon below 768 px (HDR-1).
- **Club:** The label is the fixed word `Account`. Padding 0 10 px and 6 px between icon and label from 768 px; the arrow from 900 px as in the B2B. The label is hidden below 480 px, where only the icon remains. The person icon as in HDR-1. `aria-label` `Account`. Border, background, hover and focus as the saldo button (C-HDR-3).
- **Copy:** `Account`
- **Done when:** The button has the same width for every club. At 375 px only the icon shows; at 480 px the word shows.

#### C-HDR-5 Account panel: club, dealer, three links
- **Kind:** Different from B2B
- **B2B:** Company name with `Klantnr.` (PANEL-1), five links (PANEL-2) with `Log uit` as the last link, and the `Prijzen verbergen` switch.
- **Club:** The card stays 300 px wide. Top block, padding 18 px 20 px 4 px: `<club>` 16 px weight 700, below it `via <retailer>` 13 px gray-6, line-height 1.5, 14 px space under it. Then a block with a 1 px gray-2 line on top, padding 10 px 20 px 14 px, with the links `Orders`, `Conceptorders`, `Clubgegevens` (14 px, gray-6, line-height 29 px, none bold). `Log uit` is the last link, in the same style and without an icon (PANEL-1); nothing follows it. No customer number, no person's name, no saldo, no switch.
- **Copy:** `via <retailer>`, `Orders`, `Conceptorders`, `Clubgegevens`, `Log uit`
- **Done when:** The panel shows exactly: club name, `via <retailer>`, three links and `Log uit`.

#### C-HDR-6 Mobile menu: lower part for a club
- **Kind:** Different from B2B
- **B2B:** Below the navigation: account and service links including `Downloads`, the `Prijzen verbergen` switch, and a gray block with the company and `Klantnr.` (MENU-1).
- **Club:** Below `Clubcollectie`, `Catalogus`, `Outlet` come `Mijn account`, `Klantenservice`, `Retourneren`. No `Downloads`, no `Prijzen verbergen`, no language row. `Mijn account` opens and closes as in MENU-1, with `Orders`, `Conceptorders`, `Clubgegevens` and `Log uit`. The gray block (gray-1, padding 18 px 16 px 22 px) shows left `<club>` (14 px weight 600) with `via <retailer>` below it (12 px gray-6), and right a link to Clubgegevens: `Saldo` 13 px gray-6 followed by the saldo with decimals in weight 700, colour `#3A7F30`.
  Without saldo the right side is empty (C-SALDO-1).
- **Copy:** `Mijn account`, `Orders`, `Conceptorders`, `Clubgegevens`, `Log uit`, `Klantenservice`, `Retourneren`, `via <retailer>`, sample `Saldo € 2.744,00`
- **Done when:** The mobile menu has six rows and the gray block; `Mijn account` opens and shows the same links as the account panel; tapping the saldo opens Clubgegevens.

Everything else as in the B2B: the logo, the search field and its panel (SEARCH-1 to SEARCH-4 and SEARCH-6), the cart button with its badge (K19), the way panels open and close.

### Footer (prototype screen: all)

#### C-FOOT-1 First column: the dealer
- **Kind:** Different from B2B
- **B2B:** The first column is `Nieuwsbrief` with a text and the button `Aanmelden`.
- **Club:** The first column has the heading `Leveringen via` in the style of the other footer headings. Below it (12 px lower below 768 px), not a link and in one text style: the dealer name, street and number, postcode and town, each on its own line. Then the phone number (`tel:` link) and the e-mail address (`mailto:` link, `overflow-wrap: anywhere`). Text 15 px / 24 px at opacity .85 below 768 px, 14 px / 26 px at opacity .85 from 768 px, 15 px / 24 px at opacity 1 from 1200 px. From 1200 px the column is `flex: 0 0 350px`. On mobile the column is always open; it is not an accordion.
- **Copy:** `Leveringen via`
- **Data:** See C-GEN-1.
- **Done when:** The footer shows the name, address, phone and e-mail of the club's dealer and no newsletter form. On mobile the dealer block is visible without tapping.

#### C-FOOT-2 Account column: three links
- **Kind:** Different from B2B
- **B2B:** Five links, as the account panel (FOOT-1).
- **Club:** `Orders`, `Conceptorders`, `Clubgegevens`. The column Service is unchanged.
- **Copy:** `Account`, `Orders`, `Conceptorders`, `Clubgegevens`
- **Done when:** The column matches the account panel (C-HDR-5).

#### C-FOOT-3 No Downloads column, no social icons
- **Kind:** Not in the Clublogin portal
- **B2B:** A fourth column `Downloads` with four links, and a row of social icons.
- **Club:** Neither exists. Below 768 px there are two rows that open and close as in FOOT-1: `Account`, `Service`. From 1200 px the language choice `Nederlands` stands alone, right-aligned, in the row where the social icons were; below 1200 px it sits in the bottom row as in the B2B.
- **Copy:** `Nederlands`
- **Done when:** The footer has three columns from 768 px and no social icons at any width.

#### C-FOOT-4 Copyright line without company numbers
- **Kind:** Different from B2B
- **B2B:** `© 2026 Robey Sportswear BV, KvK 64958736, btw NL855921614B01` (numbers from 1200 px).
- **Club:** `© 2026 Robey Sportswear BV`, without the numbers at every width. As in the B2B the year shows from 1200 px and `Privacy` and `Algemene voorwaarden` from 768 px.
- **Copy:** `© 2026 Robey Sportswear BV`, `© Robey Sportswear BV`, `Privacy`, `Algemene voorwaarden`
- **Done when:** No KvK or btw number in the footer at any width.

#### C-FOOT-5 Clover top right
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** The Robey clover as inline SVG, 24 px high (about 20 px wide), fill `#B68610`, `aria-hidden="true"`. It sits in a right-aligned row of 0 px height at the top of the footer content (`display:flex; justify-content:flex-end; height:0`), so nothing else moves: its right edge is on the content edge and its top is level with the heading of the first column. Same at every width.
- **Copy:** None.
- **Done when:** The clover is visible top right in the footer at 375, 768 and 1440 px, and removing it does not move any other footer element.

Everything else as in the B2B.

### Home (prototype screen: `home`)

#### C-HOME-1 Banner: one fixed image, club name, dealer
- **Kind:** Different from B2B
- **B2B:** A campaign banner with a line above the heading (`Nieuw binnen`), a heading and the button `Bestel nu`.
- **Club:** One fixed image for all clubs, `object-position: 10% center`. Overlay below 1200 px: `linear-gradient(to top, rgba(18,18,18,.3) 0%, rgba(18,18,18,0) 55%)`; from 1200 px: `linear-gradient(to right, rgba(18,18,18,.18) 0%, rgba(18,18,18,0) 45%)`. No line above the heading. Heading `<club> Clublogin` in the B2B banner heading style. Below it `Levering via <retailer>`, opacity .9, line-height 1.5: 13 px with margin -6 px 0 14 px; from 768 px 14 px with 16 px below; from 1200 px 15 px with margin -8 px 0 20 px. Button `Naar Clubcollectie` in the B2B banner button style, to the Clubcollectie page.
- **Copy:** `<club> Clublogin`, `Levering via <retailer>`, `Naar Clubcollectie`
- **Done when:** Two clubs see the same image with their own name and dealer. The button opens Clubcollectie.

#### C-HOME-2 Block 1: orders waiting for approval, otherwise the last order
- **Kind:** Different from B2B
- **B2B:** Block 1 is `Je laatste bestelling` (B7), or the club orders that wait for approval (CLUB-14); the order of the blocks is HOME-6.
- **Club:** Title `1 bestelling wacht op goedkeuring`, or `2 bestellingen wachten op goedkeuring` with more than one. Below it `Vervalt op <day month>, <time>`, with more than one `Eerste vervalt op <day month>, <time>`: the order that expires first. Thumbnails of the articles in that order, in the B2B thumbnail style. The block links to Orders.
  With no order waiting, the block is `Je laatste bestelling` as in the B2B (B7): below it the date and the status of the club's most recent order (one of the five of C-ORD-1, in lower case), its thumbnails, and it opens that order.
- **Copy:** `1 bestelling wacht op goedkeuring`, `2 bestellingen wachten op goedkeuring`, sample `Vervalt op 5 dec, 15:00`, sample `Eerste vervalt op 5 dec, 15:00`, `Je laatste bestelling`, sample `28 november, goedgekeurd`
- **Data:** Orders of the club with status Ter goedkeuring and their expiry moment; date, status and articles of the most recent order (see the orders section).
- **Done when:** With one order waiting, the block shows its expiry moment and opens Orders. When the dealer approves that order, the block reads `Je laatste bestelling` with `goedgekeurd` and opens that order.

#### C-HOME-3 Block 2: the draft orders
- **Kind:** Different from B2B
- **B2B:** The same block, in the third place (HOME-3, HOME-6).
- **Club:** In the second place, between C-HOME-2 and the dealer. Count, date, images, link and the state without drafts as HOME-3. It counts the club's draft orders in the list Conceptorders (C-CONCEPT-1). There is no cart block on the home page; the cart is in the header.
- **Copy:** `1 conceptorder`, `3 conceptorders`, sample `Laatst gewijzigd op 11 december`, `Geen conceptorders`, `Bewaar een winkelwagen om later af te maken`
- **Data:** The club's draft orders, with their changed date and articles, from the same source as the list Conceptorders.
- **Done when:** At 375 px the block is the second of three. After deleting the last draft it reads `Geen conceptorders` and opens the cart; after saving a cart as a draft it reads `1 conceptorder` with that day's date.

#### C-HOME-4 Block 3: the dealer
- **Kind:** Different from B2B
- **B2B:** `Conceptorders` (HOME-3).
- **Club:** Not a link: a `div`, no arrow, no hover change, background stays gray-1. The title `Levering via` (15 px weight 700 from 1200 px, 14 px below) with the dealer name under it (12 px gray-6). Below it, with 6 px above: the phone number and the e-mail address on two lines, as `tel:` and `mailto:` links, 12 px gray-6, line-height 1.5, underlined with 2 px offset, black on hover, `overflow-wrap: anywhere`.
- **Copy:** `Levering via`
- **Data:** See C-GEN-1.
- **Done when:** The block itself is not clickable; phone and e-mail are. A long e-mail address does not break the layout between 900 and 1250 px.

#### C-HOME-5 No Collecties and no Categorieën
- **Kind:** Not in the Clublogin portal
- **B2B:** The sections `Collecties` and `Categorieën` on the home page.
- **Club:** Both sections do not exist. `Meest besteld door jou` is the last section and gets the bottom padding of the last section (90 px from 1200 px).
- **Copy:** None.
- **Done when:** The home page has, in order: banner, greeting with the three blocks, `Meest besteld door jou` (for a new club `Clubcollectie`, C-HOME-7), footer.

#### C-HOME-6 "Meest besteld door jou" from the club's own orders
- **Kind:** Different from B2B
- **B2B:** The dealer's most ordered articles; tiles with purchase price and `Adviesprijs € …`.
- **Club:** The club's most ordered articles: its own club articles with catalogue articles in between. Tiles as C-CAT-1 and C-CAT-3, so one tile per colour ordered.
- **Copy:** `Meest besteld`, `door jou`
- **Done when:** The row only holds articles this club has ordered, and no club article of another club.

#### C-HOME-7 A club that has not ordered yet
- **Kind:** Different from B2B
- **B2B:** The greeting without `terug`, the blocks `Klantenservice`, `Downloads` and `Conceptorders`, and the row `Meest besteld` (HOME-5).
- **Club:** Until the club has sent its first order:
  - The greeting is `Welkom,` with the first name.
  - Block 1: title `Nog geen bestellingen`, below it `<retailer> geeft eerst goedkeuring`. Not a link: no arrow, no thumbnails, no hover change, as block 3.
  - Block 2 as C-HOME-3.
  - Block 3 as C-HOME-4.
  - The row below the blocks has the heading `Clubcollectie` in place of `Meest besteld door jou` and holds the articles of the Clubcollectie, in the order of that page (C-CAT-2).
- **Copy:** `Welkom,`, `Nog geen bestellingen`, sample `Voetbalshop Amersfoort geeft eerst goedkeuring`, `Clubcollectie`
- **Done when:** A new club sees these texts and no empty row. After its first order the page shows C-HOME-2 and C-HOME-6.

Everything else as in the B2B: the greeting without links next to it (HOME-1), block layout and thumbnails.

### Catalogues and search (prototype screens: `custom`, `plp`, `outlet`, `zoek`)

#### C-CAT-1 Tiles show the club price and the struck retail price
- **Kind:** Different from B2B
- **B2B:** A tile shows the purchase price and below it `Adviesprijs € …` in 12 px gray-6.
- **Club:** A tile shows the club price (15 px, weight 700, black; 13 px below 768 px) and behind it, 8 px further on the same baseline, the retail price, 13 px (12 px below 768 px) weight 500 gray-6 struck through. A price never breaks in the middle: when the retail price does not fit behind the club price, it moves as a whole to a line of its own under it, left-aligned (flex with wrap, `white-space:nowrap`). The word `Adviesprijs` does not appear. Outlet tiles as C-GEN-3, the same build with the price in red. Applies to every tile: catalogues, search results, home.
- **Copy:** sample `€ 38,47` and `€ 54,95`, `€ 13,97 – € 14,67` and `€ 19,95 – € 20,95`
- **Done when:** In the slider on the home page at 1440 px the tile with `€ 13,97 – € 14,67` has the retail price on the second line and the tile with `€ 38,47` has both on one line. No tile contains the word `Adviesprijs`.

#### C-CAT-2 Clubcollectie page
- **Kind:** Different from B2B
- **B2B:** `Custom Made` lists the club articles of the dealer's clubs, with a filter group `Clubs`, a preset chip for the chosen club and the link `Alle N clubs`.
- **Club:** Breadcrumb `Home / Clubcollectie`, title `Clubcollectie (N)`. The page shows this club's list in the order of that list (C-GEN-6). Robey keeps the order: the club's own club articles, then the selected catalogue articles with the colours of one article next to each other, then accessories. No filter group `Clubs`, no preset filter chips, no link to other clubs. The other filter groups, sorting and the grid as on the Catalogus page. `N`, the counts in the filters and the number under `Toon meer` count tiles, so an article in two colours counts twice. The filter `Kleur` has the filter colours of CAT-1 in `HANDOVER-B2B`, only those that occur in the collection, and shows the tiles of that filter colour; a club article with two colours shows under both.
- **Copy:** `Clubcollectie`, sample `Clubcollectie (22)`
- **Data:** The club's Clubcollectie list (C-GEN-6).
- **Done when:** The page shows only tiles from the club's list, and `N` equals the number of entries in that list that the club may order. The filter column starts with `Categorie`. With the filter colour `Groen` chosen, only green tiles remain, whatever the exact green, and the title counts them.

#### C-CAT-3 Clubcollectie: one tile per colour, without swatches
- **Kind:** Club only
- **B2B:** Does not exist. A catalogue tile is one article with its colours as swatches.
- **Club:** On the Clubcollectie page and in the row on the home page (C-HOME-6, C-HOME-7) a tile is one colour of an article. Two colours of one shirt are two tiles.
  - The tile shows the photo of that colour. There are no swatches, also not on the tile of a club article.
  - The line under the name holds the article number with the colour code, a comma and the colour name, in the style of the article number on every tile. A club article shows only its article number; it is always one tile.
  - The price is that of the colour on the tile, with a range when its sizes differ (C-CAT-1).
  - A click opens the product page of the article with that colour selected. All colours stay available there.
  - Which colours are in the collection is decided per article in the club's list (C-GEN-6). No colour is added automatically.
  - On Catalogus, Outlet and in search a tile is one article with all its colours as swatches, as in the B2B.
- **Copy:** samples `RS1016-502, Green`, `RS1016-100, White`, `CM78500`
- **Data:** The club's Clubcollectie list (C-GEN-6); per colour the photo, the colour name and the prices.
- **Done when:** With the Crossbar Shirt in the list in green and white, Clubcollectie shows two tiles of that shirt without swatches, and Catalogus shows one tile with nine swatches. A click on the tile `RS1030-900, Black` opens the product page with Black selected.

#### C-CAT-4 Search finds only this club's club articles
- **Kind:** Different from B2B
- **B2B:** Search covers the catalogue, the outlet and the Custom Made articles the dealer may order.
- **Club:** The search panel and the search results page cover the catalogue, the outlet, accessories and this club's own club articles. Club articles of other clubs never match, by name or by article code. Matching rules, order, limits and the empty text as in the B2B (SEARCH-1 to SEARCH-4); an article number with a colour code finds the article in that colour (SEARCH-6), also for a club article. Prices as C-GEN-2 and C-GEN-3.
- **Copy:** None new.
- **Done when:** A search on the shared first letters of club article codes returns only this club's articles. `RS1016-502` returns Crossbar Shirt in green and a click opens it with that colour selected.

Everything else as in the B2B: Catalogus and Outlet pages, filters, sorting, labels, the search results page.

### Product page (prototype screens: `pdp`, `pdpsok`, `pdpcm`, `pdpcmprod`, `pdpuit`)

#### C-PDP-1 One price row in the specifications
- **Kind:** Different from B2B
- **B2B:** Rows `Artikelcode` (K21), `Stukprijs`, `Adviesprijs`, `Eenheid`.
- **Club:** Rows `Artikelcode`, `Clubprijs`, `Eenheid`; no `Stukprijs` and no `Adviesprijs` row. The value of `Clubprijs` is the club price (14 px, weight 700, black) followed by the retail price struck through (14 px, weight 400, gray-6). On an outlet article the row is called `Outletprijs` and the price is red `#D90606`.
- **Copy:** `Artikelcode`, `Clubprijs`, `Outletprijs`, `Eenheid`
- **Done when:** The second specification row is `Clubprijs`, and `Outletprijs` on an outlet article.

#### C-PDP-2 Matrix rows and totals at club price
- **Kind:** Different from B2B
- **B2B:** Each colour row shows the purchase price under the colour name; the row totals `Aantal` and `Prijs` use the purchase price.
- **Club:** Each colour row shows the club price in the same place and style as the B2B (12 px, gray-6) with the retail price struck through under it (11 px, gray-6). Outlet rows: label `Outlet`, outlet price (12 px, weight 700, red `#D90606`), retail price struck through. `Prijs` in the row totals is quantity times club price (8 pieces at € 38,47 gives `€ 307,76`).
- **Copy:** `Aantal`, `Prijs`
- **Done when:** Row total equals the sum of quantity times club price for that colour.

#### C-PDP-3 Breadcrumb of a club article
- **Kind:** Different from B2B
- **B2B:** `Home / Custom Made / <article>`.
- **Club:** `Home / Clubcollectie / <article>`; the middle part opens the Clubcollectie page.
- **Copy:** `Home`, `Clubcollectie`
- **Done when:** The breadcrumb of a club article names `Clubcollectie`.

#### C-PDP-4 No "Vaak samen besteld"
- **Kind:** Not in the Clublogin portal
- **B2B:** A row of tiles `Vaak samen besteld` under the size matrix.
- **Club:** The section does not exist on any product page. The page uses the bottom padding of a product page without that section: 40 px, and 112 px from 1200 px.
- **Copy:** None.
- **Done when:** The size matrix is the last block before the footer.

#### C-PDP-5 Explanation under Voorraad
- **Kind:** Same as B2B
- **Club:** As B1 in `HANDOVER-B2B`. The text under the switch for Voorraad, on two lines.

#### C-PDP-6 Explanation under Productie
- **Kind:** Same as B2B
- **Club:** As B1 in `HANDOVER-B2B`. The text under the switch for Productie.

#### C-PDP-7 Club article without stock: Productie only
- **Kind:** Same as B2B
- **Club:** As B1-PROD in `HANDOVER-B2B`. In the Clublogin portal `Bekijk winkelwagen` opens the Productie cart of the club. A catalogue article is Voorraad only and has no switch.

#### C-PDP-8 The colour of a clicked swatch lights up in the matrix
- **Kind:** Same as B2B
- **Club:** As PDP-2 in `HANDOVER-B2B`.

Everything else as in the B2B: the order-type switch and its heading `Ordertype` (B1), the backorder line per colour (B5), the Productie minimum line (B5-MIN), the silent reset to the maximum, no outlet sentence (PDP-1), photos, product text.

### Size cells (prototype screens: `pdp`, `pdpsok`, `pdpcm`, `pdpuit`)

#### C-CELL-1 Productie cell without stock line
- **Kind:** Same as B2B
- **Club:** As K10 and F1 in `HANDOVER-B2B`: the head holds the size and the info symbol and there is no stock line. The head is as high as the field below it, 44 px and 45 px from 1340 px, with size and info symbol at the top, at the same place as in a cell with a stock line, so the cell is 88 px high, 90 px from 1340 px. This holds for every size cell without a stock or status line, also the read-only ones on an order and a draft order (C-OD-9). The size panel of a Productie cell has a heading and two rows: `Levertijd` with `ongeveer 12 tot 14 weken` in bold, and `EAN` with `Kopieer`. On an order and a draft order the panel shows the `EAN` only (C-OD-9).

#### C-CELL-2 Sold-out size that does not come back: gray cell with its own size panel row
- **Kind:** Different from B2B
- **B2B:** The gray cell `uitverkocht` exists (not editable); its size panel has no row of its own.
- **Club:** Cell: stock line `uitverkocht`; input disabled, no placeholder, top line gray-3 `#C4C4C4`, background gray-1 `#F3F3F3`, `cursor: not-allowed`; no maximum. The info symbol stays and opens the size panel with the heading, one row `Nu beschikbaar` with the value `0 stuks` in bold followed by `, komt niet meer terug`, without a status dot and without `Beschikbaar vanaf`, then the `EAN` row.
- **Copy:** `uitverkocht`, `Nu beschikbaar`, `0 stuks`, `, komt niet meer terug`, `EAN`, `Kopieer`
- **Data:** Per size: "sold out and no delivery coming", as distinct from "sold out, delivery coming".
- **Done when:** A size with no stock and no incoming delivery cannot be filled in, and its panel says it does not come back and lists no delivery dates.

Everything else as in the B2B: green and orange cells, `nalevering` (B3), ordering above stock (B4), the info symbol outside the tab order (T5), the size panel for sizes in stock or in backorder, white behind the cells below 768 px (PDP-3).

## Cart, print, saldo and cost summary

**In short.** The cart has three steps: the quantities, the print and an overview. The checkout follows after that. In the second step the club chooses per article and colour what is printed on which position, and types the names and numbers per piece. The dealer sets the print prices. The cost summary is a sum incl. btw in which print and service costs are amounts of their own. Saldo is not used in the cart but in the checkout, which Robey and the agency still work out together.

### Cart: page, steps and step 1 Aantallen (prototype screen: `cart`)

The club cart is one page with three steps (Aantallen, Bedrukking, Overzicht) and a fourth stage, the checkout. The two carts Voorraad and Productie exist as in the B2B; each has its own steps, print choices and cost summary.

#### C-CART-1 No breadcrumb above the title
- **Kind:** Not in the Clublogin portal
- **B2B:** The cart shows the breadcrumb "Home / Winkelwagen" above the title.
- **Club:** No breadcrumb on the cart; the step line (C-CART-3) takes its place. The page starts with the title row. Top padding of the cart page: 24 px below 768 px, 32 px from 768 px, 40 px from 1200 px.
- **Copy:** none
- **Done when:** The cart page has no breadcrumb at any width or in any step.

#### C-CART-2 Switch to the other cart is a button
- **Kind:** Different from B2B
- **B2B:** An underlined text link "Wissel naar Productie (17)", 13 px `#5C5C5C` (CART-3).
- **Club:** An outlined button directly after the order type label, 10 px from it: swap icon 15 px, then the name and piece count of the other cart. 13 px, weight 500, `#121212`, white background, border 1 px `#E4E4E4`, radius 6 px, height 26 px (the height of the label), padding `0 9px 0 7px`, 6 px between icon and text, no wrap; hover: border `#C4C4C4`, background `#F3F3F3`; tap area 44 px high (9 px extra above and below, invisible). Shown only when the other cart holds pieces; the count follows the quantities. `aria-label` starts with the visible text: "Wissel naar Productie, 30 stuks". A click shows the other cart, at the step that cart was in (each cart keeps its own step while the user is on the cart page), scrolled to the top. Both order type labels in the title have `min-width:6.2em` with centred text, so the button does not move when switching. Below 768 px label and button wrap after the title, label first: after a short title the label stays on the first line and the button stands on the second.
- **Copy:** `Wissel naar Productie (30)`, `Wissel naar Voorraad (120)`, `Wissel naar Productie, 30 stuks`, `Wissel naar Voorraad, 120 stuks`
- **Done when:** With pieces in both carts the button shows the other cart's name and count and switches on click. With the other cart empty there is no button. At 375 px the button stands under the title and nothing is cut off.

#### C-CART-3 Step line under the title
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** A `nav` with `aria-label` "Stappen" holding an ordered list of three buttons: 1 Aantallen, 2 Bedrukking, 3 Overzicht. The checkout is not a step in the line. It stands 24 px under the title row (20 px below 768 px), on the left of a row that has the Acties menu on the right (C-CART-5); the first card follows 20 px below.
  - Each step: a circle 20 × 20 px (radius 999 px) with the number, 12 px, weight 600, then 8 px, then the name. Text 15 px from 768 px, 14 px below.
  - Current step: circle filled `#121212` with a white number, name weight 700 `#121212`, `aria-current="step"`, default cursor.
  - Done step: 1 px `#121212` ring, number `#121212`, name `#121212` weight 400. No check mark, no underline.
  - Upcoming step: 1 px `#C4C4C4` ring, number and name `#5C5C5C`.
  - Hover on a step that is not the current one: name underlined (offset 3 px).
  - Between the steps a chevron pointing right, 12 × 12 px, `#898989`, with 16 px on both sides (10 px below 768 px).
  - Tap area: buttons have 12 px padding above and below with the same negative margin, so the row stays about 26 px high.
  - Below 768 px only the current step shows its name; the other names stay in the markup for screen readers (visually hidden) and those buttons are at least 44 px wide with the circle centred.
  - In the checkout stage all three steps show as done.
  - After "Winkelwagen legen" or removing the last article, and on an empty cart that is opened, the step row is not shown. While the user types every quantity down to 0 it stays.
- **Copy:** `Stappen`, `Aantallen`, `Bedrukking`, `Overzicht`
- **Done when:** In step 2 the first step shows a black ring, the second a filled black circle with bold name, the third a gray ring. At 375 px only the current step's name is visible and every step is still reachable by name with a screen reader.

#### C-CART-4 Moving between the steps
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** All three step buttons are always clickable, forward and back; the black button in the cost summary goes one step forward (C-COST-3). There is no back button in the cost summary; back goes through the step line. Every step change scrolls to the top. Going to step 3 or to the checkout, by any route, first checks the print of step 2 (C-PRINT-12): if something is missing the user lands on (or stays in) step 2, scrolled to the first card that misses something (120 px offset from the top), with focus on the empty sponsor field or on the button that opens the names dialog. Print choices, sponsor names, names and numbers are kept when moving between steps and when quantities change. A Productie cart below its minimum per colour is not stopped by the steps. Each cart keeps its own step and its own print choices; switching carts changes neither. Opening the cart page from another page, by any link (cart icon, minicart, home page, product page, "Opnieuw in winkelwagen", a draft order), starts in step 1, for both carts; quantities, print choices, sponsor names, names and numbers are kept. Reloading the page and the back button of the browser keep the step.
- **Copy:** none
- **Done when:** With the cart in step 3, opening a product page and then the cart icon shows step 1, with all print choices still there in step 2. From step 1 a click on "Overzicht" with complete print opens step 3; with a sponsor chosen but no sponsor name it opens step 2 with focus in that field. Going back to step 1 and forward again leaves all print choices intact.

#### C-CART-5 Acties menu instead of the toolbar
- **Kind:** Different from B2B
- **B2B:** A toolbar above the cards with separate controls, among them the button "Bewaar als conceptorder" (CONCEPT-1) and "Winkelwagen legen" (CART-7).
- **Club:** No toolbar. One menu button "Acties" on the right of the step row, its right edge on the right edge of the cards, in steps 1, 2 and 3. When step line and button do not fit on one row (360 px) the button wraps to its own row below the steps, right-aligned.
  - Button: text "Acties" plus a chevron 11 px; 13 px, weight 500, `#121212`, white, border 1 px `#E4E4E4`, radius 6 px, height 26 px, padding `0 8px 0 9px`, gap 6 px; hover border `#C4C4C4`, background `#F3F3F3`; tap area 44 px high. `aria-haspopup="true"`, `aria-label` "Acties voor de winkelwagen".
  - Menu: opens under the button (6 px gap), right-aligned; min-width 210 px, white, border 1 px `#E4E4E4`, radius 5 px, padding 6 px, shadow `0 14px 30px -12px rgba(18,18,18,.3)`. Entries 13 px, padding `8px 10px`, radius 3 px, hover background `#F3F3F3`: "Bewaar als conceptorder" (opens C-DRAFT-1), a 1 px `#E4E4E4` line with 6 px above and below, "Winkelwagen legen" in red `#D90606` (stays red on hover). Closes on a click outside and on a second click on the button.
  - "Winkelwagen legen" opens the confirmation of the B2B (CART-7) with the same texts; confirming empties only the cart in view and shows the emptied state of the B2B (CART-8), without step row, without Acties and without print or overview cards; that cart is back on step 1.
  - Not shown in the checkout stage. On an empty cart it follows the step row (C-CART-3): not shown after "Winkelwagen legen" or removing the last article; still there while every quantity is typed down to 0, with "Bewaar als conceptorder" disabled (C-DRAFT-1).
- **Copy:** `Acties`, `Acties voor de winkelwagen`, `Bewaar als conceptorder`, `Winkelwagen legen`, `Winkelwagen leegmaken?`, `Alle artikelen in Winkelwagen (Voorraad) worden verwijderd. De andere winkelwagen blijft staan.`, `Alle artikelen in Winkelwagen (Productie) worden verwijderd. De andere winkelwagen blijft staan.`, `Annuleren`, `Ja, leegmaken`
- **Done when:** Steps 1 to 3 show "Acties" on the step row with exactly two entries. Emptying the Voorraad cart from step 2 leaves the Productie cart and its print choices untouched.

#### C-CART-6 No search, no Weergave menu, no image download in the cart
- **Kind:** Not in the Clublogin portal
- **B2B:** The cart toolbar has the search field "Zoek in winkelwagen" (CART-4), the menu "Weergave" (CART-5) and the button "Download afbeeldingen" (CART-6).
- **Club:** None of the three exists. Hiding empty colours stays available per article in the three-dot menu of the card ("Toon alle kleuren" / "Verberg lege kleuren"), as in the B2B.
- **Copy:** none
- **Done when:** The club cart has no search field, no "Weergave" and no "Download afbeeldingen".

#### C-CART-7 Article cards show club prices
- **Kind:** Different from B2B
- **B2B:** The article number, and under it `Stukprijs € 7,48 – € 7,98` and `Adviesprijs € 19,95 – € 20,95` (K22-CART); all amounts are the dealer's purchase amounts excl. btw.
- **Club:** Under the article name two lines: the article number (12 px, gray-6), and below it the club price (12 px, weight 700, black) with the retail price struck through behind it (gray-5 `#898989`), with a range when the sizes differ. No comma and no word between them. The price under the colour name has the same build. The amount per colour row and the amount in the card head are pieces times club price (15 pieces of € 38,47: € 577,05); no struck amount there. The club never sees a purchase price. Card build, three-dot menu, colour rows, size cells, stock line, ⓘ, backorder colours, Productie cells and the Productie minimum line are those of the B2B.
- **Copy:** `CM78508` / `€ 38,47` with `€ 54,95` struck through; `RS1016` / `€ 13,97 – € 14,67` with `€ 19,95 – € 20,95` struck through
- **Data:** club price and retail price incl. btw per variant; the dealer's purchase prices must not reach the Clublogin portal.
- **Done when:** No card in the club cart shows "stukprijs", "adviesprijs" or a purchase amount. The amount in a card head equals pieces times club price.

Everything else as in the B2B.

#### C-CART-8 Article photos open the product page
- **Kind:** Different from B2B
- **B2B:** The photo of a colour row is a link to the product page, in the cart and on an order (CART-10).
- **Club:** Every article photo is a link to the product page of that article, opened on that colour: the colour rows of step 1, the print cards of step 2, the article cards of step 3, and the article cards of an order and a draft order. Hover: the image at 85% opacity. `aria-label` "Naar productpagina <artikel>, <kleur>". Below 768 px a tap on the photo opens the product page; the rest of the row still opens and closes the row.
- **Copy:** `Naar productpagina <artikel>, <kleur>`
- **Data:** none
- **Done when:** A click on the photo of `Grip Socks`, Green on an order opens the Grip Socks product page with Green selected. The same from each of the three cart steps.

### Cart, step 2 Bedrukking (prototype screen: `cart`)

#### C-PRINT-1 One print card per article and colour
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Step 2 lists one card for every article and colour that has pieces in this cart, in cart order. Card: background `#F3F3F3`, 20 px above each card. From 900 px: border 1 px `#E4E4E4`, radius 5 px, padding `18px 24px`. 768 to 899 px: same with padding `16px 18px`. Below 768 px: no border, radius 10 px, padding 16 px.
  - Head: photo 44 × 55 px on white; name 15 px, weight 700; under it 12 px `#5C5C5C` the article-colour code and colour name ("RS1016-100, White") and on the next line the piece count ("15 stuks", "1 stuk").
  - Switch "Bedrukken" per card: `role="switch"` with `aria-checked`; track 34 × 20 px, knob 16 px, on = `#121212`; label 14 px, weight 600; row min-height 44 px. Off by default. Off: the card shows only its head and the switch. On: the card opens with the drawing (C-PRINT-3) and the choice lists (C-PRINT-4).
  - From 1200 px the head and the body share a grid `276px 1fr` with a 64 px column gap: photo and name left, switch at the start of the right column. 768 to 1199 px: same grid, 40 px gap. Below 768 px: one column; the switch row is indented 56 px (under the name).
  - Switching off keeps the choices; switching on again shows them. A card that is off costs nothing and shows "Geen" in step 3.
- **Copy:** `Bedrukken`, `RS1016-100, White`, `15 stuks`, `1 stuk`
- **Done when:** A cart with three articles in four colours shows four cards, all switched off. Switching one on opens only that card.

#### C-PRINT-2 Article that cannot be printed
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** An article without a print template (for example socks) still gets its card, with the text "Geen bedrukking mogelijk" (13 px `#5C5C5C`) in the place of the switch. Step 3 shows "Niet mogelijk" for it.
- **Copy:** `Geen bedrukking mogelijk`, `Niet mogelijk`
- **Data:** per product: whether it has a print template (C-PRINT-6).
- **Done when:** An article without template shows no switch and never blocks the steps.

#### C-PRINT-3 Drawing with lettered positions
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** A line drawing of the template as inline SVG, one unit is one pixel, in a column of 276 px. Front and back stand side by side and the front overlaps the back: 252 px wide (shirt, custom, top, jas), 246 px (sporttas), 200 px (short), 132 px (broek). A rugzak shows the front only, 134 px. Outline 1.4 px and inner lines (seam, collar, zip, waistband, bag pocket) 0.7 px, both `#121212`, filled white. The inside of the neck, collar or waistband on the front is filled `#D9D9D9` with a 0.7 px line. Drawing order: back, front, inside, inner lines, logo, positions. Where the Robey logo sits on the product, the drawing shows it in `#898989` as a landmark: it is not a position, without hover or click. Every position the article allows is a rectangle (1.2 px `#121212` line, white, radius 2 px) with its letter (11 px, weight 700). A position with a choice: black fill with a white letter. The position whose list has focus or hover: fill and line gold `#B58521`, white letter. A click on a position puts focus on its choice list. Positions the article does not allow are not drawn. Below 768 px the drawing stands between the switch and the lists.
- **Copy:** none
- **Done when:** Choosing "Clublogo" for A turns rectangle A black. Focus in the list of B turns rectangle B gold. A click on rectangle E moves focus to the list of E. A click on the logo does nothing.

#### C-PRINT-4 Choice list per position
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Per allowed position one row: the letter in a square (20 × 20 px, border 1 px `#121212`, radius 2 px, 12 px weight 700; with a choice: black with a white letter), a `select`, and the price per piece.
  - Select: 228 px wide from 768 px, full width of the column below; height 40 px from 1200 px, 44 px below; 14 px (16 px below 1200 px); radius 3 px; padding `0 36px 0 12px` with a chevron right. Without a choice: border `#C4C4C4`, text `#5C5C5C`. With a choice: border and text `#121212`. Focus outline 2 px `#121212`, offset 2 px. `aria-label` "Plek A, borst links" (letter and position name).
  - Options: "Geen" first, then in this fixed order Clublogo, Sponsor één kleur, Sponsor multicolor, Naam, Rugnummer, Klein nummer, Initialen: only the kinds the template allows on that position, also a kind for which the dealer has set no price (C-PRINT-7). Every kind may be chosen on several positions of the same card, each position with its own price.
  - Price per piece after the select: 13 px `#5C5C5C`, a 56 px column (right-aligned below 768 px), empty while "Geen". Without a price it reads "Prijs in overleg" on two lines (line height 16 px).
  - The rows stand in letter order. From 1200 px in two columns, 32 px apart, the first half left (rounded up): eleven positions give A to F left and G to K right. Below 1200 px in one column. Letters can skip (jas has no C and no I). Rows 4 px padding above and below.
- **Copy:** `Geen`, `Clublogo`, `Sponsor één kleur`, `Sponsor multicolor`, `Naam`, `Rugnummer`, `Klein nummer`, `Initialen`, `Plek A, borst links`, `€ 2,50`, `Prijs in overleg`
- **Done when:** "Clublogo" can be chosen on A and on C at the same time and costs twice the price per piece. The price after the list follows the size of the position (small or large).

#### C-PRINT-5 Sponsor name
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** When a sponsor kind is chosen on a position, a text field appears under that select, same width: placeholder "Naam sponsor", `aria-label` "Naam sponsor op plek C"; height 40 px from 1200 px and 44 px below; border 1 px `#C4C4C4`, radius 3 px; 14 px (16 px below 1200 px). Required (C-PRINT-12). Each sponsor position has its own name. There is no file upload: club and dealer exchange the logo file themselves.
- **Copy:** `Naam sponsor`, `Naam sponsor op plek C`
- **Data:** sponsor name per article, colour and position, as text on the order line.
- **Done when:** Choosing a sponsor kind shows the field; choosing "Geen" removes it; the name returns in step 3 under the kind.

#### C-PRINT-6 Templates: positions and what is allowed where
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Every article that can be printed has one template, the same for all its colours. A template names the positions: letter, name, side (front or back), size (small or large) and the kinds allowed there. An article may use a subset of the positions of its template. Robey manages the templates itself (C-PRINT-13); the eight below are the ones to start with. Left and right are those of the wearer; on a bag as seen from the front. "sponsor" stands for both sponsor kinds.
  - shirt (shirts with short or long sleeves, polos, goalkeeper shirts): A Borst links (small: Clublogo, sponsor, Klein nummer, Initialen), B Borst rechts (small: Klein nummer, Initialen), C Borst midden (large: sponsor, Clublogo, Klein nummer, Initialen), D Mouw links (small: sponsor), E Mouw rechts (small: sponsor), F Rug boven (back, large: Naam, sponsor), G Rug midden (back, large: Rugnummer), H Rug onder (back, large: sponsor, Naam), I Onder de hals (small: Klein nummer, Initialen, Clublogo), J Onderkant rechts (small: Klein nummer, Initialen), K Onderkant links (small: Klein nummer, Initialen). A polo has no I.
  - custom (Custom Made shirts): C, D, E, F, G and H as on the shirt, on the same drawing.
  - top (training tops with a half zip, sweaters, hoodies without a full zip): as the shirt, without I.
  - jas (everything with a full zip: tops, hoodies, jackets): as the shirt, without C and I. A bodywarmer has no D and E.
  - short (shorts, skirts) and broek (trousers): A Pijp links and B Pijp rechts (both small: Clublogo, sponsor, Klein nummer, Initialen).
  - sporttas (sports bags, team bag, trolley): A Bak links, B Bak midden, C Bak rechts (all small, on the front of the bottom compartment: Clublogo, sponsor, Naam, Klein nummer, Initialen) and D Achterkant midden (back, large: Clublogo, sponsor). A bag without a bottom compartment (team bag, trolley) has only D.
  - rugzak (backpacks): A Voorkant (large), B Onderkant (small), C Zijvak links and D Zijvak rechts (small), all four Clublogo, sponsor, Naam, Klein nummer, Initialen.
  - On shirt, custom, top and jas the same letter is the same position.
  - No template, so no print: socks, underwear, shoes, bibs, gym bag, ball bags, water bag, airplane trolley, other accessories.
  - The product type alone does not tell which template an article has: half and full zip tops share one type and differ in the `subgroup:` tag, and hoodies with and without a full zip are not told apart. An article therefore can be linked to a template by itself, and that link goes before the one of its category.
- **Copy:** `Borst links`, `Borst rechts`, `Borst midden`, `Mouw links`, `Mouw rechts`, `Rug boven`, `Rug midden`, `Rug onder`, `Onder de hals`, `Onderkant rechts`, `Onderkant links`, `Pijp links`, `Pijp rechts`, `Bak links`, `Bak midden`, `Bak rechts`, `Achterkant midden`, `Voorkant`, `Onderkant`, `Zijvak links`, `Zijvak rechts`
- **Data:** the template of a product, through its category or set on the product itself; optionally the subset of positions for that product. The template itself: C-PRINT-13. The drawings and the data of these eight templates are in the script of the prototype (`DRUK_SOORT`, `DRUK_PLEKKEN`).
- **Done when:** A shirt shows eleven positions on a front and a back; a short shows two, both on the front; a jas shows nine, without C and I; a Custom Made shirt shows only C to H, in the drawing and in the lists.

#### C-PRINT-7 Print prices per club and what print costs
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** The dealer sets one price per piece for every kind, or two (a small and a large position) for a kind whose price differs by size. With the seven kinds to start with that makes nine: Clublogo, Naam, Rugnummer, Klein nummer, Initialen, and for Sponsor één kleur and Sponsor multicolor one for small and one for large. He sets them once as `Standaard` for all his clubs, and per club only the prices that differ (card Bedrukkingsprijzen on the page Clubinstellingen of the B2B portal, CLUB-13). The price a club sees is its own price; without one the default; without that there is no price. Without a price (for a sponsor: for that size) the club can still choose the kind: everywhere the price or amount would stand it reads "Prijs in overleg", and it does not count in any total. A price of € 0,00 is free and shows as € 0,00. Clublogo and both sponsor kinds are on every piece of the card: pieces of that colour times the price. Naam, Rugnummer, Klein nummer and Initialen are per piece: only pieces where that field is filled count (C-PRINT-9). A kind on several positions counts once for every position. The sum of all cards of this cart is the amount "Bedrukking" in the cost summary, updated at once. A changed price applies to new orders only. The dealer enters the prices incl. btw and the club sees the same prices. Club discount does not apply to print; saldo does not pay print.
- **Copy:** `Prijs in overleg`
- **Data:** per dealer the default prices and per club the prices that differ, set by the dealer and stored server-side; the club receives only the resulting prices. On the order line: per position the kind, the price per piece and the number of pieces.
- **Done when:** 15 pieces with Clublogo (€ 2,50) and a large one-colour sponsor (€ 5,00) give € 112,50. Adding Naam (€ 3,50) and Rugnummer (€ 3,00) with two pieces filled in each gives € 125,50. "Sponsor multicolor", which has no price in the prototype, can be chosen and leaves every total as it was.

#### C-PRINT-8 "Zelfde als <kleur>"
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** When another colour of the same article in this cart already has print choices that differ from this card, the card shows next to the switch a button styled as a link, "Zelfde als White" (13 px `#5C5C5C`, underlined; the name of that colour). A click switches this card on and copies the positions, kinds and sponsor names of that colour; names and numbers are copied per size, only into pieces that are still empty. The link disappears once both cards are equal.
- **Copy:** `Zelfde als White`
- **Done when:** With print set on White, the Black card of the same article offers "Zelfde als White" and one click gives it the same positions and sponsor names.

#### C-PRINT-9 Button and count for names and numbers on the card
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** As soon as a card has at least one per-piece kind (Naam, Rugnummer, Klein nummer, Initialen), a block appears under the last column of lists, indented 30 px (aligned with the selects), 12 px above it: a black button (44 px high, 14 px weight 700, padding `0 18px`) that opens the dialog of C-PRINT-10, and the count to the right of it, 12 px apart. Where that does not fit, the count stands 8 px under the button.
  - Every per-piece kind asks for a field: name (Naam), number (Rugnummer and Klein nummer) or initials (Initialen). A piece has one value per field, used on every position with a kind of that field: the same number goes on the back and on the chest, and is typed once.
  - Button label follows the chosen kinds: "Namen invullen", "Rugnummers invullen", "Nummers invullen", "Initialen invullen", "Namen en rugnummers invullen". Rule: name and initials are texts, number is a number. One kind gives its own plural ("Namen", "Initialen", "Rugnummers"; "Nummers" for Klein nummer); Rugnummer and Klein nummer together give "Nummers"; name and initials together give "Namen"; a text and a number are joined with "en". The dialog title and the row in step 3 and on an order use the same words.
  - Count, 13 px `#5C5C5C`: with one kind "13 van 15 ingevuld", with two or more "13 van 15 volledig ingevuld" (a piece counts when every chosen field of that piece is filled). While at least one piece but not all are complete the count is a yellow label: background `#FFE9A8`, text `#4D3A00`, weight 600, padding `3px 8px`, radius 6 px.
  - An empty field means: nothing of that kind on that piece, and no cost for it. A field with only a dash means the same, but counts as filled in.
- **Copy:** `Namen invullen`, `Rugnummers invullen`, `Nummers invullen`, `Initialen invullen`, `Namen en rugnummers invullen`, `Namen en nummers invullen`, `0 van 15 volledig ingevuld`, `13 van 15 ingevuld`
- **Done when:** With Naam and Rugnummer chosen the button reads "Namen en rugnummers invullen" and the count "0 van 15 volledig ingevuld". After one complete piece the count is a yellow label "1 van 15 volledig ingevuld". With Rugnummer on G and Klein nummer on B the button reads "Nummers invullen", and one filled number costs both prices for that piece.

#### C-PRINT-10 Dialog for names and numbers per piece
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** A modal dialog (`role="dialog"`, `aria-modal="true"`, focus stays inside, Esc closes). Below 768 px it fills the screen. From 768 px a white card 620 px wide, at most the viewport height minus 64 px, radius 10 px, shadow `0 24px 50px -16px rgba(18,18,18,.4)`, on a backdrop `rgba(18,18,18,.45)`.
  - Head (padding `22px 24px 8px`; `16px 16px 8px` below 768 px): title 18 px weight 800, named after the kinds ("Namen", "Rugnummers", "Namen en rugnummers", ...); under it 13 px `#5C5C5C` the article, colour and piece count (`1 stuk` for one); then one line 14 px: "Wil je een item zonder naam of rugnummer? Laat het dan leeg." (with one field: "zonder naam?", "zonder rugnummer?" or "zonder klein nummer?"; with three: "zonder naam, nummer of initialen?"). Close button 44 × 44 px top right, `aria-label` "Sluiten".
  - Table (scrolls inside the dialog): a sticky header row "Maat" plus one column per field, always in the order name, number, initials (13 px weight 600). The header is the name of the kind; "Nummer" when Rugnummer and Klein nummer are both chosen; then one row per piece, in size order, with the size (14 px weight 600) and one input per field. Grid `56px repeat(k, 1fr)` with 8 px gap (first column 44 px below 768 px). Inputs: height 40 px, 16 px, border 1 px `#C4C4C4`, radius 3 px, padding `0 10px`; `aria-label` "Naam, maat 152".
  - Text fields (name, initials): at most 20 characters. Number field: `inputmode="numeric"`, digits only, at most 3, or one dash (C-PRINT-9). A phone keyboard with digits only has no dash; leaving the field empty means the same.
  - Enter moves to the same column one row down. Pasting from a spreadsheet fills from the focused field: a tab goes to the next column, a line break to the next row.
  - Footer (border-top 1 px `#E4E4E4`, padding `14px 24px`; `12px 16px` below 768 px): left the counts per field, one per line, 13 px `#5C5C5C` ("2 van 15 namen", "2 van 15 rugnummers"); right the black button "Klaar" (48 px high).
  - Values are stored as typed, per piece, and survive closing, step changes and quantity changes of other sizes.
- **Copy:** `Namen en rugnummers`, `Crossbar Shirt, White, 15 stuks`, `Wil je een item zonder naam of rugnummer? Laat het dan leeg.`, `Wil je een item zonder naam? Laat het dan leeg.`, `Wil je een item zonder rugnummer? Laat het dan leeg.`, `Maat`, `Naam`, `Rugnummer`, `Klein nummer`, `Nummer`, `Initialen`, `Naam, maat 152`, `2 van 15 namen`, `2 van 15 rugnummers`, `Klaar`, `Sluiten`
- **Data:** per piece of an order line: size plus name, number or initials, stored with the line.
- **Done when:** 15 pieces give 15 rows. Pasting two columns of ten lines fills ten names and ten numbers. Rugnummer and Klein nummer together give one column. A letter typed in Rugnummer is refused, a dash is accepted. At 375 px the dialog covers the whole screen.

#### C-PRINT-11 Closing the dialog while partly filled
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Closing (Klaar, the cross, the backdrop, Esc) with nothing filled or everything filled closes at once. Partly filled (at least one field has a value and at least one is empty): the dialog stays, the empty fields turn yellow (background `#FCF5D9`, border `#C99A00`) and the footer is replaced by a question on `#FCF5D9` with `role="alert"`: the text (14 px weight 600) "Niet alle namen en rugnummers zijn ingevuld." (only the kinds that are partly empty: "namen", "rugnummers", ...), an outline button "Invullen" (has focus; brings the normal footer back and puts the cursor in the first empty field) and a black button "Zo laten" (closes). From 768 px text and buttons on one line (padding `14px 24px`); below 768 px the text above two equal-width buttons (padding `12px 16px 14px`, 10 px between them). Esc at the question equals "Zo laten". After closing, focus returns to the control that opened the dialog.
- **Copy:** `Niet alle namen en rugnummers zijn ingevuld.`, `Niet alle namen zijn ingevuld.`, `Niet alle rugnummers zijn ingevuld.`, `Invullen`, `Zo laten`
- **Done when:** With 15 names and no back number filled, "Klaar" asks about the back numbers. With 13 of 15 names filled, "Klaar" shows the question and marks the two empty fields yellow. "Invullen" puts the cursor in the first of them. "Zo laten" closes and the card shows "13 van 15 ingevuld" as a yellow label.

#### C-PRINT-12 What blocks going on from step 2
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Two things block step 3 and the checkout; nothing else does.
  - A sponsor kind without a name: the field gets a `#D90606` border and `aria-invalid="true"`, with under it "Vul de naam van de sponsor in." (13 px `#D90606`).
  - A per-piece kind whose column is empty for every piece: the count on the card turns `#D90606`, with on a line of its own under it "Vul de namen in om verder te gaan." ("de rugnummers", "de namen en rugnummers", ... after the kinds that are empty).
  A partly filled column does not block. The messages disappear as soon as the field or column is filled. Landing position and focus: C-CART-4.
- **Copy:** `Vul de naam van de sponsor in.`, `Vul de namen in om verder te gaan.`, `Vul de rugnummers in om verder te gaan.`, `Vul de namen en rugnummers in om verder te gaan.`
- **Done when:** With Naam chosen and no name typed, "Naar overzicht" stays in step 2 and shows the red line; after one name it goes through.

#### C-PRINT-13 Print setup is data that Robey manages
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Robey adds, changes and switches off templates, positions and print kinds without development work. The number of templates, positions and kinds is not fixed: drawing, lists, columns, prices and totals follow the data, here, on orders and in the B2B portal.
  - Template: name, drawing, the product categories and articles it belongs to, and per article optionally a subset of its positions.
  - Position: a fixed id, letter, name, side (front or back), size (small or large), place in the drawing (x, y, width, height) and the allowed kinds.
  - Kind: a fixed id, name, order in the list, on every piece or per piece, the field it asks for (none, sponsor name, name, number or initials; C-PRINT-5, C-PRINT-9), and whether the price differs by size.
  - Drawing: width and height, outlines (from back to front), the inside of neck, collar or waistband, inner lines and the place of the Robey logo (C-PRINT-3).
  - Prices: the price list of the dealer shows one row per kind that is switched on, two when the price differs by size. A new kind has no price until the dealer sets one: `Prijs in overleg` (C-PRINT-7).
  - A placed order keeps what was ordered: letter, position name, kind and price are stored on the order line and never read from the template again.
  - What is switched off can no longer be chosen, but stays readable on orders. Nothing that is used on an order is deleted.
  - Check on saving: within a template every position has its own letter, a place in the drawing and at least one allowed kind.
- **Copy:** none
- **Data:** templates, positions, kinds and drawings as above, one set for all dealers and clubs.
- **Done when:** Robey adds a template with three positions and a new kind and links an article to it; the club can choose them, sees the price of the dealer and finds them back on the order, without a code change. After a position is switched off, an order placed before still shows it.

Everything else as in the B2B.

### Cart, step 3 Overzicht and the checkout (prototype screen: `cart`)

#### C-SEND-1 Step 3: read-only article cards
- **Kind:** Club only
- **B2B:** Does not exist; the dealer goes from the cart straight to the checkout.
- **Club:** Step 3 shows one card per article and colour with pieces, and the cost summary. No section title on screen (an `h2` "Overzicht bestelling" for screen readers only). Nothing can be deleted and no quantity can be typed here.
  - Card: as the print card (C-PRINT-1: same background, border, radius and padding per width, 20 px between cards).
  - Head: photo 44 × 55 px; name 17 px weight 700 from 768 px, 15 px below; under it 12 px `#5C5C5C` "RS1016-100, White"; right the amount of the articles at club price, weight 800: 20 px from 900 px, 18 px from 768 px, 15 px below. No piece count in the head.
  - Under the head (16 px) a white box, border 1 px `#E4E4E4`, radius 5 px, with rows separated by 1 px `#E4E4E4` lines. Row padding `18px 20px` from 768 px, 16 px below. From 768 px a row is a grid `96px 1fr` with 16 px gap, label and first line on one baseline; below 768 px the label stands above the content. Labels 13 px `#5C5C5C`; content 14 px.
  - Row "Aantal": the size cells of step 1, only the sizes with a quantity, with the stock line and the ⓘ (reachable with Tab, opens the size panel) exactly as in step 1; the quantity is text (14 px weight 700) on the fill of step 1 (green, orange for backorder or more than in stock, blue for Productie; Productie cells without stock line). From 768 px cells of the fixed cell width, wrapping; below 768 px three per row, 6 px gap. 12 px under the cells: "15 stuks" (15 px weight 700) and the link "Wijzigen".
  - "Wijzigen" at Aantal (14 px `#5C5C5C`, underlined; tap area 44 px high through 12 px padding with equal negative margin; `aria-label` "Aantallen wijzigen, Crossbar Shirt White"): goes to step 1, scrolls to that card, opens that colour row on mobile and puts focus on the first size of that colour that has a quantity.
- **Copy:** `Overzicht bestelling`, `Aantal`, `15 stuks`, `Wijzigen`, `Aantallen wijzigen, Crossbar Shirt White`
- **Done when:** A colour with five filled sizes shows five cells, none editable. "Wijzigen" lands in step 1 with the cursor in the first filled size of that colour.

#### C-SEND-2 Step 3: the print per article
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Row "Bedrukking" in the white box. Content: "Geen" (switch off or nothing chosen), "Niet mogelijk" (no template), or one line per chosen position, 8 px apart, each at most 400 px wide: the letter square (as C-PRINT-4), the kind (14 px), the sum "15 × € 2,50" (13 px `#5C5C5C`, right-aligned) and the amount (right-aligned). Grid from 768 px `20px 1fr 84px 72px`; below 768 px `20px 1fr 76px` with the sum on its own line under the kind. A sponsor name stands on its own line under the kind, 13 px `#5C5C5C`. For a per-piece kind the sum counts the filled pieces ("2 × € 3,50"). With more than one line, of which at least one has a price, a closing line "Totaal bedrukking" with the amount, weight 600, a 1 px `#E4E4E4` line above it (8 px margin and padding), the label right-aligned next to the amount. No "Wijzigen" here: print is changed through step 2 in the step line.
- **Copy:** `Bedrukking`, `Geen`, `Niet mogelijk`, `15 × € 2,50`, `€ 37,50`, `Prijs in overleg`, `Totaal bedrukking`
- **Done when:** A card with logo, sponsor, name and number shows four lines and "Totaal bedrukking" equal to their sum; the sum of all cards equals "Bedrukking" in the cost summary.

#### C-SEND-3 Step 3: names and numbers per article
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Only when the card has a per-piece kind: a third row, labelled like the dialog title ("Namen", "Namen en rugnummers", ...). Content: the count of C-PRINT-9 ("15 van 15 volledig ingevuld"; yellow label while incomplete) and a link "Wijzigen" (same style as in C-SEND-1; `aria-label` "Namen en rugnummers wijzigen, Crossbar Shirt White") that opens the dialog of C-PRINT-10 on top of step 3. After closing, the count and the print amounts are updated and focus returns to the link. The names themselves are not listed in step 3.
- **Copy:** `Namen en rugnummers`, `1 van 15 volledig ingevuld`, `Wijzigen`, `Namen en rugnummers wijzigen, Crossbar Shirt White`
- **Done when:** Filling two more names through "Wijzigen" raises the count and the amount of the line "Naam" without leaving step 3.

#### C-SEND-4 Step 3 has no order fields and no saldo choice
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Step 3 contains only the article cards and the cost summary. Nothing about the order itself is asked in the portal; that belongs to the checkout (C-SEND-5). The button in the cost summary reads "Afronden" and opens the checkout after the check of C-PRINT-12, also when names were changed in step 3.
- **Copy:** `Afronden`
- **Done when:** Step 3 has no input field. "Afronden" with valid print leaves the portal cart for the checkout.

#### C-SEND-5 Checkout: sending the order to the dealer
- **Kind:** Different from B2B
- **B2B:** "Afrekenen" opens the checkout, where the dealer places the order with the brand (KO-2).
- **Club:** "Afronden" opens the platform checkout in the brand's style, for the cart in view only (Voorraad and Productie are sent separately). The club does not pay there: it sends the order to its dealer, who approves or rejects it. The content of the checkout is not fixed yet: Robey and the agency work it out together. What is certain:
  - delivery: in consultation with the dealer (`Levering in overleg met <retailer>`); the club chooses no delivery option and no address;
  - payment: on the dealer's invoice, no payment method to choose;
  - at least these are in it: the use of saldo (C-SALDO-3), the reference, the desired delivery date, the club and a remark. Which other fields there are, and how all of them look, follows later;
  - the amounts of the cost summary (C-COST-1), print and service costs included;
  - the button "Bestelling versturen".
  After sending: stock for a Voorraad order is held for 72 hours; weekends and public holidays count. The number of hours is a setting. If the dealer does not accept within that time the order expires, and the club can put it back in the cart from the page of that order (C-OD-12). The order appears in the club's Orders with the status "Ter goedkeuring" and at the dealer as a club order waiting for approval (HANDOVER-B2B CLUB-1 to CLUB-14; `Vervalt op` there is the same moment).
  The prototype has no checkout: it shows a placeholder (a dashed box, at most 640 px wide) with this content as a list and the link "Terug naar het overzicht"; cards, cost summary and Acties are hidden there. Do not build the placeholder.
- **Copy:** `Bestelling versturen`
- **Data:** the order number, issued by Shopify when the club sends the order; it stays the same after approval; the order is created as a draft order that is completed when the dealer approves; stock reservation until 72 hours after sending; the linked dealer of the club (name, address) as fixed delivery address; the reference, desired delivery date and remark stored with the order, and the person who was logged in (CLUB-6); print per line as information (C-PRINT-5, C-PRINT-7, C-PRINT-10); the print total and the service costs of the order, so every total shows what the club pays. The order the dealer places with Robey on approval holds the articles only; how the platform keeps the two apart is for the agency to work out (see "To verify on the platform").
- **Done when:** A sent order has status "Ter goedkeuring", carries the reference, print per line and names per piece, and reserves stock until 72 hours later. The dealer sees it under CLUB-1. The club never chooses a payment method or a delivery address.

#### C-SEND-6 The cart after sending
- **Kind:** Club only
- **B2B:** Does not exist as a club rule; a dealer's cart is emptied by the checkout.
- **Club:** After "Bestelling versturen" the sent cart is empty, with its print choices, sponsor names, names and numbers gone; the other cart is untouched. Draft orders are not touched: a draft order stays in Conceptorders until the club deletes it. The confirmation the club sees after sending is not designed (none of this paragraph is in the prototype).
- **Copy:** none
- **Done when:** After sending the Voorraad cart, the header count equals the Productie cart and Conceptorders lists the same draft orders as before.

Everything else as in the B2B.

### Cost summary in the cart (prototype screen: `cart`)

#### C-COST-1 Pieces and four amounts, as a sum incl. btw
- **Kind:** Different from B2B
- **B2B:** Totaal aantal, Subtotaal, Aanvullende korting (30%), Verzendkosten, a divider, Totaal excl. btw (K5).
- **Club:** Shown under the cards in steps 1, 2 and 3 with the same amounts, per cart; not shown for an empty cart. Heading "Kostenoverzicht" for screen readers only. Blocks, in this order:
  1. "Totaal aantal": the pieces in this cart, "120".
  2. "Subtotaal": pieces times club price, incl. btw.
  3. "Bedrukking": the print total of this cart (C-PRINT-7); "€ 0,00" without print. Print without a price does not count; its line in the article card reads `Prijs in overleg`. When none of the print has a price the amount reads "In overleg".
  4. "Servicekosten": C-COST-2; "€ 0,00" when they do not apply.
  5. a divider, then "Totaal incl. btw" = 2 + 3 + 4.
  There is no discount line, no "Na korting", no "Verzendkosten", no free-shipping text and no saldo line. Amounts update while typing quantities and choosing print.
- **Copy:** `Kostenoverzicht`, `Totaal aantal`, `Subtotaal`, `Bedrukking`, `In overleg`, `Servicekosten`, `Totaal incl. btw`
- **Data:** club prices (C-GEN-2); print prices per club; service-cost amount and threshold.
- **Done when:** € 2.841,90 + € 160,00 + € 0,00 shows as total € 3.001,90. The club cart never shows "Clubkorting", "excl. btw", "Verzendkosten" or "Na korting".

#### C-COST-2 Servicekosten with explanation
- **Kind:** Club only
- **B2B:** Does not exist; the dealer has Verzendkosten with an ⓘ (KO-1).
- **Club:** A fixed amount per order when the cart holds pieces and its Subtotaal (after club discount, without print) is below the threshold; otherwise € 0,00. Prototype values: € 7,50 below € 150. Only while the costs apply, an ⓘ button stands right after the label: symbol 12 px (a `#898989` disc with a white i), tap area 24 × 24 px that does not change the line height (`vertical-align:top`, block margins `calc((1lh - 24px) / 2)`), `aria-label` "Wanneer betaal je servicekosten?", `aria-expanded`. It opens a popup above the block, left edge on the block: 320 px wide (below 900 px as wide as the cost summary), white, border 1 px `#E4E4E4`, radius 3 px, padding `12px 14px`, 13 px, line height 1.45, shadow `0 4px 12px rgba(18,18,18,.12)`, with the text "Is het subtotaal € 150 of meer? Dan rekenen we geen servicekosten." (non-breaking space in "€ 150"). A click elsewhere closes it; Esc closes it and returns focus to the button. The amount in the text is the threshold setting.
- **Copy:** `Servicekosten`, `Wanneer betaal je servicekosten?`, `Is het subtotaal € 150 of meer? Dan rekenen we geen servicekosten.`
- **Data:** service-cost amount and threshold (settings, not per club in the prototype).
- **Done when:** Two pieces of € 38,47 give Subtotaal € 76,94, Servicekosten € 7,50 with an ⓘ, Totaal € 84,44. At a subtotal of € 150,00 or more the block reads € 0,00 without ⓘ.

#### C-COST-3 One button that names the next step
- **Kind:** Different from B2B
- **B2B:** A black button "Afrekenen" with a chevron, 176 px wide from 1024 px (KO-2).
- **Club:** The same black button (`#121212`, white text 15 px weight 700, height 46 px, radius 3 px, chevron 14 px with stroke 2.5 after the text, 9 px gap) with the text of the next step: "Naar bedrukking" in step 1, "Naar overzicht" in step 2, "Afronden" in step 3. From 900 px: padding `0 24px`, min-width 193 px (so the amounts do not move between steps), 80 px after the total. 768 to 899 px: min-width 186 px, padding `0 20px`, right-aligned under the amounts. Below 768 px: full width, 48 px high. No back button next to it.
- **Copy:** `Naar bedrukking`, `Naar overzicht`, `Afronden`
- **Done when:** The button is equally wide in all three steps at 1280 px and the total does not shift when the step changes.

#### C-COST-4 Layout per width
- **Kind:** Different from B2B
- **B2B:** White bar pinned to the bottom from 768 px: one row of 86 px from 1024 px; from 768 to 1023 px five blocks in a row with a full-width button below (148 px); a gray block below 768 px (K4, K5).
- **Club:** Same bar and same text styles as K4 and K5 (white to the screen edges, `position:sticky; bottom:0`, 20 px padding above and below, 1 px `#E4E4E4` top line only while it floats over the cards, 12 px margin above when it rests at the end of the page; labels 13 px weight 400 `#5C5C5C`, values 18 px weight 600 with tabular figures, total label 13 px weight 600 `#121212`, total value 24 px weight 800 with −0.01em, a 1 px `#C4C4C4` divider before the total, blocks spread evenly). Differences:
  - From 900 px the five blocks stand in one row with the button on the same row (86 px high) when it fits; with longer amounts between 900 and about 980 px the button drops to a second row (bar 144 px).
  - 768 to 899 px: still the pinned white bar, but the amounts as a list: one line per amount, label left (13 px `#5C5C5C`), value right (13 px weight 600), line height 1.7; the total line with a 1 px `#C4C4C4` line above it (4 px margin, 8 px padding), label 15 px weight 600, value 18 px weight 800; the button right-aligned under the list. About 218 px high.
  - Below 768 px: the gray block of the B2B (`#F3F3F3`, radius 10 px, padding `14px 16px 16px`, 28 px above it, not pinned) with five lines (line height 2), the total line with a 1 px `#C4C4C4` line above it (6 px margin, 10 px padding), label 15 px weight 600, value 18 px weight 800, and the full-width button 14 px below.
- **Copy:** none
- **Done when:** At 1280 px and at 1024 px the bar is one row of 86 px in all three steps, also with the service-cost ⓘ showing. At 800 px the amounts are a list in a pinned white bar. At 375 px the block is gray and scrolls with the page.

Everything else as in the B2B.

### Saldo button and panel (header, every screen)

#### C-SALDO-1 Saldo button in the header
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** A button left of the account button, only for a club that has saldo: a coin-stack icon (line icon, `#121212`, 21 px, from 900 px 22 px: C-HDR-3) and the saldo in whole euros without decimals ("€ 2.744"), 14 px weight 700 from 900 px and 13 px below, colour `#387B2E`. No border and no background; hover and open state: background `#F3F3F3`; radius 10 px; padding and gap as C-HDR-3; height 48 px from 900 px, 40 px below; focus ring 2 px `#121212`. `aria-label` "Saldo € 2.744,00, naar Clubgegevens". Shown at every width, the word "saldo" is not on the button. The saldo is the sum of the club's sponsor credit and its kickback fee, both converted to club prices (C-DATA-2), and is the same on every page and in both carts.
  - At every width the button is a link to Clubgegevens; a tap never opens the panel.
  - From 1200 px: hover opens the panel (C-SALDO-2), which closes 220 ms after the pointer has left both button and panel. Below 1200 px there is no panel.
  - Without saldo (sponsor credit and kickback fee are both € 0,00, or the club has neither) nothing about the saldo shows: no button, no panel, no saldo in the mobile menu (C-HDR-6) and no card `Saldo` (C-DATA-1). When one of the two is € 0,00 or absent, only its row is left out, in the panel and on the card.
- **Copy:** `€ 2.744`, `Saldo € 2.744,00, naar Clubgegevens`
- **Data:** per club: sponsor credit and kickback fee (current balances); whether the club has saldo at all.
- **Done when:** A club with saldo sees the green amount in the header at 375 px and at 1280 px, and one click or tap on it opens Clubgegevens at every width. A club without saldo has no such button. A club with sponsor credit and no kickback fee sees no row `Kickbackfee`.

#### C-SALDO-2 Saldo panel
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** A card that hangs under the saldo button, left edge on the button: 280 px wide, white, radius `0 0 10px 10px`, shadow `0 14px 30px -10px rgba(18,18,18,.28)`. The whole card is one link to Clubgegevens (hover background `#F3F3F3`), padding `16px 20px`. It reads as a sum, in this order in the markup:
  1. "Sponsortegoed" and "Kickbackfee" with their amounts after club discount, each on a line with the amount right, 13 px `#5C5C5C`, line height 1.75;
  2. a 1 px `#E4E4E4` line (8 px above, 10 px below), then "Saldo" (14 px weight 600 `#121212`) with the total right (16 px weight 800, `#3A7F30`).
  3. "Saldo op adviesprijs" with its amount right, in the style of the rows of 1, 4 px below the total: the total divided by (1 − club discount), rounded to cents. It tells for how much at retail price the club can order.
- **Copy:** `Sponsortegoed`, `Kickbackfee`, `Saldo`, `€ 2.744,00`, `Saldo op adviesprijs`, `€ 3.920,00`
- **Done when:** At 30% discount `€ 2.744,00` has `Saldo op adviesprijs € 3.920,00` under it. The first two rows add up to the amount after "Saldo", and that amount equals the header button.

#### C-SALDO-3 Saldo and an order
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** Saldo is never deducted in the cart: the cost summary has no saldo line and "Totaal incl. btw" is the full amount. Whether saldo is used is chosen per order, in the checkout (C-SEND-5), off by default; that part is not designed. Saldo exists from the season 2027/2028 on (1 July 2027); until then every club is a club without saldo (C-SALDO-1). The saldo and its dates in the prototype are sample data. Rules that are fixed: saldo lowers the amount "Subtotaal" one to one (the saldo is already converted, C-DATA-2), at most the lower of the saldo and that subtotal; it does not pay print or service costs. From sending the order the part used is reserved and not available for another order; when the order is rejected, cancelled or expires it goes back in full; on approval it is taken off for good. The order shows `Ingezet saldo` (C-OD-13).
- **Copy:** none
- **Data:** the saldo as a balance, and per order the part that is used. Store credit cannot be applied to a draft order. Robey and the dealer settle the saldo used between themselves, outside the platform.
- **Done when:** No amount in the cart changes with the size of the saldo.

### Minicart (header, every screen)

#### C-MINI-1 Amounts at club prices, own subtitle
- **Kind:** Different from B2B
- **B2B:** One row per cart with its piece count and the subtotal at the dealer's list prices; subtitle "Voorraad- en productieorders reken je apart af" (K11).
- **Club:** The same card and rows. The amount per cart is its Subtotaal at club prices, incl. btw (without print and service costs): Voorraad 120 pieces "€ 2.841,90", Productie 30 pieces "€ 765,60". The subtitle, shown only when both carts hold pieces, reads "Voorraad- en productieorders rond je apart af". The heading follows K11: `Mijn winkelwagen` when one cart is filled, `Mijn winkelwagens` when both are filled or both are empty. A row opens that cart in step 1 (C-CART-4). An empty cart next to a filled one is not shown; with both empty both rows stand there with "Nog leeg" and cannot be opened, as in the B2B.
- **Copy:** `Mijn winkelwagen`, `Mijn winkelwagens`, `Voorraad- en productieorders rond je apart af`, `Voorraad`, `Productie`, `Nog leeg`
- **Done when:** With both carts filled the minicart shows two rows whose amounts equal the Subtotaal of each cart, and the subtitle with "rond je apart af".

Everything else as in the B2B.

### Save the cart as a draft order (prototype screen: `cart`)

#### C-DRAFT-1 Dialog opened from Acties
- **Kind:** Different from B2B
- **B2B:** A toolbar button "Bewaar als conceptorder" opens the dialog "Bewaren als conceptorder"; the name field has the placeholder "Bijv. aanvulling voorjaar" (CONCEPT-1).
- **Club:** The dialog of CONCEPT-1, unchanged in build, options, defaults and buttons, with two differences: it is opened from the entry "Bewaar als conceptorder" in the Acties menu (C-CART-5), in steps 1, 2 and 3; and the placeholder of "Naam" is "Bijv. JO13 thuistenue". While every quantity is 0 the menu entry is disabled (`aria-disabled="true"`, text `#898989`).
- **Copy:** `Bewaar als conceptorder`, `Bewaren als conceptorder`, `Bijv. JO13 thuistenue`
- **Done when:** The dialog opens from Acties in every step and the empty name field shows "Bijv. JO13 thuistenue".

#### C-DRAFT-2 What saving keeps, and where the message stands
- **Kind:** Different from B2B
- **B2B:** A draft order stores the quantities per article, colour and size and the order type; the green message stands above the toolbar (CONCEPT-2).
- **Club:** As CONCEPT-2, and in addition the draft order stores everything of step 2: per article and colour whether print is on, the kind per position, the sponsor names, and the names, numbers and initials per piece. Overwriting replaces these too. Putting a draft order back in the cart restores them. In the cart the green message (not ticked: "<naam> bewaard bij Conceptorders" or "<naam> overschreven bij Conceptorders") and the gray message after putting a draft order back stand between the title row and the step row, 12 px above and 8 px below; the user stays in the step he was in. A message belongs to the page it appeared on: it is gone as soon as the user opens another page, also when he comes back. This holds for every message of this kind (C-OD-12 too).
- **Copy:** `<naam> bewaard bij Conceptorders`, `<naam> overschreven bij Conceptorders`, `<naam> bewaard als conceptorder`, `<naam> overschreven`, `Melding sluiten`
- **Data:** print choices, sponsor names and names per piece on a draft order (the same line fields as on an order).
- **Done when:** A cart with print and ten names, saved and put back, shows the same print choices and ten names in step 2. Saving from step 2 without the tick leaves the user in step 2 with the green message above the steps. Going to the catalogue and back to the cart shows the cart without the message.

Everything else as in the B2B.

## The account of the club

**In short.** The account has three pages: Orders, Conceptorders and Clubgegevens. An order waits until the dealer approves or rejects it. After approval the club sees no delivery status. The order page shows the print and the names per article and what the club pays. Clubgegevens shows the saldo, the totals per season and the people who have access; the club cannot change anything there.

In the copy below `Voetbalshop Amersfoort` stands for the linked dealer and `BSC 68` for the club; both come from the data.
Status labels use the label component of the B2B (K13): 24 px high, padding 0 9 px, radius 6 px, 12 px weight 600; next to an order title 28 px high, padding 0 11 px, 13 px.

### Account pages, shared (prototype screens: `account`, `conceptorders`, `gegevens`)

#### C-ACC-1 Three account pages
- **Kind:** Different from B2B
- **B2B:** Five pages in the order Orders, Conceptorders, Open orderregels, Facturen, Mijn gegevens (ACC-1).
- **Club:** Three pages, in this order everywhere the account pages are listed (tab row below 1340 px, side navigation from 1340 px, account panel in the header, footer column Account): Orders, Conceptorders, Clubgegevens. Breadcrumb from 1340 px `Home / Account / <page>`, below that `Home / Account`; the crumb Account opens Orders. Detail pages (order, draft order) have no tab row, only the back link; from 1340 px they show the side navigation with the parent page active. Tab row and side navigation are built as in ACC-3.
- **Copy:** `Orders`, `Conceptorders`, `Clubgegevens`, `Home`, `Account`
- **Done when:** Tab row, side navigation, account panel and footer show exactly these three links in this order. No other account page can be reached by a club user, also not by URL.

#### C-ACC-2 Pages the club does not get
- **Kind:** Not in the Clublogin portal
- **B2B:** Open orderregels (OR-1), Facturen (FAC-1 to FAC-3) with the credit notes (CN-1, CN-2), Mijn gegevens (MG-1 to MG-4), Clubinstellingen (CLUB-13), Mijn klanten for sales agents (SALES-4), and the Downloads pages.
- **Club:** None of these pages exists for a club user. The club is not a debtor of Robey: the dealer invoices and delivers. Clubgegevens takes the place of Mijn gegevens (C-DATA-1). There is no Wisselen and no role other than club.
- **Copy:** none
- **Done when:** A club user gets no link to any of these pages, and opening their URL does not show them.

#### C-ACC-3 Exporting per order, in Acties
- **Kind:** Different from B2B
- **B2B:** No `Exporteer` on any list (ACC-7).
- **Club:** The same: the toolbars of Orders and Conceptorders have no `Exporteer`. Exporting is per order or per draft order, in `Acties` (`Download pdf`, `Download csv`).
- **Copy:** none
- **Done when:** Neither list shows `Exporteer` at any width.

#### C-ACC-4 Delen in Acties
- **Kind:** Club only
- **B2B:** Does not exist. (A draft order has `Mailen`, CONCEPT-12; the club does not get that.)
- **Club:** `Delen` is the first entry of `Acties` on the order detail and the draft order detail, and the second entry (after `In winkelwagen`) of `Acties` on a row of Conceptorders. It is rendered only on a device that offers a system share sheet. It opens that share sheet with the order or draft order (the pdf; the prototype shares only the page title). The portal itself sends no mail.
- **Copy:** `Delen`
- **Done when:** On a phone `Delen` opens the share sheet of the device. On a device without a share sheet the entry is absent and the menu starts with `Download pdf` (on a Conceptorders row with `In winkelwagen`).

#### C-ACC-5 All amounts are what the club pays, incl. btw
- **Kind:** Different from B2B
- **B2B:** Orders, order detail and draft orders show the dealer's purchase amounts excl. btw (ORD-1, OD-1, CONCEPT-3).
- **Club:** Every amount on the account pages is at club prices incl. btw. The amount of an order or draft order (list column `Bedrag`, mobile card, line under the title, total of the cost summary) is one figure: articles at club price, minus the saldo used, plus print, plus service costs: what the club pays the dealer. Under a title it is followed by `incl. btw`. No purchase price appears on any account page. An amount excl. btw appears in two places only: under the total on the order detail page (C-OD-14) and in the season totals (C-DATA-5). An order keeps the prices it was placed at.
- **Copy:** `incl. btw`, `Bedrag`
- **Data:** per order and per draft order: subtotal at club price and at retail price, saldo used (orders only), print total, service costs, total incl. btw.
- **Done when:** For one order the amount in the Orders row, under the title of the detail page and in `Totaal incl. btw` is the same figure.

Everything else as in the B2B: side navigation (ACC-3), toolbar sizes (ACC-4), search (ACC-5), filter menus (ACC-6), pager and `Toon meer` (ACC-8), list inset (ACC-9), headings (K12), status label next to a title (K14).

### Orders (prototype screen: `account`)

#### C-ORD-1 Five statuses, the dealer's decision only
- **Kind:** Different from B2B
- **B2B:** `In behandeling`, `In productie`, `Deels verzonden`, `Verzonden`, `Geannuleerd` (K13), plus `Ter goedkeuring`, `Afgekeurd` and `Verlopen` on club orders (K13-CLUB).
- **Club:** An order has one of five statuses. The club never sees a delivery status; delivery runs through the dealer.
  - `Ter goedkeuring`: yellow, background `#FFE9A8`, text `#4D3A00`. The order waits for the dealer. Dealer's side: the same status name and colours (CLUB-3, CLUB-4).
  - `Goedgekeurd`: green, background `#DBF0E1`, text `#103A24`. The dealer approved. It stays `Goedgekeurd` for the club from then on, unless the order is cancelled later (`Geannuleerd`). Dealer's side: the order continues as `In behandeling`, `In productie`, `Deels verzonden`, `Verzonden` (CLUB-11, CLUB-12) and carries the row `Goedgekeurd` with the same date.
  - `Afgekeurd`: red, background `#FBE1E1`, text `#8A0B0B`. The dealer rejected with a reason. Dealer's side: the same status name and colours (CLUB-11).
  - `Geannuleerd`: gray, background `#DCDCDC`, text `#333333`. The club cancelled while the order waited (C-OD-11), or Robey cancelled the order after approval, at the request of the dealer (C-OD-11). Dealer's side: the same status name and colours.
  - `Verlopen`: gray, background `#DCDCDC`, text `#333333`. The dealer did not decide within 72 hours. Dealer's side: the same status name and colours.
- **Copy:** `Ter goedkeuring`, `Goedgekeurd`, `Afgekeurd`, `Geannuleerd`, `Verlopen`
- **Data:** approval status per order.
- **Done when:** No order of a club shows `In behandeling`, `In productie`, `Deels verzonden` or `Verzonden`. A waiting order shows the yellow label on both the club's and the dealer's Orders.

#### C-ORD-2 Columns and the amount
- **Kind:** Different from B2B
- **B2B:** Columns Order, Datum, Club (with a linked club), Referentie, Status, Stuks, Bedrag (excl. btw), arrow (ORD-1, CLUB-3).
- **Club:** The same columns in the same order and build, without `Club` and without the label in the reference cell. Differences: `Referentie` is always filled (a reference is required when ordering), where the B2B leaves the cell empty without one; `Status` holds one of the five labels of C-ORD-1; `Bedrag` is the total incl. btw of C-ACC-5. The list shows no order type (it is in the heading above the articles on the detail page, C-OD-8) and no expiry date. The order number starts with `B2B` for an order Voorraad and with `VO` for an order Productie, here and everywhere else the number stands: `VO97980`. The whole row opens the detail page of that order.
- **Copy:** `Order`, `VO97980`, `Datum`, `Referentie`, `Status`, `Stuks`, `Bedrag`
- **Done when:** A waiting order shows no "vervalt" text in the list. The amount in the row equals `Totaal incl. btw` on its detail page.

#### C-ORD-3 Toolbar: search, Status, Periode
- **Kind:** Different from B2B
- **B2B:** Search, `Status` (Alle statussen, In behandeling, In productie, Deels verzonden, Verzonden, Geannuleerd), `Periode` (ACC-6, ORD-2).
- **Club:** Search, `Status`, `Periode`; `Status` offers `Alle statussen`, `Ter goedkeuring`, `Goedgekeurd`, `Afgekeurd`, `Geannuleerd`, `Verlopen`, in this order. `Periode` and the search placeholder are those of the B2B; `Periode` lists every season in which the club has orders. Search matches on order number, reference, article name and article number, with or without the colour code (`RS5005` and `RS5005-502`), as in the B2B.
- **Copy:** `Zoek op order, referentie of product`, `Status`, `Alle statussen`, `Ter goedkeuring`, `Goedgekeurd`, `Afgekeurd`, `Geannuleerd`, `Verlopen`, `Periode`, `Alle periodes`, `Laatste 3 maanden`, `Seizoen 26/27`, `Seizoen 25/26`, `Seizoen 24/25`
- **Done when:** Choosing `Verlopen` leaves only expired orders and the button reads `Verlopen` with a black border. A link to Orders in the navigation, the footer or on the home page then shows all orders again (ACC-6). Searching `RS5005-502` lists the orders that contain that article in that colour.

#### C-ORD-4 Order card on mobile
- **Kind:** Different from B2B
- **B2B:** Card with order number, date (and the club), amount, reference, status label, pieces and arrow (ORD-4).
- **Club:** The same card, with only the date under the order number. The amount is the total incl. btw (C-ACC-5), the label is one of the five of C-ORD-1, the reference line is always filled.
- **Copy:** `Order B2B98903`, `2 dec 2026`, `48 stuks`
- **Done when:** At 375 px a waiting order shows the yellow label `Ter goedkeuring` on its card and no expiry date.

Everything else as in the B2B: the page of a club without orders, with only the title and `Je hebt nog geen orders.` (ACC-12), the column titles (K12), selecting text in a row with the mouse (ACC-13).

### Order detail (prototype screens: `orderwacht`, `order`, `orderaf`, `orderverlopen`, `ordergeannuleerd`)

#### C-OD-1 What each status shows
- **Kind:** Different from B2B
- **B2B:** One page whose Zendingen, Facturen and size cells differ per delivery status (OD-9); the dealer's view of a club order is CLUB-4 to CLUB-12.
- **Club:** One page for every order. Title, amount, gray block, articles and cost summary are the same for every status. What differs:

  | Status (screen) | Message under the header | Decision row in Ordergegevens | Black button | Extra in Acties | Dealer's side |
  |---|---|---|---|---|---|
  | `Ter goedkeuring` (`orderwacht`) | info line, waiting | `Vervalt op` | none | line, `Annuleren` (red) | `Ter goedkeuring` with `Afwijzen` and `Goedkeuren` (CLUB-4); `Vervalt op` is the same moment (CLUB-6) |
  | `Goedgekeurd` (`order`) | info line, approved | `Goedgekeurd` | `Opnieuw in winkelwagen` | none | `In behandeling` and the later order statuses, row `Goedgekeurd` with the same date (CLUB-11, CLUB-12) |
  | `Afgekeurd` (`orderaf`) | gray block with the dealer's reason | `Afgekeurd` | `Opnieuw in winkelwagen` | none | `Afgekeurd`, row `Afgekeurd` with the same date; the reason is the text typed in CLUB-10 |
  | `Verlopen` (`orderverlopen`) | info line, expired | `Verlopen` | `Opnieuw in winkelwagen` | none | `Verlopen`, row `Verlopen` with the same moment, no `Afwijzen` and `Goedkeuren` |
  | `Geannuleerd` (`ordergeannuleerd`, and `orderwacht` after cancelling) | info line, cancelled | `Geannuleerd` | `Opnieuw in winkelwagen` | none | `Geannuleerd` with the same date, no `Afwijzen` and `Goedkeuren` |

  An order cannot be edited in any status. To change something the club cancels (or waits for a decision) and puts the order back in the cart.
- **Copy:** see C-OD-2 to C-OD-12
- **Data:** per order: approval status, ordered at, expires at, decided at, cancelled at, expired at, reason of a rejection.
- **Done when:** Each of the five statuses renders the message, decision row and buttons of its table row. The decision date of one order is identical on the club's and the dealer's page.

#### C-OD-2 Header: title, label and amount incl. btw
- **Kind:** Different from B2B
- **B2B:** Title `Order B2B98702`, status label, and under the title the order total with `excl. btw` (OD-1, K14).
- **Club:** Back link `Orders`. Title `Order <number>` with the status label of C-ORD-1 next to it (large variant, K14). Under the title (6 px, 14 px) the total incl. btw in bold followed by `incl. btw` and, about 10 px further on the same line and without a comma, the pieces in bold: `€ 936,20 incl. btw   60 stuks` (`1 stuk` for one) (C-ACC-5).
- **Copy:** `Orders`, `Order B2B98903`, `€ 1.227,36`, `incl. btw`, `48 stuks`
- **Done when:** The amount under the title equals `Totaal incl. btw` at the bottom and the pieces equal `Totaal aantal`.

#### C-OD-3 Buttons and Acties
- **Kind:** Different from B2B
- **B2B:** `Acties` (Download pdf, Download csv, Download afbeeldingen) and the black button `Opnieuw in winkelwagen`, both on every status (OD-2).
- **Club:** `Acties` on every status with `Delen` (C-ACC-4), `Download pdf`, `Download csv`, with the content of CLUB-4; no `Download afbeeldingen`. While the status is `Ter goedkeuring` the menu ends with a divider and `Annuleren` in red (`#D90606`), which opens the dialog of C-OD-11. The black button `Opnieuw in winkelwagen` (repeat icon 14 px) shows on `Goedgekeurd`, `Afgekeurd`, `Verlopen` and `Geannuleerd`, not while `Ter goedkeuring`. Sizes, placement and menu style as OD-2.
- **Copy:** `Acties`, `Delen`, `Download pdf`, `Download csv`, `Annuleren`, `Opnieuw in winkelwagen`
- **Done when:** A waiting order shows only `Acties`, with `Annuleren` as its last entry. Every other status shows `Acties` without `Annuleren` and the black button.

#### C-OD-4 Message under the header, per status
- **Kind:** Different from B2B
- **B2B:** No message on an ordinary order; the dealer's club order has the line and the reason block of CLUB-5 and CLUB-11.
- **Club:** Directly under the header, above the gray block, one message with `role="status"`.
  - `Ter goedkeuring`, `Goedgekeurd`, `Verlopen`, `Geannuleerd`: one line, the component of CLUB-5: info icon 16 px, 8 px gap, text 14 px `#5C5C5C`, line-height 1.5, no background; 22 px above it (26 px from 1340 px) and 22 px below it (28 px from 1200 px).
  - `Afgekeurd`: a gray block, the component of the rejected state in CLUB-11: background `#F3F3F3`, radius 3 px, padding `14px 16px`, 14 px, line-height 1.5; a heading in weight 600 on its own line naming the dealer, under it the dealer's reason between curly quotes; the same space above it, and below it 22 px (16 px from 1340 px).
  - Right after the club cancels a waiting order, the waiting line is replaced by the cancelled line on the same page.
  - An order that was cancelled after approval has its own line (not in the prototype).
- **Copy:** `Je ontvangt een e-mail zodra Voetbalshop Amersfoort je bestelling heeft goedgekeurd of afgekeurd.`, `Voetbalshop Amersfoort laat je weten wanneer de bestelling klaar is.`, `Voetbalshop Amersfoort heeft deze bestelling niet binnen 72 uur beoordeeld. Zet hem terug in je winkelwagen en verstuur hem opnieuw.`, `Voetbalshop Amersfoort heeft bericht gekregen van de annulering. Iets aanpassen? Zet hem terug in je winkelwagen en verstuur hem opnieuw.`, `Deze bestelling is na de goedkeuring geannuleerd. Vragen? Neem contact op met Voetbalshop Amersfoort.`, `Reden van Voetbalshop Amersfoort` (pattern for the reason: the text between `“` and `”`)
- **Data:** name of the linked dealer; the reason of a rejection as typed by the dealer (CLUB-10).
- **Done when:** A rejected order shows exactly the text the dealer typed in the dialog `Afwijzen`. The four other statuses show one line without a background.

#### C-OD-5 Gray block: Ordergegevens, Levering via, Opmerkingen
- **Kind:** Different from B2B
- **B2B:** The gray block holds `Ordergegevens` (Ordernummer, Referentie, Klantnummer, Orderdatum), `Factuuradres` and `Afleveradres` (OD-3).
- **Club:** The same gray block and grid (from 768 px columns `minmax(max-content,3fr) minmax(0,2fr) minmax(0,3fr)`, column gap 48 px; stacked below 768 px, in the same order; headings 14 px 600 black; padding `20px 22px 24px` from 1340 px, `18px 20px 22px` from 768 px; padding on the right 48 px from 1340 px, 32 px from 768 px), with other content.
  1. `Ordergegevens`: the short list of OD-3 (label and value side by side, both weight 400 and black), with the rows of C-OD-6.
  2. `Levering via`: the dealer's name, street and number, postcode and city, each on its own line.
  3. `Opmerkingen`: the remark the club typed with the order, as plain text. Without a remark the heading stays and the text is `Geen opmerking`.
  There is no Factuuradres, no Afleveradres and no Klantnummer.
- **Copy:** `Ordergegevens`, `Levering via`, `Opmerkingen`, `Geen opmerking`
- **Data:** linked dealer: name and address; the remark of the order.
- **Done when:** An order without a remark shows `Opmerkingen` with `Geen opmerking`. The block names the dealer and holds no address of the club.

#### C-OD-6 Rows of Ordergegevens per status
- **Kind:** Different from B2B
- **B2B:** `Ordernummer`, `Referentie`, `Klantnummer`, `Orderdatum` (OD-3); on a club order `Ordernummer`, `Referentie`, `Besteld`, one status row, `Gewenste levering` (CLUB-6).
- **Club:** The rows of CLUB-6, in this order: `Ordernummer`, `Referentie`, `Besteld` (always date and time), one decision row, `Gewenste levering` (only when the club gave a date). No name of a person in any row (logins are per person, C-DATA-6; showing who ordered is not designed). The decision row per status:
  - `Ter goedkeuring`: `Vervalt op`, day, month and time (`5 dec, 15:00`). It is 72 hours after `Besteld`, weekends and public holidays included, and the same moment as `Vervalt op` on the dealer's side (CLUB-6).
  - `Goedgekeurd`: `Goedgekeurd` with the date (`28 aug 2026`), the same date as on the dealer's side.
  - `Afgekeurd`: `Afgekeurd` with the date (`29 okt 2026`), the same date as on the dealer's side.
  - `Verlopen`: `Verlopen` with date and time (`1 dec 2026, 14:20`).
  - `Geannuleerd`: `Geannuleerd` with the date (`3 dec 2026`). When the club cancels, the row `Vervalt op` is replaced by this row; after approval it replaces the row `Goedgekeurd`.
- **Copy:** `Ordernummer`, `Referentie`, `Besteld`, `2 dec 2026, 15:00`, `Vervalt op`, `Goedgekeurd`, `Afgekeurd`, `Verlopen`, `Geannuleerd`, `Gewenste levering`
- **Data:** ordered at (date and time), expires at, approved at, rejected at, expired at, cancelled at, desired delivery date.
- **Done when:** An order placed on Wednesday 2 dec at 15:00 shows `Vervalt op 5 dec, 15:00`, and the dealer sees the same moment. Exactly one decision row shows per order.

#### C-OD-7 No Zendingen and no Facturen
- **Kind:** Not in the Clublogin portal
- **B2B:** Blocks `Zendingen` and `Facturen` on shipped orders, with track and trace and invoice pdf (OD-4, OD-5).
- **Club:** Neither block exists, on any status. The page has no shipment, track and trace, invoice or payment status.
- **Copy:** none
- **Done when:** An approved order that the dealer already sees as `Verzonden` shows no Zendingen or Facturen heading for the club.

#### C-OD-8 Article cards: one per article and colour
- **Kind:** Different from B2B
- **B2B:** One card per article with the article number and under it `Stukprijs` and `Adviesprijs` (K22-CART), a colour row per colour with row totals, and below 768 px collapsed colour rows with size chips (K1-ORDER, OD-9).
- **Club:** Under the heading `Artikelen (Voorraad)` or `Artikelen (Productie)`, without a label and without the piece count (as OD-6 of `HANDOVER-B2B`, 12 px between heading and first card) one card per article and colour, 20 px apart. Card: background `#F3F3F3`; below 768 px padding 16 px, radius 10 px; from 768 px padding `16px 18px`, border 1 px `#E4E4E4`, radius 5 px; from 900 px padding `18px 24px`. Head: photo 44 × 55 px, product name (15 px 700; 17 px from 768 px), under it `CM78500-100, Groen/Wit` (article number, colour code, colour name; 12 px `#5C5C5C`), and on the right the amount of this colour at club price incl. btw (15 px 800; 18 px from 768 px, 20 px from 900 px). No piece price, no purchase price and no piece count in the head. Under the head a white panel (border 1 px `#E4E4E4`, radius 5 px, 14 px above it, 16 px from 768 px) with rows separated by a 1 px `#E4E4E4` line. A row: label (13 px `#5C5C5C`) and content (14 px); below 768 px label above content, padding 16 px; from 768 px a fixed 96 px label column, 16 px gap, padding `18px 20px`, baseline-aligned. Rows in this order: `Aantal` (C-OD-9), `Bedrukking` and the names row (C-OD-10). The same card at every width; nothing collapses on mobile.
- **Copy:** `Artikelen (Voorraad)`, `Artikelen (Productie)`, `BSC 68 Home LS`, `CM78500-100, Groen/Wit`, `Aantal`
- **Done when:** An article ordered in two colours shows two cards, each with its own amount. The amounts of all cards add up to `Subtotaal`.

#### C-OD-9 Sizes: read-only cells without status line, with a barcode symbol
- **Kind:** Different from B2B
- **B2B:** Size cells with a delivery status line and an info symbol in each header that opens the stock and EAN panel (OD-7, OD-9).
- **Club:** In the row `Aantal` only the ordered sizes, each as the read-only size cell of the B2B order detail without the status line: gray head with the size at the top left and the info symbol at the top right, then the value (14 px 700). Head and value are equally high: 44 px, 45 px from 1340 px. The value stands on the gray of the cell (`#E4E4E4`; white is for cells that can be filled in) with a 2 px line above it. The cell is 90 px high from 1340 px and 88 px below (C-CELL-1). The line has the colour of the order type, as on the product page: green for Voorraad, blue for Productie; gray (`#C4C4C4`) on an order that is `Afgekeurd`, `Geannuleerd` or `Verlopen`. No orange and no status text. The info symbol (12 px, tap area 44 by 44 px, focus outline 2 px black) opens the size panel of the product page with only its heading (`<colour code> <colour>, <size>`) and the row `EAN` with `Kopieer`; no stock and no deliveries. Esc and a click outside close it and focus returns to the symbol. Below 768 px three cells per row with 6 px gap; from 768 px cells of 105 px. Under the cells, 12 px lower, the pieces of this colour in 15 px 700. The same cells on a draft order (C-CONCEPT-7).
- **Copy:** `16 stuks`, `1 stuk`, `EAN`, `Kopieer`, aria-label `Barcode van <artikel>, <kleurcode> <kleur>, maat <maat>`
- **Done when:** No size cell on a club order or draft order has a status line or an orange line; the line is green on a Voorraad order and blue on a Productie order; every cell has an info symbol that shows the EAN of that size and nothing about stock.

#### C-OD-10 Print and player names per article
- **Kind:** Different from B2B
- **B2B:** Ordinary orders have no print; the dealer's club order shows a box with `Bedrukking` and `Nummers` in the article card (CLUB-7).
- **Club:** The same content as CLUB-7, as rows of the white panel of C-OD-8.
  - Row `Bedrukking`: one line per chosen print option, 8 px apart, at most 400 px wide: the position letter in a square (20 × 20 px, 1.2 px black border, radius 2 px, 12 px 700), the option name, the calculation `16 × € 3,50` (13 px `#5C5C5C`, right-aligned in an 84 px column) and the amount (right-aligned, 72 px column). A sponsor name stands on its own line under the option name, 13 px `#5C5C5C`. With more than one option, of which at least one has a price, a closing line `Totaal bedrukking` in weight 600 with a 1 px `#E4E4E4` line above it. Below 768 px the calculation moves under the name. A kind without a price has no calculation and reads `Prijs in overleg` in place of the amount. An article that can be printed but has no print shows the text `Geen`; an article that cannot be printed shows `Niet mogelijk`.
  - Names row, only when a chosen option is filled in per piece (name, back number, number, initials). The label names what was chosen, joined with `en`: `Namen en rugnummers`, `Rugnummers`, `Nummers`, `Initialen`. Content: a link `Bekijken` that opens a table in place and then reads `Verbergen` (a `details` element, tap area 44 px high). The table has the column `Maat` and one column per field, as in the dialog (`Naam`, `Rugnummer`, `Klein nummer`, `Nummer`, `Initialen`; C-PRINT-10) and one row per piece, in size order; 13 px, tabular figures, headers `#5C5C5C`, a 1 px `#E4E4E4` line under each row.
- **Copy:** `Bedrukking`, `Clublogo`, `Sponsor één kleur`, `Naam`, `Rugnummer`, `Klein nummer`, `Nummer`, `Initialen`, `16 × € 3,50`, `€ 56,00`, `Prijs in overleg`, `Totaal bedrukking`, `Geen`, `Niet mogelijk`, `Namen en rugnummers`, `Rugnummers`, `Nummers`, `Bekijken`, `Verbergen`, `Maat`
- **Data:** per article and colour: the chosen print options (position letter, name, optional sponsor text, price per piece) and per piece the size with its name, number or initials. The same data the dealer sees in CLUB-7.
- **Done when:** An article with name and back number shows the label `Namen en rugnummers` and a table with three columns and as many rows as pieces. Socks show `Niet mogelijk`. The print lines of one order, with their prices and amounts incl. btw, are identical on the club's and the dealer's page.

#### C-OD-11 Annuleren with a confirmation
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** `Annuleren` in `Acties` (only while `Ter goedkeuring`) opens a dialog of the build of CLUB-9 (`<dialog>`, focus trapped, Esc and a click next to the card close it; backdrop `rgba(18,18,18,.45)`; white card 420 px wide, at most the viewport minus 32 px, radius 10 px; heading 18 px 800; text 14 px `#5C5C5C`), without a close cross. Two equal-width buttons: `Terug` (outline, has focus on opening) and `Ja, annuleren` (background `#D90606`, white text). Confirming cancels the whole order: the stock it held is released and the dealer is notified. The dialog closes and the same page shows the cancelled state at once: label `Geannuleerd`, the cancelled line (C-OD-4), the row `Geannuleerd` with today's date in place of `Vervalt op`, `Annuleren` gone from `Acties`, and the black button `Opnieuw in winkelwagen`, which receives focus. The row in Orders shows `Geannuleerd`. Cancelling cannot be undone. No other status can be cancelled in the portal: after approval the order goes straight into processing. Only Robey can then still cancel it, at the request of the dealer; both portals show `Geannuleerd`.
- **Copy:** `Order B2B98903 annuleren?`, `Voetbalshop Amersfoort krijgt hiervan bericht. Iets aanpassen? Zet hem daarna terug in je winkelwagen en verstuur hem opnieuw. De voorraad kan dan intussen veranderd zijn.`, `Terug`, `Ja, annuleren`
- **Data:** cancelled at, per order; release of the stock held for the order.
- **Done when:** `Terug` and Esc change nothing. After `Ja, annuleren` the page and the Orders row show `Geannuleerd`, the order no longer counts in the dealer's line of waiting club orders (CLUB-1), and the dealer can no longer approve it.

#### C-OD-12 Opnieuw in winkelwagen
- **Kind:** Different from B2B
- **B2B:** The black button on every status puts all quantities of the order in the cart of its order type, with the dialog Toevoegen or Vervangen when that cart is not empty (ORDER-1).
- **Club:** The same flow and dialog, on `Goedgekeurd`, `Afgekeurd`, `Verlopen` and `Geannuleerd` only. It puts back the quantities and also the print per article and colour, the sponsor names and the names and numbers per piece (not in the prototype). With Toevoegen, an article and colour that is already in the cart stays one card: the quantities per size are added up, and the print that is in the cart also applies to the added pieces; the print of the order is dropped for that card. The names, numbers and initials of the added pieces come along for each field (C-PRINT-9) that the card in the cart also asks for, and are dropped for a field it does not ask for. Per size the added pieces come after the pieces already in the cart. A field that the order does not have stays empty for the added pieces and counts as not filled in (C-PRINT-9). Prices and stock are those of that moment. A quantity above the maximum that can be ordered at that moment (B6 in `HANDOVER-B2B`: stock plus incoming; Productie has no maximum) goes down to that maximum, and the last names and numbers of that size are dropped; the cart names the articles and sizes that changed (how it looks is not designed). Afterwards the user is on step 1 of that cart with the gray message; for an order the first line reads `Order <number> staat weer in je winkelwagen` (placed or replaced) or `Order <number> is toegevoegd aan je winkelwagen` (added), for an order of type Voorraad followed by the stock sentence.
- **Copy:** `Opnieuw in winkelwagen`, `Er ligt al iets in je winkelwagen`, `In je winkelwagen Voorraad liggen 28 stuks. Voeg order B2B98702 eraan toe, of vervang de winkelwagen ermee.`, `Toevoegen`, `Vervangen`, `Order B2B98702 staat weer in je winkelwagen`, `Order B2B98702 is toegevoegd aan je winkelwagen`, `Controleer de aantallen, want de voorraad kan inmiddels veranderd zijn.`, `Sluiten`
- **Done when:** After putting back a rejected order, step 2 of the cart shows the print choices and names of that order. The message contains the word `weer` when the cart was empty or replaced. Toevoegen of an order with Crossbar Shirt White and a logo on A, to a cart with the same shirt and a sponsor on C, gives one card with the sum of the quantities and only the sponsor on C. Toevoegen of 5 pieces with Naam and Rugnummer to 10 pieces of the same article and colour with only Naam, all filled in, gives `15 van 15 ingevuld` with the 5 added names and no back numbers.

#### C-OD-13 Cost summary of a club order
- **Kind:** Different from B2B
- **B2B:** `Totaal aantal`, `Subtotaal`, `Aanvullende korting (30%)`, `Verzendkosten`, line, `Totaal excl. btw` (OD-8); the dealer's club order shows the club's amounts excl. btw and his own purchase amount (CLUB-8).
- **Club:** The component of OD-8 (white card, border 1 px `#E4E4E4`, radius 10 px, padding `20px 24px`, 28 px above it; one row from 768 px, a list below 768 px; labels 13 px `#5C5C5C`, amounts 18 px 600 with tabular figures, total 24 px 800; heading only for screen readers) with the five blocks of the cart (C-COST-1) in this order: `Totaal aantal`, `Subtotaal` (pieces times club price incl. btw), `Bedrukking` (sum of all print lines, with the words of C-COST-1 for print without a price), `Servicekosten` (shown also when `€ 0,00`), the 1 px `#C4C4C4` line, and `Totaal incl. btw`. On an order with saldo a block `Ingezet saldo` follows `Subtotaal`, with a minus sign: the saldo used on this order, incl. btw; without saldo there is no such block. The sum is true: subtotal minus saldo plus print plus service costs equals the total. With six blocks the row starts at 1024 px with equal gaps; below 1024 px it is the list (on white with the border from 768 px). No Verzendkosten and no purchase amount. The line excl. btw under the total is C-OD-14.
- **Copy:** `Kostenoverzicht`, `Totaal aantal`, `Subtotaal`, `Ingezet saldo`, `− € 400,00`, `Bedrukking`, `Servicekosten`, `€ 0,00`, `Totaal incl. btw`
- **Data:** see C-ACC-5; the saldo used on the order; the service costs charged on the order.
- **Done when:** `€ 1.051,36 + € 176,00 + € 0,00` shows `Totaal incl. btw € 1.227,36`, without a block for saldo. `€ 848,70 − € 400,00 + € 487,50 + € 0,00` shows `€ 936,20`. The total equals the amount incl. btw at `Te factureren aan club` on the dealer's page of the same order (CLUB-8), to the cent: both sides use the rounded club price and the same print price per piece.

#### C-OD-14 Total excl. btw under the order total
- **Kind:** Club only
- **B2B:** The order total is excl. btw already (OD-8).
- **Club:** In the cost summary of the order detail page, directly under the amount of `Totaal incl. btw`, one line with the same total without btw: 13 px, weight 400, `#5C5C5C`, line-height 18 px; left-aligned with the amount in the row, right-aligned in the list. The other amounts stay on the line of the total amount. On every status. Also in the pdf of the order. Not in the cart, not on a draft order, not in the Orders list and not under the page title. All club amounts, print and service costs included, are incl. 21% btw, so the line is the total divided by 1.21, rounded to cents.
- **Copy:** `€ 773,72 excl. btw`
- **Data:** order total incl. btw and the btw amount of the order.
- **Done when:** `Totaal incl. btw € 936,20` has `€ 773,72 excl. btw` below it, and a draft order shows no amount excl. btw.

Everything else as in the B2B.

### Draft orders: list (prototype screen: `conceptorders`)

#### C-CONCEPT-1 Columns without creator, amount incl. btw
- **Kind:** Different from B2B
- **B2B:** Columns Naam, Aangemaakt door, Ordertype, Aangemaakt, Artikelen, Stuks, Excl. btw, Acties (CONCEPT-3).
- **Club:** Columns `Naam` (600), `Ordertype` (text), `Aangemaakt` (date; from 1340 px a second small line `gewijzigd <datum>`), `Artikelen` (from 1340 px), `Stuks`, `Bedrag`, `Acties`. No column `Aangemaakt door` and no person's name anywhere: saving asks for no name (logins are per person, C-DATA-6; showing who saved is not designed). `Bedrag` is the total incl. btw of the draft (C-ACC-5). Mobile card: name with the date below it (no creator), the amount on the right, then `Voorraad, 3 artikelen, 45 stuks` and the arrow.
- **Copy:** `Conceptorders`, `Naam`, `Ordertype`, `Aangemaakt`, `Artikelen`, `Stuks`, `Bedrag`, `gewijzigd`, `Voorraad`, `Productie`, `3 artikelen`, `1 artikel`, `45 stuks`
- **Done when:** The list has no column `Aangemaakt door`; the amount column is headed `Bedrag` and equals `Totaal incl. btw` on the draft's detail page.

#### C-CONCEPT-2 Acties per row: Delen, no Mailen
- **Kind:** Different from B2B
- **B2B:** In winkelwagen, Mailen, line, Download pdf, Download csv, line, Verwijderen (CONCEPT-5).
- **Club:** `In winkelwagen`, `Delen` (C-ACC-4), line, `Download pdf`, `Download csv`, line, `Verwijderen` (red). No `Mailen`.
- **Copy:** `Acties`, `In winkelwagen`, `Delen`, `Download pdf`, `Download csv`, `Verwijderen`
- **Done when:** No row menu contains `Mailen`.

#### C-CONCEPT-3 Empty state names Acties
- **Kind:** Different from B2B
- **B2B:** `Je hebt geen conceptorders. Vul je winkelwagen en klik op “Bewaar als conceptorder”.` (CONCEPT-6).
- **Club:** Same behaviour and style, other text, the same at every width.
- **Copy:** `Je hebt geen conceptorders. Vul je winkelwagen en kies Acties, “Bewaar als conceptorder”.`
- **Done when:** Deleting the last draft shows only the title and this line: no toolbar, no column headings, no pager. Opening Conceptorders again from the footer, the panel or the side navigation shows the same.

#### C-CONCEPT-4 No drafts of a sales agent, no Mailen, no Download afbeeldingen
- **Kind:** Not in the Clublogin portal
- **B2B:** A sales agent can save a draft for a customer; it is an ordinary draft of that customer (CONCEPT-7). `Mailen` opens a dialog that sends the draft as pdf (CONCEPT-12); `Download afbeeldingen` on the detail page (CONCEPT-13).
- **Club:** Only the club makes drafts. There is no dialog `Conceptorder mailen` and no `Download afbeeldingen`. Every draft of the cart's order type can be overwritten from the save dialog.
- **Copy:** none
- **Done when:** None of these strings appears for a club user.

Everything else as in the B2B (search, pager, order of the list, the column titles, selecting text in a row, the green message after saving).

### Draft order detail (prototype screen: `concept`)

#### C-CONCEPT-5 Heading with amount, Acties and In winkelwagen
- **Kind:** Different from B2B
- **B2B:** Title with the label `Concept`, under it the amount excl. btw and the pieces; `Acties` with Mailen, Download pdf, Download csv, Download afbeeldingen, Verwijderen; black button `In winkelwagen` (CONCEPT-8).
- **Club:** Back link `Conceptorders`; breadcrumb `Home / Account / Conceptorder`. Title: the name of the draft with the gray label `Concept` (`#DCDCDC`, `#333333`). Under the title the total incl. btw and the pieces, as on an order (C-OD-2). `Acties`: `Delen` (C-ACC-4), `Download pdf`, `Download csv`, line, `Verwijderen` (red). The black button `In winkelwagen` as in the B2B.
- **Copy:** `Conceptorders`, `Conceptorder`, `Concept`, `€ 1.390,65`, `incl. btw`, `45 stuks`, `Acties`, `Delen`, `Download pdf`, `Download csv`, `Verwijderen`, `In winkelwagen`
- **Done when:** The amount under the title equals the amount of the draft in the list. `Acties` has four entries on a device with a share sheet and three without.

#### C-CONCEPT-6 Data block: Aangemaakt, Levering via
- **Kind:** Different from B2B
- **B2B:** Gray block with Aangemaakt (date and `door <naam>`) and Gewijzigd (CONCEPT-11).
- **Club:** The same gray block (three equal columns from 768 px, the third empty; stacked below; headings 14 px 600 black) with `Aangemaakt` (date only) and `Levering via` (the dealer's name and each address line on its own line). No `Ordertype` (it is in the heading above the articles, C-CONCEPT-7), no `Gewijzigd`, no name of a person. The information line above the block is that of the B2B, including the stock sentence for a Voorraad draft only.
- **Copy:** `Aanpassen of bestellen? Zet hem dan in je winkelwagen.`, `De voorraad kan inmiddels veranderd zijn.`, `Aangemaakt`, `Levering via`
- **Data:** linked dealer: name and address.
- **Done when:** The block shows exactly these two fields; a Productie draft shows the information line without the stock sentence.

#### C-CONCEPT-7 Articles, print and cost summary as on a club order
- **Kind:** Different from B2B
- **B2B:** Article cards per article with colour rows and the cost summary of K5 (CONCEPT-11).
- **Club:** Heading `Artikelen (Voorraad)` or `Artikelen (Productie)`, as on an order (C-OD-8). Then the cards of C-OD-8 to C-OD-10: one card per article and colour, the read-only size cells with the line in the colour of the order type, the row `Bedrukking`, and the names row when names or numbers were saved. A draft keeps quantities, print choices, sponsor names and names and numbers. Then the cost summary of C-OD-13 with the same five blocks.
- **Copy:** `Artikelen (Voorraad)`, `Aantal`, `15 stuks`, `Bedrukking`, `Nummers`, `Bekijken`, `Verbergen`, `Kostenoverzicht`, `Totaal aantal`, `Subtotaal`, `Servicekosten`, `Totaal incl. btw`
- **Data:** per draft: besides the quantities, the print options per article and colour and the names and numbers per piece.
- **Done when:** A draft saved from a cart with print shows the same print lines as step 3 of that cart, and its `Totaal incl. btw` equals the amount in the list.

#### C-CONCEPT-9 In winkelwagen also restores print and names
- **Kind:** Different from B2B
- **B2B:** `In winkelwagen` places the saved quantities in the cart of the draft's order type, with Toevoegen or Vervangen when that cart is not empty (CONCEPT-9).
- **Club:** The same flow, dialog and messages. Besides the quantities it restores the print choices, sponsor names and names and numbers of the draft (not in the prototype, which restores the quantities only). Stock, quantities, names and numbers are updated to that moment, and with Toevoegen the print of an article that is already in the cart is kept and the names and numbers of the added pieces come along only for the kinds chosen there, all by the rules of C-OD-12. The user lands on step 1 of that cart.
- **Copy:** `In winkelwagen`, `Er ligt al iets in je winkelwagen`, `In je winkelwagen Voorraad liggen 28 stuks. Voeg JO13 trainingskleding eraan toe, of vervang de winkelwagen ermee.`, `Toevoegen`, `Vervangen`, `JO13 trainingskleding staat in je winkelwagen`, `JO13 trainingskleding is toegevoegd aan je winkelwagen`, `Controleer de aantallen, want de voorraad kan inmiddels veranderd zijn.`
- **Done when:** After `In winkelwagen` on a draft with a number print, step 2 of the cart shows that print and the numbers.

Everything else as in the B2B.

### Clubgegevens (prototype screen: `gegevens`)

#### C-DATA-1 Clubgegevens: three cards
- **Kind:** Different from B2B
- **B2B:** Page `Mijn gegevens` with three cards: Bedrijf, Adressen, Accountmanager (MG-1).
- **Club:** The page is called `Clubgegevens` in the navigation, title and breadcrumb. Three cards under each other, also on desktop, in this order: `Saldo`, `Totalen` (C-DATA-5), `Club`. Without saldo the card `Saldo` is left out (C-SALDO-1). Everything on the page is read-only. The card `Club` and the balances of the saldo come from Salesforce, `Totalen` is calculated from the orders (C-DATA-5); the club asks its dealer or Robey for a change, outside the portal. Card and list are those of MG-1: label and value on one line, label column fixed at 160 px with a 24 px gap (148 px and 12 px below 768 px, so the longest label stays on one line), 6 px between rows, label 14 px weight 400 `#5C5C5C`, value 14 px black; the values of all cards start at the same x-position.
- **Copy:** `Clubgegevens`, `Saldo`, `Totalen`, `Club`
- **Done when:** The page of a club with saldo shows exactly these three cards, `Saldo` first; without saldo it shows `Totalen` and `Club`. There is no link or button to change anything.

#### C-DATA-2 Card Saldo, as a sum
- **Kind:** Club only
- **B2B:** Does not exist.
- **Club:** A card without an action link, read-only. Every value has its own row. Rows:
  1. `Sponsortegoed`: the balance after club discount, and behind it in gray `#5C5C5C` the same balance at retail price: `€ 2.450,00 (€ 3.500,00 op adviesprijs)`.
  2. `Kickbackfee`: the same, `€ 294,00 (€ 420,00 op adviesprijs)`.
  3. `Te besteden`: the sum of rows 1 and 2 in 20 px weight 700, green `#3A7F30`, on the baseline of its label: `€ 2.744,00`, without the amount at retail price. No line above it.
  4. `Geldig tot`: date.
  Below 768 px the part in parentheses stands on a line of its own under the amount; for that the label column of this card is 104 px there instead of 148 px.
  Below the rows, over the full width of the card (12 px above it), the explanation in 13 px `#5C5C5C`, line-height 1.4, with the info symbol (14 px, gray, decorative, not a button) in front of it, 8 px gap. No amounts of the previous season. Both balances are kept at retail price and shown at club price: at a club discount of 30% € 3.500,00 is € 2.450,00 and € 420,00 is € 294,00. When the discount changes during a season only the conversion changes, not the balance.
- **Copy:** `Saldo`, `Sponsortegoed`, `€ 2.450,00`, `(€ 3.500,00 op adviesprijs)`, `Kickbackfee`, `€ 294,00`, `(€ 420,00 op adviesprijs)`, `Te besteden`, `€ 2.744,00`, `Geldig tot`, `30 juni 2027`, `Niet geldig voor bedrukking en servicekosten.`
- **Data:** per club: sponsor credit and kickback fee, both at retail price incl. btw; club discount percentage; valid-until date.
- **Done when:** `€ 3.500,00` sponsor credit and `€ 420,00` kickback fee at 30% show as `€ 2.450,00 (€ 3.500,00 op adviesprijs)`, `€ 294,00 (€ 420,00 op adviesprijs)` and `Te besteden € 2.744,00`, and the saldo button in the header shows `€ 2.744`.

#### C-DATA-5 Card Totalen, for one or more seasons
- **Kind:** Club only
- **B2B:** Not present.
- **Club:** A card between `Saldo` and `Club`, same card and rows as C-DATA-2, heading `Totalen`. At the right of the heading a menu button in the form of the filters `Status` and `Periode` on Orders. The menu has a checkbox per season in which the club has approved orders, newest first (rows 36 px high, checkbox of the B2B filters); more than one can be checked and the menu stays open while checking. The current season is checked when the page opens. The values are the sum of the checked seasons and change without a page load; with nothing checked all seasons count. The button reads `Seizoen 2026/27` with one season, `2 seizoenen` with more, `Alle seizoenen` with all or none. A season runs from 1 July up to and including 30 June. Only orders with status `Goedgekeurd` count, by order date, although the label says `Aantal bestellingen`; waiting, rejected, cancelled and expired orders do not. Rows:
  1. `Aantal bestellingen`: the number of approved orders.
  2. `Artikelen vóór korting`: the same articles at recommended retail price, incl. btw.
  3. `Artikelen na korting`: articles after club discount, incl. btw.
  4. `Ingezet saldo`: the saldo used on these orders, with a minus sign; only when saldo was used.
  5. `Bedrukking`: print, incl. btw.
  6. `Servicekosten`: only when the season has service costs.
  7. `Totaal incl. btw`: row 3 minus row 4 plus rows 5 and 6, bold.
  8. `Totaal excl. btw`.
  No purchase price, no commission, no export. The menu changes this card only, not `Saldo`.
- **Copy:** `Totalen`, `Seizoen 2026/27`, `2 seizoenen`, `Alle seizoenen`, `2026/27`, `2025/26`, `2024/25`, `Aantal bestellingen`, `Artikelen vóór korting`, `Artikelen na korting`, `Ingezet saldo`, `Bedrukking`, `Servicekosten`, `Totaal incl. btw`, `Totaal excl. btw`
- **Data:** per club and per season: number of approved orders, article total at recommended retail price and after club discount, saldo used, print total, service costs, total incl. btw and btw amount.
- **Done when:** `Totaal incl. btw` equals the sum of `Bedrag` of all approved orders of the checked seasons in the Orders list. Approving an order raises the totals, a rejected order does not. Checking `2025/26` next to `2026/27` adds its figures to every row.

#### C-DATA-3 Card Club, with the people who have access
- **Kind:** Different from B2B
- **B2B:** Card `Bedrijf` with Klantnummer, Naam, Contactpersoon, E-mail, Telefoon, Btw-nummer, Betaalconditie, read-only (MG-1, MG-2).
- **Club:** Card `Club`, last on the page, with four rows: `Clubnaam`; `Adres` (street and town each on a line); `Bestelt via` (the name of the linked dealer); `Toegang`: the people with a login, each on a line, the name in black and 10 px behind it the e-mail address in gray `#5C5C5C` (below the name when it does not fit), 4 px between people. No main contact, no label, no explanation, no link. The club cannot edit any value.
- **Copy:** `Club`, `Clubnaam`, `Adres`, `Bestelt via`, `Toegang`
- **Data:** per club, from Salesforce: name, address, linked dealer, and the contacts that have access (name, e-mail address).
- **Done when:** The card shows these four rows; `Wijziging aanvragen` appears nowhere in the Clublogin portal.

#### C-DATA-6 Access: one login per person, set in Salesforce
- **Kind:** Club only
- **B2B:** Not present.
- **Club:** Every person who orders for the club has a login of their own (own e-mail address, one-time code); the club has no shared login and can have several. All of them see all orders and draft orders of the club. The two carts are personal: each person has their own, and shares one by saving it as a draft order. Sales gives and withdraws access in Salesforce with the checkbox `B2B access` on the contact; a contact does not get access automatically. The club cannot ask for or change access in the portal. The people with access are listed in the card `Club` (C-DATA-3).
- **Copy:** none
- **Data:** per contact: the checkbox `B2B access`, name, e-mail address.
- **Done when:** Two people of one club who log in with their own address see the same orders and draft orders, and each their own cart. Clearing `B2B access` on one of them ends that person's access and removes the line from the card.

#### C-DATA-4 Not on Clubgegevens
- **Kind:** Not in the Clublogin portal
- **B2B:** Cards `Adressen` and `Accountmanager`, and the rows Klantnummer, Telefoon, Btw-nummer and Betaalconditie (MG-1 to MG-4).
- **Club:** None of these. The club's own address is a read-only row (C-DATA-3); there is no delivery address, no account manager, no customer number, no btw number, no payment term, no language setting (language is in the footer only).
- **Copy:** none
- **Done when:** The strings `Klantnummer`, `Adressen`, `Accountmanager`, `Btw-nummer` and `Betaalconditie` do not appear for a club user.

Everything else as in the B2B.

## Prototype only: do not adopt

The chapter with this name in `HANDOVER-B2B` applies to the club prototype wherever it has the same element: one file without URLs, images inside the file, the five product pages that every tile opens, invented stock, deliveries and EAN, header search from a fixed list, catalogue filters and paging, downloads that do nothing, and header and footer links without a destination. The list below is what is specific to the club prototype. None of the values named here is a specification.

**Prototype tooling**

- **No login.** The prototype is always one club with one dealer; there is no login screen.

**State**

- **Nothing is stored.** The club prototype uses no localStorage or sessionStorage. Cart quantities, print choices, names and numbers, saved and deleted draft orders and a cancelled order live in memory; after a reload the cart is filled again with the same example (150 pieces), there is one draft order and the waiting order waits again. Real: all of it is stored on the server.
- **Fixed dates.** The period filter counts from 13 dec 2026; a newly saved draft order is dated 11 dec 2026 and one without a name is called `Concept 11 december`; a cancelled order gets `3 dec 2026`; `Vervalt op 5 dec, 15:00` is fixed text on the home page and on the waiting order. Real: the current date and the real timestamps.

**Navigation that points to the same example**

- **Season totals.** Built once from the rows of the example list; the split between `Artikelen na korting` and `Bedrukking` is an example figure. Real: calculated from all orders of the club.
- **Order detail.** There are five examples, one per status. A row opens the example of its status, so all 34 approved rows open order B2B98702, and number, reference, date, pieces and amount of a row differ from the page it opens. Real: each row opens its own order.
- **Order of type Productie.** The five examples are all of type Voorraad. Real: an order Productie has a number with `VO`, the heading `Artikelen (Productie)` and blue lines in the size cells.
- **Draft order detail.** There is one example. A draft saved in the prototype opens that same page with its own name, date, order type, pieces and amount, but with the articles, print and cost summary of the example. Real: each draft shows its own content.
- **Home page.** `1 bestelling wacht op goedkeuring` and its expiry line are fixed text and the block opens Orders. Real: counted from the orders.
- **States of the home page.** A club without a waiting order (C-HOME-2) cannot be called up. A club that has not ordered yet (C-HOME-7) keeps the example cart, draft order and saldo of the example club, and its row holds the first twelve articles of the Clubcollectie. Real: its own data and all articles.
- **Saldo panel.** The total stands first in the HTML and is moved down with CSS. Real: the markup order of C-SALDO-2.
- **Mobile menu.** `Klantenservice` and `Retourneren` point to a screen that is not in the file. Real: their own pages.

**Example data that is invented or does not add up**

- **Club and dealer.** Club name, persons, e-mail addresses, dealer name, address, phone and e-mail address are made up. Real: from the club and its linked dealer.
- **Saldo.** Sponsor credit `€ 3.500,00`, kickback fee `€ 420,00` and `geldig tot 30 juni 2027` are fixed text in the header button, the saldo panel, the mobile menu and Clubgegevens. The saldo never changes when the club orders. Real: from the saldo source.
- **Price per size.** An article whose sizes differ in price is calculated with one price for the whole colour, so the sample amounts of such articles are not exact. Real: each size its own club price.
- **Club discount.** 30% is a fixed number in the script. Real: the percentage of the club.
- **Service costs.** € 7,50 under a subtotal of € 150 are placeholders. Real: Robey's amount and threshold.
- **Print.** The templates, the kinds, which article has which template and the prices per piece are data in the script, the same for every club. The sponsor name is an example. Real: the print setup of Robey (C-PRINT-13) and the print prices of the club.
- **Players.** Names and numbers on orders come from one fixed list of sixteen players, handed out in size order on every order; initials are derived from those names. No example article has more than sixteen pieces. Real: what the club typed per piece.
- **Orders list.** Only the five example rows have the pieces and amount of their detail page; the other rows have free numbers. Real: counted.
- **Order dates.** `Besteld` shows a time on two examples and not on the other three; `Gewenste levering` is filled on two examples. Real: always date and time (C-OD-6).
- **Rejection reason.** The quoted reason on the rejected order is example text. Real: what the dealer typed.
- **Club and dealer prototype do not match.** The club orders in the dealer prototype (other numbers, dates, pieces and amounts) are not the orders of the club prototype. Real: one order, two views.

**Controls that do nothing or take a shortcut**

- **Afronden.** Step 4 of the cart is a text block that describes the checkout; no order is placed and Orders never gets a new row. Real: the checkout or the order flow that is chosen (see Open decisions).
- **Opnieuw in winkelwagen.** Shows the dialog and the message and opens the cart, but the cart itself does not change. Real: C-OD-12.
- **In winkelwagen on a draft order.** Restores the quantities, not the print and names, and only for articles that are in the example cart. Real: C-CONCEPT-9.
- **Annuleren.** Switches elements on the open page and the label of the Orders row; nothing is sent to the dealer, no stock is released, and after a reload the order waits again. Real: C-OD-11.
- **Delen.** Is shown by a width rule (below 768 px) instead of a check for a share sheet, so it never shows in the row menu of Conceptorders, and it shares only the page title. Real: C-ACC-4.
- **Download pdf, Download csv.** Do nothing. Real: they deliver the file.
- **Club article with a colour code.** `CM78508-900` finds nothing, because the tile of a club article has no colour code in the file. Real: it is found (C-CAT-4).
- **Search, Status, Periode, pager.** Work on the 38 example rows in the page. Real: they query all orders of the club.

## Data the Clublogin portal needs

Fields and sources the B2B portal does not have. One line each: what, and where it shows.

- **Club as a customer type.** A company location that is marked as a club, with a name, under the company of the dealer. Shows: account panel, home banner, Clubgegevens, the dealer's club order (CLUB-6).
- **Linked dealer of the club.** Name, address lines, phone, e-mail address. Shows: home banner and block `Levering via`, footer column `Leveringen via`, account panel and mobile menu (`via <dealer>`), `Levering via` on order and draft order, `Bestelt via` on Clubgegevens, every message that names the dealer.
- **Address of the club and its contacts.** From Salesforce: the club's address, and per contact the name, e-mail address and the checkbox `B2B access`. Shows: Clubgegevens; name and e-mail address of the person who ordered on the dealer's club order (CLUB-6).
- **Club price and retail price, incl. btw.** The club never sees a purchase price. Shows: catalogue, product page, cart, orders, draft orders.
- **Club discount percentage.** Shows: in every price; in the conversion of the saldo (C-DATA-2); in `Clubprijs` on the dealer's club order (CLUB-8). Not applied to outlet articles.
- **Saldo.** Sponsor credit and kickback fee, both at retail price incl. btw, and the valid-until date. The sponsor credit comes from Salesforce and is added on 1 July; the kickback fee is a percentage of the product turnover of the club's Ledenshop and is added on 1 January and 1 July. What is left of both expires on 30 June. A club without a running contract has € 0,00, not an error; the portal then shows nothing about the saldo (C-SALDO-1). Shows: saldo button and panel in the header, mobile menu, card `Saldo` on Clubgegevens; the part used on an order: order detail (C-OD-13), card `Totalen` (C-DATA-5), the dealer's club order (CLUB-8).
- **Club collection.** The list of this club: its own club articles plus a small selection of catalogue articles and accessories, each with one colour code, that the club uses or reorders often. Shows: page Clubcollectie, search, `Meest besteld` on the home page.
- **Sold out for good.** Per size: sold out and no delivery coming, as distinct from sold out with a delivery coming. Shows: the gray cell and its size panel (C-CELL-2).
- **Season totals.** Per club and season, from the approved orders. Shows: the card `Totalen` (C-DATA-5).
- **Print setup.** Managed by Robey: the templates with their drawing and positions (letter, front or back, small or large), the kinds, what may be printed on each position, and which article has which template (C-PRINT-6, C-PRINT-13). Shows: the drawing and the choice lists in step 2 of the cart.
- **Print prices per club.** Set by the dealer: a default price per kind for all his clubs (per size for both sponsor kinds), and per club the ones that differ. A kind without a price can be chosen and is `Prijs in overleg` (C-PRINT-7). Shows: step 2 and 3 of the cart, order and draft order (C-OD-10), the dealer's club order (CLUB-7).
- **Print on an order line.** Per article and colour: the chosen option per position, the sponsor text, and per piece the name, number or initials. Print is paid to the dealer, not to Robey: it counts in the total of the club and not in the purchase order of the dealer. Shows: order, draft order, dealer's club order, pdf.
- **Print limits.** Maximum length of names and initials, range of numbers. Shows: the dialog Namen en nummers.
- **Service costs.** Amount, threshold and the amount the threshold is measured on. Shows: cost summary of cart, order and draft order.
- **Order details of a club order.** Reference (required), desired delivery date, remark. Shows: `Ordergegevens` and `Opmerkingen` on both sides.
- **Approval status and its timestamps.** Status (waiting, approved, rejected, cancelled, expired), ordered at with time, expires at (72 hours later; the number of hours is a setting), decided at, cancelled at, expired at, and the reason of a rejection. Shows: Orders, order detail, home block `1 bestelling wacht op goedkeuring` with `Vervalt op`, the dealer's pages (CLUB-1 to CLUB-11).
- **Stock held by a waiting order.** A waiting order of type Voorraad holds its stock until it is approved, rejected, cancelled or expired. Shows: nowhere for the club; the size cells of other users.
- **Stock of Custom Made articles.** Club articles have stock and an order type Productie. Shows: product page and cart.
- **Draft orders with print.** Name, order type, created and changed date, quantities, print and names; a mark that tells a draft from an order that waits for approval. Shows: Conceptorders, draft order detail, save dialog.
- **Documents.** A pdf and a csv per order and per draft order; the pdf is also what `Delen` shares.
- **Notifications.** To the club: order sent, approved, rejected. To the dealer: new club order, cancelled by the club. Content not designed.

To verify on the platform, by the agency:

- Whether a draft order created through the API (`draftOrderCreate`) gets the catalogue prices of the company location.
- Holding stock until a moment (`reserveInventoryUntil`) ; whether cancelling without deleting the draft order releases the held stock at once.
- That store credit cannot be used on a draft order, and what that means for the saldo.
- Club discount as a price list with a percentage decrease: one list per percentage or one per club, with the retail price as compare-at price and with outlet articles left out of the percentage.
- A club as a location under the company of the dealer: a person of the club sees only that location, its orders, its draft orders and its catalogue; the portal can tell a club from an ordinary branch of the dealer, so that a club gets the Clublogin portal.
- The Clubcollectie as a field on the company location with a list of articles per colour (C-GEN-6). An article is one product with the options colour and size, so an entry has to point to one colour, for example through one variant of that colour; a deleted variant must not silently remove the tile. How many entries the field can hold. The counts and filters of C-CAT-2 count tiles, not products, so the page does that itself.
- Adding a new club article to the list and to the B2B catalogue of the club in one step.
- The order number of a waiting order: a draft order has a number of its own, and the number the club sees when sending has to stay the same after approval.
- Print prices as an object per dealer and per club that only the backend can read and write.
- Print per colour on the order against one order line per size.
- Where the print total and the service costs are kept: they belong in what the club pays and not in the dealer's purchase order with Robey.

## Open decisions at Robey

Build what the items say; these points can change them.

- **Btw on print prices.** Whether the dealer sets print prices excl. or incl. btw. Build: incl. btw, on both sides (CLUB-7, CLUB-13). Only the cost summary of the dealer's club order shows print excl. btw, like the rest of that bar (CLUB-8). Both pages of one order end at the same total incl. btw.
- **Club discount.** One percentage per club or a price per product. The items assume one percentage; the saldo at club price and `Saldo op adviesprijs` (C-DATA-2, C-SALDO-2) only work with that.
- **Saldo in exceptional cases.** The last contract year; an order that is cancelled after approval; an order that is waiting on 30 June; returned articles.
- **Finishing the order.** Which fields the checkout has besides saldo, reference, desired delivery date, club and remark (C-SEND-5); and whether it is the checkout (prototype default) or the portal, with a draft order that the backend completes on approval.
- **Service costs.** The amount and the threshold. The threshold counts the subtotal after club discount, the amount the club sees.
- **Lead time of Productie for club articles.** The number of weeks, and one setting or per article. The text is one that Robey changes itself.
- **From the B2B, also valid here.** Which statuses the ERP supplies after approval.

## Not designed

- **The dealer's side beyond approving.** The dealer's list of clubs and their saldo, and the e-mail `nieuwe clubbestelling`.
- **Using saldo in the checkout.** The rules are in C-SALDO-3.
- **The checkout and what follows it.** Robey and the agency work it out together. Step 4 is a placeholder; there is no page for an order that was just sent.
- **The e-mails to the club:** sent, approved, rejected.
- **Empty states:** a club without a contract or dealer.
- **Managing the print setup** (C-PRINT-13): the screens with which Robey does it; which app they are part of is up to the agency. Also what an open cart does with a choice that is no longer possible after a change.
- **The layout of the pdf** of an order and a draft order. The content is in CLUB-4, on the club's pdf with the amounts of C-OD-13 and C-OD-14.
- **Logging in** as a club (per person: own e-mail address with a one-time code).
