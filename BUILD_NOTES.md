# Build notes

Handover for the Ahmed & Omnia wedding invitation page.

- Live: https://experimentt278-code.github.io/ahmed-omnia-invitation/
- Repo: https://github.com/experimentt278-code/ahmed-omnia-invitation (branch `main`, served by GitHub Pages)
- No build step. `index.html` is the whole page: CSS in one `<style>`, markup, and one inline `<script>`. The only external dependency is Google Fonts (Cinzel, Cormorant Garamond, Great Vibes, Amiri).

## 1. Files

| File | What it is |
| --- | --- |
| `index.html` | The entire page. All styles, markup and behaviour. |
| `curtain.jpg` | 512x2048 velvet texture. One panel, stretched to fill each 50%-wide curtain. The six folds, the sheen and the gathered hem are baked into this image, not drawn in CSS. |
| `alcove.jpg` | 439x1180 still that fills the alcove behind the curtains. |
| `film.mp4` | 540x960, 18.4s. The couple's first film, shown right after the verse card. Re-encoded from their 720x1280 original. |
| `film-portrait.mp4` | 540x960, 8.2s. The second film, inside OUR MOMENTS. |
| `film.jpg` | 540x960 poster frame used by both videos. |
| `wide.jpg` | 720x440 wide landscape frame in the gallery. |
| `g2.jpg` `g3.jpg` `g4.jpg` `g5.jpg` | 480x600 gallery stills in arched frames. |
| `photo2.jpg` | 700x900 still in the arch beside the WISHES & PHOTOS text. |
| `music.mp3` | The song. Loops, starts on the tap that opens the curtain. |

`hero.jpg` was deleted and must stay deleted; nothing references it.

## 2. The curtain, as measured

All of this is in the `<script>` at the bottom of `index.html`: `OPENW`, `PAUSE`, `DUR`, `setT()`.

- The stage is fixed and fills the viewport. Two panels, each `width: 50%`, one at `left: 0` and one at `right: 0`. Closed, they meet at a seam down the middle (x = 195 at 390 wide).
- On tap the button reads "Opening…" and nothing moves for **900ms** (`PAUSE`).
- Then the panels part over **3000ms** (`DUR`). Progress `k = elapsed / 3000`, eased with a cosine: `e = 0.5 - 0.5 * cos(PI * k)`. Slow at both ends, no snap.
- Each panel translates by **57% of its own width** (`OPENW = 57`). A percentage in `translate3d` is relative to the element, and each panel is 195px at 390 wide, so at rest each panel has moved **111.15px** and the gap between them is **222.3px**, which is 57% of 390. Each side keeps a curtain border of 21.5% (83.85px).
- 57% is not a taste call. The alcove is inset `left: 21.5%; right: 21.5%`, so it is exactly 57% wide, and the panels stop precisely at its edges: the alcove is fully exposed with no curtain over it, and no dark gap beyond it.
- The valance across the top (11.5% tall, scalloped, gold fringe) does not move. The panels slide behind it.
- Names and countdown start hidden (`body.pre`). The class is removed when `k > 0.4`, about 1200ms into the part and 2100ms after the tap; they fade in over 0.8s.
- Music volume follows the same curve, `0.85 * e`.
- Reopening in the same session: `sessionStorage['invite-opened']` is set, so the page starts open (`setT(1)`, `finish()`) with no animation.
- Scrolling past 55% of the viewport height hides the stage (panels and valance) so the page scrolls cleanly over it.

## 3. The alcove image

`alcove.jpg` is a frame taken at **2.4s** from the couple's dancing footage (the 720x1280 film). It was chosen because it is the only moment in their material where both of them are in frame together, full length, with both faces visible.

Their material has **no full-length standing portrait of the two facing the camera**. That is the one thing that would improve this frame, and it needs no code change: replace `alcove.jpg` with any portrait image. The element is `object-fit: cover; object-position: 50% 50%` in a box that is 57% of the width and runs from 4% to 12% from the top and bottom. At 390 wide the box is 222x709 CSS px, so 444x1418 device px at 2x; `alcove.jpg` at 439x1180 is therefore about 1.2x upscaled vertically. A larger crop from the 720x1280 original would remove that.

