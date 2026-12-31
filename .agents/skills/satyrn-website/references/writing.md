# satyrn-website: copy that goes public

Published copy is a product surface. These rules come from comparing the writing of projects
developers trust and talk about — Django, Ladybird, Buzz, Biome, Lightpanda — and they apply to
every sentence a reader can reach.

## Voice

The site sounds like the people building Satyrn, talking to developers. Think Django and the
kernel's contributor docs, not a foundation press release.

- **Be concrete.** Name what the reader actually deals with, not an abstraction. "A provider
  outage is someone else's bad day" beats "resilient and reliable".
- **Cut the words that carry no information** — "trust", "innovative", "seamless", "enterprise
  scale" — unless something specific follows them.
- **Say what it isn't.** A short negative ("Not a hosted service.") lands faster than another
  claim. Use only one you would still stand by in a year.
- **Say what isn't finished.** Keep "Where it's at" on the home page current, and put a "Still
  being written" admonition on an unfinished section rather than leaving a gap that reads as a
  claim.

## Spelling and casing

US spelling throughout. `cspell` runs in `just ci`, with the project wordlist in
`.github/cspell-project-words.json`: add a word there when the project genuinely uses it, and do
not widen the list to make a line pass.

| Word | Rule |
|---|---|
| software | Uncountable. "Software", never "softwares". |
| open source / open-source | Two words as a noun, hyphenated before a noun. Never "open-source software" as two nouns, never "opensource". |
| local-first | Hyphenated. It is one of the three pillars, so it appears in nav and headings; keep the casing identical everywhere. |
| AI | Acceptable as shorthand. Prefer naming the thing — a model, an agent, a hosted model — when being specific helps. Never "AI-powered". |
| Satyrn | Capital S, one word. Not SATYRN, not satyrn (except in code, paths and domains). |

The three pillars are named consistently across nav, headings and body copy. If you rename one,
that rename reaches the navigation, every page that names it, and `zensical.toml`'s title-keyed
settings — see [gotchas.md](gotchas.md).

## Claims

- A number states its basis: what was measured, on what hardware, in which run. A number with no
  record behind it does not go on a page.
- Provisional pages state that they are provisional. Quote their intent, not their technical
  detail, in anything durable.
- A negative claim ("Not a hosted service.") is a promise. Only make one the project will keep.

## Unfinished work

Mark it rather than hiding it: a "Still being written" admonition on the section, and no placeholder
copy that reads as finished. `just check-placeholders` exists because placeholders ship when nobody
looks.
