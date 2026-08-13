# Ghostty Config & Theme

My [Ghostty](https://ghostty.org) terminal config, based on the built-in
**Everforest Dark Hard** theme with a few personal tweaks (cursor/selection
colors, transparency, font) plus some optional GLSL shader effects.

## Contents

- `config` — main Ghostty configuration
- `shaders/` — optional GLSL shaders (CRT look, cursor trail). Only enabled
  ones are active; toggle by commenting/uncommenting `custom-shader` lines
  in `config`.

## Requirements

- [Ghostty](https://ghostty.org) with the `Everforest Dark Hard` built-in theme
  (bundled with Ghostty, no separate install needed)
- [MesloLGS NF](https://github.com/romkatv/powerlevel10k#fonts) font (or swap
  `font-family` for any Nerd Font you have installed)

## Install

```sh
git clone https://github.com/ziangchen7/ghostty-config-theme.git
cp ghostty-config-theme/config ~/.config/ghostty/config
cp -r ghostty-config-theme/shaders ~/.config/ghostty/shaders
```

Then reload Ghostty (`cmd+shift+,` or restart).

## Shader credits

The shaders in `shaders/` are not originally mine — sources and licenses are
credited in each file's header:

- `crt.glsl` — [qwerasd205](https://github.com/qwerasd205), public domain (Unlicense)
- `bettercrt.glsl` — adapted by [arithefirst](https://github.com/m-ahdal/ghostty-shaders), original via Shadertoy (CC BY-NC-SA 3.0)
- `cursor_blaze.glsl` — based on a [gist by chardskarth](https://gist.github.com/chardskarth/95874c54e29da6b5a36ab7b50ae2d088)

## License

The `config` file is released under the MIT license (see `LICENSE`). Shaders
retain their original licenses as noted above and in-file.
