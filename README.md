# Linnet linen store (prototype)

A clickable e-commerce prototype for a 100% linen clothing brand.

## Open it

Unzip the folder and open `index.html` in Chrome, Safari, Edge or Firefox. Keep the `img` folder next to it.

Everything runs in the browser. The bag, saved pieces, sizes and orders are kept in that browser only, and nothing you enter is sent anywhere.

## What's inside

- `index.html`: the whole site (pages, styles and script).
- `img/`: product, campaign and fabric photos (WebP).

## Pages

Home, Women, Men, All linen, colour and category filters, product pages, size guide and fit finder, Our linen, Care, Journal with four articles, Shipping/returns/FAQ, Account, Saved, Gift cards, Bag, Checkout and Order confirmation.

Try the discount code FIRSTLINEN on the bag page. Checkout uses a demo card and takes no payment.

## Layout versions

The tab on the right edge of every page, "Versions", opens a panel that switches five sections between three arrangements each. Your choice is kept in the browser.

- Header. A: words, no icons. B: two capsules floating over the page. C: ruled cells and a photo menu.
- Hero. A: "Women" and "Men" set large as the links. B: split photo, women and men. C: ruled rows in the corner of the photo.
- Photo block under the hero. A: pieces pinned on the photos, with sizes. B: off-grid photo strip. C: tiles with a butter bar.
- Product cards. A: sizes on every card. B: one button that names the next step. C: the original cards, with View, Filter and Sort written as words and a photo or fabric view.
- Product page. A (the default): a hang tag that holds colour, size, delivery and Add to bag. The tag's top line reads back your choice, the colour chips show the fabric, Standard or Express is picked on the page and carried to checkout, and the button carries the price. B: quiet, with a small Add button and a strip of other pieces. C: opens on the fabric, with the fabric facts beside the button.

These changes are in every version: the bag's step strip, the delivery strip on the check-out button (fixed to the bottom on phones), the "Added to your bag" sheet that suggests the piece that finishes the outfit, the journal caption strip, the one-line sign-up in the footer, and the Our linen step strip.

The study behind them: https://claude.ai/artifact/4ZKfeXkYQnrUJiJERSQAbh#bd4bc876-b726

## Built from the reference study (v7)

- Hero D, the default: the Relaxed Shirt hangs on a rail. Flick through its five colours with the arrows, the fabric chips or a swipe; the background takes the colour, and you can pick a size and add to bag from the hero.
- Search opens with popular linen searches, piece counts, colour chips and the most worn pieces, and suggests words as you type.
- Size guide: fits explained in words (Close, Relaxed, Boxy, Wide) and a Garment / Body switch on the measurement tables. The fit finder asks how you like a piece to sit.
- Product pages: model height and size on each on-body photo, the fit type beside the sizes, a photo counter, and a sticky bar that shows your colour and size.
- Collections: sleeve and length filters, an "In stock in my sizes" switch, a filter drawer that shows the result count before you apply, and removable filter chips. Cards name the colour instead of showing a row of dots.
- New pages: Shop by look, Most worn, New colours.
- The phone menu keeps Bag, Saved and Account at the bottom. The empty bag offers two places to start. The order page shows what happens day by day. The footer sign-up asks women's, men's or both.

- Dye gradients, after Alex Marin's gradient set: a "Five dyes, one cloth" row of dye cards on the home page, each a four-stop gradient of one garment colour, and a soft gradient with fine grain behind the shirt on the rail.
- Every button and control has 8px corners.

## Refinement pass (v8)

- Buttons are in sentence case at 15px, not spaced capitals.
- Colours are listed with indigo last.
- On screens under 1100px the Versions tab is hidden; the footer has a "Compare layout versions" button instead.
- The hero's fabric chips sit under the shirt, and "Choose your size" and "Find my size" share one row.
- The dye cards show the colour name and piece count only.
- Areas that scroll sideways (size tables, the Our linen steps) can be reached and scrolled with the keyboard.
- Phones: the hero opens with the headline, the shirt, the colour chips, sizes and Add to bag on the first screen (the arrows give way to the chips and swiping), and the page no longer jumps while the shirt changes colour. Delivery prices stack under each option, the sign-up choices sit on one line, the fits in the size guide stack, and the zoom hint is hidden on touch screens.
- Checked with axe-core on every page, in light and dark, on desktop and phone, in all three layout versions.

The study behind it: https://claude.ai/artifact/RwzXEqtqJ3ndVNvZ6qDXfj

## Notes

- Photos are AI-generated concept shots. The Relaxed Shirt in chalk, olive, natural flax and washed indigo, and the fabric swatches, are recoloured from single shots.
- Pieces marked "Photo to come" show their fabric until their photos exist. To add a photo, put the file in `img/` and add a line in the product registry near the top of the script, for example: `put('the-tank','chalk-body','img/the-tank-chalk-body.webp','The Tank in chalk, worn','On body')`. For a hanger packshot, set `p.img['chalk-pack']`.
- Fonts load from Google Fonts (Jost), so the first open needs an internet connection.


## Creative references applied (v10)

- Phone menu: the departments are giant words with a small photo and a piece count (SSENSE, GANNI). Three photo tiles open Shop by look, Most worn and New colours (Zara). Bag, Saved and Account sit at the bottom, within thumb reach (Apple).
- Worn this summer: staggered, overlapping photos instead of a grid (Zara), pieces pinned where they sit on the body (Nudie Jeans), a short caption naming each piece (Rains), and a Looks / Pieces switch in one control (Romie). The Shop by look page uses the same collage.
- Most worn: numbered 01 to 06 with a rule, because it is a ranking (the numbered two-up edit).
- Our linen: two photos side by side, the field and the loom, joined by one line, "Grown in Normandy" to "Woven into cloth" (Face Formula), with a one-sentence link under them (In Common With). On phones it reads "Grown" to "Woven".
- Bag: a bar fills towards free delivery above the checkout button (Dollar Shave Club).
- Layouts: phones stack the collage with two overlapping portraits; tablets get their own arrangement; nothing scrolls sideways at 360px. The text on the linen photos keeps at least 6:1 contrast.


## Motion and interaction detail (v11)

Each section reveals once, the first time it scrolls into view. Motion otherwise only answers a tap or a scroll, and nothing loops. With reduced motion switched on in the phone or computer settings, everything appears at once and nothing moves.

- Header (Moncler): scrolling down shrinks the bar and slides the delivery note away. Scrolling up brings it back. It never leaves the screen.
- Menu (Apple): fades in, the rows rise one after another, and the small photos settle into place. The page you are on is marked with a butter dot. Rows darken slightly when pressed.
- Worn this summer:
  - The pins rest as small + buttons so the photos come first. The name and price grow out of the button on hover or keyboard focus, and tapping opens the card with sizes.
  - The photos unmask upwards in turn, then the pins pop in with one ring each.
  - Opening a pin grows its card out of the dot, and the card is kept on screen at the edges of a phone.
  - Hovering or focusing a caption link outlines its pin on the photo.
  - On the Looks / Pieces switch, the filled part slides across. The views crossfade while the section height eases to fit.
- Most worn: the number lines draw in and the cards rise one after another. Switching Women and Men plays it again. The arrows fade out at the ends of the row.
- Our linen: the line draws across the seam between the two photos. "Grown in Normandy" comes in from the left and "Woven into cloth" from the right.
- Added to your bag (Glossier): on phones there is a handle. Swipe it down to close the sheet, or tap outside it. The free-delivery bar grows from where it was before, here and on the bag page.
- Add to bag on the product page already turns into "Added to bag" with a tick (Selfridges).
