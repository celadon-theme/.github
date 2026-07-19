<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/celadon-theme/celadon-theme/main/assets/celadon-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/celadon-theme/celadon-theme/main/assets/celadon-logo-light.svg">
    <img src="https://raw.githubusercontent.com/celadon-theme/celadon-theme/main/assets/celadon-logo-universal.svg" alt="Celadon logo — a crackle-glaze tile" width="120">
  </picture>
</p>

<h1 align="center">Celadon</h1>

<p align="center"><em>calm green. honest color.</em></p>

<p align="center">
  <a href="https://celadontheme.com">celadontheme.com</a> ·
  <a href="https://github.com/celadon-theme/celadon-theme">get the theme</a>
</p>

---

A **sage-green theme family for terminals and editors**, named for the pale
grey-green ceramic glaze.

Celadon keeps the field calm — low-saturation sage, dark or light — while the
accents stay **honest to their ANSI meaning**: red is red, green is green, so
diffs, test output, and prompts read the way they should. And every hex is
**generated, not hand-tuned**: a small set of OKLCH parameters and rules, with
each build gated on APCA contrast and accent-distinctness checks.

<p align="center">
  <img src="https://raw.githubusercontent.com/celadon-theme/celadon-theme/main/assets/screenshots/celadon.png" alt="celadon in Ghostty — a diff, pytest output, and the oh-my-posh prompt, every accent honest to its ANSI meaning" width="880">
</p>

## Variants

One graded family, light → dark: **sky → powder → celadon → jade**.

| variant | field | for |
|---|---|---|
| `celadon-sky` | light · sage paper | daytime |
| `celadon-powder` | dark · low contrast | night, dim rooms |
| `celadon` | dark · medium contrast | **the default** |
| `celadon-jade` | dark · high contrast | bright rooms, glare |

See all four side by side, with palettes and install steps, in the
[hub repo](https://github.com/celadon-theme/celadon-theme).

## Repositories

- **[celadon-theme](https://github.com/celadon-theme/celadon-theme)** — the hub.
  The palette generator (the source of truth), flat-file ports
  (Ghostty · iTerm2 · oh-my-posh · palette JSON), and the logo + screenshot
  assets. Start here.

Ports that a plugin manager installs from a repo root — Neovim next — get their
own repos under the org as they land.

## Get started

Every port ships all four variants as plain files — copy or curl, nothing to
install. For Ghostty:

```sh
mkdir -p ~/.config/ghostty/themes
curl -o ~/.config/ghostty/themes/celadon \
  https://raw.githubusercontent.com/celadon-theme/celadon-theme/main/ports/ghostty/celadon
```

Then `theme = celadon` in your Ghostty config. iTerm2, oh-my-posh, and a port
request form: [celadon-theme](https://github.com/celadon-theme/celadon-theme).

## License

Everything here is [MIT](https://github.com/celadon-theme/celadon-theme/blob/main/LICENSE).
