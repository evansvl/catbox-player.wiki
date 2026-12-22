Music from other sites can go straight into your library, without downloading it by hand.

1. Choose **Import from a site…** in the menu.
2. The first time, the player offers to download yt-dlp, the free program that does the work.
3. Paste a link and press **Find**. A link to an album or a playlist lists all its tracks. Or type a title and an artist, and choose where to look for them: YouTube or SoundCloud.
4. Tick what you want and press **Import**.

Each track is downloaded, gets its title, artist and cover, and is uploaded to your catbox. The bar shows how far it is. You can close the window meanwhile; the bar is at the bottom of the player too.

> [!IMPORTANT]
> Import only what you may copy, such as your own music, free music, or what the law where you live allows. Files on catbox can be opened by anyone who has their link.

## Which sites work

YouTube, SoundCloud, Bandcamp, Mixcloud, the Internet Archive and [many others](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

Spotify, Apple Music, Deezer, Tidal and other services that protect their music do not. Search for the title instead.

## Good to know

- Sound is kept as the site gives it, without converting, so nothing is lost on the way.
- Tracks of an album or playlist go into a playlist of the same name. Turn that off above the buttons if you don't want it.
- A link you have imported before is not downloaded again.
- Names are taken from the site and may need a touch: right-click a track to change them.
- Up to 500 tracks of a list are shown, and a file can have up to 200 MB, which is the limit of catbox.

## When it does not work

| What you see | What to do |
|---|---|
| It worked before, and now there are only errors | Sites change often. Press **Update yt-dlp**, which appears after an error |
| "The site gives only a preview…" | SoundCloud plays only the first seconds of some tracks without a subscription. Those are left out |
| "This site protects its music" | Search for the title instead |
| A private or age-restricted video | It cannot be imported: the player does not sign in anywhere |

## What is downloaded to your computer

yt-dlp and QuickJS, a small engine that YouTube needs, come from their releases on GitHub. Their checksums are compared before they are used. They are kept in the `tools` folder beside your library; delete it to remove them. If yt-dlp and Deno are installed on your computer already, those are used.
