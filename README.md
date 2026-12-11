# Vibe

Vibe is a local music and video player for your own files on Windows. It scans the folders in `config.json`, stores the list in a local database, and serves it at `http://localhost:3000`. Nothing in the media folders is changed.

## What you need

1. **Node.js 20 or newer** (this project was set up with Node 24).
   - Download the Windows installer from [https://nodejs.org](https://nodejs.org) and choose the LTS version.
   - During setup, leave "Add to PATH" checked.
   - Close and reopen any terminal after installing.
   - Check it with:

     ```powershell
     node -v
     npm -v
     ```

2. **ffmpeg** (optional, used for video thumbnails and for mkv, avi, and mov playback).
   - Download the Windows build from [https://www.gyan.dev/ffmpeg/builds/](https://www.gyan.dev/ffmpeg/builds/) (release essentials is enough).
   - Unzip it and add the `bin` folder to your PATH, so `ffmpeg` works in a new PowerShell window.
   - Check it with `ffmpeg -version`.
   - If ffmpeg is missing, mp4 and webm still play. Thumbnails show a placeholder, and other video types offer an "Open in default player" button.

## First-time setup

Open PowerShell in this project folder (`D:\VIBE`) and install the packages:

```powershell
cd D:\VIBE
npm install
```

## Where your files are

Paths live only in `config.json`:

```json
{
  "musicPath": "D:\\SONGS",
  "videoPath": "D:\\Video songs"
}
```

In JSON, a backslash is written twice (`\\`). You can change either path. Subfolders are included. File names can contain spaces, brackets, and letters from Hindi, Tamil, and other languages.

## Run the app

```powershell
npm run dev
```

Leave that window open. It starts the API on port 3000 and the player on port 5173. The first start reads tags for every song and video, then saves them in `data/library.db`. The next start only checks which files are new or changed, so it is much faster. Press `Ctrl+C` to stop.

Open [http://localhost:5173](http://localhost:5173). You should see your songs. Click one to play it. The bar at the bottom seeks, changes volume, and moves to the next song when the current one ends. Click the album art in that bar to open Now Playing: large art, a visualizer that moves only while the song is playing, and a background tinted by the art. The song list only draws the rows on screen, and the sidebar shrinks to icons in a narrow window.

Videos are on the Videos tab, including video files that live in the music folder. mp4 and webm play directly. mkv, avi, and mov are converted while they play. A partly watched video shows a green line on its thumbnail and continues from that spot next time. Thumbnails are saved under `data/thumbs`. **Hide duplicates** keeps one card when two files share a name and duration. A `.webm` file with no video track is listed with the songs.

The heart saves a favorite. Playlists are in the sidebar: create one there, add songs from the `...` menu, or drag a song onto a playlist. A song counts as played after 30 seconds, or when a shorter song finishes. Recently Played and Most Played use those counts. Favorites, playlists, and play counts are stored in `data/library.db` and stay there after a restart. Nothing is written into your music or video folders.

Album art is read from the file and saved as a small thumbnail under `data/art`. Songs without embedded art show a placeholder. The files in your music and video folders are never edited.

To rescan after you add or delete files:

```powershell
Invoke-RestMethod -Method Post http://localhost:3000/api/library/scan
```

If a folder is missing, Vibe keeps the songs it already cached and reports the problem. Songs without tags use the file name as the title. A file that was deleted is removed from the cache on the next scan.

## Desktop app

```powershell
npm run dist
```

That builds an installer and a portable exe in `release`. The installer adds a desktop shortcut. The first window asks for your music and video folders. Those paths, `library.db`, album art, and thumbnails are stored in your Windows user data folder (`%APPDATA%\Vibe`). The media folders are only read.

`npm run desktop` opens the app without making an installer. Vibe uses ffmpeg from your PATH when it is installed, and otherwise the copy bundled with the app.

After `npm run desktop` or `npm run dist`, `npm run dev` may need a fresh native module for Node:

```powershell
npm rebuild better-sqlite3 sharp
```