## 4. Header scrim and countdown fade

- `#topscrim`: fixed to the top, full width, **94px** tall, `z-index: 60`, `pointer-events: none`, opacity 0 until `body.scrolled` is set (scroll past 55% of the viewport height), then it fades in over 0.35s.
- Its background is `linear-gradient(180deg, oklch(11% .04 18) 0%, oklch(11% .04 18) 74%, oklch(11% .04 18/.88) 82%, oklch(11% .04 18/0) 100%)`. That is fully opaque over the first 74% of its height, then a short fade over the last ~24px so it does not end on a hard line. Nothing reads through the band.
- **The countdown fades out as it scrolls.** `syncScrollFx()` sets `#cdbar` opacity to `1 - clamp((scrollY - 20) / 240, 0, 1)`, so it is gone by 260px of scroll. This was added because an opaque band alone still sliced the digits where the band's edge crossed them; now no part of the countdown is ever visible near the header.
- The name block has its own plate for legibility over the white flowers: `.hero__names::before`, a radial gradient from `rgba(12,3,7,.74)` at the centre to transparent at 90%, `width: min(112%, 430px)`, `height: calc(100% + 40px)`, `top: -20px`, `z-index: -1`. On top of that, `.kicker`, `.names` and `.hero__date` carry their own text shadows, and the Arabic date line is 9px at `oklch(95% .06 85/.97)`.

## 5. Page order

1. Hero: closed curtain, "You are invited", "Tap to open", date.
2. Verse card (`#verse`): Bismillah, Ar-Rum 21, the invitation line, the two fathers.
3. Their first film (`#film1`).
4. The events (`#events`).
5. The schedule (`#schedule`): 8, 9, 10, 11 PM.
6. OUR MOMENTS (`#moments`): the short film, then two arched stills.
7. Gallery (`#gallery`).
8. WISHES & PHOTOS (`#wishes`).
9. Footer.

## 6. Arabic and English

- The two languages are **separate texts, not translations**. Every string in the markup is a pair:
  `<span data-l="en">…</span><span data-l="ar">…</span>`, 41 pairs in total. CSS shows one and hides the other off `html[lang]`. The Arabic copy is the family's own wording; do not machine-translate one side from the other.
- `setLang(l)` sets `documentElement.lang` and `dir` (`rtl` for Arabic), saves the choice to `localStorage['invite-lang']`, and the pill toggles between the two. Default is `en`.
- Dates, times, schedule rows and countdown labels follow the language, with Arabic-Indic numerals in the Arabic text (١٣ مارس ٢٠٢٧, ٨ مساءً). Countdown digits stay Latin in both.
- Fonts: Cinzel for display, Cormorant Garamond for body and the names, Great Vibes for the script names, Amiri for Arabic.
- To add a string, add both halves of the pair. Do not add one without the other.

## 7. Still open

- **Venue name.** Not decided. The footer reads "Venue to be announced" / "اسم القاعة هيتضاف قريب" and the events section deliberately has no venue line. It is a marked placeholder, not the reference site's venue. When the hall arrives, put it in the footer pair and add it to the ceremony row.
- **The couple's WhatsApp number.** The WISHES & PHOTOS button (`#waBtn`) has `href="#"` and no script wiring, so it is inert. Point it at `https://wa.me/<number>` when the number arrives.
- **Six optional additions were sent to Mo on 23 Dec and none is applied.** They are: an add-to-calendar button in the footer (.ics plus a Google Calendar link); a native share button; Arabic by default when the phone is set to Arabic; turning the venue line into an open-in-maps link once the hall is named; a WhatsApp RSVP line next to the wishes button ("I'll be there" / "can't make it", pre-filled); and a guest photo album link under WISHES & PHOTOS. Wait for his pick before building any of them.
- Two things were deliberately not built and should stay unbuilt: an "our story" paragraph (it would be invented words about real people) and an upload form on the page (it cannot receive anything without a backend).
