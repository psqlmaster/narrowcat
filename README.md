![Narrowcat screenshot](https://raw.githubusercontent.com/psqlmaster/narrowcat/master/images/screenshot.png)

# Narrowcat

**[Repository](https://github.com/psqlmaster/narrowcat)** · **[Demo](https://sqlmaster.mooo.com/)** · **[Configuration guide](doc/configuration.md)**

A reading-first Hugo theme with an adaptive dock, a breadcrumb context bar, Shadcn-style semantic tokens, and a centered content width that readers can adjust.

**Narrowcat** is a maintained fork of [hugo-narrow](https://github.com/tom2almighty/hugo-narrow) v2. The upstream project was archived by its author at v2.1.4; this fork continues the v2 codebase under its own release line (`v1.5.x`, matching the Go module path without `/v2`).

Fork additions on top of upstream v2.1.4:

- Catppuccin color scheme (Latte light / Mocha dark) in the palette switcher.
- `params.themeMode` (`light` | `dark` | `system`) to set the default light/dark mode.
- Cover thumbnails in post cards, taken from the page `cover` param.
- Dock buttons to open the table of contents on the right or mirrored to the left edge; the chosen side is remembered.

## Installation

The theme is distributed as a Go module. Initialize the site as a Hugo module first,
then pull the theme in:

```bash
hugo mod init github.com/<you>/<my-site>   # creates go.mod (run once, in the site root)
hugo mod get github.com/psqlmaster/narrowcat@latest
```

```yaml
# hugo.yaml
module:
  imports:
    - path: github.com/psqlmaster/narrowcat
```

Requires Hugo Extended 0.165.0 or newer. Pin a release tag (see [releases](https://github.com/psqlmaster/narrowcat/releases)) instead of tracking `master`.

## Development environment

- Hugo Extended 0.165.0 or newer (CI builds with 0.168.x)
- Go 1.26 or newer (for `gotmplfmt`)
- Node.js 18 or newer
- pnpm 10

```bash
go install github.com/gohugoio/gotmplfmt@v0.5.0
pnpm install
pnpm run dev:parallel
```

`dev:parallel` runs the Tailwind watcher and the Hugo server together. Run `pnpm run compile` after changing Tailwind classes if you use plain `hugo server`.

## Build and deploy

```bash
pnpm run check   # format check + production build
pnpm run build   # compile assets/css/compiled.css, then hugo --minify
```

The example site is built into `exampleSite/public` and deployed to GitHub Pages from `master`. When packaging the theme, ship the regenerated `assets/css/compiled.css`; Hugo only fingerprints and minifies it. The theme has no Nginx or container configuration; mount it in a Hugo site or serve the static output from your own runtime.

## License

BSD-3-Clause. See [LICENSE](LICENSE). Based on hugo-narrow v2 by tom2almighty (originally AGPL-3.0).
