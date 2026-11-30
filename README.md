# First Principles Resuscitation

Live site: https://fpresus.github.io/First-Principles-Resuscitation/

Medicine, physiology and pharmacology, written up as I learn it. This repository holds the notes and the [Quartz](https://quartz.jzhao.xyz) setup that publishes them as a website.

## Where things live

| Path | What it is |
|---|---|
| `content/` | The notes. Open this folder as a vault in [Obsidian](https://obsidian.md). |
| `content/<Chapter>/index.md` | A chapter's title and description. |
| `content/Catalog.base` | The catalog table. It works in Obsidian (Bases) and on the site. |
| `content/Question bank.md` | Every entry's practice questions, pulled in by transclusion. |
| `content/templates/Entry.md` | The template for new entries (not published). |
| `content/_guide/Writing guide.md` | How to write and format entries (not published). |
| `quartz.config.yaml` | Site name, fonts, colors and plugins. |
| `quartz/styles/custom.scss` | The site's own styles. |
| `.github/workflows/deploy.yml` | Builds the site and publishes it to GitHub Pages. |

## Writing

Open `content/` in Obsidian, create a note inside a chapter folder, and insert the **Entry** template. The writing guide covers properties, callouts, links, formulas and references.

Small fixes also work straight from GitHub: open a note, press the pencil icon, and commit.

## Publishing

Every push to the `v5` branch rebuilds the site with GitHub Actions and publishes it to GitHub Pages, usually within two minutes. The **Actions** tab shows each build.

The first time only: in the repository's **Settings → Pages**, set **Source** to **GitHub Actions**, and set `baseUrl` in `quartz.config.yaml` to the site's address without `https://` (`fpresus.github.io/First-Principles-Resuscitation` for this site).

## Previewing on a computer

Needs Node.js 22.22 or later.

```bash
npm ci
npx quartz plugin install
npx quartz build --serve
```

Then open http://localhost:8080.

## Updating Quartz

```bash
npx quartz upgrade
```

If the upgrade reports a conflict in this README or in `.gitignore`, keep this repository's version.

Quartz is © jackyzha0 and contributors, under the MIT license (`LICENSE.txt`).
