# signout

Sign out of your Windows session from the empty home screen: click the tile, or press `Alt+O`.

It declares `press` and no `value`, so nothing ever runs on its own, there is nothing to display, and it draws as a button the way Mic and Screensaver do. Because signing out closes open applications, it ships with `confirm` enabled.

**Requires.** Look v0.6.13 or newer. Nothing else: `shutdown.exe` ships with Windows.

**Platforms.** Windows.

## Install

Tiles are merged, not copied. Two edits in `~/.look/super-actions.toml` (on Windows: `%USERPROFILE%\.look\super-actions.toml`):

1. Put `signout` in the `layout` drawing, in place of a built-in you do not use:

   ```toml
   layout = [
       "lslot       lslot       bluetooth   wifi        battery     weather",
       "lslot       lslot       theme       keepawake   signout     weather",
       "mic         restart     shutdown    nowplaying  nowplaying  nowplaying",
   ]
   ```

2. Paste the block from [`signout-windows.toml`](signout-windows.toml) onto the end of the file.

`make show NAME=signout` prints it. Reload with `Ctrl+Shift+;`.

## The tile

| Tile | Shows | Press |
| --- | --- | --- |
| `signout` | its title and default glyph; there is nothing to read | signs out of the current Windows session |

## Customise

- **`mnemonic = "O"`** asks for `Alt+O`, which is free on the default strip. A letter held by a built-in on *your* strip is never given away, so if you keep a tile using `O` this one goes without a key and still works by click. `Q` always belongs to quitting Look.
- **`confirm`** is enabled by default: the tile arms on the first press and fires on the second, the way Restart and Shut Down do. Signing out closes open windows and can drop unsaved work, so keep it on unless you are sure.
- **`icon`.** Windows takes the strip's built-in glyph names only (`bluetooth`, `wifi`, `theme`, `keepawake`, `battery`, `screensaver`, `mic`, `restart`, `shutdown`). Left off, it draws the default glyph.
- **`title`** is what the tile is called. Without it the name is title-cased (`Signout`), so it is set explicitly to `Sign Out`.
