# Project: Local Music & Video Library App ("Vibe")

## Goal
Build a Spotify/YouTube-style app that runs on my Windows laptop and plays my own local files.
It scans my folders, shows them in a beautiful dark UI, and lets me search, play, queue, favorite, and generate mood-based playlists.

## My folders (Windows)
- Music: `D:\SONGS`
- Videos: `D:\Video songs`

Both paths must be editable in a `config.json` file (never hard-coded in the code). Folders may contain subfolders, and file names may contain spaces, brackets, and non-English characters (Hindi, Tamil, etc.), so handle Unicode properly.

## Tech stack
- Backend: Node.js + Express (TypeScript preferred)
- Frontend: React + Vite + Tailwind CSS
- Database: SQLite (`better-sqlite3`) to cache the scanned library, favorites, play counts, and playlists
- Metadata: `music-metadata` npm package (title, artist, album, duration, embedded album art)
- Video thumbnails: `ffmpeg` via `fluent-ffmpeg` (optional; fall back to a placeholder if ffmpeg is not installed)
- Everything runs locally. Start with a single command: `npm run dev`

## Supported formats
- Audio: mp3, m4a, flac, wav, ogg, opus, aac
- Video: mp4, mkv, webm, avi, mov

## Features

### 1. Library scanner
- Recursively scan both folders on startup and via a "Rescan" button
- Only process new or changed files on rescan (compare path + modified time)
- If a file has no tags, use the file name as the title
- Extract and cache album art as small thumbnails
- Show scan progress in the UI

### 2. Music player
- Play, pause, next, previous, seek bar, volume, shuffle, repeat (off / all / one)
- Persistent bottom player bar like Spotify
- Queue panel: add to queue, play next, reorder, remove
- Keyboard shortcuts: Space = play/pause, Arrow keys = seek and volume, N/P = next/previous
- Stream files with HTTP Range support so seeking works instantly
- Media Session API so media keys and the Windows overlay work

### 3. Video player
- Separate "Videos" page with a thumbnail grid
- Custom player with fullscreen, playback speed, and resume from where I left off
- Auto-play the next video in the list
- Picture-in-picture button

### 4. Browse and search
- Tabs: Songs, Albums, Artists, Folders, Videos, Favorites, Recently Played, Most Played
- Instant search across title, artist, album, and file name (fuzzy search with `fuse.js`)
- Sort by name, date added, duration, and play count

### 5. Playlists and favorites
- Heart button to favorite any song or video
- Create, rename, and delete playlists; drag and drop songs into them
- Play counts and last-played time saved in SQLite

### 6. AI mood playlists (bonus feature)
- A "Make me a playlist" box: I type something like "chill late night drive" or "workout energy"
- Send song titles and artists (not the files) to the Claude API and get back a matching playlist of songs from MY library only
- API key goes in a `.env` file (`ANTHROPIC_API_KEY`); never expose it to the frontend, so call the API from the backend
- If no API key is set, hide the feature gracefully

### 7. UI and design
- Dark theme with a modern look: sidebar navigation, big album art, smooth hover animations
- Accent color extracted from the current album art, used for a gradient background behind the now-playing view
- Animated audio visualizer (Web Audio API `AnalyserNode`) on the now-playing screen
- Responsive layout; looks good full-screen and in a small window
- Skeleton loaders and empty states (for example, "No songs found. Check your folder path in config.json")

## Project structure
```
vibe/
  server/        # Express API, scanner, SQLite, streaming
  client/        # React + Vite frontend
  config.json    # { "musicPath": "D:\\SONGS", "videoPath": "D:\\Video songs" }
  .env.example
  README.md
```

## API (suggested)
- `GET /api/library/songs`, `/albums`, `/artists`, `/videos`
- `POST /api/library/scan`
- `GET /api/stream/:id` (Range support)
- `GET /api/art/:id`
- `POST /api/favorites/:id` and `DELETE /api/favorites/:id`
- `GET/POST /api/playlists`
- `POST /api/ai/playlist`

## Rules for Cursor
1. Build in the phases below. After each phase, stop, tell me how to run and test it, and wait for me before continuing.
2. Do not delete, move, rename, or modify any of my media files. The app is strictly read-only on the media folders.
3. Keep code clean and commented, with small files and clear names.
4. Handle errors gracefully (corrupt files, missing folders, missing ffmpeg) without crashing.
5. Write setup steps in the README for a Windows beginner (Node.js install, ffmpeg install, how to run).

## Build phases
- **Phase 1:** Project setup, config loading, and the scanner that prints the song and video list to the console.
- **Phase 2:** SQLite caching plus the REST API and Range-based streaming.
- **Phase 3:** React UI with the sidebar, songs list, and a working audio player bar.
- **Phase 4:** Albums, Artists, Search, Queue, and keyboard shortcuts.
- **Phase 5:** Video page, thumbnails, and the video player with resume.
- **Phase 6:** Favorites, playlists, play counts, and recently played.
- **Phase 7:** Visualizer, dynamic colors, and UI polish.
- **Phase 8:** AI mood playlists.
- **Phase 9 (optional):** Package it as a desktop app with Electron so it opens like a normal Windows program.

## Definition of done
I run `npm run dev`, open the app, and see all my songs and video songs from D: with album art. I can search, play, queue, favorite, and make a mood playlist, and everything survives a restart.
