# HyperFlux — All-in-One Downloader, Cinema 4K Player, Smart TV Cast & AirBeam

**Publisher:** Cyberoly ([https://cyberoly.com](https://cyberoly.com))  
**Latest Version:** v2.1.0 · **Platform:** Windows 10 / 11 (x64) · **License:** Free (1-Year Free License included on install)

> **Why install 5 separate apps when one fast, modern desktop app does it all?**  
> **HyperFlux** replaces your torrent client, web video downloader, media player, music visualizer, TV caster, and Wi-Fi file/chat transfer tool — all inside one clean Windows app with **Day Mode (default) & Night Mode**, **bundled FFmpeg**, **no Python setup required**, and **built-in privacy protections**.

---

## ⬇️ Download HyperFlux for Windows

➡️ **[Go to Latest Release (v2.1.0)](https://github.com/MianAshfaq/HyperFlux-Releases/releases/latest)**

| File | Size | Best For |
|---|---|---|
| **[HyperFlux-Setup-2.1.0.exe](https://github.com/MianAshfaq/HyperFlux-Releases/releases/download/v2.1.0/HyperFlux-Setup-2.1.0.exe)** | `202.0 MB` | **Recommended** — 1-click Windows installer (bundled FFmpeg, Start Menu & Desktop shortcut option, `magnet:` link handler, uninstaller) |
| **[HyperFlux-Portable-2.1.0-win64.zip](https://github.com/MianAshfaq/HyperFlux-Releases/releases/download/v2.1.0/HyperFlux-Portable-2.1.0-win64.zip)** | `300.7 MB` | **Portable** — no installation; unzip and run `HyperFlux.exe` |
| **[SHA256SUMS.txt](https://github.com/MianAshfaq/HyperFlux-Releases/releases/download/v2.1.0/SHA256SUMS.txt)** | `195 B` | Verify download integrity with SHA-256 checksums |

### 🆕 What's New in v2.1.0
- **Fixed YouTube Playlist Separate Audio & Video:** Static **FFmpeg** is now bundled directly inside both the installer & portable build — 1080p/4K video & audio merge cleanly into **one complete MP4 file** (with automatic single-file MP4 fallback if FFmpeg is ever unavailable).
- **Interactive Playlist Video Picker:** Adding, fetching, or browsing any playlist opens a checklist of all videos — search, **Select All / None / Invert**, pick one by one, and click **Download All** or **Download Selected**.
- **Fixed Browser Extension (`v2.1.0`):** Live auto-pairing refresh, automatic `401` retry, 15s timeout, Shorts/Reels detection, fullscreen auto-hide, and backup pairing-token input.
- **In-App Update Notice & Verified Downloader:** Full *"What's New"* dialog with progress bar, SHA-256 verification, and 1-click installer launch.

---

## ✨ What Makes HyperFlux Stand Out

- **5-in-1 All-in-One Powerhouse:** BitTorrent + HD/4K Social Video & Playlist Downloader + Cinema 4K & Music Player + Universal Smart TV Caster + AirBeam Wi-Fi Transfer & Two-Way Voice Messenger.
- **Built for Speed & Control:** Router-friendly defaults, adaptive speed presets, rolling piece-deadline prioritization for faster playback starts, and parallel local Wi-Fi transfers with zero cloud upload limits.
- **Cinema-Grade Music & Video Experience:** True edge-to-edge fullscreen, 3-second auto-hide controls, **9 real-audio FFT visualizers**, **synced karaoke lyrics**, **10-band live EQ**, and an always-on-top **Mini Music Bar**.
- **Zero-App Mobile Sharing:** Scan a QR code on iPhone or Android to send/receive files, whole folders, text, emojis, clickable links, and **WhatsApp-style inline voice messages** over your Wi-Fi.
- **Privacy & Safety First:** Clipboard monitoring is **OFF by default**, executable upload blocking is **ON by default**, browser bridge is locked to loopback with automatic token auth, diagnostics redact secrets automatically, and `HyperFlux` never hosts or indexes third-party content.
- **Clean, Modern & Beginner-Friendly:** Crisp Day Mode & Night Mode, searchable offline **Guide & FAQ**, automatic updates, and zero technical setup needed.

---

## 🚀 Every Feature & Option Explained

### 1. 🧲 BitTorrent Engine (`All Downloads`)
- **One-Click Adding:** Click any `magnet:` link in your browser, double-click a `.torrent` file, drag-and-drop into the app, or use **Add Magnet** (`Ctrl+L`) / **.torrent** (`Ctrl+O`).
- **3 Speed Presets:**
  - **Balanced** *(default)* — smooth speeds while keeping your router & RAM happy.
  - **High-Throughput** — tuned for fast fiber/LAN connections.
  - **Quiet / Battery Saver** — light resource use on laptops.
- **Smart Acceleration & Discovery:** Supports DHT, PeX, LSD, UPnP, NAT-PMP, uTP/TCP, optional public tracker supplementation *(never applied to private torrents)*, **Anti-Stall** re-announce triggers, and **Rolling Piece-Deadline Prioritization** to help progressive playback start sooner *(smoothness depends on swarm speed and media bitrate)*.
- **Cache URL Mirror Fallback:** Supported cache links automatically retry fallback mirrors safely.
- **Unified Download Manager:** View **both torrents and active web video downloads** together in **All Downloads**. Stop/delete active downloads instantly, or click **Clear Completed** to tidy history while keeping your files on disk.
- **Optional Clipboard Monitor (`Auto-Clip`):** OFF by default for privacy — turn it on anytime to detect copied magnet links.
- **System Tray Support:** Closing the window can minimize to the tray so downloads keep running; right-click the tray icon → **Exit** to quit completely.

### 2. 🌐 HD / 4K Web Video & Complete Playlist Downloader (`Web Video (HD)`)
- **Supported Platforms:** YouTube, Facebook, TikTok, Instagram, X/Twitter, Vimeo, Dailymotion, Twitch, Reddit, Rumble, and more via `yt-dlp` + `FFmpeg`. *(DRM-protected services such as Netflix, Disney+, and Prime Video are not supported.)*
- **Resolutions & Audio:** Pick watermark-free video qualities up to **4K HD** or extract **Audio (MP3)**.
- **Complete Playlist Support:** Check **Download Complete Playlist** *(auto-checked for playlist links)* to save entire multi-video playlists neatly into a folder.
- **Instant Stop & Cleanup:** Live progress appears on both the Web Video page and **All Downloads** — click `✕` anytime to stop immediately and clean up `.part` files.
- **Floating IDM-Style Browser Button (Edge / Chrome / Brave):**
  - Open **Web Video (HD)** → click **Edge / Chrome Floating Button** → **Open Folder** → enable Developer Mode at `edge://extensions` or `chrome://extensions` → **Load unpacked** on `browser_extension`.
  - **100% Automatic Pairing** — no pairing code copy-paste needed while HyperFlux is running!

### 3. 🎬 Cinema 4K Player & Real-Audio Music Stage (`Cinema 4K Player`)
- **Plays Virtually Anything:** MP4, MKV, WebM, AVI, MOV, HEVC, AV1, MP3, FLAC, WAV, Opus — powered by hardware-accelerated **`mpv`** *(when installed)* with automatic built-in **`Qt 6 FFmpeg`** fallback.
- **True Cinema Fullscreen:** Press `F` or double-click the video. The bottom control dock hides automatically after **3 seconds** of inactivity and reappears on mouse move or key press — zero distracting top bars.
- **Multi-Language Audio & 1-Click Online Subtitles:**
  - Switch between embedded audio languages right from the bottom dock.
  - Load local `.srt`, `.ass`, or `.vtt` files **or** click **Search & Add Subtitles Online (1-Click)** inside the player.
- **9-Style Real-Audio FFT Visualizer & Pitch Tracker** *(auto-activates on audio files and audio-only `.webm`/`.mp4`/`.mkv`!)*:
  - Choose from **Bars, Orb, Waves, Stars, Vinyl, Helix, Mirror, Galaxy, and Synth** — driven by a live 48-band `numpy` FFT + dominant pitch detector synced to the exact playback millisecond.
- **Synced Karaoke Lyrics:** Automatically loads local `.lrc` sidecars or fetches synced lyrics from **LRCLIB** (with plain-text fallback via `lyrics.ovh`), cached locally for offline replay. Includes an optional auto-fetch toggle.
- **10-Band Live Equalizer & Bass Boost:** Real-time MPV audio filter EQ with 8 built-in presets: *Flat, Bass Boost, Vocal Clarity, Rock, Pop, Electronic, Cinema / Movie, Night Mode*.
- **Pro Playback Tools:** Picture adjustments (*Brightness, Contrast, Saturation, Gamma*), *Audio & Subtitle Delay*, **A–B Loop** (`B`), **Frame Step** (`E` / `.`), **Aspect Ratio**, **Rotate**, **Sleep Timer**, **Screenshot** (`S`), and playback speed control.
- **Always-on-Top Mini Music Bar:** Compact draggable controller with a live 12-band spectrum strip for listening while you work.
- **Smart Playlist Queue:**
  - Load **entire folders** of mixed videos and music (natural sorting: *Episode 2* before *Episode 10*).
  - **Drag & Drop** reordering, numbering (`#1..#N`), exact **`# Pos`** positioning, **Play Next**, **Live Search**, **Shuffle**, **Repeat** (*Off / All / One*), **Save / Load `.m3u`**, **Auto-Next** at end of file, and a **collapsible edge arrow handle** to hide/show the sidebar.

### 4. 📺 Universal Smart TV & Wireless Casting
- **Multiple TV Protocols:** Auto-discovers **Chromecast / Google TV / Android TV**, **DLNA / UPnP Smart TVs** *(Samsung, LG, Sony, Kodi)*, plus manual TV IP entry if your router blocks discovery.
- **Phone / iPad AirPlay & Browser Cast:** Scan the QR code to watch on mobile or AirPlay, open in a browser, or trigger **Wireless Display (Miracast)**.
- **Smart Compatibility Stream (FFmpeg):** Automatically transcodes MKV/HEVC to universal H.264/AAC MP4 on the fly so stubborn TVs play smoothly.
- **Built-in Firewall Helper:** One-click **Allow Firewall** helper if your TV can't reach your PC on Private Wi-Fi.

### 5. ⚡ AirBeam Transfer & Two-Way Room Messenger (`AirBeam Transfer`)
- **Zero-App Local Wi-Fi Sharing:** Transfer large files and **entire folders** *(fast streaming ZIP)* at full Wi-Fi/LAN speed — **no cloud uploads, no file-size limits, no app required on phones**.
- **3 Transfer Modes:**
  - **PC ↔ Mobile** — scan the QR code from iPhone or Android to send/receive files.
  - **Mobile ↔ Mobile Shared Room** — both phones scan the same QR code and exchange files instantly.
  - **PC ↔ PC Direct Push** — nearby HyperFlux PCs discover each other automatically; push files securely with a **6-digit Room PIN**.
- **Two-Way Room Messenger & Voice Notes:**
  - Sleek expandable chat bubble on both PC and mobile (`✕` minimizes back to the corner bubble).
  - Supports **text, emojis, auto-clickable links**, and **WhatsApp-style inline voice messages** playable right inside the chat.
  - Optional local **HTTPS/TLS** mode *(ECDSA P-256)* encrypts transfers and unlocks inline microphone recording on mobile browsers.
- **Built-in Safety:** Blocks `.exe` uploads by default (**Block `.exe`**), protects against path traversal & symlinks, and uses atomic `.airbeam_part` writes.

### 6. 🛡 Security Shield, Home & Searchable Guide
- **Executable Guard:** Warns on `.exe` / `.bat` / `.ps1` / `.vbs` files inside torrents and blocks executable uploads in AirBeam.
- **Hardened Browser Bridge:** Restricted strictly to `127.0.0.1` loopback with extension-only origin checks and per-install secret token authentication.
- **Protocol Encryption & Privacy Tools:** MSE/PE encryption, Anonymous Mode *(masks user-agent/peer ID; does not hide your IP)*, SOCKS5/HTTP proxy, IP blocklist filter, and fail-closed IPv4 adapter binding *(use your VPN/OS firewall too for strict kill-switch protection)*.
- **Redacted Diagnostics:** One-click **Copy Redacted Diagnostics** exports a safe support summary with passwords, tokens, install IDs, and license keys automatically masked.
- **Cyberoly Home & Offline FAQ:** Opens on live read-only **Cyberoly Home** (`cyberoly.com`) with safe offline fallback, plus a **searchable offline Tutorial & FAQ Guide** with quick-jump buttons to every section.
- **Day Mode / Night Mode & Auto-Updates:** Instant theme toggle in the top bar and lightweight HTTPS update notifications.

---

## ⌨️ Keyboard Shortcuts

| Context | Shortcuts |
|---|---|
| **Main Window** | `Ctrl+L` Add Magnet · `Ctrl+O` Open `.torrent` · `Ctrl+V` Paste Magnet/Hash · `Ctrl+F` Search · `Delete` Remove Selected |
| **Cinema Player** | `Space` Play/Pause · `F` Fullscreen · `Esc` Exit Fullscreen · `M` Mute · `S` Screenshot · `B` A–B Loop · `E`/`.` Frame Step |
| **Seek & Queue** | `←` / `→` Seek ±5s · `↑` / `↓` Volume ±5% · `N` / `PageDown` Next Track · `P` / `PageUp` Previous Track |

---

## 💻 System Requirements & First-Launch Notes
- **OS:** Windows 10 or Windows 11 (64-bit)
- **Python:** **Not required** (bundled inside both the installer and portable ZIP)
- **Optional (Recommended):** Install **`mpv`** and **`ffmpeg`** for hardware-decoded 4K playback, live 10-band EQ filters, and smart compatibility TV transcoding.
- **Windows SmartScreen:** Until Authenticode code signing is added, Windows may display *"Windows protected your PC"* on first launch. After verifying the checksum in `SHA256SUMS.txt`, click **More info → Run anyway**.

---

## 📄 Policies, Licenses & Support
- [Terms & Conditions](TERMS_AND_CONDITIONS.md)
- [Privacy Policy](PRIVACY_POLICY.md)
- [Third-Party Licenses](THIRD_PARTY_LICENSES.md)
- [Support](SUPPORT.md)

---
*This repository hosts official compiled Windows releases and public documentation only. Source code is maintained privately by Cyberoly.*

© 2026 **Cyberoly** — [https://cyberoly.com](https://cyberoly.com). All rights reserved.
