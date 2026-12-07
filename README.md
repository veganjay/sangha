# Sangha Notes

A personal collection of meditation and Dharma notes, built with Jekyll and Just the Docs.

Live site: https://veganjay.github.io/sangha/

## Adding a note

Create a Markdown file in the repository root, for example `2026-12-06-example.md`:

```yaml
---
title: Your Note Title
date: 2026-12-06
tags:
  - mindfulness
---
```

Write the note below the front matter. The default layout, navigation, and search are supplied automatically. Home appears first; other pages without `nav_order` are sorted by title. Tags are metadata only; automatic tag archives are not configured.

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000/sangha/. To serve at the root instead, use `bundle exec jekyll serve --baseurl ""`.

## Styling

- `_sass/color_schemes/sangha.scss`: dark sage palette.
- `_sass/custom/custom.scss`: typography, navigation, quotations, welcome panel.
- `assets/images/favicon.svg`: lotus icon.

Use Just the Docs callouts in Markdown:

```markdown
{: .teaching }
A teaching to remember.

{: .practice }
A practice to revisit.
```

GitHub Pages deployment is configured in `.github/workflows/`. The site uses Just the Docs 0.12.0.

MIT License — see LICENSE.
