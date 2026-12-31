# satyrn-website: what actually breaks here

Each line has already cost someone an afternoon, in this repository or in a review.
Read this before you touch CSS, images, navigation, fonts or the hero.

## Checks that pass while the site is wrong

- **A page title that stops matching.** `nav_order`, `nav_collapse`, `nav_hide` and
  `nav_menu` address pages by rendered title, character for character, em dash included.
  None of them error on a match of nothing: an unmatched `nav_order` drops the page to the
  end of the sidebar and an unmatched `nav_menu` removes the menu item. Both build clean.
  Rename a page and you grep `zensical.toml` for the old title. `just check-nav` covers only
  the menu bar.
- **A built-in palette name creeping back.** The theme ships rules like
  `[data-md-color-scheme=slate][data-md-color-primary=indigo]`, whose specificity beats the
  brand tokens. `zensical.toml` sets `primary` and `accent` to `"custom"` so none match. Put
  a real colour name back and dark mode returns to indigo links, with no warning.
- **A placeholder avatar that stays.** The contributor carousel's avatars are placeholders
  until real contributors replace them, and `just check-placeholders` fails the build until
  they do. That is a deliberate failure — do not remove the check to unblock a build.

## Images and accessibility

- **`width` and `height` must match the file's real pixels.** They reserve the box before the
  image loads; getting them wrong shifts the layout under the reader. This has been wrong
  here: a logo declared `480x334` while the file was `480x480`.
- **`alt=""` for decorative, a description for content.** An absent `alt` makes a screen
  reader read the filename. If the idea is already in adjacent text, use `alt=""` rather than
  saying it twice. Inside a link, `alt` describes the destination, not the picture.
- **Colour alone never marks a link.** In dark mode the gold sits at 1.48:1 against body
  text, under the 3:1 WCAG 1.4.1 asks for when colour does the work. Inline links carry an
  underline (`.satyrn-footer__link--inline`). Standalone nav links are exempt because
  position already says they are links.
- **A real element before an ARIA attribute.** `<nav>`, `<main>` and `<footer>` already carry
  the right roles, and no ARIA beats wrong ARIA. Three `<nav>` landmarks can be on a page at
  once — tab bar, sidebar, breadcrumbs — each named by the theme, so anything you add needs a
  name too.
- **Targets are at least 24x24px** and focus stays visible: custom links define their own
  `:focus-visible` ring because the theme default washes out against the brand backgrounds.
  `just lint` catches missing alt text, and that is roughly all it catches.

## Colour tiers are not interchangeable

| Token | Hex | Valid for | Contrast |
|---|---|---|---|
| `--satyrn-yellow-dark` | `#e3d678` | Text and logo on dark | 8.40:1 |
| `--satyrn-yellow-ui` | `#7f7435` | Large text, icons, borders on light | 3.02:1 |
| `--satyrn-yellow-text` | `#423c1b` | Body-size text on light | 7.09:1 |

- The UI tier is **not** for body text. Blocks use `--satyrn-accent` and
  `--satyrn-accent-text`, which pick the right tier per scheme.
- A yellow fill on greige is 1.06:1 and all but disappears — hence a charcoal button with a
  yellow label in light mode, inverted in dark.
- A border that is the only thing marking a control uses `--satyrn-control-border` (3:1 or
  better), not the faint `--satyrn-border` used for dividers and cards.

## Fonts, motion and the hero

- **A font weight you did not declare snaps** to the nearest declared one and quietly pulls a
  second file. JetBrains Mono is loaded with no code blocks today on purpose: this is a
  documentation site and the pages that need it are coming.
- **There is no config key for a third face.** Zensical's font config takes a text face and a
  code face; Fredoka arrives through an overridden `fonts` block in `overrides/main.html`.
- **Light and dark variants of one image** use Zensical's `#only-light` and `#only-dark` URL
  fragments, not a hand-rolled CSS swap.
- **Nothing decorative sits behind text.** The starfield and the scene's left edge are masked
  away from the text column: a dot beside a word reads as a stray full stop.
- **Motion follows input, never a clock.** Scrolling or pointer only; the shooting star and
  twinkle are one-shots; browsers without scroll timelines get one short sweep; everything
  stops under `prefers-reduced-motion`. Anything that moves on its own for more than five
  seconds needs a pause control (WCAG 2.2.2) — that is why the contributor carousel has one.
- **The hero's colours come from tokens** (`--satyrn-space-*`, `--satyrn-mark-*`). Change them
  there, not in the block.
- Breakpoints are written in `em`, which in a media query means the 16px browser default, not
  the site's 125% root size. Above 1220px full desktop, 960px one column with the planet scene
  under the buttons, 480px full-width buttons.

## Before you call a page done

Both colour schemes, not just the one you worked in. 320px up to desktop with nothing
overflowing sideways. Tab through it. Measure contrast — do not eyeball it. And before adding
an ornament, a numbered label or a tinted band, check it is doing a job a heading or a hairline
is not already doing.
