# 🎵 Vanilla JS Music Player

A responsive and accessible **music player** built with **HTML, CSS, and
Vanilla JavaScript** --- no frameworks required.\
It supports playlists, search, shuffle, repeat, autoplay, volume
control, and more.

------------------------------------------------------------------------

## ✨ Features

-   🎶 **Playlist support** with title, artist, cover art, and track
    duration\
-   🔍 **Search** by title or artist in real-time\
-   ▶️ **Playback controls** (Play/Pause, Next, Previous, Shuffle,
    Repeat-one)\
-   📀 **Track progress bar** with seek functionality\
-   🔊 **Volume control** with percentage display\
-   🔁 **Autoplay** toggle for continuous playback\
-   🖼️ Responsive and modern **UI design** (dark gradient theme)\
-   ♿ **Accessibility** with ARIA roles and labels

------------------------------------------------------------------------

## 🚀 Demo

Clone the repo and open `index.html` in your browser:

``` bash
git clone https://github.com/your-username/vanilla-js-music-player.git
cd vanilla-js-music-player
open index.html   # or just double-click in file explorer
```

------------------------------------------------------------------------

## 📂 Project Structure

    vanilla-js-music-player/
    │
    ├── index.html       # Main HTML file (player UI + script)
    ├── covers/          # Album cover images
    │   ├── runaway.jpg
    │   ├── itterasshai.jpg
    │   └── ...
    ├── tracks/          # Music files (.mp3, .webp etc.)
    │   ├── PSY - GANGNAM STYLE.mp3
    │   ├── YOASOBI - Yoru ni Kakeru.mp3
    │   └── ...
    └── README.md        # Project documentation

------------------------------------------------------------------------

## 🛠️ How It Works

-   The **`tracks` array** in `index.html` defines your playlist:

``` js
const tracks = [
  { 
    title: "Runaway", 
    artist: "AURORA", 
    src: "AURORA - Runaway.mp3", 
    cover: "covers/runaway.jpg" 
  },
  { 
    title: "Gangnam Style", 
    artist: "PSY", 
    src: "PSY - GANGNAM STYLE.mp3", 
    cover: "covers/gangnam_style.png" 
  }
];
```

-   Each track is dynamically rendered in the playlist with its
    duration.\
-   Controls are wired to the `<audio>` element with JavaScript event
    listeners.

------------------------------------------------------------------------

## 🎮 Controls

  Action                 Button / Key
  ---------------------- --------------
  Play / Pause           ▶️ / ⏸️
  Next track             ⏭️
  Previous track         ⏮️
  Shuffle playlist       🔀
  Repeat current track   🔁
  Adjust progress        Seek bar
  Adjust volume          Volume bar

------------------------------------------------------------------------

## 📌 To-Do / Future Improvements

-   ✅ Save **user settings** (volume, shuffle, repeat, autoplay) in
    `localStorage`\
-   ✅ Add **keyboard shortcuts** (Space = play/pause, Arrows =
    seek/next/prev, M = mute)\
-   ✅ Lazy-load metadata for large playlists

------------------------------------------------------------------------

## 📄 License

This project is open-source under the [MIT License](LICENSE).\
Feel free to use, modify, and share.

------------------------------------------------------------------------

💡 *Made with Vanilla JavaScript and a love for music 🎧*
