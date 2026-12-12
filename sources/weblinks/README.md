# weblinks

Sites you open by name. Type `facebook`, press Enter, and facebook.com opens in
your default browser.

This is not a search box. The [quicklinks](../quicklinks/README.md) source is
for `ghs ripgrep`-style searches that take a query; this one is for plain links
with nothing to type after the name.

The list is a file of your own: add a line, reload, and the site is a row.

**Requires.** Look v0.6.12 or newer, and Python 3 on your `PATH`. The
[browser-history](../browser-history/README.md) source is optional: it caches
the favicons the rows borrow, and without it every row shows the 🔗 fallback.

**Platforms.** macOS and Linux. The file is written to run unchanged on Windows
as well, but is untested there.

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
| `weblinks` | every link and group in your list | opens it in your default browser; a group, one tab per site |

## Your list

Your links live in `~/.look/weblinks.txt`, one per line:

```
https://www.youtube.com | YouTube
https://example.com     | Example | 🌟
```

`url | title | icon`, where the icon is optional and `#` starts a comment. Add,
change or delete a line, then reload Look.

The first run creates the file with four sites in it (Facebook, YouTube,
LinkedIn and X), so there is something to edit straight after installing.
The links are kept out of `bin/weblinks-rows` on purpose: installing or
updating this example replaces that script, and never touches the file.

## Groups

Put several addresses on one line, separated by spaces, and they are one row:

```
https://mail.google.com https://calendar.google.com | Morning | ☀️
```

Enter opens each in its own tab. The row says `2 tabs: mail.google.com,
calendar.google.com`, and the panel lists every address before you press it.
A group shows 📑 unless you give it an icon, since no one site's favicon
stands for it.

## Icons

Leave the icon out and the row shows the site's own favicon. These are read from
`~/.look/cache/favicons/<host>.png`, the cache the browser-history source fills
from your browsers' own favicon databases. Nothing is downloaded here.

A site you have never opened in a browser has no favicon cached yet, so its row
falls back to 🔗. Visit it once and reload Look, or give the row a third field:
an emoji, or the path to an image.

## One file for every platform

Nothing in the source names an OS:

- **Opening** is Python's `webbrowser` module, which asks for the system's
  default browser, instead of `open` / `xdg-open` / `start ""`. It is a
  one-line `python3 -c` program rather than `python -m webbrowser`, because
  Look passes `{id}` as one argument and a group's id is several addresses:
  the program splits it and opens a tab for each. The line tries `python3` and
  then `python`, since Windows calls it the second. `||` means the same in
  `sh` and in `cmd`.
- **Finding the script** uses `cwd = "~/.look/bin"`. `cwd` is a path key, so Look
  expands the `~` on every platform; inside a command, `~` is the shell's job
  and `cmd` has none.
- **The links file** is read and written as UTF-8 whatever the system's code
  page, so a title in any language survives Windows.
- **The favicon path** is built with `os.path` and `expanduser`, so it works with
  Windows separators and `USERPROFILE`.

## Customise

- **A specific browser**: change `open` to that browser's command, such as
  `open -a Firefox {id}` on macOS. That line is no longer portable, and since
  a group's id is one argument, groups stop working with it.
- **Another favicon folder**: set `LOOK_WEBLINKS_ICONS` on the `run` line.
- **Another links file**, for a list kept in your dotfiles: set
  `LOOK_WEBLINKS_FILE` on the `run` line.
