# icedcoffeesunjoo.github.io

Academic website of Sun Joo Jang, PhD, RN — Associate Professor, College of
Nursing, Seoul National University. Published at
<https://icedcoffeesunjoo.github.io>.

## How it is built

GitHub Pages builds the site with Jekyll. The design comes from
[Beautiful Jekyll](https://beautifuljekyll.com) 6.0.1, pulled in as a *remote
theme*, so this repository holds only content — no theme code to maintain.

| File | What it is |
|---|---|
| `_config.yml` | Site settings: title, navigation, colours, social links |
| `index.md` | Home page: bio, research interests, education, positions, contact |
| `research.md` | Publication list by year, with DOI links |
| `assets/img/` | Images (e.g. a profile photo named `avatar.jpg`) |

## Editing

Change a `.md` file, commit, and push. GitHub rebuilds the site within a minute
or two; no local setup is needed. To add a page, create `newpage.md` with front
matter like

```yaml
---
layout: page
title: Teaching
---
```

and add it to `navbar-links` in `_config.yml`.

To show a profile photo, put a square image at `assets/img/avatar.jpg` and
uncomment the `avatar:` line in `_config.yml`.
