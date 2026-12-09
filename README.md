# The Solutions Are Known

Notes on technical (and other) solutions, built with [Hugo](https://gohugo.io/)
without an external theme, searched with [Pagefind](https://pagefind.app/), and
deployed by `.github/workflows/deploy.yml` on push to `main`.

```sh
hugo server -D            # local preview
hugo build --minify       # production build into public/ (git-ignored)
npx -y pagefind@"$(cat .pagefind-version)" --site public   # search index; the deploy workflow does this
```

The Hugo version used by the deploy and link-check workflows is in `.hugo-version`, and the
Pagefind version used by the deploy workflow is in `.pagefind-version`. Dependabot cannot see
either, so the "Tool versions" workflow (`.github/workflows/tool-versions.yml`) checks weekly for
newer releases, builds the site with them, and opens a pull request that bumps the file. To check
by hand without opening anything, run that workflow from the Actions tab with "dry run" ticked.
Use the same Hugo version locally (`hugo version`).

New article: `hugo new content articles/my-title.md`, then fill in `description`.
Use lowercase tags, and keep categories to a few broad buckets.

Article listings on the homepage, article collection, category/tag collections, and
Recent Posts sidebar are ordered by last-modified date (newest first). Hugo uses
an explicit `lastmod` value when present, otherwise the Git file modification time,
then the article's publication date. Publication dates shown in article metadata
remain unchanged.

Optional front matter for policy articles:

- `series_order = N` puts the article in the Public Policy series (shown on
  `/categories/public-policy/`, with Previous/Next links in that order).
- `lastreviewed = 2026-10-14` shows a "Last reviewed" date; update it when the
  article is reviewed for current information.
- `toc = false` hides the table of contents that long articles (over 1,500
  words) get automatically.
- Figures: `![alt text](image.svg "Caption")` renders as `<figure>` with the
  title as its `<figcaption>`.
- `{{< staticfig framed="true" ... >}}` draws the figure in a bordered panel, which
  keeps screenshots from blending into the text.

## Link checking

[![Check Links](https://github.com/hdholm/tsak/actions/workflows/linkcheck.yml/badge.svg)](https://github.com/hdholm/tsak/actions/workflows/linkcheck.yml)

The site deploys under `/tsak/`, so build into a `tsak/` directory and point
[lychee](https://lychee.cli.rs/) at the parent as its root:

```sh
hugo build --destination _site/tsak
lychee --config lychee.toml --offline --root-dir "$PWD/_site" \
  --remap "https://holmgrown.com/tsak/ file://$PWD/_site/tsak/" _site/tsak   # internal only
# drop --offline to check external links too
```

`.github/workflows/linkcheck.yml` runs the offline check on every push and pull
request, and the full check weekly. Add `-D` to the build to also check drafts.
