# satyrn-website: the command surface and what each check proves

Everything runs through `uv`, so `just` and `uv` are the only two things you need installed.
Run `just` on its own to list what is available.

## Recipes

| Recipe | What it does |
|---|---|
| `just serve` | Dev server with live reload at <http://localhost:8000> |
| `just serve-at 0.0.0.0:9000` | Same, on another address |
| `just docker-serve` | Dev server in a container, repo bind-mounted |
| `just build` | `uv run zensical build --strict` into `./site` |
| `just clean` | Delete build output, caches and the generated dev config |
| `just lint` | Every hook in `prek.toml`: markdown, spelling, whitespace, config syntax. Skips files that are not staged with `git add`. |
| `just ci` | What CI runs before a merge: `rebuild check-nav check-blog check-assets check-placeholders lint weigh` |
| `just check-nav` | The built menu bar matches `extra.nav_menu`, in order |
| `just check-blog` | Posts and the generated feed hold together |
| `just check-placeholders` | Fails while a placeholder is still in the built site |
| `just check-assets` | Asset references resolve to files that exist |
| `just weigh` | Page weight report |
| `just encode-assets <dir>` | Regenerate artwork |
| `just og-image` | Rebuild the social card from the brand logo |
| `just contributors` | Regenerate the contributor avatar list in `src/index.md` from `.all-contributorsrc` |
| `just sync-contributors` | Add new committers across the satyrn-ai repos to `.all-contributorsrc`, then run `just contributors` |

## What each check catches, and what it does not

**`check-nav` builds first.** It compares the *built* menu bar against `nav_menu`, because
`overrides/partials/tabs.html` resolves each entry against the nav tree and renders nothing when the
lookup fails — a page renamed out from under `nav_menu`, or a `page` key with a typo, loses its menu
item while the build reports success. Comparing the built bar also catches an item dropped for any
other reason, such as a section with no index page. Top-level links and dropdown children are both
validated. It covers the menu bar only; `nav_order`, `nav_collapse` and `nav_hide` are on you.

**`check-blog` covers what the blog plugin does not.** The plugin enforces registered authors and
allowed categories. This check adds bare dates, descriptions, the feed's shape, the article metadata the
site's own template adds, and the landing cards — which read posts the same way `main.py` does.

**`check-placeholders` is a deliberate blocker.** Two stand-ins exist until the real thing does:
`INVITE_CODE` for the Discord invite, and the placeholder contributor avatars on the home page. Both
render and build without complaint, and fake contributors in production would be worse than none. Fix
the placeholder; do not remove the check.

**`check-assets` walks the built pages** and reports every asset reference whose target does not exist.

## `just serve` writes a generated config — and that has a cost

The dev server builds from `.zensical.serve.toml`, a copy of `zensical.toml` with `site_url` pointed at
the address the browser is actually on. That exists because `navigation.instant` fetches `sitemap.xml`
from the absolute `site_url` to work out which links are internal; against the production URL the request
is cross-origin, the browser refuses it, and instant navigation quietly degrades to full page loads while
the console fills with CORS errors.

A generated copy is the only lever available: Zensical resolves `!ENV` and `INHERIT` in the YAML config
loader only, so a `.toml` project has no environment-specific configuration at all.

Two consequences to know:

- The server watches the copy, not the original. **A change to `zensical.toml` needs a restart.**
- Edit `zensical.toml`, never `.zensical.serve.toml`. The generated file says so in its header and is
  rewritten on every `just serve`.

## Hooks

`uv run prek install` once, and markdownlint, cspell and editorconfig-checker run on each commit.
`prek.toml` is prek's own format — plain `pre-commit` cannot read it — and the installed hook calls the
prek inside `.venv`, so re-run `uv sync` if you delete `.venv`.

## Deployment facts that are not in this repository

Cloudflare Pages builds from `main` with `uv run zensical build --strict` into `site`. Those settings live
in the Cloudflare dashboard, so do not go looking for a deploy config here. GitHub Actions runs checks;
it does not publish. `--strict` is what makes a broken link fail instead of ship.

## No decision records yet

This repository has no `docs/adr/`. A durable convention belongs in `CONTRIBUTING.md`, written as a
decision with its reason — that file is where the next contributor will look.
