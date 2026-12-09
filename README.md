<div align="center">

# UnBoard 98

A client-side Spotify playlist organizer with a Windows 98 aesthetic.

<p>
  <a href="https://sawanose275.github.io/UnBoard-98/">Live Site</a> ·
  <a href="#features">Features</a> ·
  <a href="#setup">Setup</a> ·
  <a href="#running-locally">Running Locally</a> ·
  <a href="#project-structure">Structure</a> ·
  <a href="#license">License</a>
</p>

<img src="assets/backgrounds/ondas-azuis.gif" alt="UnBoard 98" width="520" />

</div>

---

UnBoard 98 lets you shuffle and sort Spotify playlists of any size directly in your browser. It runs 100% client-side with Spotify OAuth 2.0 (PKCE), keeping your Client ID and tokens only in your browser.

Spotify only allows reordering playlists you own or collaborative playlists. Local files (`spotify:local:`) are skipped automatically.

---

## Features

### Shuffle Modes

| Mode | Description |
| :--- | :--- |
| **Full Shuffle** | Randomizes every track in the playlist |
| **Shuffle by Album** | Randomizes album order while keeping tracks from the same album together |
| **Shuffle by Artist** | Randomizes artist order while keeping tracks from the same artist together |
| **Shuffle by Name** | Groups tracks by starting letter and shuffles both groups and tracks inside them |

### Sorting Modes

| Criterion | Options |
| :--- | :--- |
| **Track Name** | A -> Z / Z -> A |
| **Artist** | A -> Z / Z -> A |
| **Album** | A -> Z / Z -> A |
| **Release Date** | Newest / Oldest |
| **Duration** | Longest / Shortest |
| **Popularity** | Most Popular / Least Popular |
| **Date Added** | Newest / Oldest |

- Handles playlists of any size with paginated reads and chunked saves.
- Preview and undo reordered tracks before saving to Spotify.
- Supports 10 languages with automatic browser detection (`EN`, `PT`, `ES`, `FR`, `DE`, `IT`, `JA`, `KO`, `ZH`, `RU`).
- Works on desktop and mobile (draggable windows, taskbar, Start menu, and touch layout).

<div align="right"><a href="#unboard-98">[Top]</a></div>

---

## Setup

**Live URL:** https://sawanose275.github.io/UnBoard-98/

Because Spotify apps in development mode only allow a small set of accounts, each user needs to create their own free Spotify app and paste the Client ID in UnBoard 98.

### 1. Create a Spotify App

1. Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and click **Create App**.
2. Enter any app name and description.
3. Under **Redirect URIs**, add the exact URL (including the trailing `/`):
   - **Live site:** `https://sawanose275.github.io/UnBoard-98/`
   - **Local testing:** `http://127.0.0.1:5500/`
4. Under **APIs used**, check **Web API**.
5. Save and copy your **Client ID**.

### 2. Connect and Organize

1. Open [UnBoard 98](https://sawanose275.github.io/UnBoard-98/).
2. Click **Configure Client ID**, paste your Client ID, and save.
3. Click **Log in with Spotify** and authorize access.
4. Pick a playlist, choose a shuffle or sort mode, and click **Save to Spotify**.

<div align="right"><a href="#unboard-98">[Top]</a></div>

---

## Running Locally

Clone the repository and serve it with any static HTTP server:

```bash
git clone https://github.com/sawanose275/UnBoard-98.git
cd UnBoard-98
python3 -m http.server 5500 --bind 127.0.0.1
```

Then open `http://127.0.0.1:5500/` in your browser (use the exact host registered in your Spotify app; `127.0.0.1` and `localhost` are treated differently by Spotify).

<div align="right"><a href="#unboard-98">[Top]</a></div>

---

## Project Structure

```text
UnBoard-98/
├── index.html
├── src/
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── i18n.js
│       ├── spotify-auth.js
│       ├── spotify-api.js
│       ├── sorters.js
│       ├── app.js
│       └── desktop.js
├── assets/
│   ├── backgrounds/
│   └── icons/
├── robots.txt
├── sitemap.xml
├── LICENSE
└── README.md
```

<div align="right"><a href="#unboard-98">[Top]</a></div>

---

## License

Released under the [MIT License](LICENSE).
