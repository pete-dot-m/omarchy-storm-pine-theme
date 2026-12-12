# Storm Pine

A dark Omarchy theme inspired by lightning over water, a stained-glass dome, and fog between the pines. Seafoam marks the active window against deep navy. Slate blue and sage carry through the terminal.

![Storm Pine desktop preview with Blue Hour](preview.png)

## Install

Once published, copy the HTTPS clone URL from the repository’s Code menu and run the following in Bash or Zsh. Omarchy replaces any existing local theme named Storm Pine, so back up local edits first.

```sh
printf 'Theme repository URL: '
read -r repo
omarchy theme install "$repo"
```

To switch back to an installed copy, run `omarchy theme set "Storm Pine"`.

## Palette

| Role | Hex |
| --- | --- |
| Background | `#051623` |
| Foreground | `#d2d8d8` |
| Accent | `#89beb5` |
| Selection | `#214557` |
| Blue | `#78a7d1` |
| Green | `#a4b18c` |

Omarchy generates application colors from [colors.toml](colors.toml). To check changes and render a preview, run `omarchy agent look theme "$PWD"` from this directory.

## Wallpaper sources

These are local titles. The linked accounts uploaded the images to Wallhaven. The original artists and redistribution permissions are unverified.

| Wallpaper | Wallhaven upload |
| --- | --- |
| Blue Hour (default) | [Gritbo](https://wallhaven.cc/w/0wer6r) |
| Moss Steps | [periwrinkles](https://wallhaven.cc/w/72kx69) |
| Low Cloud | [buluxisi](https://wallhaven.cc/w/zx1low) |

## Licensing

The Storm Pine palette and original documentation are available under the [MIT License](LICENSE).

The third-party wallpapers in `backgrounds/` and the desktop screenshot in `preview.png` are excluded from this license. Redistribution permissions for the images remain unverified.
