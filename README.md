# YTKACE Enhanced

This is my music-friendly fork of [YTKACE](https://github.com/itzzace/ytkace) by **itzzace**. All the credit for the original tweak goes to them, I just wanted Downloads to feel more like an actual music library. Everything upstream does is still here (ad blocking, SponsorBlock, background play, Liquid Glass, downloads, queue, all of that), so one sideloaded app covers both YouTube and my songs.

Quick heads-up: I've had AI help me build and test the Enhanced bits. The original YTKACE is itzzace's work.

## Install (SideStore / AltStore)

Add this source once and updates just show up in place:

```
https://raw.githubusercontent.com/Joshua-Ai/ytkace-enhanced/main/store.json
```

SideStore → Sources → + → paste the link → install **YTKACE Enhanced**. You need iOS 17 or newer. Every release is also on the [Releases page](https://github.com/Joshua-Ai/ytkace-enhanced/releases) with its IPA and changelog if you'd rather grab it from there.

> The "Open in YTKACE" Safari extension and the download Live Activity are included, and your existing downloads stay put across updates.

## Screenshots

The Enhanced music stuff first, then official YTKACE screenshots (by itzzace) of the parts this fork doesn't touch.

<img src="screenshots/enhanced/music-downloads-v7.png" alt="Music downloads" width="180"> <img src="screenshots/enhanced/mini-player-v7.png" alt="Mini player" width="180"> <img src="screenshots/enhanced/synced-lyrics-v7.png" alt="Synced lyrics" width="180"> <img src="screenshots/enhanced/playlist-tools-v7.png" alt="Playlist tools" width="180"> <img src="screenshots/enhanced/settings-v7.png" alt="Settings" width="180"> <img src="screenshots/enhanced/official-video-download-v8.png" alt="Download video or audio (official YTKACE screenshot)" width="180"> <img src="screenshots/enhanced/official-video-player-v8.png" alt="Downloaded video player (official)" width="180"> <img src="screenshots/enhanced/official-shorts-v8.png" alt="Shorts menu (official)" width="180"> <img src="screenshots/enhanced/official-sponsorblock-v8.png" alt="SponsorBlock and DeArrow (official)" width="180"> <img src="screenshots/enhanced/official-player-settings-v8.png" alt="Player button settings (official)" width="180"> <img src="screenshots/enhanced/official-tabs-v8.png" alt="Tab editor (official)" width="180"> 

## The music bits I added

- **Real album covers** - square YouTube Music artwork for new and older downloads (iTunes as a fallback), instead of video thumbnails
- **Clean song info** - tidy title and artist, "- Topic" removed, and you can long-press any song to edit its title/artist/album or swap the cover
- **Synced lyrics** - there's a lyrics button on the player, the current line is highlighted, tapping a line seeks to it, and plain lyrics are there as a fallback. Cached for offline too
- **Lyrics romanisation** - the Aa toggle switches Malayalam, Hindi, Punjabi, Tamil, Telugu, Kannada, Bengali, Gujarati, Odia and Urdu/Arabic lyrics over to English letters
- **Cover double-tap seek** - double-tap the left or right side of the album cover to skip back or forward 5 seconds, YouTube-style ripple included
- **Offline lyrics** - lyrics download on their own for existing and new songs, so they're there with no connection
- **Spotify-style mini bar** - slim bottom bar with previous/play/next, swipe it left or right to dismiss, it hides on normal YouTube videos, and swiping down from the full player morphs straight into it
- **Cover-colour player** - the player background gets tinted from the album art
- **Downloads library** - search, sort by artist/album, Arrange A–Z in playlists (you can restore the original order), and a Downloads tab in the tab bar
- **Playlist auto-check** - if your linked YouTube playlist gets new songs it asks, then downloads just those
- **Queue restore** - your queue, song and position come back after the app closes or gets re-signed
- **Lock screen** - cover, title and artist, and the progress resets straight away when a song replays

## Upstream YTKACE features

Everything from upstream YTKACE by itzzace is included too:

## Features

| Area | Included |
|---|---|
| Ad blocking | Video, feed and Shorts ads, Shorts sticker ads, product tags and Premium prompts |
| Downloads | Video, audio, Shorts and whole-playlist downloads, with a default quality, audio language and embedded subtitles; save to the library, Photos or the share sheet; sorting; backup and restore |
| Queue | Play next or play last without Premium, with reorder, swipe to remove, shuffle, loop and clear |
| Playback | Background audio, PiP, loop, sleep timer, default speed and quality, custom hold speed, auto fullscreen, zoom past 8x, end time, lock screen skip, Keep Playing and an HLS playback fix |
| Player | Speed, quality, loop, PiP and sleep timer buttons; hide any player or fullscreen button; keep controls visible; remove dimming, end screens and autoplay prompts |
| Gestures | Brightness and volume swipes with a YouTube volume boost, swipe, hold and tap to seek, custom double tap and two-finger tap to pause |
| Captions | Default captions and language, captions on AirPlay, and a transcript button to copy or share them |
| SponsorBlock | Category controls, progress markers, skip modes, skip notices and sounds, a player button to vote and submit segments, and DeArrow titles and thumbnails |
| Return YouTube Dislike | Dislike counts on videos and Shorts, with optional vote submission |
| Shorts | Limit, auto-scroll, play once, speed, progress bar, pinch to fullscreen, button cleanup, and hiding live Shorts, posts and pause suggestions |
| Home & Feed | Normal Home layout, stop feed previews, and remove Shorts shelves, mixes, posts, live videos, playables, AI summaries, filter chips and the Subscriptions channel list |
| AI channels | Hide channels on the AiSList blocklist and report AI channels from the ⋯ menu |
| Watch Page | Edit the button row; hide comments, comment GIFs and suggested videos |
| Sharing and links | iOS share sheet, share at the current time, clean copied links and open links directly |
| Interface | OLED black, 120 Hz on ProMotion screens, classic font, skip launch animation, menu and top bar cleanup, hold to copy text, enlarge avatars and save post images |
| Liquid Glass | Glass tab bar, top bar buttons, menus, sheets, player buttons and YTKACE popups on iOS 26, with shrink on scroll and a selected tab color |
| Tabs | Hide, reorder, rename and add YouTube destinations, with frosted or label-free tab bars |
| iPhone Duo | System tab bar in every position, video above the crease with controls below when half open like a laptop, the status bar hidden over the watch page video, and fullscreen video moved clear of the camera |
| Library | Downloaded video, Shorts and audio players with resume support |
| Settings | Quick Setup on first launch, searchable settings, 17 languages and a native YouTube settings section |

## Compatibility

- **iOS:** 17.0 and newer (YouTube 21.51.1 base)
- **Architecture:** arm64
- **YTKACE:** 1.3.2

## Upstream

This is a fork of [itzzace/ytkace](https://github.com/itzzace/ytkace). I merge upstream releases in regularly and keep the Enhanced changes on top. For the original project, its features and its community, check the upstream repo and their [Telegram](https://t.me/ytkace).

## Settings

Open the YTKACE tab and tap the gear, or go into YouTube Settings and pick YTKACE. Both pages have the same options, and the YouTube Settings one has a search bar.

## Privacy

YTKACE has no activation service, analytics or telemetry. Update Alerts, when it's on, checks GitHub once a day.

## Notes

The playback fix that shipped after 0.8.0 was taken from another project without credit, so it's been removed. The current Playback Fix is adapted from Mark02's YTPlaybackFix under the MIT license and is credited in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). If you spot anything else that isn't credited, open an issue and it'll get credited or removed.

## Contributing

Contributions are welcome, issues and pull requests both help.

For bug reports, please include your device, iOS version and YouTube version.

For pull requests, try to keep each one to a single change and match the style around it. Two things worth knowing:

- Hooks are installed by name through the helpers in `Tweak/Runtime/Hooking.h`, not a hooking framework, so a missing class or selector fails quietly instead of crashing on older YouTube versions.
- New user-facing strings go through `YTKACELocalized` and belong in `Resources/YTKACE.bundle/en.lproj/Localizable.strings`. Translations for the other 14 languages can follow separately.

## License

YTKACE source is available under the [MIT License](LICENSE). See [Third-Party Notices](THIRD_PARTY_NOTICES.md) for components and services with separate terms.
