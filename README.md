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
| `assets/css/main.css` | **All** styling. Design tokens at the top |
| `index.html`, `writing.html`, `work.html`, `projects.html` | The four pages |
| `Jekyll-site/_posts/` | Blog posts live here |

Three things worth knowing before editing:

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
  be overridden by the header toggle (persisted in `localStorage`).
- Anything drawn on top of `--accent` must use `var(--on-accent)` for its text
  colour: dark mode's accent is a light blue, so hardcoded white fails contrast.
- GitHub Pages builds this site with its own Jekyll (3.x) since the deploy
  workflow was removed, so it may differ slightly from local Jekyll 4.4.1.
