# Solstice — Crimson

An Omarchy theme built on the **Solaris CDE "Crimson4" palette**
(`Crimson4.dp`): deep rose selection, rose-tinted chrome, warm sand canvas,
and a warm taupe for inactive window borders. The palette was re-calibrated
to keep every accent at 3:1 or better on the sand canvas. The core colors
keep the CDE Crimson family character — rose instead of steel blue, warm
chrome instead of sage — while sharing the family's structure.
See [Solstice Daylight](https://github.com/circumspace/omarchy-solstice-daylight-theme)
(Solyaris skeleton) and
[Solstice Nightwatch](https://github.com/circumspace/omarchy-solstice-nightwatch-theme)
(dark companion) for the other palettes in the family.

## Preview

![Solstice Crimson](preview.png)

## Install

```bash
omarchy theme install https://github.com/circumspace/omarchy-solstice-crimson-theme
```

Then select **Solstice Crimson** from the Omarchy theme picker.

Or manually:

```bash
git clone https://github.com/circumspace/omarchy-solstice-crimson-theme \
  ~/.config/omarchy/themes/solstice-crimson
```

## Palette

| Role | Hex | Source |
|------|-----|--------|
| Rose (accent, selection, active border) | `#A93F6C` | `Crimson4.dp` slot 1, re-calibrated |
| Chrome (panels, bars) | `#91707E` | rose-tinted from `Crimson4.dp` slot 2 |
| Recessed (troughs, secondary) | `#64525A` | rose-tinted from `Crimson4.dp` slot 3 |
| Inactive window border | `#7D6E74` | warm taupe, rose family |
| Canvas (terminal, docs) | `#F2E9D9` | `Crimson4.dp` slot 4, exact |
| Ink (foreground) | `#000000` | ink on chrome |

The semantic keys in [`colors.toml`](colors.toml) are the single source of
truth; Omarchy's resolver derives the full ANSI palette from them.

## What's themed

- **Hyprland** — rose active border (`#A93F6C`), warm taupe inactive border.
- **GTK 3 / GTK 4** — chrome + rose selection via the generated templates;
  colors follow `colors.toml` like the stock themes.
- **Terminal** — Ghostty / Alacritty / Kitty / foot palettes generated from
  `colors.toml`; terminals sit on the sand canvas with WCAG-checked accents.
- **Browser chrome** — `chromium.theme` sets the frame tint; apply with
  `omarchy theme set browser` (the policy write needs sudo). For full
  toolbar/tab colors, enable **Use GTK** in the browser's appearance settings —
  Chromium picks up this theme's GTK CSS.
- **Neovim** — generated from `colors.toml` by Omarchy 4's theme pipeline.
- **btop, Zed/VS Code, Helix** — generated from `colors.toml`.

## Wallpapers

Eleven procedurally-generated backdrops in `backgrounds/` (6K), rendered at
an 8× tile scale from [NsCDE](https://github.com/NsCDE/NsCDE) XPM patterns
with the Motif colorset derived from this palette's chrome: **Solyaris, Dune,
Toronto, SandLight, CircuitBoards, Lattice, PinStripe, RicePaper, RakedSand,
Wooly, Ankh**. Regenerate them with
[circumspace/scripts `gen-cde-wallpapers`](https://github.com/circumspace/scripts).

## License

MIT — see [LICENSE](LICENSE).
