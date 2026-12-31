# Bio-Here identity · Field Index

Field Index is the Bio-Here visual identity adopted on 2026-12-31. This folder contains the master artwork. The three symbols share a 64-unit grid and a dot. The dot opens the **B**, sits inside the leaf of **placecare** and marks the end of the **seq-here** stroke.

## Files

| Use | Bio-Here | placecare | seq-here |
| --- | --- | --- | --- |
| Light background | [B](bio-here.svg) | [P](placecare.svg) | [S](seq-here.svg) |
| Dark background | [B](bio-here-inverse.svg) | [P](placecare-inverse.svg) | [S](seq-here-inverse.svg) |
| Avatar, vector | [SVG](bio-here-avatar.svg) | [SVG](placecare-avatar.svg) | [SVG](seq-here-avatar.svg) |
| Avatar, 512 × 512 | [PNG](bio-here-avatar.png) | [PNG](placecare-avatar.png) | [PNG](seq-here-avatar.png) |

Use the [horizontal signature](wordmark.svg) on light backgrounds and the [inverse signature](wordmark-inverse.svg) on dark ones. The letters are outlines, so the wordmark does not require a font. For browser tabs use the [16-unit favicon](favicon.svg) rather than reducing the full wordmark.

## Rules

- Spell the organization **Bio-Here**, the GitHub handle `bio-here` and the tools `placecare` and `seq-here`. Use `seq_here` only as a Rust crate import.
- Tagline: **Bioinformatics, right here.** Chinese editorial line: **生物信息学，就在手边。** Keep this separate from the wordmark.
- Leave clear space at least one quarter of the symbol height on each side. Do not stretch the mark, recolor individual strokes or move the dot. Use the square avatar where the host crops an image into a circle.
- For product headings, pair the avatar with the product name as real text. An icon alone or color alone is not an accessible label.
- Paper `#F7F9F4`, ink `#102F39`, jade `#007864`, leaf `#006650`, file blue `#244DC0`, mint `#7EE4BB`. Mint is for dark surfaces. Product avatar backgrounds are `#DAF4CE` and `#DDE8FF`.

The website, organization profile and two Rust projects carry local copies of the symbols they use. The `.github` repository keeps both wordmarks and the two product avatars under `profile/assets/`. When revising a master, update those copies and regenerate the 512-pixel avatars. Check light and dark backgrounds at 16, 24, 32 and 64 pixels before publishing.
