# Onyx Gold for qBittorrent

A flat OLED theme for qBittorrent Desktop with true black backgrounds, gold accents (`#F9B420`), Comfortaa headings, Quicksand body text and 88 Font Awesome icons.

Primary text uses `#ECECF0`, secondary labels use `#A1A1AB`, and muted text uses `#6B6B75`.

![Qt preview of the toolbar, tabs and progress indicator](Controls.png)

*Preview rendered in Qt. Testing in qBittorrent is still pending.*

## Install

1. Download the [full ZIP](https://raw.githubusercontent.com/Legitti/qbittorrent-oled-gold/main/dist/Onyx-Gold-Comfortaa.zip) and extract it, or get the [theme alone](https://raw.githubusercontent.com/Legitti/qbittorrent-oled-gold/main/Onyx-Gold-Comfortaa.qbtheme) and skip step 2.
2. Install **Comfortaa.ttf** for headings and tabs and **Quicksand.ttf** for lists, labels and controls. You can skip any font already installed.
3. Save **Onyx-Gold-Comfortaa.qbtheme** somewhere permanent.
4. In qBittorrent, open **Tools → Options → Behavior** and enable **Use custom UI Theme**.
5. Select the theme file, apply the change and restart qBittorrent.

To restore the default appearance, disable the custom theme and restart.

## Customize

Edit [stylesheet.qss](src/stylesheet.qss) for layout and controls or [config.json](src/config.json) for transfer colors. Rebuild from the repository root with Qt's resource compiler.

```sh
rcc --binary --no-compress --format-version 1 src/gold.qrc -o Onyx-Gold-Comfortaa.qbtheme
```

## Credits

- Adapted from [Nightseed OLED](https://github.com/Xtenso/qbittorrent-theme) by Stefan Borisov under the [MIT license](src/Nightseed-LICENSE.txt). See [credits](src/NOTICE.txt) and [Apache 2.0](src/Apache-2.0.txt) for Material Icons.
- [Comfortaa](https://fonts.google.com/specimen/Comfortaa) is distributed under the [SIL Open Font License](OFL.txt).
- [Font Awesome Free 6.7.2](https://fontawesome.com/) icons by Fonticons, Inc. were recolored and padded under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [license notice](src/FontAwesome-LICENSE.txt).
- [Quicksand](https://fonts.google.com/specimen/Quicksand) is distributed under the [SIL Open Font License](Quicksand-OFL.txt).
