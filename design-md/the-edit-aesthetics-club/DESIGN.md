---
version: alpha
name: The-Edit-Aesthetics-Club-design-system
description: A luxury urban medical spa for Roscoe Village, Chicago. Onyx-black and warm-ivory canvases are lit by a single rose-gold metal, taken directly from the logo. A light, high-contrast serif carries the editorial voice; widely tracked geometric capitals, set between thin rules, carry the clinical precision. The brow-curve "swoosh" from the monogram is the one ornament. It's quiet, expert and members-only in feel, but it never reads as cold.

colors:
  # Brand metal (sampled from the logo files)
  rose-gold: "#D4987F"
  rose-gold-light: "#F3B79D"
  rose-gold-highlight: "#FCE7DD"
  rose-gold-deep: "#B97C63"
  copper: "#8A4F38"
  copper-ink: "#6E3D2A"
  # Dark surfaces
  onyx: "#0B0A09"
  onyx-raised: "#161311"
  onyx-line: "#2A2320"
  espresso: "#221A16"
  # Light surfaces
  ivory: "#F8F3EE"
  porcelain: "#FFFDFB"
  blush: "#F3E4DB"
  sand: "#E8DAD0"
  hairline: "#E3D3C8"
  # Text
  ink: "#1A1512"
  ink-muted: "#5E524B"
  ink-subtle: "#74675F"
  on-dark: "#F8F3EE"
  on-dark-muted: "#B8AAA1"
  # Utility
  success: "#4F6B57"
  error: "#9B3B2E"
  focus: "#D4987F"

gradients:
  rose-gold-foil: "linear-gradient(100deg, #B97C63 0%, #F3B79D 28%, #FCE7DD 46%, #D4987F 64%, #8A4F38 100%)"
  rose-gold-soft: "linear-gradient(135deg, #F3B79D 0%, #D4987F 100%)"
  onyx-vignette: "radial-gradient(120% 90% at 50% 30%, #221A16 0%, #0B0A09 70%)"

typography:
  display-xl:
    fontFamily: "Cormorant Garamond, Cormorant, 'Times New Roman', serif"
    fontSize: 88px
    fontWeight: 300
    lineHeight: 1.0
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Cormorant Garamond, Cormorant, 'Times New Roman', serif"
    fontSize: 64px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Cormorant Garamond, Cormorant, 'Times New Roman', serif"
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 0
  display-sm:
    fontFamily: "Cormorant Garamond, Cormorant, 'Times New Roman', serif"
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0
  display-italic:
    fontFamily: "Cormorant Garamond, Cormorant, 'Times New Roman', serif"
    fontSize: inherit
    fontWeight: 300
    fontStyle: italic
  wordmark-caps:
    fontFamily: "Cormorant Garamond, Cormorant, 'Times New Roman', serif"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.18em
    textTransform: uppercase
  eyebrow:
    fontFamily: "Montserrat, 'Helvetica Neue', Arial, sans-serif"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.32em
    textTransform: uppercase
  nav-link:
    fontFamily: "Montserrat, 'Helvetica Neue', Arial, sans-serif"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.2em
    textTransform: uppercase
  button:
    fontFamily: "Montserrat, 'Helvetica Neue', Arial, sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.22em
    textTransform: uppercase
  lead:
    fontFamily: "Montserrat, 'Helvetica Neue', Arial, sans-serif"
    fontSize: 19px
    fontWeight: 300
    lineHeight: 1.65
    letterSpacing: 0.01em
  body:
    fontFamily: "Montserrat, 'Helvetica Neue', Arial, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Montserrat, 'Helvetica Neue', Arial, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.01em
  price:
    fontFamily: "Cormorant Garamond, Cormorant, 'Times New Roman', serif"
    fontSize: 26px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.02em
    fontVariantNumeric: lining-nums
  caption:
    fontFamily: "Montserrat, 'Helvetica Neue', Arial, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.04em
  fine-print:
    fontFamily: "Montserrat, 'Helvetica Neue', Arial, sans-serif"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.03em

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  arch: "999px 999px 0 0"
  pill: 999px
  full: 50%

spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 48px
  "8": 64px
  "9": 96px
  "10": 128px
  "11": 176px

