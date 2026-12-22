Everything the desktop player can do. For the first steps, see [[Home]].

![Albums as a grid of covers](https://raw.githubusercontent.com/evansvl/catbox-player/main/docs/images/main.jpg)

## Playing

- A track starts playing before it has fully downloaded, and the next two are fetched ahead of time. Downloads are kept on disk, up to 2.5 GB unless you choose another limit in "Settings"; the tracks not played for the longest time go first.
- Formats: MP3, FLAC, Ogg Vorbis, Opus, AAC/M4A, WAV, AIFF.
- The queue and the position in the track are still there after a restart.
- Closing the window leaves the player near the clock, and the music goes on. Quit from the menu there, or turn off "Keep playing when closed" in "Settings". There you can also have the player start with the computer.
- The mini player stays above other windows: drag it anywhere, and it shows the line being sung. How it looks and where the lyrics go is [[up to you|Making a look]].
- The full screen shows a big cover and the lyrics. The sleep timer in the menu fades the music out after a while, or stops it after the current track.

## The library

- Your changes are sent automatically after a few seconds; changes from other devices are checked every 10 minutes.
- "Albums", "Artists" and "Genres" show covers in a grid. A track by several artists is with each of them, guests too. If a name was split that should not be, put a semicolon after it in "Edit details": `This & That;`. "For you" has lists that make themselves: recently added, not played lately, and most played.
- The search looks at titles, artists, albums and genres. Name one of them to look only there: `genre:rock`, `artist:"the band"`, `album:live`, `title:night`.
- Drag the tabs at the top to change their order, and right-click one to hide it. The "+" beside them makes a playlist and brings hidden tabs back.
- The list follows the track that plays, unless you have scrolled it in the last ten seconds. Click the small cover at the bottom left to go to that track at any time.
- Click the artist or the album under the title at the bottom left, or at the top of the menu of a track, to open everything by that artist or that album. If a track has several artists, you can choose one.
- Choose several tracks with Ctrl, Shift or Ctrl+A to queue, like, sort into playlists or remove them at once. Drag them to change the order of the queue or a playlist, and press Delete to take them out.
- Drop files or folders on the window to upload them. A bar at the bottom shows how far they are.
- [[Bring in music from YouTube, SoundCloud and other sites|Importing music]] with a link or a search.
- "Statistics" shows how long you listened, and to what most, this month, this year and ever. All your devices count together. A track counts as played after half of it, or four minutes.

## Lyrics

- Lyrics are shown beside the track list, and the line being sung is lit if the times are known. They come from the music file, from a `.lrc` file next to it at upload, or from a search on [lrclib.net](https://lrclib.net). Lyrics you pick are synced with the library.
- Searching for lyrics sends lrclib.net the words you search for. The player does so by itself, for tracks without lyrics, only if you turn on "Find missing lyrics automatically" in "Settings".

## Sound

- Tracks can play equally loud, one by one or album by album ("Sound" in the menu). ReplayGain tags are used if there are any; other tracks are measured once they are on disk, and the result is synced with the library. The files themselves are not changed.
- A ten-band equalizer with presets is in the same window. It lowers the overall volume as much as needed for boosted bands not to clip.
- Tracks can fade into each other ("Crossfade" in "Sound"). Those that follow each other on an album still play without a gap.

## Sharing

- Right-click a playlist to share it: it gets a public page on catbox.moe, and one link is enough for friends to listen. Update the page after changes, or stop sharing, in the same place.
- The current track can be shown in Discord. This is off until you turn it on in "Settings". The cover is then uploaded to your catbox account, where anyone with the link can see it, as Discord only shows pictures from the internet. Discord gets it through [wsrv.nl](https://wsrv.nl), a public image cache, because it often fails to load pictures from catbox itself. If you like, a button in your status leads others to the download page.
- A right click on a track opens its menu. "Copy link" copies the address of the file on catbox, to send to friends: anyone who has it can listen, without the player.

## Updates

- The player asks GitHub every hour whether there is a new version, and shows an "Update" button next to the search when there is. It is in the menu too. Nothing is installed until you press it. "Settings" has a switch for the hourly check and a button to check at once.
