# sleep

Put your Mac or Windows PC to sleep - Sleep mode is a low-power state that turns off your display and pauses most activity while keeping your apps, documents, and session open.

**Requires.** Look v0.6.13 or newer. `osascript` ships with macOS; `powershell.exe` ships with Windows.

**Platforms.** macOS and Windows, one file each.

## Install

Tiles are merged, not copied. Two edits in `~/.look/super-actions.toml` (on Windows: `%USERPROFILE%\.look\super-actions.toml`):

1. Put `sleep` in the `layout` drawing, in place of a built-in you do not use:

   ```toml
   layout = [
       "lslot       lslot       bluetooth   wifi        battery     weather",
       "lslot       lslot       theme       keepawake   sleep       weather",
       "mic         restart     shutdown    nowplaying  nowplaying  nowplaying",
   ]
   ```

2. Paste the block from [`sleep-macos.toml`](sleep-macos.toml) or [`sleep-windows.toml`](sleep-windows.toml) onto the end of the file. Take one, not both: they declare the same tile.

`make show NAME=sleep` prints them. Reload with `Cmd+Shift+;` (macOS) or `Ctrl+Shift+;` (Linux, Windows).

## The tile

| Tile | Shows | Press |
| --- | --- | --- |
| `sleep` | title and icon; there’s nothing to read | puts the system to sleep |

## Why PowerShell on Windows

The common one-liner `rundll32.exe powrprof.dll,SetSuspendState 0,1,0` is unreliable on Windows: `SetSuspendState` does not have the callback signature `rundll32` expects, so `rundll32` passes a non-zero first argument (`bHibernate`) and **hibernates** the machine whenever hibernation is enabled (the default on Windows 10 and 11 because of Fast Startup).

`sleep-windows.toml` calls `[System.Windows.Forms.Application]::SetSuspendState([System.Windows.Forms.PowerState]::Suspend, $false, $false)` through built-in Windows PowerShell so `bHibernate` is explicitly `false`.

## Customise

- **`mnemonic = "S"`** asks for `Cmd+S` (macOS) / `Alt+S` (Windows). On the default strip `screensaver` holds `S`; a letter held by a built-in on *your* strip is never given away, so if you keep `screensaver` this tile goes without a key and still works by click. `Q` always belongs to quitting Look.
- **`confirm`** arms the tile on the first press and fires on the second, the way Restart and Shut Down do.
- **Hibernate instead (Windows).** Replace `PowerState::Suspend` with `PowerState::Hibernate` in `sleep-windows.toml` (requires hibernation enabled in Windows).
- **`icon`.** macOS takes any SF Symbol (`moon.zzz.fill`). Windows takes the strip's built-in glyph names only (for example, `icon = "theme"` draws the moon glyph; leaving `icon` off draws the default glyph).
- **`title`** is what the tile is called. Without it the name is title-cased, which for `sleep` gives the same word.
