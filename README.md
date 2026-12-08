# Not Another Anime — Yapfast adaptation (v3.0.4)

A dual-mode Yapfast adaptation of [NotAnotherAnimeTheme by puckzxz](https://github.com/puckzxz/NotAnotherAnimeTheme/tree/50d1dca2f31425a0b3e722469a473a9a71e7f87a).

## Visual direction

The dark variant preserves the original charcoal/black foundation and uses emerald `#43b581` selectively for accents and selected states. Mentions retain an amber/orange treatment; neutral controls, borders and scrollbars stay grey. The light variant uses a muted sakura/lavender palette with dark text.

## What it recreates

- Full-window anime wallpaper with dark overlays.
- Native Yapfast frosted-glass panes across the rail, sidebar, chat, member list, account panel, composer, menus, popouts, settings, picker, embeds and tooltips.
- Circular server tiles, flat original-style messages, hover actions, muted channel rows, and neutral scrollbars.
- Amber mentions, red unread indicators, selective emerald accents, a custom home mark, and restrained sparkle effects.
- Both **Dark** and **Light** theme variants.

## Glass settings

The frosted panes use Yapfast's native `art.glass` renderer. It places a blurred copy of the window wallpaper beneath each selected pane, then blends the pane's own translucent ground over it. The glass blur is 24 px by default. The tint slider ranges from 0.52 to 0.82 so the light variant remains readable even at its most transparent setting.

Open **Settings → Themes → Not Another Anime → Options** to adjust glass on/off, blur, tint, wallpaper darkness, pane spacing, flat/bubble messages, rail side and sparkles.

**Windows limitation:** in-app frosted panes are separate from transparency of the entire Yapfast window. Blurring the Windows desktop behind the whole app window is not supported by the current Windows renderer. The in-app glass blurs the theme wallpaper beneath panes; it does not blur live messages or other windows behind them.

## Accessibility corrections in v3.0.4

- Light-mode muted and placeholder text were darkened to `#554d5e`; the muted/sidebar and muted/account pairs are both above 5:1.
- Light channel-row labels, member metadata, icons and folder labels use the readable muted tone.
- Light message bubbles have explicit pale grounds and dark text.
- Selected-row text, action buttons, badges and member metadata retain readable foreground/background pairs.
- The glass-tint minimum was raised after testing the light surfaces at the lowest slider setting.

## Known translation limits

The pinned BetterDiscord CSS forces a two-column server list at a fixed width. Yapfast's theme API exposes native rail side, tile shape/size/gap and hover, but not arbitrary multi-column CSS rearrangement. This theme uses Yapfast's native circular rail instead of claiming an exact two-column server list.

## Install from GitHub

1. Create a public GitHub repository.
2. Extract this ZIP and upload its contents directly into the repository root: `theme.json`, `wallpaper.webp`, `preview.webp`, `icon.png`, `icons/`, `previews/`, `README.md` and `LICENSE`.
3. In Yapfast, open **Settings → Themes → Add from URL** and paste the public repository URL.
4. Review the package, install it, then apply it.

## Validation

The manifest is strict JSON; every referenced image is bundled; image and SVG formats, ZIP integrity, theme dimensions and the documented text-contrast pairs were checked locally. The light/dark defaults and each independent theme-option alternative were also audited against the current public Yapfast checker rules. The native Yapfast executable is not available in this build environment, so the final `yapfast theme check` still needs to be run by Yapfast itself after installation.

Run locally from the extracted folder:

```powershell
yapfast theme check .\not-another-anime-yapfast-v3.0.4
yapfast --theme-dev .\not-another-anime-yapfast-v3.0.4
```
