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

The three photographs were released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) before Unsplash changed its license in June 2017. The links below document each dedication on Wikimedia Commons.

| Background | Photographer | Resolution |
| --- | --- | --- |
| [Mist over a dark forest](https://commons.wikimedia.org/wiki/File:Mist_over_a_dark_forest_%28Unsplash%29.jpg) (default) | Paul Gilmore | 5472 × 3080 |
| [The Dark Forest](https://commons.wikimedia.org/wiki/File:The_Dark_Forest_%28Unsplash%29.jpg) | Max Delsid | 2431 × 2422 |
| [Misty shroud over a forest](https://commons.wikimedia.org/wiki/File:Misty_shroud_over_a_forest_%28Unsplash%29.jpg) | Jay Mantri | 2200 × 1467 |

## Licensing

The Storm Pine palette and original documentation are available under the [MIT License](LICENSE). The photographs retain their CC0 dedications. The Omarchy preview shows the first photograph.
