# sourabh-khot65.github.io

Personal site - Jekyll, deployed by GitHub Pages from `master`.

## Running it locally

macOS ships Ruby 2.6, which is too old for Jekyll 4.4 (it needs >= 2.7) and is
SIP-protected, so don't install gems into it. Use Homebrew's Ruby instead.

**One-time setup:**

```sh
brew install ruby

# Put Homebrew's Ruby ahead of the system one. Add this to ~/.zshrc:
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"

# Then, in this repo:
gem install bundler
bundle install          # installs into ./vendor/bundle (see .bundle/config)
```

**Every time:**

```sh
./bin/serve
```

That serves <http://localhost:4000> and rebuilds on save with live reload.
Equivalent to `bundle exec jekyll serve --livereload`.

**One-off production build** (what gets published, output in `_site/`):

```sh
JEKYLL_ENV=production bundle exec jekyll build
```

## Layout of the repo

| Path | What it is |
| --- | --- |
| `_layouts/default.html` | Site chrome - header, nav, theme toggle, footer |
| `_layouts/post.html` | Blog post wrapper |
| `_includes/head.html` | `<head>`: titles, OG/Twitter meta, icons, fonts |
| `_includes/page-header.html` | The coloured field and big title on every interior page |
| `_includes/post-row.html` | One post in a list, on home and Writing |
| `_includes/social-links.html` | Social links: icons on home, words in the footer |
| `assets/css/main.css` | **All** styling. Fonts and design tokens at the top |
| `assets/fonts/` | The site's own copies of the fonts, Latin letters only, and their licence |
| `index.html`, `writing.html`, `work.html`, `projects.html` | The four pages |
| `_data/roles.yml` | Job titles, dates and bullets, some with a figure for the margin. Work prints them, home lists them |
| `Jekyll-site/_posts/` | Blog posts live here |

Things worth knowing before editing:

- **Icons are an inline SVG sprite**, defined once at the top of
  `_layouts/default.html` and used as
  `<svg class="icon"><use href="#i-github"/></svg>`. Font Awesome was removed -
  don't add an icon-font CDN back; add a new `<symbol>` to the sprite instead.

- **Posts live in `Jekyll-site/_posts/`,** not a root `_posts/`. Jekyll recurses
  into subdirectories to find `_posts`, so this works. The rest of
  `Jekyll-site/` is a leftover `jekyll new` scaffold and is excluded in
  `_config.yml` - don't exclude the whole directory or every post disappears.
- **All CSS is in `assets/css/main.css`.** Layouts and pages carry no `<style>`
  blocks; keep it that way so there's one place to change a colour or spacing.
- **Each page picks its suit** with `ink: red`, `ink: blue` or `ink: night` (the
  default is `white`) in its front matter. That colours the opening field, its web
  the footer and the active nav link; the sets are under "Section inks" in
  `main.css`. In dark mode `red` and `night` trade places, so the red suit becomes
  the black one, and `white` turns black with a white web. Red and blue never touch: keep night or white between them.
- **Two edges align every page.** Headings, dates and labels start at the
  container's left; body text starts at the second column (`--split`). Use `.split`
  for a section, `.row` for a list item and `.ruled` for the rule on top: heavy for a
  section, a hairline between rows.
  Below 56rem there is one edge.
- **The web is one file,** `assets/images/web.svg`, used as a CSS mask by `.web`
  so it takes the section's ink. Its anchor is the centre of the drawing; place it
  with `--x`, `--y` and `--w`. Project pictures are inline SVG in `projects.html`,
  simple diagrams of what each project does, made of strands and nodes only. All artwork is original: don't add
  Marvel logos, lettering or official art.
- **One hover everywhere:** a strand extends along the bottom of a link or the top
  rule of a row or card. On links it is a `background-image` on `a` and `button`, so
  give filled links a `background-color`, not the `background` shorthand.
- **Motion lives in section 12 of `main.css`,** inside
  `prefers-reduced-motion: no-preference`, and shares `--quick`, `--enter` and
  `--ease`. Page changes use cross-document view transitions, the Work strand uses a
  scroll-driven animation, and small scripts in `default.html` run the theme toggle's
  circle, the rules, the reading strand and a post's "On this page" list. A browser that lacks a feature shows the
  finished page, so never hide content for an animation to reveal.
- **The spider emblem** is `#i-spider` in the sprite. The favicon set repeats it.

## SEO & social

- `_includes/head.html` emits titles, descriptions, canonical, OG/Twitter tags
  and JSON-LD directly. `jekyll-seo-tag` is deliberately **not** enabled - it
  would duplicate all of it.
- Structured data: `Person` + `WebSite` on ordinary pages, `BlogPosting` on
  posts. Validate changes at <https://validator.schema.org/>.
- `sitemap.xml` comes from `jekyll-sitemap`; `robots.txt` points at it. Exclude a
  page with `sitemap: false` in its front matter (the 404 already is).
- The share card is `assets/images/og_preview_img.png` at **1200×630** - the
  1.91:1 ratio LinkedIn/X/Facebook expect. Keep that ratio if you regenerate it.
- Per-post override: add `image: /path.png` and `description:` to a post's front
  matter and the OG/Twitter/JSON-LD tags pick them up automatically.

## Notes

- Styling is token-driven: edit the custom properties under `:root` in
  `main.css` to reshape the palette. Dark mode follows the OS by default and can
  be overridden by the header toggle (persisted in `localStorage`). Each colour is
  written once as `light-dark(light, dark)`; browsers from before 2024 lack it and
  stay in the light theme.
- The `--ink-*` colours are fixed in both themes. For red text on the page use
  `--red`, which lightens in dark mode; `--ink-red` fails contrast there. Text on a
  field uses `--on-field`; keep it clear of the web (only the home title overlaps it).
- GitHub Pages builds this site with its own Jekyll (3.x) since the deploy
  workflow was removed, so it may differ slightly from local Jekyll 4.4.1.
