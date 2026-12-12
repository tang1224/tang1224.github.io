# Osteria Trattoria Menu

Visual system for the Ris illustration and commission site. Use it for every new page, including a commission price calculator, so the site stays one menu rather than a set of unrelated screens.

Sources, inspected 2026-12-12:

- Authoritative stylesheet: `index.html` in this repository (`:root` and the component rules that follow it). Token values below are copied from that file.
- Live homepage: [https://tang1224.github.io/](https://tang1224.github.io/). A full-page capture at 1920×3617 confirmed the cotton-rag ground, tomato double rules, square corners, one-row header, square gallery tiles, and the closed commission panels.
- Branding read from that capture: background `#F8F3E8`, text `#2A211B`, primary `#7A1F2B`, link `#B83A28`, corner radius `0`, families Cormorant Garamond, Noto Serif TC, and Noto Sans TC. The capture reported a secondary-button fill of `#FCF8F0`; the stylesheet sets that button to `transparent`, and `#FCF8F0` is the card behind it.

`ETwedding.html` and `ETweddingrest.html` are separate pages and do not use this system.

## Rules for every page

These are part of the system. Keep them on the homepage and on any new page.

- Header navigation stays on one horizontal row at desktop and mobile widths. The bar uses `flex-wrap: nowrap`, the nav uses `flex-flow: row nowrap`, and brand, nav buttons, and dropdown links use `white-space: nowrap`. Narrow viewports shrink type and padding. They do not wrap the row.
- Gallery artwork tiles use a uniform square frame: `aspect-ratio: 1 / 1` on `.image-slot`, with the image `object-fit: cover` and `object-position: center`.
- The contact email is plain inline text. It has no background, border, radius, or padding. A separate control may copy it or link out. The address itself is never a button or a pill.
- Creative work and code carry `© Rispapafu, all rights reserved`. That is the copyright line. An open-source license does not apply.
- Public art credit is the handle `@risppf666`. Present it as that handle. Do not add a heavy “hand-drawn” label beside it.

## Color

All colors are exact `:root` tokens unless noted. The page is light only (`color-scheme: light`).

| Token | Hex | Role |
| --- | --- | --- |
| `--paper` | `#F8F3E8` | Cotton-rag page background, sticky header, `theme-color` |
| `--card` | `#FCF8F0` | Cards, primary-button label, inner gap of the double rule |
| `--tint` | `#F2EBD9` | Nav button fill, summary hover, empty image well |
| `--tomato` | `#B83A28` | Menu rules, wide eyebrows, list markers, panel links, brand star, focus ring |
| `--olive` | `#5A6B3F` | Secondary button border, olive panel cap, visit labels, notice heading bar |
| `--olive-dark` | `#3E4C2A` | Secondary button label, notice headings, hero stamp |
| `--chianti` | `#7A1F2B` | Primary buttons, `strong` / `b`, open summary, emphasized words in `h1` |
| `--ink` | `#2A211B` | Body text |
| `--muted` | `#5A4B3C` | Secondary copy, captions, footer |
| `--leader` | `#CBBBA6` | Dotted leaders and dividers |
| `--line` | `#D9CBB5` | Hairline borders |
| `--line-soft` | `#E2D6C3` | Softer frame inside the hero image |

Other literal colors in `index.html`:

| Value | Role |
| --- | --- |
| `#F0D2C6` | Text selection |
| `#641821` | Primary button hover (chianti pressed darker) |
| `rgba(42, 33, 27, 0.1)` | Dropdown shadow only (`0 14px 30px`) |

Links inside panels and the footer are tomato, underlined 1px with a `--leader` underline, offset 3px. Hover shifts the link and the underline to chianti.

## Typography

Load the three families from Google Fonts, with the weights already requested in `index.html`:

`Cormorant Garamond` 500/600/700 and italic 500/600, `Noto Sans TC` 400/500/600/700, `Noto Serif TC` 500/600/700.

| Role | Family | CSS |
| --- | --- | --- |
| Display | `--display`: Cormorant Garamond, then EB Garamond, Palatino | Italic 600. Brand wordmark (28px, tracking `0.03em`), panel titles such as “Commission info” (32px), contact title, project numbers, the `＋` toggle |
| Headings | `--serif`: Noto Serif TC, then Cormorant Garamond, Songti TC, PMingLiU | `h1` and `h2` at weight 600, tracking `0.03em`, normal (upright) style. `h1` is `clamp(40px, 4.6vw, 64px)`. Section `h2` is `clamp(32px, 4vw, 48px)` |
| UI and body | `--sans`: Noto Sans TC, then PingFang TC, Microsoft JhengHei | Body 16px / 400 / line-height 1.75. Nav buttons 14px / 600. Eyebrows 12px / 600 |
| Hero intro | System UI stack on `.intro` only | 22px / line-height 1.65 / tracking `0.02em`, `white-space: pre-line`. This face is for that kaomoji line. Use `--sans` for other body copy |

Wide tomato eyebrows (`.eyebrow`): Noto Sans TC, 12px, weight 600, `letter-spacing: 0.2em`, `text-transform: uppercase`, color `--tomato`, line-height 1.7. Examples: `04 / Commission`, `Personal playground · Since 2026`.

Notice-panel section headings (`.notice-content h3`): Noto Serif TC, 20px, weight 600, upright, olive-dark, tracking `0.04em`, with a 3px `--olive` bar on the left and 12px of padding before the words.

`strong` and `b` inside panels and notice copy are chianti, weight 700.

## Layout

- Page ground is `--paper`. Content sits in `.shell`: `width: min(1060px, calc(100% - 48px))`, centered.
- Breakpoints already in the page: at 860px the shell inset becomes 32px and the hero stacks; at 640px the inset is 20px; at 400px it is 12px. Nav type and padding shrink at those steps so the row stays single-line.
- Sections are separated by `border-top: 1px dotted var(--leader)`, with 64px of vertical padding (48px under 640px). The hero has no top rule.
- Section heads place the eyebrow and `h2` on the left and a short muted note on the right (`14px`, max about 22em). Under 640px the note drops below the title and aligns left.
- Anchor targets use `scroll-margin-top: 96px` so the sticky header does not cover them.
- Cards, buttons, images, inputs, and rules use sharp square corners (`border-radius: 0`).

## Components

### Double tomato menu rule

The hero text card and each commission panel use the same frame:

```css
border: 2px solid var(--tomato);
border-radius: 0;
box-shadow:
  inset 0 0 0 5px var(--card),
  inset 0 0 0 6px var(--tomato);
```

Read from the outside inward: a 2px tomato outer rule, a 5px `--card` gap, and a 1px tomato inner rule. The 5px card shadow sits on top of a 6px tomato shadow, which leaves the inner 1px visible. Use this frame for a price calculator’s main sheet.

### Hairlines and dotted leaders

- Hairline: `1px solid var(--line)` on the header bottom, ordinary cards, gallery frames, the contact block, and nav buttons.
- Soft hairline: `1px solid var(--line-soft)` on the inner hero image.
- Dotted leader: `1px dotted var(--leader)` under `h1`, above sections, above the footer, above commission status, above project “visit” lines, and between a panel summary and its rules.
- A few cards add a 3px cap: tomato on the first About card, olive on the second About card and on Contact.

### Buttons

Square pills, Noto Sans TC, 13px, weight 600, tracking `0.06em`, min-height 42px, padding `10px 16px`, `white-space: nowrap`. Transition is 160ms ease.

| Kind | Rest | Hover |
| --- | --- | --- |
| Primary (`.pill`) | Fill and border `--chianti`, label `--card` | Fill and border `#641821`, label `--card` |
| Secondary (`.pill.secondary`) | Transparent fill, border `--olive`, label `--olive-dark` | Fill `--olive`, border `--olive-dark`, label `--card` |

Nav buttons are a separate control: `--tint` fill, 1px `--line` border, 14px / 600, min-height 38px. Hover turns the border and label tomato. The open button (`aria-expanded="true"`) fills with tomato and uses a `--card` label.

### Collapsible commission panels

`details.notice-collapse` carries the double tomato rule, `--card` fill, and 12px padding. `summary` hides the native marker, uses Noto Serif TC 18px / 600 / tracking `0.04em`, and spreads the title and a Cormorant `＋` (`1.5rem`, tomato) to opposite ends. Hover fills the summary with `--tint`. When open, the summary turns chianti and the `＋` rotates 45deg over 180ms.

`.notice-content` is 15px / line-height 1.9 (14.5px under 640px), with a dotted `--leader` rule along the top. Ordered and unordered lists use `padding-left: 1.45em` and `margin: 0.3em 0`. Items use `margin: 0.4em 0`. Markers are tomato, weight 600.

Direct paragraphs in `.notice-content` use the same inset and line box as those lists (`margin: 0.3em 0`, `padding-left: 1.45em`, `line-height: 1.9`, `white-space: normal`) so the unnumbered lines in「委託內容」keep their menu indent.

The two panels stay closed until the visitor opens them. The summary labels stay in `index.html`:

- `01. 委託前必讀`
- `02. 作品權利與使用規範`

### Header

Sticky, `--paper`, 1px `--line` bottom border, min-height 76px (60px at 640px, 54px at 400px). Brand is Cormorant italic 600, 28px, with a 36px square `images/icon.png` and a tomato `✳`. Dropdowns are `--card`, 1px tomato border, square, and open under the button.

### Gallery

Three columns, 18px gap (8px under 640px). Each tile is a square `.image-slot` with a 1px `--line` frame. The bitmap covers the square. Hover turns the frame and the caption tomato. Captions are muted, 13px, tracking `0.03em`.

The hero image is a separate 3:2 frame (`.image-placeholder`), also `object-fit: cover`, with a 1px `--line-soft` inner edge. It is not a gallery tile.

### Contact email

`.email-copy > span` is inline Noto Sans TC, 16px, weight 400, color `--ink`, transparent background, no border, no radius, no padding. On the homepage the visible string is the obfuscated address; the real address is copied by the neighboring secondary pill.

### Footer

13px muted text, dotted `--leader` top rule. The copyright reads `© Rispapafu, all rights reserved`. The credit link reads `@risppf666`.

### Focus and motion

`:focus-visible` is a 2px tomato outline, offset 3px. `scroll-behavior: smooth` on `html`. Under `prefers-reduced-motion: reduce`, scroll is auto and transitions are removed.

## Imagery

| File | Use |
| --- | --- |
| `images/icon.png` | Header mark and favicon. Drawn square, no radius |
| `images/firstpic.PNG` | Hero, cropped by the 3:2 cover frame |
| `images/fanart.PNG` | Gallery tile, square cover |
| `images/ocs.PNG` | Gallery tile, square cover |
| `images/commission.jpg` | Gallery tile, square cover |

## Commission copy

The words inside the two panels are Markdown, rendered into the existing panels when GitHub Pages builds the site. Edit these files, then commit. No local build is required.

| Panel | File |
| --- | --- |
| 01 委託前必讀 | `content/01-read-before.md` |
| 02 作品權利與使用規範 | `content/02-rights-and-use.md` |

Write section titles as `###`, numbered rules as `1.` lists, nested rules indented three spaces, and bullets as `-`. Leave a blank line between the unnumbered lines in section 一. Do not put a `---` front-matter block at the top of either file. Jekyll’s include tag also needs these ASCII filenames; the Chinese panel names stay on the summaries in `index.html`.

`index.html` sets `layout: none`. `_layouts/none.html` outputs the page as written, so the Merlot theme named in `_config.yml` does not replace this layout.

## A new page

A price calculator should reuse this file’s tokens, type, square corners, dotted leaders, and the double tomato frame on its main sheet. Primary actions are chianti pills. Secondary actions are olive pills. Prices and labels can sit on a dotted leader, the same way menu items do. Carry the header row, the copyright line, and the `@risppf666` credit. If the page shows artwork, use the square cover frame.
