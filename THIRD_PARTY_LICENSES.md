# HyperFlux — Third-Party Open-Source Licenses & Credits

HyperFlux gratefully uses or interfaces with the following open-source projects. Each remains the property of its respective authors and is governed by its own license terms:

| Component | Purpose | Typical License |
| --- | --- | --- |
| **PySide6 / Qt 6** | Desktop UI, QtWebEngine, QtMultimedia | LGPLv3 / GPLv3 |
| **libtorrent (Rasterbar)** | BitTorrent engine | BSD-3-Clause |
| **NumPy** | 48-band real-time FFT audio & pitch analysis | BSD-3-Clause |
| **yt-dlp** | Web video & playlist extraction | Unlicense |
| **pychromecast** | Google Cast / Chromecast / Android TV discovery & control | MIT |
| **cryptography** | Local ECDSA P-256 HTTPS/TLS certs for AirBeam inline mic | Apache-2.0 / BSD-3-Clause |
| **qrcode** | AirBeam & Cast QR code generation | BSD-3-Clause |
| **psutil** | Network adapter & system telemetry | BSD-3-Clause |
| **mpv** *(optional external binary)* | Hardware-accelerated 4K media playback & live EQ | GPLv2+ / LGPLv2.1+ |
| **FFmpeg** *(bundled in Qt / optional external)* | Media decoding & compatibility transcoding | LGPLv2.1+ / GPLv2+ |
| **LRCLIB API** | Public synced lyrics lookup service | Community API |

> **Distribution Note:** When distributing a bundled standalone installer (e.g., PyInstaller / Microsoft Store MSIX) containing GPL-licensed components such as `mpv.exe`, include the corresponding license texts and source-offer notices in accordance with each component's license.
