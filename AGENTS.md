# Instructions for coding agents

This repository publishes satyrn.ai. It has no test suite: a change goes live when it merges to
`main`. That is why the hooks and the checks below are not optional.

## Skills

Load [Satyrn Website](.agents/skills/satyrn-website/SKILL.md) before you change anything in this
repository, including a one-line fix. It carries the `just` recipes and prek hooks that gate every
change, the checks that fail quietly, the voice and spelling rules for published copy, blog
frontmatter, accessibility gates, and the colour tiers.

- [CI](.agents/skills/satyrn-website/references/ci.md) — hooks, recipes and what each check means.
- [Writing](.agents/skills/satyrn-website/references/writing.md) — voice, spelling, blog frontmatter.
- [Pages and posts](.agents/skills/satyrn-website/references/pages-and-posts.md) — nav, layout,
  marking unfinished work.
- [Style and assets](.agents/skills/satyrn-website/references/style-and-assets.md) — templates,
  stylesheets, images, fonts, colour and contrast.
- [Gotchas](.agents/skills/satyrn-website/references/gotchas.md) — failures that do not announce
  themselves.
- [Model policy](.agents/skills/satyrn-website/references/model-policy.md) — name the weights that
  produced a change, and what never goes into a published page.

[CONTRIBUTING.md](CONTRIBUTING.md) stays the authority for copy, accessibility and layout detail;
the skill links to it rather than restating it.

The 🪐 marker in your harness means the project skill loaded and your agent is working with this
repository as intended. No marker means it did not load: check before you trust the work. Do not
add other skills to this repository. Contributor skills install into your own skill directory.
