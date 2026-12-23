# Gamify Wiki (`v2.7.1`)

> **Interactive Full Wiki (Users & Developers):** https://gamim3.github.io/Gamify/wiki.html  
> **Project Home:** https://gamim3.github.io/Gamify/  
> **Releases:** https://github.com/Gamim3/Gamify/releases

---

## Quick Navigation

### For Users
- **Install & Flavors** — Gamify Full (`v2.7.1`) vs. Gamify Lite (`v1.0.0-lite`), Docker Compose, Proxmox LXC (`gamify-update`)
- **Music Servers & Direct Upload** — OpenSubsonic/Navidrome, Jellyfin, Plex, Local Folders, Direct Local Upload
- **Audio Engine & DSP** — Rust `emify-audio` (Symphonia + cpal), Exclusive DAC mode, Real Envelope Sweet Fades, Per-Output DSP, BS.1770 LUFS Fallback, Parametric EQ & Offline AutoEQ
- **Flow v2.1, Power Search & Lookback** — Context seed boosts, 3-pass rollouts, Flow Lenses, Smart Playlists v2, inline search filters, Lookback & GDPR/Last.fm History Importer
- **Tag Studio v3, Lyrics, Connect, Cast & Jam** — SQLite Undo Journal, AcoustID `fpcalc`, Quick Picard, Duet/Romaji Lyrics, Desktop Mini-Player & Floating Lyric Bar, Mobile P2P Link, Chromecast/DLNA, Jam Rooms
- **Self-Hosting & Security** — HTTPS reverse proxy, `ALLOWED_UPLOAD_USERS`, `EMIFY_PLUGIN_ALLOWED_HOSTS`, `EMIFY_PLUGIN_TOKEN_*`

### For Developers
- **Architecture & Local Dev** — React 19 + Zustand + Vite 6, Rust Axum/Tokio Companion, Electron 45 + Fuses, Tauri 2 + Android Media3
- **Gamify API v2 Declarative Plugins** — Pure-JSON `uiView` blocks (`search-action`, `form-action`, `live-list`, `json-panel`) and action slots (`discover-release-card`, `artist-missing-release`, `album-menu`, `track-menu`) with zero JS execution
- **Companion HTTP & WS API** — `POST /api/v1/auth/session` HMAC Bearer tokens, `/api/v1/plugins/{id}/invoke`, `/ws/realtime`, `EMIFY_LOCAL_IPC_TOKEN`
- **Branch Strategy** — `main` (stable `v2.7.1`), `2.7.x-fixes` (tiny bugfixes only), `2.8.0-dev` (UI/UX & Myxer Default)

For the full formatted guide with searchable/filterable **Users** and **Developers & Plugins** views, open the **[Interactive Gamify Wiki](https://gamim3.github.io/Gamify/wiki.html)**.