layout:
  container-max: 1320px
  container-narrow: 760px
  gutter-desktop: 48px
  gutter-mobile: 20px
  grid-columns: 12
  nav-height: 84px
  nav-height-scrolled: 68px

shadows:
  none: none
  card-light: "0 24px 60px -30px rgba(74, 42, 28, 0.25)"
  metal-glow: "0 0 40px rgba(212, 152, 127, 0.18)"

motion:
  ease-silk: "cubic-bezier(0.22, 0.61, 0.36, 1)"
  duration-fast: 200ms
  duration-base: 450ms
  duration-reveal: 900ms

components:
  announcement-bar:
    backgroundColor: "{colors.copper-ink}"
    textColor: "{colors.rose-gold-highlight}"
    typography: "{typography.eyebrow}"
    height: 38px
  global-nav-transparent:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: "{layout.nav-height}"
  global-nav-solid:
    backgroundColor: "{colors.onyx}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: "{layout.nav-height-scrolled}"
    borderBottom: "1px solid {colors.onyx-line}"
  button-primary-dark:
    backgroundColor: "{colors.rose-gold}"
    textColor: "{colors.onyx}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 18px 36px
  button-primary-dark-active:
    backgroundColor: "{colors.rose-gold-light}"
    textColor: "{colors.onyx}"
    rounded: "{rounded.none}"
  button-primary-light:
    backgroundColor: "{colors.onyx}"
    textColor: "{colors.ivory}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 18px 36px
  button-primary-light-active:
    backgroundColor: "{colors.copper-ink}"
    textColor: "{colors.ivory}"
    rounded: "{rounded.none}"
  button-outline-dark:
    backgroundColor: transparent
    textColor: "{colors.rose-gold}"
    border: "1px solid {colors.rose-gold}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 17px 35px
  button-outline-light:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    border: "1px solid {colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 17px 35px
  text-link-underline:
    backgroundColor: transparent
    textColor: "{colors.copper}"
    typography: "{typography.button}"
    borderBottom: "1px solid currentColor"
    padding: 0 0 6px
  text-link-underline-on-dark:
    backgroundColor: transparent
    textColor: "{colors.rose-gold}"
    typography: "{typography.button}"
    borderBottom: "1px solid currentColor"
  ruled-eyebrow:
    textColor: "{colors.copper}"
    textColorOnDark: "{colors.rose-gold}"
    typography: "{typography.eyebrow}"
    ruleWidth: 56px
    ruleWeight: 1px
    gap: 20px
  hero-cinematic:
    backgroundColor: "{colors.onyx}"
    overlay: "linear-gradient(180deg, rgba(11,10,9,0.15) 0%, rgba(11,10,9,0.65) 100%)"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    minHeight: 92vh
    padding: 0 48px 96px
  section-ivory:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.ink}"
    padding: 128px 48px
  section-onyx:
    backgroundColor: "{colors.onyx}"
    textColor: "{colors.on-dark}"
    padding: 128px 48px
  section-blush:
    backgroundColor: "{colors.blush}"
    textColor: "{colors.ink}"
    padding: 128px 48px
  treatment-card:
    backgroundColor: "{colors.porcelain}"
    textColor: "{colors.ink}"
    typography: "{typography.display-sm}"
    rounded: "{rounded.none}"
    imageAspect: "4 / 5"
    padding: 0 0 28px
  treatment-card-arch:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    imageRounded: "{rounded.arch}"
    imageAspect: "3 / 4"
  category-tile-dark:
    backgroundColor: "{colors.onyx-raised}"
    textColor: "{colors.on-dark}"
    border: "1px solid {colors.onyx-line}"
    typography: "{typography.display-sm}"
    rounded: "{rounded.none}"
    padding: 40px
  membership-card:
    backgroundColor: "{colors.onyx}"
    textColor: "{colors.on-dark}"
    border: "1px solid {colors.rose-gold}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px 40px
  membership-card-featured:
    backgroundColor: "{colors.espresso}"
    textColor: "{colors.on-dark}"
    borderTop: "3px solid {colors.rose-gold}"
    rounded: "{rounded.none}"
    padding: 48px 40px
  process-step:
    textColor: "{colors.ink}"
    numeralTypography: "{typography.display-lg}"
    numeralColor: "{colors.rose-gold-deep}"
    typography: "{typography.body}"
  provider-card:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    imageAspect: "3 / 4"
    imageFilter: "grayscale(0.15) contrast(1.02)"
    nameTypography: "{typography.display-sm}"
    roleTypography: "{typography.eyebrow}"
  testimonial-quote:
    backgroundColor: "{colors.onyx}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    quoteMarkColor: "{colors.rose-gold}"
  price-row:
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    priceTypography: "{typography.price}"
    borderBottom: "1px solid {colors.hairline}"
    padding: 20px 0
  input-underline:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    borderBottom: "1px solid {colors.ink-subtle}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 14px 0
    height: 52px
  input-underline-focus:
    borderBottom: "1px solid {colors.copper}"
  sticky-book-bar-mobile:
    backgroundColor: "{colors.onyx}"
    textColor: "{colors.rose-gold}"
    typography: "{typography.button}"
    height: 60px
  footer:
    backgroundColor: "{colors.onyx}"
    textColor: "{colors.on-dark-muted}"
    typography: "{typography.body-sm}"
    padding: 96px 48px 40px
