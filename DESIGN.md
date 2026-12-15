---
name: Kyumus
description: The website for Kyumus, read as the booklet of an opened CD case.
colors:
  desk: "#1f1b22"
  spine: "#141116"
  tray: "#2a2630"
  booklet-paper: "#e9e4da"
  slip-paper: "#f4f0e8"
  ink: "#1d1a1f"
  ink-soft: "#4a4350"
  rule: "#c9c0b1"
  plum: "#5a2a4f"
  plum-hi: "#6e3561"
  stamp-red: "#c4302b"
  label-blue: "#2a4a96"
typography:
  display:
    fontFamily: "Bricolage Grotesque, Adwaita Sans, Cantarell, system-ui, sans-serif"
    fontSize: "clamp(44px, 5.3vw, 76px)"
    fontWeight: 800
    lineHeight: 0.98
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Bricolage Grotesque, Adwaita Sans, Cantarell, system-ui, sans-serif"
    fontSize: "clamp(32px, 3.4vw, 48px)"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Bricolage Grotesque, Adwaita Sans, Cantarell, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Bricolage Grotesque, Adwaita Sans, Cantarell, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    letterSpacing: "0.14em"
  typed:
    fontFamily: "Courier Prime, Adwaita Mono, ui-monospace, monospace"
    fontSize: "14.5px"
    fontWeight: 400
    lineHeight: 1.6
rounded:
  photo: "4px"
  code: "8px"
  pill: "999px"
spacing:
  page: "clamp(28px, 4.4vw, 64px)"
  spread-gap: "72px"
components:
  button-primary:
    backgroundColor: "{colors.plum}"
    textColor: "{colors.slip-paper}"
    typography: "{typography.body}"
    rounded: "{rounded.pill}"
    padding: "15px 26px 15px 22px"
  button-primary-hover:
    backgroundColor: "{colors.plum-hi}"
  code-block:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.slip-paper}"
    typography: "{typography.typed}"
    rounded: "{rounded.code}"
  mode-switch-selected:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.slip-paper}"
    rounded: "{rounded.pill}"
    padding: "7px 15px"
---

# Design System: Kyumus

## Overview
**Creative North Star: "The opened CD case"**

The site is the booklet of a CD case, opened on a desk in the evening and read spread by spread. Paper pages carry the words; the dark case, tray and spine carry the navigation and the disc. Everything a visitor reads is set like liner notes: plain, confident type, credits in small capitals, facts typed like a rip log.

