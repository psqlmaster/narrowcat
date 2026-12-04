# Narrowcat configuration guide

All feature settings support **page front-matter overrides of site params**: global values
live in `params.yaml` (or `hugo.yaml`), and a page can override them in its own
front matter under `params.*`. The theme resolves each feature through partials in
`layouts/_partials/config/`, so the merge rules are identical everywhere.

Paths below are relative to your site root (`config/_default/…`).

## Table of contents

- [Site basics](#site-basics)
- [Appearance: color scheme, dark mode, blur, grain, width](#appearance)
- [Menus and navigation](#menus-and-navigation)
- [Home page](#home-page)
- [Posts](#posts)
- [Table of contents (TOC)](#table-of-contents-toc)
- [Search](#search)
- [Images, gallery and lightbox](#images-gallery-and-lightbox)
- [Code blocks](#code-blocks)
- [Math and diagrams](#math-and-diagrams)
- [Comments](#comments)
- [Analytics](#analytics)
- [Announcement bar](#announcement-bar)
- [PWA, favicon and SEO](#pwa-favicon-and-seo)
- [Dates and languages](#dates-and-languages)
- [Custom CSS and JS](#custom-css-and-js)

## Site basics

`hugo.yaml`:

```yaml
defaultContentLanguage: en
defaultContentLanguageInSubdir: false
title: My Site

mainSections: ["posts"]        # drives recent posts, archives, search index

pagination:
  pagerSize: 20                # posts per page on list pages (default); pagination starts after the first page

taxonomies:                    # required if you use categories/tags/series features
  category: categories
  tag: tags
  series: series

markup:
  highlight:
    style: catppuccin-latte    # must have a dark counterpart; see "Code blocks"

outputs:
  home: ["HTML", "RSS", "JSON", "WebAppManifest"]   # JSON is the search index, manifest for PWA

module:
  imports:
    - path: github.com/psqlmaster/narrowcat
```

Initialize the site as a Hugo module once (`hugo mod init github.com/<you>/<my-site>`),
then pin a release: `hugo mod get github.com/psqlmaster/narrowcat@v1.6.x`.

Requires **Hugo Extended ≥ 0.165.0** (image processing needs Extended).

## Appearance

### Color scheme

`params.colorScheme` picks the default palette shown in the appearance panel:

```yaml
params:
  colorScheme: catppuccin   # default | catppuccin | … see data/themes.yaml
```

Each scheme is a `[data-theme="…"]` block of oklch custom properties in
`assets/css/themes.css` plus an entry in `data/themes.yaml` (name, label, order) that
populates the switcher. To add your own scheme without touching the theme, create a
site layout override or use [custom CSS](#custom-css-and-js) with a
`[data-theme="mine"] { … }` block and register it in `data/themes.yaml` (a site-level
`data/themes.yaml` merges with the theme's).

### Light/dark default (fork addition)

```yaml
params:
  themeMode: dark   # light | dark | system (default: system)
```

Sets the initial light/dark mode for first-time visitors. Users can override it in the
appearance panel; their choice is stored in `localStorage` and wins afterwards.

### Floating surfaces

```yaml
params:
  backdropBlur: 12      # 0-24 px blur radius for dock, popovers, context bar
  grainSize: 25         # 0-100 background grain texture (0 = off)
  contentWidth: "65%" # default: % of viewport (rem/px also accepted); users get a 40-90rem slider
```

All three are also adjustable at runtime in the appearance panel (persisted per browser).

## Menus and navigation

Menus live in `menus.yaml` (per language: `menus.<lang>.yaml`). The dock "menu" button
opens them as a two-column grid. Top-level entries may carry an icon; children of a
`parent` entry render as grouped submenus:

```yaml
main:
  - name: Posts
    pageRef: /posts
    weight: 10
    params:
      icon: posts          # any SVG in assets/icons/ (theme) or your own site icons
  - name: More
    weight: 30
    params:
      icon: layers
  - name: Categories
    parent: More
    pageRef: /categories
    weight: 1
```

The breadcrumb context bar appears on all non-home pages. On posts it also shows series
progress (see [Posts](#posts)).

## Home page

The home layout composes sections listed in `home.contentOrder`:

```yaml
params:
  home:
    recentPostsCount: 5      # default; "View all" goes to the first list page
    contentOrder:
      - author-section     # avatar, name, tagline, social links (params.author)
      - recent-posts       # cards from mainSections
      - featured-projects  # pages under content/projects with params.featured: true
      - page-content       # the body of content/_index.md as a highlighted card
```

`author-section` reads `params.author`:

```yaml
params:
  author:
    name: Jane Doe
    title: "Systems engineer"        # one-line tagline
    description: "Short bio."
    avatar: "/images/avatar.jpg"
    social:
      - { name: GitHub, url: "https://github.com/jane", icon: github }
```

`recent-posts` links "view all" to the first `mainSections` entry. Post cards show a
thumbnail when the post has `params.cover` (see [Posts](#posts)).

## Posts

Front matter on a post:

```yaml
---
title: My post
date: 2026-01-01
draft: false
cover: "images/cover.jpg"   # page resource, global resource, static path or URL;
                            # used as card thumbnail and article header image
summary: "Explicit summary for cards and SEO."   # falls back to description, then first 140 chars
tags: [postgres]
categories: [db]
series: [replication]       # enables the series progress bar in the context bar
license: "CC BY-NC-SA 4.0"  # per-post override; false hides it
toc: true                   # per-page TOC override
comments: true              # per-page comments override
---
```

Site-wide post defaults (`params.post`):

```yaml
params:
  post:
    showRelated: true
    relatedPostsCount: 3
    license: "CC BY-NC-SA 4.0"   # string; empty hides the license chip in meta
```

## Table of contents (TOC)

```yaml
params:
  toc:
    enabled: true
```

The dock shows a TOC button only on pages that actually have headings. Fork behaviour:

- The panel is **pinned open by default** on wide landscape screens (≥ 105rem); the pin
  button in the panel header toggles this, and the choice persists per browser.
- Two dock buttons place the panel: `☰>` opens it next to the dock (right), `<☰` mirrors
  it to the left edge. The last chosen side is remembered (`localStorage`).

Per page: `params.toc: false` disables it for that page.

## Search

Client-side search over the JSON index rendered from the home output format:

```yaml
params:
  search:
    enabled: true            # default true; false drops button, dialog and script
    indexContentLength: 2000 # characters of each page stored in the index
```

Make sure `outputs.home` includes `JSON`. Per-page exclusion: `params.search: false` is
not supported; instead keep pages out of `mainSections` or set `disableKinds` as needed.

## Images, gallery and lightbox

```yaml
params:
  image:
    webp: true       # emit WebP srcset for JPEG/PNG page/global resources
    quality: 82      # WebP quality (1-100)
  gallery:
    enabled: true
    defaultLayout: justified   # justified | masonry | grid
    gap: 10                    # px between items
    targetRowHeight: 200       # justified layouts
    lastRowBehavior: center    # left | center | right | fill | hide
    columnWidth: 200           # masonry with columns: auto
    columns: 4                 # grid columns; masonry accepts a number or auto
  lightbox:
    enabled: true
```

Galleries are detected at render time: consecutive images separated only by blank lines
form one gallery, and the gallery/lightbox scripts load only on pages that contain them.
Markdown captions (`![alt](img.jpg "caption")`) render as `<figcaption>`. The `sizes`
attribute is derived from `contentWidth`, so wide-image breakpoints need no configuration.

## Code blocks

Syntax colors come from Hugo's Chroma styles; set one in `hugo.yaml`:

```yaml
markup:
  highlight:
    style: catppuccin-latte   # pick a style that has a dark counterpart
```

The theme generates both light and dark stylesheets at build time and switches them with
dark mode. Good pairs: `catppuccin-latte`/`catppuccin-mocha`, `github`/`github-dark`.

Folding (fork feature):

```yaml
params:
  codeblock:
    collapse:
      enabled: true
      defaultState: expanded   # expanded | collapsed
      maxLines: 30             # blocks longer than this get a fold control
      collapsedHeight: 120     # px shown when collapsed
```

## Math and diagrams

```yaml
params:
  katex:
    enabled: true
    delimiters:                # auto-render delimiters; override per page if needed
      - { left: "$$", right: "$$", display: true }
      - { left: "$", right: "$", display: false }
  mermaid:
    enabled: true              # loads only on pages containing mermaid code blocks
```

Mermaid follows light/dark mode and re-renders on theme change.

## Comments

```yaml
params:
  comments:
    enabled: false
    provider: giscus   # giscus | disqus | utterances | waline | artalk | twikoo | comentario
    giscus:
      repo: "user/repo"
      repoId: "…"
      category: "General"
      categoryId: "…"
      mapping: pathname
      theme: preferred_color_scheme
```

Each provider has its own config block (see `exampleSite/config/_default/params.yaml`
for a full template). Providers that support theming follow the site's light/dark switch
automatically. Enable per page with `params.comments: true` once globally enabled; sites
can also drop in their own provider by adding
`layouts/_partials/features/comments/<name>.html`.

## Analytics

```yaml
params:
  analytics:
    provider: ""      # google | baidu | clarity | umami; empty disables everything
    google: { id: "G-…" }
    umami: { id: "…", src: "https://…", domains: "example.com" }
```

## Announcement bar

Site-wide banner above the content, closable by visitors:

```yaml
params:
  announcement:
    enabled: true
    message: "New post every Friday!"
    type: info          # info | warning | destructive
    dismissible: true
    autoClose: 8        # seconds; 0 keeps it until dismissed
```

Per page, `params.announcement.dismissible` etc. can be overridden via front matter.

## PWA, favicon and SEO

```yaml
params:
  shortName: "MySite"
  pwa:
    backgroundColor: "#ffffff"
    themeColor: "#09090b"
    darkThemeColor: "#18181b"
    orientation: portrait-primary   # any | natural | portrait-primary | landscape-primary
    appleTouchIcon: "/apple-touch-icon.png"
  favicon:
    svg: "/favicon.svg"
  description: "Site description for SEO/OG."
  keywords: ["blog", "postgres"]
  images: ["/images/og-default.avif"]   # default OG image
```

`outputs.home` must include `WebAppManifest`. Per-page OG images: set `images:` in the
page front matter.

## Dates and languages

UI strings are translated via `i18n/*.toml`; content languages use Hugo's filename
suffixes (`post.ru.md`). Date rendering (helpers/date.html) resolves in order:
`params.dateFormat` (site or language), then `data/dateFormats.yaml`, then Hugo's
localized tokens:

```yaml
params:
  dateFormat:
    long: ":date_long"        # post headers
    short: ":date_short"      # cards, archives
    month: "January 2006"     # archive month headings
```

For CJK and Vietnamese the correct month order ships in `data/dateFormats.yaml`; use
valid Hugo locales (`zh-Hans`, not `zh-CN`). RTL languages work via `language.direction`
and logical CSS properties.

## Custom CSS and JS

Without forking the theme:

- `assets/css/custom/*.css` — every file is auto-included after the main stylesheet.
- `assets/js/custom/*.js` — every file is auto-bundled into the page script.
- Any theme layout can be overridden by placing a file with the same path under your
  site's `layouts/`.
