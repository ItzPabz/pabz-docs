# pabz-docs

Public documentation for pabz.dev projects. Hugo with the
[hugo-book](https://github.com/alex-shpak/hugo-book) theme -- GitBook-style three-column layout.

## Edit

```powershell
git clone --recurse-submodules https://github.com/ItzPabz/pabz-docs
cd pabz-docs
hugo server
```

`http://localhost:1313`, live reloads on save. If you already cloned without submodules:
`git submodule update --init --recursive`.

## Structure

The left nav is generated from the `content/docs/` tree -- there is no index file to maintain.

```
content/
  _index.md                    landing page
  docs/
    getting-started/_index.md  sidebar section header
    getting-started/activate.md
    bot/...
    lkm/...
```

Front matter that matters:

- `weight` -- order within a section. Lower first.
- `bookFlatSection: true` -- on a section's `_index.md`, renders it as a bold header with its
  pages listed flat underneath, instead of a collapsible folder.

Adding a project is one new folder with an `_index.md`.

Link between pages with `{{< relref "path/to/page" >}}` rather than a raw path -- a typo then fails
the build instead of shipping a dead link.

## Deploy

Push to `main`. The Pages workflow builds and publishes automatically. The theme is pinned as a
submodule, so a theme update is a deliberate commit, never a surprise.

## Scope

This repo is public. Operator-only material -- admin tokens, signing key recovery, deployment
secrets -- belongs in the private project repos, not here.
