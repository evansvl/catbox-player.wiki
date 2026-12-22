The whole look is a text file, in the manner of Hyprland's config. Open the editor with Ctrl+, or from the menu. It has a window of its own, beside the player: changes show as you type, and a line with a mistake is reported and skipped.

```ini
$pink = #ff4fa3

colors {
    accent = $pink
    border = #38e1ff $pink 45deg
    panel = rgba(100f1ccc)
}

wallpaper {
    image = cover
}

shape {
    gap = 12
    rounding = 12
    border-width = 2
}

bind = CTRL SHIFT, S, shuffle
```

- Colors, gradients, transparency, blur, wallpaper, fonts, gaps, corners, borders, the places of the player and lyrics, animations and keys can be changed. The [usual look](https://github.com/evansvl/catbox-player/blob/main/crates/desktop/looks/Gold.conf) lists every setting.
- `accent = cover` and `image = cover` take the color and the background from the cover of the current track.
- To share a look, copy its text or save it to a file. A look cannot run programs or open addresses.
- The look in use is `look.conf` in the data folder (`%APPDATA%\catbox-player` on Windows, `~/.local/share/catbox-player` on Linux), and can be edited there as well. Your own looks and wallpapers go to the `looks` folder next to it.
- Windows can be see-through, or made of acrylic or mica, whatever the look: choose it above the text of the look. Acrylic and mica need Windows 11.


| Liquid Glass | Rosé Pine |
|:---:|:---:|
| ![Liquid Glass](https://raw.githubusercontent.com/evansvl/catbox-player/main/docs/images/look-liquid-glass.png) | ![Rosé Pine](https://raw.githubusercontent.com/evansvl/catbox-player/main/docs/images/look-rose-pine.png) |

Made a nice one? [Share it](https://github.com/evansvl/catbox-player/issues/new?template=look.yml).