---

## Overview

**The Edit Aesthetics Club** (theeditaestheticsclub.com) is a new-ownership rebrand of Innovative MedSpa (innovative-medspa.com). It opens in **Roscoe Village, Chicago**, with the same providers and the same service menu. The site has to do two jobs. It has to read as a step up: more editorial, more members-club, more "neighborhood atelier". And it has to keep the clinical credibility that a nurse-injector and physician-led practice already has.

The visual language comes directly from the client's logo. Every page is built from three ingredients.

1. **Onyx and ivory.** These are two canvases that alternate down the page. The change of color is the section divider. No boxes or borders separate sections.
2. **One metal: rose gold.** This is the logo's color, sampled from the supplied files. Use it as light, not as paint: thin rules, numerals, a CTA fill on dark, the swoosh. It never fills a large area.
3. **Two type voices.** A light, high-contrast serif (Cormorant Garamond, a close match to the wordmark) carries emotion and headlines. Widely tracked Montserrat capitals (a close match to "AESTHETICS CLUB") carry navigation, labels and CTAs, which is the clinical, precise voice.

The single ornament is the **brow-curve swoosh** from the monogram, the stroke that crosses the "E". Use it once per view at most: as a hero flourish, a section transition, or a loader. Don't use it as a repeated pattern.

