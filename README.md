<img src=".github/banner.jpg" alt="NeruLyrics, a lyrics player in React, showing its own sample lyrics with timestamps" width="100%">

# NeruLyrics

Lyrics that fill the screen and move with the song. Search, press play, and the controls fade out while you read. It is a prototype of that screen, in React and TypeScript, with a placeholder sound instead of streamed music.

**How do I start it?**
`npm install`, then `npm run dev`. There are also `npm run build`, `npm run lint` and `npm run preview`.

**When do the controls disappear?**
After 4 seconds without mouse or keyboard, while something is playing.

**How do I search for real songs?**
With a YouTube key. Without one you get three sample songs. The key goes in `YOUTUBE_API_KEY` at the top of `src/services/youtubeAPI.ts`. The `VITE_YOUTUBE_API_KEY` in `.env.example` is not read yet. A key in browser code is visible to visitors, so restrict it to your domain.

**Where do the lyrics come from?**
[Lyrics.ovh](https://lyrics.ovh). If that call fails, the app shows its own timed sample lyrics.

**Do they follow the music?**
Only when they are timed, line by line, as `[00:15.00]`. The sample lyrics are. Lyrics.ovh sends plain text, so those stay still, and full screen shows nothing for them.

**What if the styling doesn't load?**
Look at `postcss.config.js` first. It is written for Tailwind 3, and the project installs Tailwind 4.

**What is in `scripts/`?**
Commit helpers, explained in `AUTO_COMMIT_GUIDE.md`. The ones ending in `-push` push to the remote.

Search uses the [YouTube Data API](https://developers.google.com/youtube/v3) and the icons are [Lucide](https://lucide.dev). This project is licensed under the MIT License.
