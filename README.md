# Sangha Notes - Meditation & Dharma Lessons

A personal site for storing meditation dharma lessons and workshops, built with Jekyll and the Just the Docs theme, published on GitHub Pages.

## Live Site
https://veganjay.github.io/sangha/

## Purpose
This repository contains markdown notes from meditation dharma lessons and workshops. Each note is organized by:
- **Date** — using Jekyll's date-based posting (`YYYY-MM-DD-title.md`)
- **Topics/Tags** — each note can have one or more tags, which generate archive pages (e.g., `/tags/difficult-emotions/`)

## Notes Structure
Notes follow this pattern:

```markdown
---
title: Note Title
date: YYYY-MM-DD
tags:
  - tag1
  - tag2
---
```

**Existing notes:**
- `2026-12-06-befriending-difficult-emotions.md` — Befriending Difficult Emotions (day retreat with Bodhipaksa)
- `2026-10-25-mudita.md` — Muditā — Sympathetic Joy (Portsmouth Buddhist Center, Oct 25, 2026)

Tags create automatic archive pages. For example, `/tags/mudita/` shows all notes tagged with "mudita".

## Adding New Notes
Create a new markdown file in the repo root with YAML front matter:

```markdown
---
title: Your Note Title
date: YYYY-MM-DD
tags:
  - relevant
  - tags
---
```

Then commit and push:
```bash
git add .
git commit -m "Add note title"
git push origin main
```

GitHub Actions will automatically rebuild and deploy the site.

## Local Development
```bash
bundle install
bundle exec jekyll serve
```

Preview at `localhost:4000`. The built site stores in `_site/`.

## GitHub Pages Deployment
The site is configured to deploy from the `main` branch via GitHub Actions. Push to `main` and the site builds/publishes automatically at `https://veganjay.github.io/sangha/`.

## Customization Already Applied
- **Dark mode**: `color_scheme: dark` in `_config.yml`
- **Callout styling**: `warning` and `important` callout styles configured
- **Favicon placeholder**: `favicon_ico: "/assets/images/favicon.ico"` (add your own favicon.ico)
- **Site title/description**: Customized for dharma notes

## Editing Notes
Each note's YAML front matter controls:
- `title` — display title (also used in heading)
- `date` — controls ordering and display
- `tags` — creates tag archive pages

Use callouts to highlight key teachings:

```markdown
::: {.callout-warning}
**Teaching:** We tend to tense up around discomfort.
:::

::: {.callout-important}
**Key Practice:** Offer warmth and support to yourself.
:::
```

## License
MIT License — see [LICENSE](LICENSE) for details.
