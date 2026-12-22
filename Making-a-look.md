You need no other program for this: open **Customize** (Ctrl+,), click the look closest to what you want, and change its text. The player follows as you type. If a line has a mistake, it is named below the text and skipped, so nothing can break.

Your own changes are kept. When you choose another look, the one you had is saved as **My look** in the list. To remove a look, point at it and click the cross. Your own go to the folder `looks/removed`, and those that come with the player are hidden until you click **Show hidden**.

- [The first change](#the-first-change)
- [Colors](#colors)
- [Shape](#shape)
- [A picture behind everything](#a-picture-behind-everything)
- [Glass](#glass)
- [The mini player](#the-mini-player)
- [Keys](#keys)
- [A whole look to start from](#a-whole-look-to-start-from)
- [When something looks wrong](#when-something-looks-wrong)

## The first change

A look is made of sections with settings in them:

```ini
colors {
    accent = #ff4fa3
}
```

Delete everything in the editor and paste this. You get the usual look with a pink accent, because **anything you leave out stays as usual**. A look can be three lines long.

- One setting on a line: `name = value`.
- `#` with a space after it starts a comment.
- If a setting is there twice, the last one counts.

## Colors

A color is written like on the web:

| Written | Meaning |
|---|---|
| `#f2b544` | A color |
| `#fb4` | The same, shorter |
| `rgba(f2b54480)` | With transparency at the end: `00` cannot be seen, `80` is half, `ff` is solid |

A color you use often can have a name:

```ini
$pink = #ff4fa3
$night = #120f1c

colors {
    accent = $pink
    background = $night
    border = $pink
}
```

The big areas (`background`, `title-bar`, `list`, `panel`, `player`, `border`) can also be gradients of two or three colors, with an angle:

```ini
colors {
    background = #1b1140 #3a1452 #0d2b45 45deg
    title-bar = #00000000
    panel = #00000040
    player = #00000040
}
```

And the accent can follow the music. This takes the brightest color of the cover, and pink when there is no cover:

```ini
colors {
    accent = cover #ff4fa3
}
```

**For a light look**, make `popup` light: the player tells light looks from dark ones by it. Then set `text`, `dim` and `faint` to dark colors.

## Shape

By default the areas touch each other. With a gap they become cards:

```ini
shape {
    gap = 12
    rounding = 14
    border-width = 1
    row-height = 34
    row-rounding = 8
    cover-rounding = 10
}
```

`cover-rounding = 300` makes covers round, like records.

`layout` moves the parts around:

```ini
layout {
    player = top
    panel = left
    panel-width = 380
}
```

## A picture behind everything

The cover of the current track, blurred:

```ini
wallpaper {
    image = cover
    blur = 40
    opacity = 0.5
}
```

Or a picture of your own:

1. Put a jpg, png or webp file into the `looks` folder: `%APPDATA%\catbox-player\looks` on Windows, `~/.local/share/catbox-player/looks` on Linux. Make the folder if it is not there yet.
2. Write its name:

```ini
wallpaper {
    image = my sky.jpg
    blur = 0
    opacity = 0.6
}
```

The picture lies on the background and under the areas. If you can hardly see it, make `title-bar`, `panel` and `player` more transparent, such as `#00000060`.

## Glass

What is behind the window can show through it:

```ini
window {
    blur = acrylic
    opacity = 0.7
}
```

`acrylic` is frosted glass, `mica` takes only faint colors of the desktop picture. Both need Windows 11. Elsewhere, `opacity` alone makes the window see-through.

## The mini player

![Four mini players: lyrics in place of the artist, below over the cover, three lines, and a gradient](https://raw.githubusercontent.com/evansvl/catbox-player/main/docs/images/mini-looks.jpg)

Press **Mini player** at the bottom of Customize to have it beside the player while you change it.

**One line at a time**, coming in with the music:

```ini
mini {
    lyrics = below
    lyrics-size = 18
    lyrics-effect = rise
}
```

Try `lyrics-effect = wipe` as well: the line writes itself from left to right. A line that is too long gets smaller to fit.

**Several lines**, with the one being sung in the middle:

```ini
mini {
    lyrics = below
    lyrics-lines = 3
    width = 460
}
```

**Over the cover**, with buttons only while the pointer is on it:

```ini
mini {
    lyrics = below
    background = cover
    buttons = hover
    progress = none
}
```

**Just the words**, large, on a gradient:

```ini
mini {
    lyrics = below
    lyrics-size = 26
    lyrics-align = left
    cover = none
    buttons = hover
    background = #5b2a86 #1b6a8c 45deg
    width = 600
}
```

**As small as it gets**:

```ini
mini {
    width = 280
    lyrics = none
    buttons = none
}
```

- Without buttons, Escape brings the big player back.
- Lines can follow the music only if the lyrics have times. Where they do not, the mini player says so. **Find lyrics** in the menu of a track marks those with times as "synced".
- How fast lines move is `lyrics-scroll` in `animation`. With 0 they change at once.

## Keys

```ini
bind = CTRL SHIFT, S, shuffle
bind = , F2, sound
unbind = , space
```

That is `bind = modifiers, key, action`; the comma stays even without modifiers. All the actions are in [[Look settings|Look-settings#keys]].

Your keys stay yours: they move along when you choose another look, unless that look has keys of its own.

## A whole look to start from

```ini
# Night drive
$pink = #ff4fa3
$blue = #38e1ff

colors {
    background = #0f0c1d #1d1033 60deg
    title-bar = #00000000
    list = #00000030
    panel = #00000030
    player = #00000050
    border = $blue $pink 45deg
    popup = #171228
    raised = #2a2145
    line = #31284f
    text = #f1ecff
    dim = #a99fc9
    faint = #857ba6
    accent = cover $pink
}

wallpaper {
    image = cover
    blur = 50
    opacity = 0.3
}

shape {
    gap = 10
    rounding = 14
    border-width = 1
    row-height = 33
    row-rounding = 8
    cover-rounding = 10
}

font {
    lyrics-size = 17
}

mini {
    lyrics = below
    lyrics-size = 17
    lyrics-effect = wipe
    background = cover
}
```

## When something looks wrong

| What you see | What to do |
|---|---|
| A line below the text such as `Line 5: …` | That line is skipped. The message says what was expected |
| A setting does nothing | Check that it is in the right section, and not repeated further down |
| The wallpaper does not show | The name has to match the file, ending included, and the file has to be in the `looks` folder itself |
| Text is hard to read | Lower the `opacity` of the wallpaper, or make the areas less transparent |
| No acrylic or mica | They need Windows 11, with transparency effects turned on in its settings |
| Everything is a mess | Click **Gold** in the list. Your text is kept as **My look** |
