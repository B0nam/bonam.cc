# bonam.cc

Personal blog built with [Hugo](https://gohugo.io) and [hugo-theme-stack](https://github.com/CaiJimmy/hugo-theme-stack), deployed to GitHub Pages at <https://bonam.cc>.

## Local development

Requires Hugo **extended** and Go (the theme is loaded as a Hugo Module).

```sh
hugo server          # http://localhost:1313, drafts: add -D
hugo --gc --minify   # production build into public/
```

## Languages

The site has an English section at `/` and a Portuguese section at `/pt/`. Each has its own posts, search, archives and RSS. A post's language comes from its file name:

| Language | File | URL |
|---|---|---|
| English | `content/post/<slug>/index.md` | `/p/<slug>/` |
| Portuguese | `content/post/<slug>/index.pt.md` | `/pt/p/<slug>/` |

- **Translations:** to link a post and its translation, give both the same `translationKey` in their front matter. The post then shows "Read in English" / "Leia em português", and the EN | PT switch in the sidebar goes straight to the translation.
- **Per-language settings:** the sidebar subtitle, home intro and site description for each language are in `config/_default/languages.toml`.
- **Interface text:** Portuguese UI strings are in `i18n/pt.toml`.
- **First visit:** browsers set to Portuguese go to `/pt/`. After that, the language a visitor picks is remembered. The script is in `layouts/_partials/head/custom.html`.

## Writing a post

**With Claude Code:** run `/publish-post path/to/draft.md`. The skill (`.claude/skills/publish-post/`) does the whole flow below:
- fixes grammar and spelling
- organizes the Markdown and lints it (`.markdownlint-cli2.jsonc`)
- writes the front matter and builds the page bundle
- pushes, then checks the deploy

**By hand:**

```sh
hugo new post/my-new-post/index.md      # English
hugo new post/meu-novo-post/index.pt.md  # Portuguese
```

Put images next to `index.md` in the same folder and reference them by file name. Set `image:` in the front matter for the cover. Remove `draft: true` when it's ready.

Pushing to `main` builds and deploys the site (`.github/workflows/deploy.yml`). After each deploy, the `indexnow` job sends the sitemap's URLs to Bing, Yandex, Seznam and Naver through [IndexNow](https://www.indexnow.org). Its key file is `static/<key>.txt`.

### SEO checklist

- `description`: about 150 characters, using the words people would search for. It's shown in search results.
- `slug`: short and keyword-rich. It becomes the URL (`/p/<slug>/`).
- `image`: a cover image, used for search and social previews.
- Descriptive alt text on every image: `![Playwright test running in VS Code](shot.png)`.

## Publishing to Medium (blog first)

1. Push the post and wait for the deploy to finish.
2. Open <https://medium.com/p/import>.
3. Paste the post URL, e.g. `https://bonam.cc/p/my-new-post/` or `https://bonam.cc/pt/p/meu-novo-post/`, and click **Import**.
4. Review the draft and publish.

Medium sets the story's canonical link to bonam.cc, so search engines treat the blog as the original.

## Importing posts from Medium

Posts first published on Medium can be pulled in with:

```sh
python3 scripts/medium_import.py            # skips posts that already exist
python3 scripts/medium_import.py --force    # re-imports everything
```

The script reads `https://medium.com/feed/@danibonam` (it only has the 10 most recent posts), converts each post to Markdown and downloads its images. It sets `canonicalUrl` to the Medium URL and keeps the post out of the sitemap, so search engines index the Medium original. Portuguese posts are written as `index.pt.md`. After importing, do these by hand:
- add `categories`
- rewrite the generated `description`
- add a shared `translationKey` to translation pairs

## Design

The "Tabby" theme lives in `assets/scss/custom.scss`. Its colors are tokens at the top of the file (`--tabby-*`): charcoal and amber in dark mode, cool gray and dark amber in light mode.

Fonts are loaded in `layouts/_partials/head/custom-font.html`:
- Bricolage Grotesque for the interface and headings
- Literata for article text
- JetBrains Mono for code

## Theme

`.github/workflows/update-theme.yml` updates the theme module daily. Theme overrides live in `layouts/`:

- `_partials/helper/responsive-image.html` skips srcset resizing for GIFs, since resizing animated GIFs is very slow.
- `_partials/head/custom.html`:
  - generates the favicons from `assets/img/favicon.jpg`
  - adds JSON-LD structured data
  - marks tag, category and search pages `noindex`
- `_partials/data/title.html` appends the site name to page titles.
- `_partials/data/description.html` cleans up and shortens meta descriptions.
- `robots.txt` points crawlers to the sitemap.
- `_partials/footer/footer.html` shows only the copyright, without the theme credit.
- `home.html` + `_partials/article-list/row.html`: home intro and compact post rows.
- `_partials/sidebar/left.html`: the EN | PT language switch.
- `_partials/article/components/details.html`: plain category chips and the "Read in …" translation link.
- `static/p/<old-pt-slug>/index.html`: redirects from the Portuguese posts' old URLs (before `/pt/`).
