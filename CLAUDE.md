# HA5LA QRZ Page

Version-controlled source for the QRZ.com bio pages of **HA5LA** (Laszlo Ashin).

## Files

| File | Purpose |
|---|---|
| `ha5la.html` | Fixed station bio — paste into QRZ bio editor |
| `ha5la-portable.html` | Portable station bio — paste into QRZ portable sub-page editor |
| `ha5la.css` | Custom CSS — paste into QRZ > Edit Bio > Custom CSS |

## How to deploy

1. Paste `ha5la.css` into **QRZ > Edit Bio > Custom CSS**
2. Paste `ha5la.html` into the **Bio** tab (fixed page)
3. Paste `ha5la-portable.html` into the portable sub-page (`qrz.com/db/ha5la/p`)

## Design

- **Theme**: light/white background to match QRZ's chrome (dark bio area looks jarring against QRZ's white navigation)
- **Accent color**: amber `#c67c00` for headings and list markers
- **Link color**: `#006fa6`
- **Font**: `'Courier New', Courier, monospace` — terminal aesthetic
- **Morse divider**: HA5LA in CW (`· · · · · − · · · · · · − · · · −`) as a softly breathing animated element between the region info line and the first heading

## QRZ CSS constraints (hard limits)

- No `@import url(...)` — blocked by QRZ's sanitizer (the Google Fonts URL triggered "illegal CSS characters")
- No backslash Unicode escapes in `content:` (e.g. `\25B8`) — use plain ASCII instead (`>`, `-`)
- No 8-digit hex colors (`#rrggbbaa`) — use `rgba()` for transparency
- `@keyframes` and CSS animations are allowed
- `::before` / `::after` pseudo-elements are allowed
- `:hover` pseudo-class is allowed
- No `filter:` (risky — may be blocked)
- No `user-select:`

## QRZ HTML constraints (hard limits)

- No `<script>` tags
- No HTML event attributes (`onclick`, `onmouseover`, `onchange`, etc.)
- Images must be hosted on QRZ (`/hampages/ha5la/` or `https://static.qrz.com/a/ha5la/`)
  - External image exceptions: `flagcounter.com`, `hamalert.org`, `rbn.telegraphy.de`, `ha5la.github.io`
- iframes must be from QRZ's approved list (clublog.org, logbook.qrz.com, neon1.net/sota, pota-stats.wd4dan.net, etc.)
- `class` attributes on HTML elements are allowed and used for layout

## Navigation tab pattern

Both pages share the same `h1` header that acts as a two-tab selector:

- **Fixed page** (`ha5la.html`): `Working Condition [FIXED badge] | [PORTABLE link]`
- **Portable page** (`ha5la-portable.html`): `Working Condition [FIXED link] | [PORTABLE badge]`

The active page uses `<span class="mode-tag">`, the inactive one uses a plain `<a href>`.

## Station info

### Fixed station
- **Primary QTH**: Budapest, Hungary — JN97mm
- **Alternative QTH**: Albertirsa, Hungary — JN97tf (used for URH Puskás Kupa)
- **RIGs**: ICOM IC-9700, ICOM IC-7300mk2 (100W max, 40W for FT8)
- **Antennas JN97mm**: hfkits EFHW (80/40/20/15/10m, attic), 80m horizontal quad loop (attic, 1:4 balun), 2m/70cm collinear (roof)
- **Antennas JN97tf**: 5+8 element DK7ZB dual-band Yagi on 10m Magirus mast, RCA 10W707 rotator (photo pending)

### Portable station
- **RIGs**: truSDX QRP (kit-built), Quansheng UV-K5(8) with Si4732 v2.5 mod
- **Output**: 5W max
- **Antennas**: portable vertical, K6ARK ultra-portable EFHW, tape measure Yagi (UHF/VHF)
- **Activity**: SOTA, POTA
