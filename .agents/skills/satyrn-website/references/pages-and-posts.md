# satyrn-website: pages, posts and the checks that fail quietly

## Where things live

| Path | What it is |
| --- | --- |
| `src/index.md` | The landing page, all its copy as markdown |
| `src/mission.md`, `src/local-first.md`, `src/get-involved.md` | Top-level pages |
| `src/blog/posts/` | Posts, one markdown file each |
| `src/blog/.authors.yml`, `src/blog/author/` | Author registry and one bio page per author |
| `src/tags/index.md` | The tags page, filled by the tags plugin marker |
| `main.py` | Reads posts from disk for the landing page cards |
| `src/stylesheets/satyrn.css` | Brand palette, landing layout, blog styling |
| `overrides/` | Theme chrome and blog partials, shadowed from the theme |

Read `docs/BLOG.md` before you change anything under `overrides/`. It covers how the
plugins and the overrides fit together and which parts break without saying so.

## Navigation comes from the directory tree

There is no `nav` list in `zensical.toml`, on purpose: a hand-written list would have
to name every page to stay correct and says nothing when it stops doing so. The blog
plugin builds its own sections and does not read it.

## Things that fail quietly

Each of these has already cost someone an afternoon.

**A page title that stops matching.** `nav_order`, `nav_collapse`, `nav_hide` and
`nav_menu` in `[project.extra]` address pages by their rendered title, character for
character, em dash included. None of them error on a title that matches nothing: an
unmatched `nav_order` entry drops the page to the end of the sidebar, and an unmatched
`nav_menu` entry removes the menu item. Both build clean. So renaming a page means
grepping `zensical.toml` for its old title. `just check-nav` covers the menu bar only;
the rest are on you.

**Built-in palette colour names.** The theme ships rules such as
`[data-md-color-scheme=slate][data-md-color-primary=indigo]`, whose specificity beats
the brand tokens. `zensical.toml` sets `primary` and `accent` to `"custom"` so none of
them match. Put a real colour name back and dark mode returns to indigo links.

**Blog frontmatter that builds but reads wrong.** Lists go one item per line, never a
flow sequence: `unresolved_references` validation reads `[example]` as a markdown
reference link and fails the build looking for its definition.

## Blog post requirements

A post is `src/blog/posts/<file>.md`. The filename is part of the URL, so renaming a
post moves it.

| Key | Rule | What fails if you get it wrong |
|---|---|---|
| `title` | Plain text | — |
| `date` | Plain `YYYY-MM-DD`, no time | `just check-blog` fails |
| `authors` | Slugs from `src/blog/.authors.yml`, all listed | unregistered slug fails the build |
| `categories` | Must come from `categories_allowed` in `zensical.toml` | a value outside that list does not build |
| `tags` | Free text, no file needed | chips link to `tags/#tag:<name>` |
| `description` | One sentence; optional to the build | listing row and feed entry come out empty, and `just check-blog` fails |
| `<!-- more -->` | Required, ends the listing excerpt | a post without one fails the build |
| `draft: true` | Leaves the post out of build, listing, feed and landing page | — |
| `image:` | Overrides the link preview for this post | otherwise falls back to `extra.og_image`, built by `just og-image` |

A post has to live under `src/blog/posts/` to appear in the RSS 2.0 feed at
`/feed.xml`; `match_path = "blog/posts/.*"` keeps other pages out. The landing page
cards read posts through `main.py`, which repeats `post_url_format` — change that
setting and `just check-blog` fails until `main.py` agrees.

## Adding a blog author

- `src/blog/.authors.yml` needs an entry with `name`, `avatar` and a one-line
  `description`. All three are required, and the description is plain text shown in
  the author card on the post.
- `src/blog/author/<slug>.md` holds the bio, with a quoted `description` in its front
  matter, such as `"Posts by Carol Willing."`, which becomes the profile's link-preview
  text.
- Leave `url` out of the yml entry. When it is set, author names link to that address
  instead of the profile, and nothing on the site links to the profile.

Old `/tags/<tag>/` and `/authors/<slug>/` URLs are not redirected.
