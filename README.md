# Website — how it is organised

Built by GitHub Pages with Jekyll on every push (no local build needed).

- French pages are at the root (`/research.html`), English pages under `/en/` (`/en/research.html`).
- **Texts** live in `_data/*.yml`, one file per page, each text with an `en:` and a `fr:` version.
- **Layout** (head, EN/FR toggle, navigation, footer) is written once in `_layouts/default.html`.
- **Page structure** is in `_layouts/<page>.html`.
- **Menu** items are in `_data/nav.yml`.
- `index.html`, `research.html`, … and `en/*.html` are 4-line stubs (layout + language). Don't put content there.

Common edits:
- Add a student: copy an entry in `_data/team.yml`.
- Add a course link: `_data/teaching.yml`.
- Change application info: `details` in `_data/prospective.yml` (Markdown; keep a blank line before lists).

Add a page `foo`:
1. Create `_data/foo.yml` (with at least `title: {en: …, fr: …}`) and `_layouts/foo.html` (copy an existing one).
2. Create `foo.html` and `en/foo.html` stubs with `layout: foo` and `lang: fr` / `lang: en`.
3. Add it to `_data/nav.yml`.

YAML tips: quote a text that contains `: ` or starts with `[`, `{`, `*`, `#` or `'`. If the build fails, GitHub shows the error in the repository's **Actions** tab.

Preview locally (optional, needs Ruby): `gem install jekyll && jekyll serve`, then open http://localhost:4000.
