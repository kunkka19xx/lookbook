# weblinks

Sites you open by name. Type `facebook`, press Enter, and facebook.com opens in
your default browser.

This is not a search box. The [quicklinks](../quicklinks/README.md) source is
for `ghs ripgrep`-style searches that take a query; this one is for plain links
with nothing to type after the name.

**Requires.** Look v0.6.12 or newer, and Python 3 on your `PATH`. The
[browser-history](../browser-history/README.md) source is optional: it caches
the favicons the rows borrow, and without it every row shows the 🔗 fallback.

**Platforms.** macOS, Linux and Windows, from one unchanged file.

## Install

```bash
mkdir -p ~/.look/bin
cp sources/weblinks/*.toml ~/.look/sources/
cp sources/weblinks/bin/weblinks-rows ~/.look/bin/
chmod +x ~/.look/bin/weblinks-rows
```

Or `make install NAME=weblinks`, which does the same. Reload with `Cmd+Shift+;`
(macOS) or `Ctrl+Shift+;` (Linux, Windows).

## Blocks

| Block | Lists | Enter |
| --- | --- | --- |
| `weblinks` | every link in the list | opens its URL |

## Adding a link

All links are lines in the `LINKS` list at the top of `bin/weblinks-rows`
(`~/.look/bin/weblinks-rows` once installed):

```
https://www.youtube.com | YouTube
https://example.com     | Example | 🌟
```

`url | title | icon`. The icon is optional. Reload Look afterwards.

## Icons

Leave the icon out and the row shows the site's own favicon. These are read from
`~/.look/cache/favicons/<host>.png`, the cache the browser-history source fills
from your browsers' own favicon databases. Nothing is downloaded here.

A site you have never opened in a browser has no favicon cached yet, so its row
falls back to 🔗. Visit it once and reload Look, or give the row a third field:
an emoji, or the path to an image.

## One file for every platform

Nothing needs changing per OS, which is the part the quicklinks source cannot
do: its rows are `open "<url>"`, so Linux and Windows need a `sed`.

- **Opening** is `python -m webbrowser <url>`, which asks Python for the system's
  default browser, instead of `open` / `xdg-open` / `start ""`. The line tries
  `python3` and then `python`, since Windows calls it the second. `||` means the
  same in `sh` and in `cmd`.
- **Finding the script** uses `cwd = "~/.look/bin"`. `cwd` is a path key, so Look
  expands the `~` on every platform; inside a command, `~` is the shell's job
  and `cmd` has none.
- **The favicon path** is built with `os.path` and `expanduser`, so it works with
  Windows separators and `USERPROFILE`.

## Customise

- **A specific browser**: change `open` to `firefox {id}`. That is the one line
  that stops being portable.
- **Another favicon folder**: set `LOOK_WEBLINKS_ICONS` on the `run` line.
