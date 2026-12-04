# CLAUDE.md

Guidance for Claude Code when working in the nxthdr blog (Hugo site).

## Writing style

- **No em-dashes (`—`) or en-dashes (`–`).** Use commas, colons, parentheses, or separate sentences instead. This applies to all post content.
- Match the voice of existing posts in `content/`: first-person plural ("we"), narrative seasonal updates with `##` section headings.
- Keep links concrete and prefer linking project names to their repos/docs.

## Structure

- Posts live under `content/YYYY/MM/<slug>.md`.
- Seasonal updates use front matter: `title`, `date` (`YYYY-MM-DD`), the `authors` block, and tags `update` + `season`.
- Put a `<!--more-->` after the intro paragraph to mark the summary cutoff.

## Local preview

- `hugo server`. There is no theme: templates live in `layouts/` and styles in `assets/css/main.css`.
- The blog is served at the root of `https://blog.nxthdr.dev/`, locally and in production alike, e.g. `http://localhost:1313/2026/06/spring-update/`.
- **Internal links must not start with `/blog/`**: write `/2026/06/spring-update/`. A `/blog/...` link 404s in production (`nxthdr.dev/blog/...` is not the blog either).
