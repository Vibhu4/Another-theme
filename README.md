# Not Another Anime — Yapfast adaptation (v3.0.5)

A Yapfast adaptation of [NotAnotherAnimeTheme by puckzxz](https://github.com/puckzxz/NotAnotherAnimeTheme/tree/50d1dca2f31425a0b3e722469a473a9a71e7f87a).

## Visual direction

This is not a green theme. It follows the reference's black/charcoal base, with the original emerald `#43b581` used selectively for focus and selected states. Mentions are amber/orange; ordinary controls, borders and scrollbars are neutral grey. The wallpaper uses a custom anime night scene with a cool indigo/lavender palette so the accent doesn't take over the screen.

## What it recreates

- Full-window anime wallpaper under the application.
- Dark translucent chat, rail, sidebars, account panel, composer, embeds, search/menu surfaces and profile popouts.
- Circular server tiles, flat stock-style messages, muted hover buttons and grey scrollbars.
- Amber mention highlights, red unread badges, the original emerald accent, and a restrained rainbow unread-ring animation.
- A custom sakura logo mark, subtle surface shadows, light borders and wallpaper-backed popouts.

## Actual frosted-glass implementation

The package uses Yapfast's native `art.glass` feature across the rail, sidebar, chat, member list, account panel, composer, menus, dialogs, cards, emoji/GIF picker, popouts, profile pane, settings, tooltips, embeds and code panes. It draws a **blurred copy of the window wallpaper** beneath each glass pane (24 px blur by default), with a translucent dark ground, pane spacing, inset shade and a thin highlight/rim.

Open **Settings → Themes → Not Another Anime → Options** to adjust:

- Frosted glass on/off
- Glass blur
- Glass tint/translucency
- Wallpaper darkness
- Pane spacing
- Flat or bubble messages
- Left or right server rail
- Sparkle effects

**Windows limitation:** the in-app frosted panes above are separate from transparency of the entire Yapfast window. Seeing the Windows desktop blurred behind the whole app window is not supported on Windows currently. The in-app glass blurs the theme wallpaper beneath panes; it does not blur live messages or other windows behind them.

## Known translation limits

The pinned BetterDiscord CSS forces a two-column server list at 126 px. Yapfast's current theme API exposes the server rail's side, tile shape/size/gap and hover, but not arbitrary multi-column CSS rearrangement. This theme therefore uses Yapfast's native circular rail rather than claiming an exact two-column server list. The reference's selectors and component-specific tricks are translated to the nearest supported Yapfast theme tokens.

## Install from GitHub

1. Create a **public** GitHub repository.
2. Extract the ZIP and upload the contents of this folder directly into the repository root: `theme.json`, `wallpaper.webp`, `preview.webp`, `icon.png`, `sakura.svg`, and `previews/`.
3. In Yapfast, open **Settings → Themes → Add from URL** and paste the public repository URL.
4. Review the package, install it, then apply it.

## Local testing

```powershell
yapfast theme check .\not-another-anime-yapfast-v2
yapfast --theme-dev .\not-another-anime-yapfast-v2
```

The manifest is valid JSON and all referenced images exist. Run `yapfast theme check` on the installed Windows build before sharing or publishing; this package has not been executed inside Yapfast here.


## Theme modes

Version 3.0.3 improves action-button surface contrast in both variants.

This package includes both Yapfast theme variants:

- **Dark:** the reference-inspired charcoal/black look with selective emerald accents and amber mention highlights.
- **Light:** a soft sakura-tinted light palette with dark readable text and lighter frosted panes.

Yapfast's Auto mode can select between the dark and light variants based on the system appearance where supported.


### Selected-row contrast (3.0.3)

Selected rows now use explicit foreground/background pairs: dark `#FFFFFF` on muted forest `#315445`, and light `#FFFFFF` on muted indigo `#495F98`. Both exceed the WCAG 4.5:1 body-text contrast threshold.


### Release 3.0.5 asset-path fix

The custom logo asset is stored as `sakura.svg` in the repository root and the manifest points to that root-level file. This avoids a nested `icons/` directory being omitted during browser-based GitHub uploads.
