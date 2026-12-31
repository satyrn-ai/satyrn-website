---
name: satyrn-website
description: "Required for any work in the satyrn-website repository. Covers the just recipes and prek hooks that gate every change, the checks that fail quietly, the voice and spelling rules for published copy, blog frontmatter requirements, accessibility gates, and the colour tiers that only pass against the elements they were measured on. Use whenever the task changes a page, blog post, stylesheet, nav entry, image or build configuration here."
---

# 🪐 satyrn-website: how work happens here

Load this skill before you change anything in the repository. This repository has
no `AGENTS.md`, so this skill and `CONTRIBUTING.md` are the working rules. Read
`CONTRIBUTING.md` for the detail; it is long, and most of what is in it is a
decision someone made for a reason that is not visible in the code.

The site is Zensical (MkDocs Material based). What ships is plain HTML, CSS and a
little JavaScript, published by Cloudflare Pages from `main`. Its build command is
`uv run zensical build --strict` and its output directory is `site`. Those settings
live in the Cloudflare dashboard, not in this repository.

## No decision records yet

This repository has no `docs/adr/` directory. Its rules live in `CONTRIBUTING.md`,
and that file is where a durable decision belongs. Write one there before a
convention needs to outlive a pull request.

## Run the gate before you open anything

```bash
just ci
```

That is what CI runs: a strict build, a navigation check, the blog checks, an
asset-reference check, the linters and the page weight report. `uv run prek install`
once, so markdownlint, cspell and editorconfig-checker run on each commit.

Two things about the tooling that catch people:

- `prek.toml` is prek's own format. Plain `pre-commit` cannot read it. The installed
  hook calls the prek in `.venv`, so re-run `uv sync` if you delete `.venv`.
- `just lint` skips files that are not staged with `git add`, so a new post is not
  linted until it is staged.

## Strict means warnings are failures

`zensical build --strict` turns Zensical's warnings into a non-zero exit. Link and
anchor checking is on by default; `--strict` is what makes it fail rather than warn.
A broken link ships if you build without it.

Build locally with the site URL pointed at localhost, as `just serve` does. Without
it, instant navigation degrades to full page loads locally and you test the wrong
thing.

## Never publish private data

Do not put personal information, network detail or credential material in a repository,
a pull request, an issue, a commit message or a comment. That covers account names and home
paths, hostnames, private addresses, ports, keys and tokens. Report a finding by its effect,
not by the value that exposes it: say "the endpoint answered on a private port", not the
address. Redact before you commit, not after a reviewer asks.

Your agent may print your home path, hostname, model route or a key while answering an unrelated question. Read every output before you paste or commit it.
## Read next

| Task | File |
|---|---|
| Where a change goes: templates, stylesheets, assets, config | [references/pages-and-posts.md](references/pages-and-posts.md) |
| Copy that goes public: voice, spelling, claims, unfinished work | [references/writing.md](references/writing.md) |
| Layout, navigation overrides, CSS conventions, images and fonts | [references/style-and-assets.md](references/style-and-assets.md) |
| Running a check, reading what it proves, the dev-config trap | [references/ci.md](references/ci.md) |
| Before you call a page done: contrast, landmarks, motion, quiet failures | [references/gotchas.md](references/gotchas.md) |
| Choosing a model or agent, adding a commit trailer | [references/model-policy.md](references/model-policy.md) |