**Reference DNA (from the client's inspiration list)**
- *thefitzmed.com*: the "aesthetic club" tone, warm and confident second-person copy ("Start with your skin. The rest will follow."), a numbered three-step consultation process, and skincare commerce sitting next to services.
- *ovme.com*: membership framed as "consistent and guided care", clear tier cards with a monthly price, and education-first service blurbs.
- *spaderma.com*: a Chicago medspa with dual "Book a Treatment / Shop Now" CTAs and seasonal offer modules with fine-print notes.
- *cadellaaesthetics.com*: a deep treatment taxonomy (face, body, laser) and a social-proof band.
- *fewinstitute.com*: a concierge-grade, restrained luxury nav with the phone number always visible, and a physician-authority tone.

**Key characteristics**
- Full-bleed cinematic hero on onyx, with slow-moving video or photography of skin and texture, plus a light serif headline that includes one italic word.
- Section rhythm: **onyx hero → ivory intro → ivory treatment grid → onyx membership → blush process → ivory providers → onyx testimonial → ivory journal/shop → onyx footer.**
- Square-cornered buttons, uppercase and tracked. Luxury here comes from precision, not softness. The only curve is the **arch** image mask, which echoes the swoosh.
- Generous whitespace. Sections breathe at 128px vertical padding on desktop.
- The ruled eyebrow (`——  AESTHETICS CLUB  ——`), taken straight from the logo lockup, introduces every section.
- Photography is warm, close, real skin with natural texture. There are no stock-smile clichés, and no plastic retouching.

## Colors

> **Source:** Sampled from the two supplied logo files (black wordmark lockup, rose-gold TE monogram). The rose-gold midtone is #D4987F in both. Highlights run to #FCE7DD and shadows to #8A4F38.

### Brand metal
- **Rose Gold** (`{colors.rose-gold}`, #D4987F): The signature. Use it for primary CTA fills on dark surfaces, eyebrow rules, the swoosh, step numerals and active nav underlines. On onyx it gives about 8.1:1 contrast, so it's safe for text.
- **Rose Gold Light** (`{colors.rose-gold-light}`, #F3B79D): The pressed or active state for rose-gold buttons, and the foil highlight.
- **Rose Gold Highlight** (`{colors.rose-gold-highlight}`, #FCE7DD): The bright specular point of the foil gradient. Also used as announcement-bar text.
- **Rose Gold Deep** (`{colors.rose-gold-deep}`, #B97C63): Large numerals and decorative marks on light surfaces. Use it for display sizes only.
- **Copper** (`{colors.copper}`, #8A4F38): **The accent color for text on light surfaces.** Eyebrows, text links and the focus underline on ivory all use it. Rose gold itself fails contrast on ivory (about 2.2:1), so on light backgrounds the metal "darkens" to copper.
- **Copper Ink** (`{colors.copper-ink}`, #6E3D2A): The announcement bar, and the pressed state of dark buttons on light surfaces.

### Surfaces
- **Onyx** (`{colors.onyx}`, #0B0A09): The logo's black, slightly warm so it never looks blue on screen. Used for the hero, membership, testimonial and footer.
- **Onyx Raised** (`{colors.onyx-raised}`, #161311) and **Espresso** (`{colors.espresso}`, #221A16): Cards and the featured tier on dark sections.
- **Onyx Line** (`{colors.onyx-line}`, #2A2320): Hairlines on dark.
- **Ivory** (`{colors.ivory}`, #F8F3EE): The main light canvas. Avoid pure white as a page background.
- **Porcelain** (`{colors.porcelain}`, #FFFDFB): Cards resting on ivory.
- **Blush** (`{colors.blush}`, #F3E4DB): A third canvas used once or twice per page (process steps, offers) to break up the light sections.
- **Sand / Hairline** (#E8DAD0 / #E3D3C8): Dividers and image placeholders.

### Text
- **Ink** (#1A1512) for headlines and body on light. **Ink Muted** (#5E524B) for secondary copy. **Ink Subtle** (#74675F) for captions and fine print only.
- **On Dark** (#F8F3EE) and **On Dark Muted** (#B8AAA1) on onyx.

### The foil gradient
`{gradients.rose-gold-foil}` reproduces the brushed-metal look of the logo. It's **reserved for the logo, the swoosh and display headlines of 64px and up** (applied with `background-clip: text`). Never use it on buttons, cards or body copy.

## Typography

### Font families
- **Display: Cormorant Garamond** (Google Fonts; weights 300, 400 and 500, plus italic). Its sharp, high-contrast serifs and fine hairlines are the closest free match to the wordmark's flared caps.
- **Functional: Montserrat** (Google Fonts; weights 300, 400, 500 and 600). It matches the wide geometric capitals of "AESTHETICS CLUB".
- Optional paid upgrade for production: **Canela** or **Ogg** for display, and **Neue Haas Unica** or **Brown** for functional text. Keep the same scale.

### Hierarchy
| Token | Size / weight | Use |
|---|---|---|
| `display-xl` | 88 / 300 | Hero headline only (down to 48px on mobile) |
| `display-lg` | 64 / 300 | Section headlines on key pages, large step numerals |
| `display-md` | 44 / 400 | Section headlines, testimonial quotes |
| `display-sm` | 30 / 400 | Card titles, provider names, membership tier names |
| `eyebrow` | 12 / 500, +0.32em, caps | Section labels, always with flanking or leading rules |
| `nav-link` / `button` | 12 / 500–600, +0.2em, caps | Navigation and every CTA |
| `lead` | 19 / 300 | The intro paragraph under a headline |
| `body` | 16 / 400, 1.7 lh | Running copy |
| `price` | 26 / 500 serif | Prices on the pricing and membership pages |

### Principles
- **One italic word per headline** for emotional emphasis. For example: "Your skin, *edited*." "Expert hands. *Natural* results." "Care that *compounds*."
- Headlines use sentence case. Only the eyebrow, nav and button tokens use caps. Never set the serif in all caps except for the wordmark itself.
- Keep serif headlines light (300–400). Bold serif reads cheap here.
- Keep body text to about 65 characters per line (`{layout.container-narrow}`).

## Layout

### Spacing and grid
- An 8px-based scale (`{spacing.*}`). Section padding is `{spacing.10}` (128px) on desktop, `{spacing.8}` (64px) on tablet and `{spacing.7}` (48px) on mobile.
- A 12-column grid with a `{layout.container-max}` of 1320px and 48px gutters (20px on mobile).
- Use **asymmetric editorial splits**: 5/7 or 7/5 image-to-text. Offset images vertically by 64–96px against the text column for a magazine feel. Reserve centered layouts for the hero, the testimonial and the final CTA.

### Whitespace philosophy
White space is the luxury signal. When a section feels empty, the fix is better photography, not more elements. Don't fill gaps with icons, badges or decorative shapes.

## Elevation and depth
- The page is essentially flat. Depth comes from **surface alternation** (onyx and ivory) and photography.
- `{shadows.card-light}` is the single shadow. It's a long, low, warm drop, used only on porcelain cards on ivory, and only if a card needs to lift on scroll.
- `{shadows.metal-glow}` is a faint rose halo behind the swoosh or monogram on onyx. Never put it behind text.
- Glassmorphism is allowed only on the scrolled nav over hero imagery: `backdrop-filter: blur(14px)` with onyx at 80% opacity.

## Shapes

### Radius
- **Square (`{rounded.none}`)** is the default for buttons, cards, inputs and tiles. This is a precise, clinical luxury.
- **Arch (`{rounded.arch}`)** is the single signature curve, used as an image mask on treatment-category and provider imagery. It echoes the swoosh and the brow line. Use it at most once per section.
- **Pill or full** is only for small chips (treatment-area filters) and circular icon buttons (carousel arrows, social icons).

### The swoosh
Recreate the monogram's crossing stroke as an SVG path, tapered at both ends with a rose-gold foil fill. Approved uses:
1. A hero flourish drawn in with a stroke-dashoffset animation of about 1.4s on load.
2. A divider between the hero and the first section, at most 240px wide.
3. A loading or transition mark.
4. A favicon or social avatar, using the TE monogram.

## Components

### Announcement bar
A slim copper-ink strip carrying offers and membership launch messages, in the `eyebrow` style with rose-highlight text. It can be dismissed. Example: "NOW OPEN IN ROSCOE VILLAGE · FOUNDING MEMBERSHIPS AVAILABLE".

### Navigation
- The nav starts transparent over the hero (`global-nav-transparent`), then becomes solid onyx after 80px of scroll (`global-nav-solid`).
- Left: the wordmark (horizontal lockup, about 160px wide). Center: Treatments, Membership, Our Team, Pricing, Shop, Journal. Right: the phone number in `nav-link` style, then **BOOK NOW** as `button-primary-dark`.
- The Treatments mega-menu is an onyx panel with four columns: **Injectables · Laser & Light · Skin & Facials · Health & Body**. Each column has a rule-led eyebrow and serif links, plus one featured image in an arch.
- Active state: a 1px rose-gold underline offset 8px below the label.

### Buttons
- **On dark:** rose-gold fill with onyx text (`button-primary-dark`), or a rose-gold 1px outline (`button-outline-dark`).
- **On light:** onyx fill with ivory text (`button-primary-light`), or an ink outline (`button-outline-light`).
- **Tertiary:** an uppercase tracked text link with a 1px underline (`text-link-underline`). Example: "EXPLORE INJECTABLES →".
- Pair at most two buttons: primary "Book a Consultation" and secondary "View Membership".
- Hover is a 450ms `ease-silk` fill shift. On outline buttons, the fill wipes in from the left.

### Hero (`hero-cinematic`)
Full-bleed, at 92vh. The background is a slow-motion texture video (water on skin, a glass serum bottle in light, a candid portrait), with a darkening gradient at the bottom. The content is bottom-left aligned:

```
——  ROSCOE VILLAGE · CHICAGO
Your skin,
*edited.*
Expert-led injectables, lasers and skin health — from the
team Chicago already trusts, in a new neighborhood home.
[ BOOK A CONSULTATION ]   EXPLORE TREATMENTS →
```

### Ruled eyebrow (`ruled-eyebrow`)
A 56px, 1px rule, a 20px gap, then the label. It's centered with rules on both sides (exactly like the logo lockup) on centered sections, and uses a single leading rule on left-aligned sections. It's copper on light and rose gold on dark.

### Treatment cards
- `treatment-card`: a 4:5 image, then the eyebrow (category), a serif title, a one-line benefit and the tertiary link. On hover, the image zooms 1.04 over 900ms.
- `treatment-card-arch`: the same content with the image in an arch mask. Use it for the four top-level categories on the homepage.
- `category-tile-dark`: a text-only tile on onyx with a 1px onyx-line border, used for long treatment lists (CoolSculpting, IV Therapy and so on).

### Membership (`membership-card`)
Three tiers sit side by side on onyx. Each card shows the tier name in `display-sm` serif, the price in `price` ("$199 / month"), a hairline, a benefit list with small rose-gold diamond bullets (◆ at 6px), and a CTA. The middle tier uses `membership-card-featured` with a rose-gold top bar and a "MOST CHOSEN" eyebrow. Copy frames membership as *a club*: preferred pricing, monthly treatment credit, priority booking and member events.

### Process (`process-step`)
Three steps on blush. Large rose-gold-deep serif numerals ("01", "02", "03"), a serif step title and a short body:
1. **Consult**: a complimentary skin and goals assessment with a licensed provider.
2. **Design your plan**: a personalized roadmap of treatments and home care.
3. **Edit, refine, maintain**: treatments timed for natural, compounding results.

### Provider cards (`provider-card`)
A 3:4 portrait, either arch-masked or square, with a soft warm grade. Below it: the name in serif and the credential in eyebrow style (for example "RN, BSN · AESTHETIC INJECTOR"). Clicking opens a side drawer on ivory with the bio, specialties as chips and a **Book with [Name]** CTA. These are the existing Innovative MedSpa team bios, carried over and lightly rewritten into the new voice.

### Testimonial (`testimonial-quote`)
Centered on onyx. An oversized rose-gold opening quote mark, the quote in `display-md` light serif, then the attribution as an eyebrow. Use only real, consented client reviews migrated from existing review platforms. Never invent quotes.

### Pricing (`price-row`)
Editorial menu rows: the service name (body) on the left, a dotted or hairline leader, and the price (serif) on the right. Group rows under ruled eyebrows matching the treatment categories. Put the financing note (CareCredit, Affirm) in `fine-print` at the foot.

### Forms (`input-underline`)
Underline-only inputs on ivory, with floating labels in `caption` style. Focus turns the underline copper. Errors use `{colors.error}` text below the field. Never use filled boxes.

### Mobile sticky booking bar
Below 768px, a 60px onyx bar fixed to the bottom with two equal halves: **CALL** and **BOOK NOW**, in rose-gold uppercase.

### Footer
Onyx, in four columns: the monogram and a short brand line; a Roscoe Village address with an embedded map link and hours; the treatment links; and newsletter sign-up (underline input on dark) with socials. A final row holds the legal text, "Medical services provided under the supervision of a licensed physician" and the privacy, HIPAA and accessibility links, all in `fine-print`.

## Content and voice
- **Voice:** a knowledgeable friend who happens to be a clinician. It's warm, confident and calm, and never salesy or clinical-cold. Address the reader as "you".
- **Naming device:** lean into "edit" without overusing it. Use it once per page at most: "Your skin, edited." "The Edit Membership." "Edit, refine, maintain." "The Journal" (not "The Edit Journal").
- **Service taxonomy** (carried over from Innovative MedSpa):
  - *Injectables:* Botox, Dysport, dermal fillers (Juvéderm, Restylane, Volbella, Voluma), Sculptra, Kybella, lip augmentation, PDO thread lift, masseter and hyperhidrosis Botox.
  - *Laser & Light:* HALO, BBL, IPL photofacial, Opus Plasma, laser skin resurfacing (Cynosure 1540), laser hair removal.
  - *Skin & Facials:* HydraFacial, Keravive, microneedling, chemical peels, acne treatment, PRP and regenerative skin, Plasma Pen fibroblast.
  - *Health & Body:* CoolSculpting, EMSCULPT, IV therapy, medical weight loss, PRP hair regrowth, Botox for migraines, longevity medicine.
- **Rebrand messaging:** "Same trusted team, new name, new home in Roscoe Village." Add a short "Formerly Innovative MedSpa" note in the footer and on the About page for SEO and client continuity. Set up 301 redirects from the old service URLs.
- Use "complimentary consultation", not "free consult".

## Imagery
- Warm, natural light. Tones lean toward ivory and blush, with deep, warm shadows. No cold blue grading.
- Close crops of real skin texture, hands, glass vessels and brushed metal. Include the Roscoe Village streetscape and interior details (brick, brass, plaster) to ground the "urban neighborhood" story.
- Feature diverse ages (late 20s to 60s), skin tones and genders. Anti-aging is a core offer, so show mature skin with dignity.
- Before-and-after photos appear only on treatment pages, on porcelain cards with a consent caption. Never put them on the homepage hero.

## Do's and don'ts

### Do
- Alternate onyx and ivory to create rhythm. Let a change of color do the work a divider would.
- Use rose gold sparingly, as a metal accent, and switch to copper for text on light surfaces.
- Keep buttons square, uppercase and tracked.
- Give every section a ruled eyebrow, a light serif headline with one italic word, and at most two CTAs.
- Keep "Book" reachable at all times: the nav CTA on desktop, the sticky bar on mobile.

### Don't
- Don't use rose gold for body text on ivory or white, because it fails contrast.
- Don't apply the foil gradient to buttons or large areas, or it starts to look like a costume.
- Don't add a second accent hue. There's no teal, sage or purple.
- Don't use rounded "SaaS" cards or drop shadows on everything.
- Don't use bold or all-caps serif headlines.
- Don't use stock-photo smiles, spa-stone clichés, or orchid-and-towel imagery.
- Don't use the swoosh more than once per view.

## Responsive behavior

### Breakpoints
| Name | Width | Changes |
|---|---|---|
| Mobile | < 768px | Single column. `display-xl` 48px, `display-lg` 40px, `display-md` 32px. Section padding 48px. Sticky booking bar appears. Nav collapses to a full-screen onyx menu. |
| Tablet | 768–1199px | Two-column grids. Hero headline 64px. Membership cards scroll horizontally with snap. |
| Desktop | ≥ 1200px | Full 12-column grid, asymmetric splits, mega-menu. |

### Touch targets
All interactive elements are at least 44×44px. Mobile menu links are serif `display-sm` with 20px vertical padding.

### Image behavior
Hero video falls back to a still poster on mobile and when `prefers-reduced-motion` is set. Use `object-fit: cover` and art-directed crops (portrait crops on mobile).

## Accessibility
- Contrast pairs that pass AA: ink on ivory, on-dark on onyx, rose gold on onyx (8.1:1), copper on ivory (about 5.9:1), and onyx on rose gold (buttons).
- The focus ring is a 2px `{colors.focus}` outline offset by 3px on dark, and 2px copper on light.
- Respect `prefers-reduced-motion`: disable the swoosh draw-in, parallax and the hero video autoplay.

## Iteration guide
1. Build one component at a time and reference its YAML key directly (`{component.membership-card}`, `{component.hero-cinematic}`).
2. Use token references everywhere. Never inline hex values.
3. Before adding any element, ask whether it should be an onyx or ivory section, and whether it has an eyebrow, a serif headline and at most two CTAs.
4. When emphasis is needed, change the surface or the scale before reaching for color.
5. Treat rose gold as the jewelry in an outfit, never as the outfit itself.

## Known gaps
- The supplied logo files are raster (JPG and WebP). **Request vector (SVG/AI) files** for the wordmark, the horizontal lockup and the TE monogram, plus a one-color ivory version for use on photography.
- The exact typefaces in the logo weren't supplied. Cormorant Garamond and Montserrat are close free substitutes; confirm the licensed originals with the logo designer.
- The membership tier names, prices and benefits weren't provided. The $199 per month figure is a placeholder taken from the reference sites.
- The Roscoe Village address, hours, phone number and booking platform (the current site links to an online scheduler) still need confirming.
- No brand photography exists yet. A half-day shoot (space, team portraits, treatment textures) is recommended before launch.
