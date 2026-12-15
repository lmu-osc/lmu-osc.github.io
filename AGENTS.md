# AGENTS.md: lmu-osc.github.io

Instructions for AI coding agents (and a quick orientation for people) working on the
LMU Open Science Center website. Human documentation lives in `README.md` and the section
READMEs: `people/README.md`, `news/README.md`, `events/README.md`, `config/README.md`,
`.github/workflows/README.md`. Read the one for the section you are changing.

## Build and publishing

- Quarto website with R; dependencies via `renv` (`renv::restore()`, then `quarto preview`).
  Rendering executes R code; `renv::restore()` downloads packages.
- Two Quarto profiles set the site URL: `_quarto-github.yml` (lmu-osc.github.io) and
  `_quarto-production.yml` (www.osc.lmu.de).
- `.github/workflows/publish.yml` runs on every push to `main` (and weekly). It renders both
  profiles and publishes to `gh-pages` (GitHub Pages) and `prod-pages`, which a webhook
  deploys to www.osc.lmu.de within minutes. **Merging into `main` publishes to the live
  website.**
- Generated, never edit or commit: `_site/`, `_freeze/`, and the branches `gh-pages` and
  `prod-pages`.

## Content model

The structured sections are driven by YAML front matter; listings read it automatically.

| Section | Source files | Template | Notes |
|---|---|---|---|
| People | `people/people/<firstname>-<lastname>.qmd` | `people/people/templates/_people_template.qmd` | `memberships` (`type`, `status`, `start`/`end`) decides on which pages a person appears; types and faculty short names are listed in `people/README.md` |
| News | `news/news/YYYY-MM-DD-short-slug.qmd` | `news/news/templates/_news_template.qmd` | one category from the template list, e.g. `Announcement` (singular) |
| Events | `events/events/YYYY-MM-DD-short-slug.qmd` | `events/events/_event_template.qmd` | `event.start_date`/`end_date` decide Upcoming vs. Past; each year needs a past-events listing in `events/index.qmd` |

- Keep the `template:` and `filters:` lines from the templates; delete unused placeholder
  fields rather than publishing template text.
- Profile photos go to `people/people/images/`. Most existing files are named
  `lastname_firstname.jpg`; the documented rule is still being settled, so follow the
  majority and ask.
- Personal data: publish only what the person supplied or agreed to (photo sources are
  restricted, see `people/README.md` and the OSC manual).
- `_announcements.yml` must stay valid YAML (use `{}` for no announcement).
- `matomo-analytics.html` is managed by OSC staff; don't edit it.

## Checks (CI) and how to run them locally

| Check | Local command | Notes |
|---|---|---|
| Profile file names | `python3 .github/_name_checker.py` | lowercase ASCII, hyphens, unique; umlauts transliterated (`ü` → `ue`) |
| Spelling | cspell with `cspell.config.yaml` | **US English** (British spellings are forbidden words); new names → `config/cspell/names.txt`, German words → `german.txt`, acronyms → `acronyms.txt` |
| File names | none | path length ≤ 65, depth ≤ 2 for content files; exceptions in `.filenameignore` |
| Links | none | monthly link checker |

Render the pages you changed (`quarto render <file>.qmd`, plus the listing page that shows
them) before opening a PR.

## Working conventions

- Branch names: `<issue-number>-<kebab-title>` when there is an issue (GitHub's "create a
  branch" from the issue, e.g. `917-onboard-tobias`); small changes without one use `fix/…`,
  `feature/…`, `docs/…` or `refactor/…`. Significant changes start with an issue.
- Never commit directly to `main`. Open a pull request; at least one review before merging.
- One concern per PR; commit messages in the imperative, summary ≤ 50 characters.
- Lowercase kebab-case file and folder names; don't rename existing pages without
  checking links (renames change public URLs).

## Rules for AI agents

- Don't push, open, merge or close PRs or issues, or change repository settings without
  explicit approval from a maintainer. Show the diff before every commit.
- Ask before anything that needs network access or credentials (`renv::restore()`, fetching,
  checking external links).
- Don't invent content: names, dates, affiliations, publications and links come from the
  maintainer or the person concerned.