The world exists to prove one thing: Kyumus delivers music untouched and shows you. So proof is printed or stamped onto the object itself (the signal path etched in the disc's inner ring, Bit-perfect and Verified stamped in red), never floated as a badge. It rejects the dark SaaS product page: no glow behind the hero, no gradient text, no eyebrow labels, no grid of icon cards.

**Key Characteristics:**
- Two square-ish pages meeting at a shaded gutter; content never crosses the fold.
- A dark vertical spine as navigation on wide screens, lying flat as a top bar on phones.
- Two families only: Bricolage Grotesque for everything set, Courier Prime only for etched codes, logs, readouts and commands.
- Real screenshots printed in the booklet like photographs; illustrations labelled as examples.

## Colors
Warm booklet paper and dark plum-black plastic, with one plum for action and two stamp inks reserved for proof.

### Primary
- **Plum** (#5a2a4f): the Install button, link colour, credit terms, the EQ curve. Hover deepens to Plum Hi (#6e3561).

### Neutral
- **Desk** (#1f1b22) is the page background, lit from the top left. **Spine** (#141116) and **Tray** (#2a2630) are the case's dark plastic.
- **Booklet Paper** (#e9e4da) is every page; **Slip Paper** (#f4f0e8) is a sheet laid on a page (readout, EQ plate); the rip log slip is #fbf9f4.
- **Ink** (#1d1a1f) for headings and body; **Ink Soft** (#4a4350) for secondary text; **Rule** (#c9c0b1) for hairlines.

### Named Rules
**The Two Inks Rule.** Stamp Red (#c4302b) marks only something checked and correct (Bit-perfect, Verified). Label Blue (#2a4a96) appears only on the disc label. Neither is ever decoration, a link or a button.

## Typography
**Display and body:** Bricolage Grotesque (self-hosted variable font, 200–800), a grotesque with ink-trap character that reads like a well-set booklet. **Typed:** Courier Prime, for what a machine wrote: etched codes, signal path values, the rip log, commands.

### Hierarchy
- **Display** (800, clamp(44px, 5.3vw, 76px), 0.98, -0.025em, max 11ch): the first spread's headline only.
- **Headline** (800, clamp(32px, 3.4vw, 48px), 1.02, -0.02em, max 16ch): one per spread.
- **Lede** (400, 18–21px, 1.5): the opening paragraph of a spread.
- **Body** (400, 17px, 1.55, measure ~36em): liner text.
- **Credits label** (700, 12px, uppercase, 0.14em): the term column of a credits list, in Plum.
- **Typed** (Courier Prime 400/700, 12.5–14.5px): data and commands.

## Layout
Spreads are max 1280px wide, two equal columns (`minmax(0, 1fr)`), aspect ratio 2:1 as a minimum height, 72px apart. Page padding is clamp(28px, 4.4vw, 64px), with a folio (page number and section) at the foot of each page. Wide spreads (Sound, the photo spread) keep a two-column grid with a gap twice the page padding so the fold falls in the gap. Below 1100px spreads lose the fixed ratio; below 860px pages stack, the spine becomes a sticky top bar, and gutters disappear.

## Elevation & Depth
Physical light only. Spreads sit on the desk with a contact shadow plus a long soft drop (`0 2px 3px rgb(0 0 0 / .35), 0 28px 50px -24px rgb(0 0 0 / .75)`). Slips laid on a page use a warm brown drop (`0 1px 2px rgb(60 40 30 / .25), 0 14px 26px -18px rgb(60 40 30 / .6)`). The gutter is a 46px brown shade on each page's inner edge. The disc casts a drop shadow onto the tray.

## Shapes
Paper is square-cornered. Pills (999px) for the button, the output-mode switch and the rate pill; 8px for code blocks; 4px for screenshots. Stamps are rectangles with a 3px (or 4px double) border, rotated a few degrees.

## Components
- **Spine:** brand mark and name, section links, version, set vertically; the Install link is a plum pill. Focus ring in paper colour.
- **Install button:** plum pill with a download stroke icon; hover lifts 1px and deepens; active presses down.
- **Signal path readout (signature):** a slip with a three-way output-mode switch over a fixed table; switching mode changes only the values, which drop in over 320ms. Rows: File, Decoded, Output, Equaliser and character, Device reports, then a stamped verdict.
- **Credits list:** a two-column `dl`, plum small-caps term, soft-ink description, hairline between entries.
- **Disc:** inline SVG; dark disc, clear inner ring with the etched path fitted to the circumference, paper label with the name in Label Blue and a red stamp.
- **Rip log slip:** Courier Prime list on a slightly rotated slip with a double-bordered Verified stamp.
- **Code block:** ink block with typed text and a Copy pill beside it, never over it.
- **Disclosure:** `details` with a bold summary and a plum +/− in Courier Prime, hairlines above and below.

## Do's and Don'ts
### Do:
- **Do** put every claim beside its evidence: a format, a number, a file, or a labelled example.
- **Do** label illustrations and demo data as examples where a visitor could take them as real.
- **Do** keep new content on a page of a spread or on a new spread below; the back tray card ends the page.
- **Do** use Courier Prime only for codes, data, logs and commands.

### Don't:
- **Don't** use eyebrow labels above headings, gradient text, glows, or grids of icon cards.
- **Don't** use Stamp Red or Label Blue for anything but proof and the disc label.
- **Don't** let content cross the fold between two pages.
- **Don't** load fonts, scripts or images from other sites.
