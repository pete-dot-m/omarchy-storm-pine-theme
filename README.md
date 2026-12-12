# Storm Pine

A dark Omarchy theme inspired by rainy forests, silence, and fog between the pines. Seafoam marks the active window against deep navy. Slate blue and sage carry through the terminal.

![Storm Pine desktop with a terminal editor and system monitor over Pine Shroud](preview.png)

## Install

Run this command in an Omarchy terminal to install and activate Storm Pine. If you’ve edited an existing copy, back up your changes first. The installer replaces `~/.config/omarchy/themes/storm-pine/`.

```sh
omarchy theme install https://github.com/pete-dot-m/omarchy-storm-pine-theme.git
```

To switch back to an installed copy, run `omarchy theme set "Storm Pine"`.

## Palette

| Role       | Hex       |
| ---------- | --------- |
| Background | `#051623` |
| Foreground | `#d2d8d8` |
| Accent     | `#89beb5` |
| Selection  | `#214557` |
| Blue       | `#78a7d1` |
| Green      | `#a4b18c` |

Omarchy generates application colors from [colors.toml](colors.toml). To check changes and render a preview, run `omarchy agent look theme "$PWD"` from this directory.

## Wallpapers

Storm Pine starts with **Mist Ridge**. Run the following command to cycle through the backgrounds while the theme is active.

```sh
omarchy theme bg next
```

### Photo credits

The three photographs were released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) before Unsplash changed its license in June 2017. The links below document each dedication on Wikimedia Commons.

| Wallpaper                                    | Source                                                                                                              | Photographer | Resolution  |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------ | ----------- |
| [Mist Ridge](backgrounds/1-mist-ridge.jpg)   | [Mist over a dark forest](https://commons.wikimedia.org/wiki/File:Mist_over_a_dark_forest_%28Unsplash%29.jpg)       | Paul Gilmore | 5472 × 3080 |
| [Dark Forest](backgrounds/2-dark-forest.jpg) | [The Dark Forest](https://commons.wikimedia.org/wiki/File:The_Dark_Forest_%28Unsplash%29.jpg)                       | Max Delsid   | 2431 × 2422 |
| [Pine Shroud](backgrounds/3-pine-shroud.jpg) | [Misty shroud over a forest](https://commons.wikimedia.org/wiki/File:Misty_shroud_over_a_forest_%28Unsplash%29.jpg) | Jay Mantri   | 2200 × 1467 |

## Licensing

The Storm Pine palette and original documentation are available under the [MIT License](LICENSE). The photographs retain their CC0 dedications. The desktop screenshot shows Pine Shroud.
