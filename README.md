# pabz-docs

Public documentation for pabz.dev projects. Built with [mdBook](https://rust-lang.github.io/mdBook/).

## Edit

```powershell
mdbook serve        # http://localhost:3000, live reloads on save
```

`cargo install mdbook` if you do not have it.

## Structure

`src/SUMMARY.md` is the whole structure. A bare `# Heading` in it becomes a sidebar section; a page
not listed there is not built.

Adding a project is one new block:

```markdown
# My New Thing

- [Overview](newthing/overview.md)
```

A list item written without a link renders as a greyed-out placeholder, which is the cheap way to
stub a page you have not written yet.

## Deploy

Push to `main`. The Pages workflow builds and publishes automatically.

## Scope

This repo is public. Operator-only material -- admin tokens, signing key recovery, deployment
secrets -- belongs in the private project repos, not here.
