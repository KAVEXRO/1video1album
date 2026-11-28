# 1video1album

Turn a cover image and your songs into one full-album video for YouTube. Everything runs in your browser, and your files are never uploaded to a server.

## Features

- One MP4 (1920×1080) containing your whole album
- Reorder and rename songs, or paste all the titles at once
- Two styles: cover with a highlighted tracklist, or cover only
- Optional wave at the bottom that moves with the music (smooth or bars)
- Optional 1 or 2 second pause between songs
- YouTube title and description with timestamps
- Thumbnail download
- Optional Shorts teaser: a vertical clip with an automatically chosen part of your music
- Layout that adapts to phones
- Right-to-left song titles, such as Hebrew

1video1album does not post to YouTube. You download the video and upload it yourself.

## How to use

1. Add your cover image.
2. Enter the album title and artist.
3. Add your songs (MP3, WAV, M4A, FLAC or OGG, depending on browser support) and check their order.
4. Choose the style, pause and wave.
5. Press **Make video** and keep the page open until it finishes.
6. Press **Save video**.
7. Upload it to YouTube and paste in the title and description.

## Shorts teaser (optional)

1. Add your cover and songs. You don't need to make the full video first.
2. Under **Shorts teaser**, choose a length (15, 30 or 60 seconds) and a wave style. Leave the song on **Pick for me** or choose one.
3. Press **Make teaser** and watch the result.
4. Press **Save teaser**, or **Pick another part** to try a different section.

The teaser is a 1080×1920 video. The part is chosen by looking at loudness, build-ups and repeated sections. This often finds a hook, but it is an estimate, so listen before you post.

## Browser support

1video1album needs the WebCodecs video and audio encoders.

| Browser | Support |
| --- | --- |
| Chrome or Edge on a computer | Recommended |
| Chrome on Android | Works on Android 17 with the latest Chrome |
| Safari on iOS 26 or later | Expected to work, not yet tested on an iPhone |
| Older Safari | Not expected to work |

The video uses H.264 and AAC where the browser offers them, and falls back to other codecs (VP9 or Opus) where it does not.

## Performance

Export time and file size depend on your device, browser, album length and cover image. Turning the wave on makes export slower and the file bigger, because the video goes from 2 to 24 frames per second.

Long albums are built in memory, so phones and older computers may run out.

## YouTube notes

- Chapters need timestamps starting at 0:00, at least 3 of them, each section at least 10 seconds long.
- Videos longer than 15 minutes need a verified YouTube account.
- Only upload music and artwork you have the rights to use.

## Privacy

Songs and images are processed on your device. The page loads its fonts from Google Fonts, which is its only external request.

## Built with

Plain HTML, CSS and JavaScript, using WebCodecs, Web Audio, Canvas and a small built-in MP4 writer.

## License

Copyright © 2026 KAVEXRO

1video1album is free software under version 3 of the GNU Affero General Public License (AGPL-3.0-only). See [LICENSE](LICENSE). It comes with no warranty.

### Credit

Additional term under section 7(b) of the license: modified versions must keep the credit "Based on 1video1album by KAVEXRO" with a link to https://github.com/KAVEXRO/1video1album, in the source notices and in the legal notices shown in the user interface.
