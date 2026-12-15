---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: ["style.css"]
---

# kyumus.app landing page

Scope: index.html and style.css, the whole site (one page). Mode: Persuade.
Audience and job: Linux audiophile collectors deciding whether to install; success is an install via Flatpak.
Proof: signal path read back from hardware; AccurateRip matches; real app screenshots; signed Flatpak repo.
Constraints: static HTML/CSS, self-hosted fonts only, no third-party requests; download links point at the published 1.3.1 release (1.3.0 was never published). Spectrum is 1.3 content. One line near download says Kyumus is written by Claude (user's choice). Pronunciation "Queue Muse" appears. Equaliser and analogue character are Standard output only.
User's tell-tales to avoid: glow and gradient text, icon-tile feature grid, template landing order (eyebrows, alternating splits, centred download), generic voice/visuals.

## Direction contract

THESIS: The site is the booklet of an opened CD case, read spread by spread; it refuses the dark SaaS product page with a glowing hero, eyebrow labels and an icon-card grid.

OWN-WORLD: Warm booklet paper (#e9e4da) pages laid on a near-black plum desk (#221e26), ink #1d1a1f, plum #5a2a4f for actions and running heads, stamp red #c4302b only for verified marks, stamp blue #2a4a96 only for file facts on the disc label. Bricolage Grotesque for headlines and liner text; Courier Prime only for etched codes, logs and commands. A dark vertical spine carries navigation. Square-ish pages meeting at a shaded gutter.

STORY: The visitor learns Kyumus plays owned music untouched and proves it, sees the signal path change by output mode, sees where colour (EQ, tape/vinyl/tube, spectrum) is allowed, sees the library and verified CD rips, then installs from the back tray card.

FIRST VIEWPORT: Spine left (Kyumus, section links, 1.3). Spread: left page liner notes with credit line including "Queue Muse", headline "Your music, exactly as it was made.", lede, short notes, plum Install with Flatpak button bottom-left; right page the tray holding a dark disc with a white stamped label (KYUMUS, red BIT-PERFECT stamp) and the signal path etched in the inner ring.

FORM: Impeccable's pick, CD booklet (grounded list position 1); user steer: replace the demo album art with the test-pressing disc. seed:47ee86512a5612ba

FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"

Signature interaction: on the Playback spread, a three-way output-mode switch over a fixed signal-path table; columns never move, only values change, and EQ/character rows read "unavailable" outside Standard. Motion: the disc settles into the tray once on load; the spectrum waterfall runs only in view and stops under reduced motion.
