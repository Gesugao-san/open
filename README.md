# open

Clickable "open in app" links, hosted on GitHub Pages.

GitHub (and many other sites) won't render custom-scheme links such as
`unigetui://…` as clickable. This repository serves one small static page that
turns an ordinary `https://` link into the app link and opens it.

## UniGetUI

```
https://gesugao-san.github.io/open/unigetui?manager=<manager>&source=<source>&id=<package>
```

| Parameter | Short | Required | Default |
|-----------|-------|----------|---------|
| `manager` | `m`   | no       | `scoop` |
| `source`  | `s`   | no*      | `main` for Scoop |
| `id`      | `i`   | yes      | — |

\* Managers other than Scoop have no default source, so `source` must be given.

If both a full and a short key are present, the full one wins. The handler name
(`unigetui`) is case-insensitive; parameter values are passed as-is.

### Examples

| Link | Opens |
|------|-------|
| [`/open/unigetui?s=gesu&i=NBT-Studio`](https://gesugao-san.github.io/open/unigetui?s=gesu&i=NBT-Studio) | `NBT-Studio` from the `gesu` bucket |
| [`/open/unigetui?i=7zip`](https://gesugao-san.github.io/open/unigetui?i=7zip) | `7zip` from Scoop `main` |
| [`/open/unigetui?m=scoop&s=extras&i=vlc`](https://gesugao-san.github.io/open/unigetui?m=scoop&s=extras&i=vlc) | `vlc` from Scoop `extras` |

### Markdown snippet

```markdown
[Open in UniGetUI](https://gesugao-san.github.io/open/unigetui?s=gesu&i=NBT-Studio)
```

### Requirements

- [UniGetUI](https://github.com/Devolutions/UniGetUI) installed.
- The bucket (source) added in UniGetUI, unless it is a default one.
- On first use the browser asks for permission to open `unigetui` links.

If nothing happens, the page keeps an **Open again** button and shows the raw
link to copy.

## How it works

The whole site is a single [`404.html`](404.html). GitHub Pages serves it for
every path that doesn't exist, so no build step, CI or per-package pages are
needed. A short script reads the path and query, builds the app link and opens
it once — no timers, no auto-closing tabs.

Safety: the target scheme is hardcoded per handler and every value is encoded
with `encodeURIComponent`, so a link can only ever open `unigetui://`, never an
arbitrary website.

## Adding a handler

Add an entry to the `HANDLERS` table in `404.html`. The key is the first path
segment (e.g. `/open/<name>?…`), `build()` returns the app URL or `null` for
bad input.
