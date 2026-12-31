# satyrn-website: layout, CSS and assets

Read this before you touch a template override, a stylesheet rule or an asset.

## Layout

The landing page opts out of the docs layout in its front matter:

```yaml
---
template: home.html
---
```

Every other page uses the stock Zensical layout — sidebar and search — with the same brand
palette over it. The landing page is hand-written HTML wrapped around markdown, and
`.markdownlint.jsonc` allows only the elements it needs (`<section>` for the latest-post cards as
a labelled region). Any other element, `<br>` or `<b>`, is still flagged by `just lint`.

**`hide: navigation` is a trap.** It looks like the way to give the landing page full width. It puts
`hidden` on the primary sidebar, and below 1220px the primary sidebar *is* the mobile drawer, with
nothing in the theme's CSS bringing it back — the hamburger then opens onto an empty panel.
`overrides/home.html` wraps the sidebar in a class instead and hides it with one media query above
the width the tab bar appears at.

## Navigation is three separate things

| Part | Where | How it works |
|---|---|---|
| Menu bar | `[[project.extra.nav_menu]]`, rendered by `overrides/partials/tabs.html` | An editorial list, not a mirror of the top level. Adding `src/whatever.md` does not earn a menu item. Entries resolve against the nav tree rather than carrying URLs, so links and active states stay the theme's job. |
| Sidebar | `overrides/partials/nav.html` | Walks the tree Zensical derives from `src/`. Above 1220px `md-nav--lifted` narrows it to the current tab; below that there is no tab bar and the same markup becomes the drawer holding everything. |
| Previous/next | `overrides/partials/footer.html` | Built from the directory tree in document order, which knows nothing about `nav_order` or `nav_hide`, so the override filters out anything inside a hidden section — in both directions, so those sections neither appear as a destination nor link back out. |

`nav_hide` is what all three read: adding a section to it removes it from the chrome everywhere at
once. And `nav_hide` keeps an item when that item *is* the current page — on desktop lifted has
already hidden it elsewhere, so the only thing it really removes is a drawer entry. Drop it
unconditionally and a page loses its own navigation.

## Pillar cards

They use the theme's own `grid cards`: a markdown list inside
`<div class="grid cards satyrn-pillars" markdown>`, so card styling comes from Zensical and only the
column counts are ours. The grid deliberately does **not** use `auto-fit`: auto-fit packs in as many
columns as happen to fit, passing through a 3+1 layout and stranding one card alone on a row. Column
counts are declared per breakpoint — 4 across, 2x2, or 1, nothing else. Add a fifth card and those
numbers need revisiting.

## CSS conventions

Zensical's stylesheet is BEM (`.md-header__button`, `.md-nav__link--active`) and
`src/stylesheets/satyrn.css` follows it where it can. Three kinds of selector live there:

| Kind | Example | For |
|---|---|---|
| Block / element | `.satyrn-footer__link` | Markup we hand-write in `overrides/*.html` |
| Scoped descendant | `.satyrn-mission h2` | Tags the markdown parser emits |
| Token | `--satyrn-mark-filter` | Values that differ per colour scheme |

If you wrote the tag, give it a class. If markdown wrote the tag, match it by name inside its block —
descendant selectors stay one level deep and scoped to a block. Annotating copy with BEM classes
(`### Open Source { .satyrn-pillars__title }`) drags styling hooks into content, which is what the
markdown-drives-the-page approach exists to avoid.

Two time-savers:

- **Most rules do not need a `.md-typeset` prefix.** Material's typeset rules are single-class
  specificity and this stylesheet loads after them, so `.satyrn-hero__text h1` already wins. Reach for
  more specificity only after watching a rule actually lose.
- **Style the concept, not the instance.** The dark-mode logo halo and the display font were both first
  written against the two elements that happened to need them, and both then missed every other place
  the same thing appeared.

## Assets

Regenerate artwork with `just encode-assets <dir>` rather than by hand — the choices below are easy to
undo by accident.

- **One logo file, not two.** Light and dark variants used to be swapped in CSS, which made every
  visitor download both: a `display: none` image is still fetched. The dark artwork also carried more
  transparent padding, so the same CSS width rendered it about 40% smaller. One file plus a halo in dark
  mode is smaller and behaves the same in both schemes.
- **The social card is JPEG and generated.** `just og-image` renders
  `artwork/satyrn-square-dark.svg` onto brand charcoal at 1200x630 through `uv` with a pinned SVG
  renderer, so it needs no ImageMagick and stays in step with the logo. The logo sits inside the centre
  square so 1:1-cropping unfurlers keep all of it. JPEG because only crawlers build link previews from
  it and their format support is narrower than a browser's. It carries no typeset text: title and
  description travel as meta tags, and the wordmark is drawn as outlines.
- **AVIF for the mascot only.** It saves 13 KB there and has exactly one consumer. The logo stays
  WebP-only because `theme.logo` renders as a bare `<img>` with no `<picture>`, so AVIF would ship the
  same artwork twice — 24 KB instead of 15 KB.
- **Fredoka is fetched at a single weight.** Asking for `wght@500;600;700` pulls a separate file per
  weight and only 600 renders, so anything using the display font needs an explicit `font-weight: 600`.
  Inheriting another weight snaps to the nearest declared one and quietly pulls a second file.
- **JetBrains Mono is loaded with no code blocks today**, deliberately: this is a documentation site and
  the pages that need it are coming.

## Page weight

`just page-weight` reports what a page costs. The rules above — one logo, one font weight, format chosen
per consumer — are why the numbers are where they are. Check the report after an asset change rather than
assuming a saving.
