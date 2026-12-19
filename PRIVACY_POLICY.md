# HyperFlux — Privacy Policy

**Publisher:** Cyberoly ([https://cyberoly.com](https://cyberoly.com))  
**Effective Date:** December 19, 2026

## 1. Local-First Design
Your download history, saved playback positions, lyrics cache, settings (`config.json`), and rotating diagnostic logs remain locally on your Windows PC under `%APPDATA%\HyperFlux`. HyperFlux **never** collects filenames, torrent hashes, downloaded URLs, browsing history, usernames, or IP addresses for analytics.

## 2. Anonymous Global Install & Country Counter (Opt-Out Anytime)
To help Cyberoly understand how many users run HyperFlux around the world (by country and version) and keep HyperFlux free:
- Once per day, if enabled (default: ON), HyperFlux sends a minimal HTTPS POST to `https://license.cyberoly.com/api/hyperflux/heartbeat` containing only:
  - A randomly generated anonymous `install_id` (not tied to your name, email, or hardware serial).
  - The HyperFlux version number (e.g., `2.0.0`).
  - General OS label (e.g., `windows-11`).
- **Country only at edge:** Cloudflare determines only the 2-letter country code (`request.cf.country`) during the request; your IP address is **never logged or stored** for HyperFlux.
- **How to disable:** Uncheck **"Share anonymous version & country count"** in **Settings → General** at any time.

## 3. Other Network Requests
- **Auto-Update Check:** Performs a read-only HTTPS GET to `https://license.cyberoly.com/api/hyperflux/version.json` on startup and every 6 hours (can be turned off in **Settings → General**). It **never** silently installs executables.
- **Optional Future Sponsor Banner:** HyperFlux's backend includes a disabled-by-default banner endpoint (`https://license.cyberoly.com/api/hyperflux/banner.json`) that may be used in the future to display non-intrusive announcements or sponsor notices to keep the app free.
- **BitTorrent, Cyberoly Home, Lyrics (LRCLIB), Subtitles, AirBeam & Cast:** Operate only when you open or trigger those features.

## 4. Redacted Diagnostics
The **Copy Redacted Diagnostics** action strips pairing tokens, proxy passwords, anonymous `install_id`, URL credentials, and Windows usernames before copying to your clipboard.

## 5. Contact
For privacy questions, visit [https://cyberoly.com](https://cyberoly.com).
