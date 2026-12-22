Every setting of a look, with its default. New to this? Start with [[Making a look]].

Numbers are in pixels unless said otherwise. A number outside its limits is reported and skipped.

## colors

An **area** takes a color or a gradient: `#1b1140 #0d2b45 45deg`, up to three colors. The others take one color.

| Setting | Takes | Default | What it colors |
|---|---|---|---|
| `background` | area | `#111215` | The window, under everything |
| `title-bar` | area | `#18191d` | The bar with tabs |
| `list` | area | `#00000000` | Tracks |
| `panel` | area | `#15161a` | Cover and lyrics |
| `player` | area | `#18191d` | The part with the buttons |
| `border` | area | `#292a31` | Borders of the areas, seen with `border-width` |
| `popup` | color | `#18191d` | Menus, dialogs and small windows. Its transparency is ignored. If it is light, the look counts as a light one |
| `raised` | color | `#24252b` | Buttons, fields, and what is under the pointer |
| `line` | color | `#292a31` | Thin lines |
| `text` | color | `#e4e4e8` | Titles |
| `dim` | color | `#9698a3` | Artists, albums, icons |
| `faint` | color | `#747682` | The least important text |
| `error` | color | `#f2777a` | Errors, and buttons that delete |
| `accent` | color, `cover`, or `cover` and a color | `#f2b544` | The current track, the line being sung, main buttons |

## window

| Setting | Takes | Default | What it does |
|---|---|---|---|
| `blur` | `none`, `acrylic`, `mica` | `none` | What the window is made of. Windows 11 only |
| `opacity` | `auto`, or 0 to 1 | `auto` | How much of the window's colors is left. `auto` suits the blur |
| `corners` | `round`, `small`, `square` | `round` | Corners of the window. Windows 11 only |

## wallpaper

| Setting | Takes | Default | What it does |
|---|---|---|---|
| `image` | `none`, `cover`, or a file name | `none` | The cover, or a jpg, png or webp file in the `looks` folder |
| `blur` | 0 to 100 | `30` | How blurred it is |
| `opacity` | 0 to 1 | `0.35` | How much of it is seen |

## font

| Setting | Takes | Default | What it does |
|---|---|---|---|
| `family` | a font's name, or nothing | nothing | A font installed on the computer. Nothing for the system's own |
| `size` | 10 to 20 | `13` | Most of the text |
| `lyrics-size` | 10 to 36 | `14` | Lyrics in the panel |

## shape

| Setting | Takes | Default | What it does |
|---|---|---|---|
| `gap` | 0 to 32 | `0` | Between the areas |
| `rounding` | 0 to 32 | `0` | Corners of the areas, buttons and fields |
| `border-width` | 0 to 6 | `0` | Borders of the areas |
| `row-height` | 22 to 60 | `29` | A track in the list |
| `row-rounding` | 0 to 30 | `0` | Corners of the chosen track |
| `cover-rounding` | 0 to 300 | `4` | Corners of covers; a large number makes them round |

## layout

| Setting | Takes | Default | What it does |
|---|---|---|---|
| `player` | `top`, `bottom` | `bottom` | Where the buttons are |
| `panel` | `left`, `right` | `right` | Where the cover and lyrics are |
| `panel-width` | 240 to 560 | `320` | How wide they are |
| `album-titles` | `left`, `center`, `right`, `none` | `right` | Titles above the tracks of an album |

## animation

| Setting | Takes | Default | What it does |
|---|---|---|---|
| `fade` | 0 to 2000 ms | `120` | Changes of color and the like |
| `lyrics-scroll` | 0 to 2000 ms | `250` | How fast lyrics move on, in the mini player too |

0 turns an animation off.

## mini

The mini player. Everything else about it, such as its font and accent, comes from the sections above.

| Setting | Takes | Default | What it does |
|---|---|---|---|
| `width` | 280 to 900 | `380` | How wide it opens. It can still be dragged wider by its edge |
| `height` | 84 to 160 | `84` | The part with the cover, which grows along. Lyrics below come on top of this |
| `lyrics` | `title`, `below`, `none` | `title` | In place of the artist, in a part of their own, or not at all |
| `lyrics-lines` | 1 to 7 | `1` | How many lines are seen, with `lyrics = below` |
| `lyrics-size` | 10 to 36 | `15` | Their size, with `lyrics = below` |
| `lyrics-align` | `left`, `center`, `right` | `center` | Where they stand, with `lyrics = below` |
| `lyrics-effect` | `none`, `fade`, `rise`, `wipe` | `rise` | How the next line comes in, when one line is seen |
| `cover` | `left`, `right`, `none` | `left` | Where the cover is |
| `buttons` | `always`, `hover`, `none` | `always` | `hover` shows them only under the pointer |
| `progress` | `top`, `bottom`, `none` | `bottom` | The thin line that shows how far the track is |
| `background` | `auto`, `cover`, or an area | `auto` | `auto` is the color of menus, `cover` the blurred cover |
| `on-top` | `yes`, `no` | `yes` | Whether it stays above other windows |

## Keys

Outside of sections: `bind = modifiers, key, action`, and `unbind = modifiers, key` to free a key.

- **Modifiers:** `CTRL`, `SHIFT`, `ALT`, several with spaces between, or none.
- **Keys:** any character, or `space`, `comma`, `left`, `right`, `up`, `down`, `tab`, `backspace`, `delete`, `insert`, `home`, `end`, `pageup`, `pagedown`, `f1` to `f12`.

| Action | What it does | Key from the start |
|---|---|---|
| `play-pause` | Plays or pauses | Space |
| `next`, `previous` | Another track | Ctrl+→, Ctrl+← |
| `seek-forward`, `seek-back` | Moves within the track | →, ← |
| `volume-up`, `volume-down` | Louder or quieter | Ctrl+↑, Ctrl+↓ |
| `shuffle`, `repeat` | Turns them on or off | |
| `like` | Adds the current track to Liked | |
| `search` | Opens the search | Ctrl+F |
| `lyrics` | Shows or hides the panel | Ctrl+L |
| `all-music`, `liked`, `queue` | Opens the tab | |
| `customize`, `sound`, `settings`, `statistics` | Opens the window | Ctrl+, and Ctrl+E for the first two |
| `mini` | Mini player and back | Ctrl+M |
| `full-screen` | Full screen and back | F11 |
| `minimize`, `maximize`, `close` | What the buttons of the window do | |
| `sync` | Syncs now | |
| `quit` | Quits | Ctrl+Q |

## Names

`$name = value` gives a value a name, and `$name` puts it in anywhere further down. A name can stand for a part of a value too: `border = $blue $pink 45deg`.

## Files

| | Windows | Linux |
|---|---|---|
| The look in use | `%APPDATA%\catbox-player\look.conf` | `~/.local/share/catbox-player/look.conf` |
| Your looks and wallpapers | `%APPDATA%\catbox-player\looks` | `~/.local/share/catbox-player/looks` |

Any `.conf` file in the `looks` folder appears in the list. If you change `look.conf` in another program, do it while the player is closed. A look can be up to 64 KB.
