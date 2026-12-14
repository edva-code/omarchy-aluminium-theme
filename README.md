# Aluminium

A dark Omarchy theme in the colours of macOS: Apple's dark-mode system palette, the blue `#0A84FF` accent, translucent "glass" menus, launcher and notifications, and five California landscapes in the spirit of the classic Mac wallpapers.

![Aluminium preview](preview.png)

![Wallpapers](wallpapers.jpg)

## Install

```bash
omarchy theme install https://github.com/edva-code/omarchy-aluminium-theme
```

It's applied straight away. Switch between its wallpapers with Super+Ctrl+Space (the background switcher), or run `omarchy theme bg next`.

**Want the whole Mac look?** This repo is only the colours, glass styling and wallpapers. The [Aluminium kit](https://github.com/edva-code/omarchy-aluminium) adds the rest: a menu bar with File/Edit/View menus, page-dot desktops, a Mac battery, squircle windows with soft shadows, spring animations, MacTahoe icons, Inter, the macOS cursor and Nautilus. It installs this theme for you.

## Update and remove

```bash
omarchy theme update              # pull the latest version of your git themes
omarchy theme remove aluminium    # delete it (switch to another theme first)
```

## What's in it

| File | What it does |
|---|---|
| `colors.toml` | macOS dark system colours: red `#FF453A`, orange `#FF9F0A`, yellow `#FFD60A`, green `#32D74B`, blue `#0A84FF`, purple `#BF5AF2`, on window background `#1E1E1E`. Omarchy generates every app's colours from it: terminal, editor, btop, borders, lock screen and more. |
| `shell.toml` | Frosted cards for menus, launcher, notifications, tooltips and the lock screen (`#282828` at 72%, hairline white border), selections filled with the accent, and no dimmed backdrop behind menus. |
| `backgrounds/` | Five photos, at least 3456 px wide: Big Sur, Emerald Bay, Half Dome, Lake Tahoe and the Mesquite dunes. |
| `preview.png` | Screenshot for theme listings. |

The glass effect needs blur behind Omarchy's shell. Hyprland blurs some surfaces by default; with the kit installed, every glass surface is blurred.

## Wallpaper credits

All five photos come from Wikimedia Commons under free licences that allow sharing, and are credited in [CREDITS.md](CREDITS.md). The only changes were resizing and re-encoding.

## Licence

The theme files are MIT (see [LICENSE](LICENSE)). The wallpapers keep their own licences (CC0, CC BY and CC BY-SA), listed in [CREDITS.md](CREDITS.md).

Not affiliated with Apple. macOS is a trademark of Apple Inc.
