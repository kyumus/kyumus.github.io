# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Linux audiophile collectors: people who own their music (hi-res downloads such as Qobuz purchases, and CD rips), often listen through an external DAC, and care that playback is bit-perfect and rips are verified. They arrive technical and somewhat skeptical, comparing Kyumus with other Linux players, and want to know whether it is worth installing.

## Product Purpose

kyumus.app is the website for Kyumus (pronounced "Queue Muse"), a free, open-source (GPL-3.0-or-later) music player for Linux, written in Rust with GTK4 and libadwaita. The site explains what Kyumus does and gets visitors to install it. Success is an install through Flatpak: the `kyumus.flatpakref` button, or the terminal command, with the single-file bundle and build-from-source as secondary routes.

## Positioning

Kyumus is a personal project with a stated aim: the best, most beautiful bit-perfect music player on Linux, shaped around its maintainer's own listening (owned music, files and CDs, hi-res where possible, reaching the DAC untouched). It does not try to suit everyone.

Kyumus proves bit-perfect playback instead of asking you to trust a setting: its signal path readout reads the format back from the hardware, so you can see nothing changed between file and DAC. Neighbouring Linux players (Strawberry, Quod Libet, Amberol) cannot truthfully make that claim. Supporting it: art-first album and now-playing views, a self-maintaining library, and CD ripping verified against AccurateRip.

## Operating Context

Visitors are on a Linux desktop, usually GNOME or KDE, and install through GNOME Software or KDE Discover via the flatpakref, or from a terminal. Updates come from the Kyumus Flatpak repository at `kyumus.app/repo` (signed key `4C16 AA66 … C2B8 E182`); the GNOME runtime comes from Flathub. Release notes and other versions live on the GitHub releases page.

## Capabilities and Constraints

- Product capabilities the site may describe: three output modes (bit-perfect with exclusive ALSA access, rate-matched, standard); gapless playback; EBU R128 / ReplayGain, opt-in; a 10-band parametric equaliser with presets and an analogue character (tape, vinyl or tube, with a Drive control), both in Standard output only; pre-emphasis detection with an optional de-emphasis filter; a Spectrum pane (20 Hz–20 kHz in the cover's colours; sideways by default, frequency up and scrolling in from the right, and a click switches it to a falling waterfall); one accent colour taken from the playing cover; album, artist, composer, work and genre browsing with proper classical handling; grouping every copy of an album on one page and playing the best; personal tags for albums; import of Qobuz purchase zips and folders, rename templates, tag and cover editing, journaled undo; manual and smart playlists, M3U in and out; type-ahead search; synced lyrics (embedded, `.lrc`, or LRCLIB on request); secure CD ripping with offset correction, AccurateRip, MusicBrainz metadata, FLAC plus log, cue, cover and booklet; MPRIS; translations; light and dark following the desktop.
- Never present the equaliser or analogue character as part of bit-perfect playback: Rate-matched and Bit-perfect output send the music unchanged, and there they are unavailable.
- Privacy: no accounts, no tracking, no cloud. Online lookups (CD metadata, lyrics, and Discogs collector interest for CD-quality copies with the user's own token, never stored) happen only when switched on or requested.
- Site stack: plain static HTML and CSS on GitHub Pages at `kyumus.app` (Cloudflare DNS-only). No build step, no external fonts, no third-party scripts, no trackers. Keep it that way.
- Each release updates version numbers and download URLs in `index.html` (currently 1.3.2; 1.3.0 was tagged but never published, so 1.3.1 is the first 1.3 release). Only link a version once its GitHub release and repo update exist. Version mentions must stay consistent across the page.
- App ID `io.github.kyumus.Kyumus`; the project was called Qobux during development.

## Brand Commitments

- Name: Kyumus, pronounced "Queue Muse". App icon at `assets/icon.svg` (also `icon-128.png`).
- Written by Claude: the app is written entirely by Claude, a deliberate, permanent choice stated openly in the app README so people who prefer not to use AI-written software know up front. How prominently the website says so is undecided.
- Voice: plain, concrete, British spelling ("colours", "catalogue", "equaliser", "analogue", "centre"), short sentences that state what the software does and how you can check it. No hype words.
- Legal lines to keep: not affiliated with or endorsed by Qobuz; Discogs attribution where Discogs is mentioned; GPL-3.0-or-later licence.

## Evidence on Hand

- Real app screenshots in `assets/` (from `data/screenshots/` in the Kyumus repo, as WebP): `albums.webp`, `album.webp`, `album-light.webp`, `now-playing.webp`, `playlist.webp`; social image `og-albums.png`. The app repo retook all five on 2026-12-15 (after the site's copies). There is no screenshot yet of the equaliser, analogue character or Spectrum pane.
- Release notes per version: `data/io.github.kyumus.Kyumus.metainfo.xml` in the app repo. Albums shown are made up for the screenshots, and the site says so.
- The signal-path and AccurateRip cards are illustrative reconstructions of real app output.
- No testimonials, user counts, press, benchmarks or download figures exist. Do not invent them.

## Product Principles

1. Show, don't assert: every quality claim points to something a visitor can see or verify (signal path readout, AccurateRip match, checksums, signed repo).
2. Install is the destination: one obvious Flatpak route, with alternatives present but secondary.
3. Respect the audience: technical detail is accurate and specific, never dumbed down or inflated.
4. Practise what the app preaches: private, lightweight, no trackers or third-party requests.
5. The music owner's collection comes first; the site never implies streaming or a service.
