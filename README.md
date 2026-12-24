<div align="center">

<img src="docs/brand/icon.png" width="104" alt="Devil Music">

# Devil Music

**Your music on Android. Free, no ads, no account.**

[![Download APK](https://img.shields.io/badge/Android-Download_1.0.1-e8284c?style=for-the-badge&logo=android&logoColor=white&labelColor=161b22)](https://github.com/Pronexsteam/DevilMusic/releases/download/v1.0.1/Devil-Music-1.0.1-android.apk)
[![Downloads](https://img.shields.io/github/downloads/Pronexsteam/DevilMusic/total?style=for-the-badge&label=downloads&color=e8284c&labelColor=161b22)](https://github.com/Pronexsteam/DevilMusic/releases)
[![Stars](https://img.shields.io/github/stars/Pronexsteam/DevilMusic?style=for-the-badge&color=e8284c&labelColor=161b22)](https://github.com/Pronexsteam/DevilMusic/stargazers)

Android 8 or newer, 64-bit ARM · English, Russian and Spanish

[What it does](#what-it-does) · [Coming in 1.1](#coming-in-11) · [Install](#install) · [Privacy](#privacy) · [Report a problem](https://github.com/Pronexsteam/DevilMusic/issues/new)

</div>

![Devil Music on a tablet and on a phone](docs/screenshots/android-hero.webp)

Devil Music opens the YouTube Music catalog and plays it. It is a native app for phones and tablets, written from scratch for version 1.0. The same player lives on the computer inside [Deviload](https://github.com/Pronexsteam/deviload).

## What it does

- **Find anything.** Songs, artists, albums and playlists, plus twelve genres from around the world.
- **Lyrics that follow the song.** Lines move with the music, and words light up one by one when the timing is known. Tap a line to jump to it.
- **Listen offline.** Save a song, an album or a whole playlist.
- **DJ mix.** The next song comes in on the beat. If you like it calm, use a plain crossfade.
- **Sound your way.** Equalizer, playback speed and a sleep timer.
- **Your library.** Likes, playlists, albums, artists and your listening stats. Save it all to a file and open it on another phone.
- **Colours from the cover.** The whole app takes the light of the song that plays.
- **Updates inside the app.** A new version shows up by itself, Android only asks you to confirm.

![Home, an artist, the player, lyrics and downloads](docs/screenshots/android-listen.webp)

## Coming in 1.1

The pictures on this page are from 1.1. It is being tested right now and brings:

- **Downloads by link.** YouTube, TikTok, Instagram and many other sites, as a video or only the sound. Share a link to the app or paste it.
- **Music videos** right in the player, in step with the song.
- **Looks.** Change the font, the background and the layout of the player, then save your look or share it.
- **Lyric cards.** Hold a line and send it as a picture.
- **What's playing?** Hold the phone near the music and it names the song. Only a fingerprint of the sound is sent, never the recording.
- **Devil Wrapped.** Your week, month or year as a short story.
- **Your own files.** FLAC, MP3, M4A and more, played as they are.
- **Sync with the computer** by a QR code, and sign in to bring your YouTube Music and Spotify likes.

![Looks, a lyric card, song recognition, Wrapped and a playlist](docs/screenshots/android-more.webp)

## Install

1. Download [Devil-Music-1.0.1-android.apk](https://github.com/Pronexsteam/DevilMusic/releases/download/v1.0.1/Devil-Music-1.0.1-android.apk).
2. Open it and let Android install it.

Coming from the old 0.0.18? Install over it and don't uninstall first. Your likes, playlists, history and downloads stay.

## Privacy

There is no Devil Music account and no Devil Music server. Your library and your listening history stay on the phone. The app talks to YouTube for the music, to lyrics services for the words and to GitHub for updates.

## The code

The new app is Kotlin and Jetpack Compose on a Rust core, the same core the iPhone app uses. It lives in the [Deviload repository](https://github.com/Pronexsteam/deviload/tree/android/native/mobile/android) under MIT.

What you see in this repository is the source of the first app, up to 0.0.18, under [GPL-3.0-or-later](LICENSE). [BUILDING.md](BUILDING.md) and [PRIVACY.md](PRIVACY.md) belong to it.

If you like the app, a star helps others find it.
