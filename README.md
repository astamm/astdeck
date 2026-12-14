# astdeck — Quarto format extension

A custom RevealJS format for teaching slide decks (`astdeck-revealjs`), used
by the [astamm.github.io](https://github.com/astamm/astamm.github.io) teaching
site. It bundles:

- the `astamm-theme` SCSS branding theme (was `ensai-theme.scss`),
- `code-pop.lua` — the code-pop filter (slide → on-disk qmd source popup),
- 9 slidecrafting scripts (`include-after-body`),
- the `codewindow` and `tabset` RevealJS plugins (vendored, inside
  `_extensions/astdeck/_extensions/`).

## Install

```bash
quarto add astamm/astdeck
```

Then declare the format in a deck's front matter:

```yaml
format: astdeck-revealjs
```

Anything else in `format` (logo, footer, navbar, knitr options, custom
`include-in-header`) merges with the format's defaults.

## Render

```bash
quarto render deck.qmd
```

Dependencies: Quarto >= 1.4, R + packages for the executing chunks (see the
course setup guides).

---

## Branding

The theme is a dark course-wide identity on a fixed **1280 × 700** canvas.

### Palette

The palette is defined once via SCSS `--scss:defaults` in `astamm-theme.scss`
and exposed to decks as the accent classes below. All twelve decks share it —
do not redefine it per deck.

| Token | Hex | Role |
| --- | --- | --- |
| `$draft` | `#2E7D6B` | assignments / objects (green) |
| `$review` | `#E8A33D` | console output (amber) |
| `$release` | `#4A5899` | functions (indigo) |
| `$ink-light` | `#F1EEE6` | text on dark canvas (cream) |
| `$ink-dark` | `#17251F` | ink on light canvas (near-black green) |

The three stage colors are also aliased `$brand-1/2/3`. "Draft → review →
release" is the course's process metaphor: assignments are *draft* (green),
console output is what you *review* (amber), and functions/verbs are the
*release* (indigo).

Derived presentation colors (computed by the SCSS build, shown compiled):

- `.green` accent = `lighten($draft, 18%)` ≈ `#7BC8B0`
- `.indigo` accent = `lighten($release, 25%)` ≈ `#96A0CC`
- `.hl-draft` = `lighten($draft, 25%)` ≈ `#94C9B8`
- `.hl-release` = `lighten($release, 25%)` ≈ `#96A0CC`
- link color = `lighten($draft, ~22%)`; link dark = `$draft`; selection = `lighten($draft, ~26%)`
- `$ink-light` with alpha is used for muted text (`rgba($ink-light, 0.6–0.7)`)

### Typography

- Body/headings: **Jura** (Google Fonts), loaded via `@import` in the theme.
- Code: system monospace fallback stack — `SFMono-Regular`, Menlo, Monaco,
  Consolas, `Liberation Mono`, `Courier New`.
- Base slide font-size is `0.85em` with `line-height: 1.22`, applied on every
  slide so dense, normal, and `.paper` slides all render at the same size.
- Standard content slides pad `88px 80px 64px 96px` (the 96px left inset
  clears the lateral banner). `.paper` and `.center` slides opt out.

### Layout building blocks

- **Canvas**: fixed `1280×700`, `center: false`, top-anchored slides, margins
  `0`, `auto-animate-duration: 0.9s`, `code-overflow: wrap`.
- **Lateral banner**: a fixed 2em vertical strip on the left edge of every
  slide. Each deck supplies its own text via `include-in-header`:

  ```html
  <style>.reveal::before{ --banner:"Futureverse"; }</style>
  ```

  The strip's border is a 3-band gradient of `$draft → $review → $release`.
- **Title slide**: dark masthead, centered flex column; 74px/700 title in
  `$ink-light`, author name in `lighten($draft, 22%)`, muted date below.

---

## Classes and components

Classes are plain CSS classes (pandoc fenced divs or raw HTML). You toggle
most of them by adding class names to a heading or a `::: {.class}` fence.

### Slide modes (heading classes)

| Class | Effect |
| --- | --- |
| `{.dark}` | explicit dark canvas (the default) |
| `{.light}` | cream "your turn" canvas (`#F1EEE6`), dark ink text, `88px 80px 64px 96px` padding; absolute-positioned panels anchor to the padded box |
| `{.inv}` | nothing layout-wise anymore — historically the "dense/inverted" slide; still allowed in markup (e.g. `{.inv .unnumbered}`), and a few component styles key off it |
| `{.paper}` | slide becomes a "task card": transparent slide canvas, and the `.paper-card` fills most of it |
| `{.finale}` | dark closing slide (rarely used) |

`.light`, `.dark`, `.finale` all pin to `height: 700px`.

### Content components

| Class | What it is | Notes |
| --- | --- | --- |
| `.callout-desc` | the standard descriptive callout under a slide's content | left border `lighten($draft,18%)`, muted fill |
| `.spread` | stacked flex column that fills the remaining slide height, `space-between` | variants: `.spread-evenly`, `.spread-around`; document text at `0.45em` via `.spread-cap`; a paired `.callout-desc`/`.highlight-last`/`.paper-card` is laid out to stay on-screen |
| `.paper-card` | the cream "printed page" card on a `{.paper}` slide | `top:112px; right/left:6%; bottom:15%`, radius 18px, `#FDFBF4`, dark ink, shadow |
| `.side-panels` / `.side-panel` | two side-by-side panels inside a paper card | `.p-tidy` (indigo top border), `.p-console` (amber top border) |
| `.split-2` | generic two-column flex (codewindow + note), equal columns | `.split-2-wide-left` gives the left column 68% |
| `.qgrid` | 2×2 grid of `.qbox` cards on `{.inv}` slides | `.qgrid-3` = 3 columns; `.qbox` accents via `.q-green`, `.q-amber`, `.q-indigo`, `.q-grey` |
| `.statgrid` | 4-column big-number strip | `.stat` card with `.stat-num` (oversized number) + `.stat-cap`; accents `.s-green/.s-amber/.s-indigo/.s-grey` |
| `.hex-row` | row of package hex logo + caption | `.hex` with `<img>` + `.hex-cap`; `.hex-row-lone` for a single row; `.hex.badge`, `.pkg-badge` variants |
| `.ladder-grid` | icon ladder (stacked rows of image + label) | `.ladder-item` |
| `.course-grid` | course overview boxes | `.course-box` with `.course-h`; accents `.c-amber`, `.c-indigo`, inline `.h-green/.h-amber/.h-indigo` |
| `.pipeline` | promise-pipeline diagram | stages `.pipe-stage`, glyph rows `.pipe-glyphs` (`.pipe-grid`, `.pipe-progress`), `.pipe-fan`, `.pipe-fanrow`, `.pipe-mini-arrow`, `.pipe-stack` (with `.pipe-under`, `.pipe-flip`), `.pipe-converge`, `.pipe-cols`, `.pipe-bar`, `.pipe-arrows`, `.pipe-arrow` |
| `.session-arc` | "where you are" stepper: numbered pill steps + connectors | `.step` + `.n`; `.step.s1/s2/s3` tint by stage; `.step.current` highlights; markup lives in the RR decks, e.g. `<div class="step s3 current"><span class="n">3</span>Repeat & package</div>` |
| `.term` | monospace terminal block (`:::{.term}` with `.prompt` divs, e.g. CLI/uv/git lines) | prompt text in `$review`, body `$ink-light`, `0.5em` |
| `.big-title` | oversized floating title (absolute) | |
| `.highlight-last` | fragment styling for "reveal the last line" reveals | |
| `.draft`/`.review`/`.release`-style `.card` | animated process cards | `.card[data-id=draft/review/release]`; `.card .h` (32px heading), `.card .p` (19px body) |
| `.marker` | 40×40 accent square recalling a neighboring step | |
| `.refs-list` | references list on a closing slide | `.refs-compact` for the dense variant; `.refs-credit` for a credit line; `#references.refs-s3` for the session-3-specific tweak |
| `.mono` | raw monospace text (no theme colors applied) | used with `.qmd-render` |

### Simulation / animation components

These ship as HTML+JS widgets (in `include-after-body`) driven by a
`<script type="application/json">` config block. They animate teaching
concepts in-browser with CSS transitions — no backend.

| Class | What it simulates | Config key |
| --- | --- | --- |
| `.queue-sim` | a job queue filling one worker cream | `data-queue` |
| `.async-sim` | future() launch-and-forget while async jobs run | `data-async` |
| `.prog-sim` | "your turn" timing widget with a progress bar | `data-prog` |
| `.chunk-sim` | chunk-execution lanes (chunk tiles traveling down lanes) | `data-chunk` |
| `.cli-demo` | CLI progress bar (Quarto-style) with `%`/ETA | `data-cli` |
| `.tile-stage`/.tile-flow/.tile-grid/.tile-row/.tile/.tile-panel/.tile-cue/.tile-arrows | colored-tile data-shape animations of vector/column operations | (various) |

The queue/async/prog sims share a `.sim-*`/`.async-*`/`.prog-*` naming family:
`.sim-head`, `.sim-timer`, `.sim-clock`, `.sim-note`, `.sim-run`,
`.lane-body/.lane-window/.lane-arrival/.lane-person`, `.async-stage`,
`.async-wire/.async-wire-label/.async-worker/.async-worker-head`,
`.async-progress/-fill`, `.async-job` (`.launched` amber → `.done` green),
`.async-you/.async-tray/.async-tick`, `.prog-bar/-fill`, `.prog-footer`,
`.prog-timer/-clock/-note/-run`. On `{.light}` slides there are light-variant
overrides so the widgets stay legible on cream.

### Code windows & transcripts

- `.codewindow` — pinned to a readable 16px monospace (the vendored plugin
  defaults to a tiny 0.45em). A codewindow can wrap a *live* `{r}` chunk:
  Quarto's `.cell` chrome (line-number gutter, copy buttons) is stripped and
  printed output is repainted in `$review` (amber), indented under its code.
- `.al-chunk` — the `aligned` knitr engine's transcript grid: one row per
  source line with its console output in the adjacent cell, all outputs
  aligned to a fixed code column. Source in `$ink-light`, output in `$review`.
- `.cw-roles` — the "who knows what" two-role code block: `.cw-dev`/`.cw-user`
  halves with a `.cw-legend` (`.lg-dev`/`.lg-user`), fragment-driven.
- `.qmd-render` — a rendered Quarto report as a small cream "printed page"
  card; executed cells inside are re-themed to the report palette, with
  printed output in the console hue.
- `.code-build` — build-up code block with a `.cb-cur` current-line cursor.

### Diagram families (per-session, image + CSS)

- `.dispatch-stage` / `.stack-stage` / `.copy-stage` / `.share-stage` — the
  session-2 engine-comparison diagrams (images + captions).
- `.rng-diagram` / `.rng-master` / `.rng-stream` / `.rng-arrow` / `.rng-note` —
  random-number-stream split diagram (`.s2` amber, `.s3` grey, `.s4` indigo).
- `.msg-arc` / `.msg-panel` / `.msg-console` (`.muted`, `.relay`) — messaging
  panels.
- `.handlers-layout` / `.handlers-left` — promise-handlers layout.
- `.ds-row` / `.ds-node` (`.green/.amber/.indigo`, `.n`, `.lbl`, `.en`) /
  `.ds-arrow` / `.ds-ring` — the data-science cycle diagram (RW session 1).
- `.plot-stack` / `.step-plot` — plot-stack and stepwise plot builds.

### Per-slide tweak classes

Slide ids used by a few rules for per-slide layout (e.g. `#the-rule-of-thumb`,
`#which-engine-when`, `#furrr-vs-in_parallel`, `#mirai-future-a-mapping`,
`#the-two-strategies-side-by-side`, `#modeling-as-a-loop`,
`#one-split-then-loop-over-resamples`, `#spec-vs-recipe-two-pipelines-one-workflow`)
and a family of `.xxx-slide` classes that tighten spacing on specific slides:
`.menu-slide`, `.promise-slide`, `.serialize-slide`, `.rng-slide`, `.msg-slide`,
`.handlers-slide`, `.chunk-slide`, `.cant-travel-slide`, `.hand-by-hand-slide`,
`.bootstrap-slide`. These exist because their rules need to be scoped — they
are not a public API and may change.

## Filters & scripts

- **code-pop.lua** — appended to every content slide (unless the slide heading
  has `.no-code-pop`): a footer trigger that opens a popup showing the raw
  qmd source for that slide, with copy button and syntax highlighting.
  Keyboard-accessible; closes on `c`, trigger, or outside click. Reads the
  source from the on-disk `.qmd`, so executable chunk bodies appear in full.
- **spread-script.html** — sizes `.spread` to exactly fill its slide, so the
  spread never spills past the canvas.
- **mono-whitespace.html** — marks trailing spaces with a middle-dot in the
  code-pop source view (they mean forced line breaks in markdown).
- **logo-link.html** — makes the top-left header logo link to the course
  homepage (`../../index.html`).
- **paper-adv-popup.html** — the `.paper-adv` "Going further" modal on
  `{.paper}` slides: trigger button + backdrop + modal, closed on button,
  backdrop-click, or Esc.
- **queue-sim / sim-async / sim-progress / sim-cli / sim-chunk** — the
  playable simulation widgets above (Reveal-ready, independent boxes).

## Layout defaults recap

Quick reference for sizing that matters when authoring slides:

| Thing | Value |
| --- | --- |
| Canvas | 1280 × 700, margins 0, `center: false` |
| Content slide padding | `88px 80px 64px 96px` |
| `.paper-card` | `top:112px; left/right:6%; bottom:15%`; radius 18px |
| `.qgrid` | 2 columns, gap `18px 26px`; `.qgrid-3` = 3 columns |
| `.statgrid` | 4 columns, gap 18px |
| `.codewindow` / `.al-chunk` font | 16px monospace |
| Slide base font | `0.85em` / 1.22 |
| `.term` font | `0.5em` monospace |

## License & provenance

The extension bundles two vendored RevealJS plugins:

- `mcanouil/tabset` — MIT (LICENSE included).
- `emilhvitfeldt/codewindow` (quarto-revealjs-codewindow v1.6.0) — **MIT**.
  Upstream added a LICENSE file (`MIT License, Copyright (c) 2023-2026 Emil
  Hvitfeldt`) whose README states MIT "applies to all versions of the
  extension, including releases made before the license file was added", so
  the grant is retroactive to v1.6.0; some inline file icons are adapted from
  Simple Icons (CC0) per that README. The vendored copy ships the upstream
  LICENSE file alongside it, satisfying MIT's notice-in-copies requirement;
  the local fragment-ordering patch in `codewindow.js` is a permitted MIT
  derivative. See `ASSET-LICENSES.md` in the course repo for the full
  provenance.

The theme, filter, and scripts are original work of A. Stamm (CNRS) for the
Futureverse / R Statistical Language / Reproducible Workflows / Data Science
with R courses.
