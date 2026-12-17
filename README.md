# 📝 Noted. Todo & Notes PWA

**A fast, installable, offline-first notes and to-do app built with plain HTML, CSS and JavaScript.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8?logo=pwa&logoColor=white)

Built for the Mobile Application Development (MAD) lab, experiment 10: turn a web app into a **Progressive Web App**.

## Features

- Capture a note in one line and file it under **Personal**, **Work** or **Ideas**
- Mark notes done, delete them, and filter by **All / Active / Done**
- Live counter of completed notes and today's date in the header
- **Installable** on Android, desktop Chrome and Edge (Web App Manifest, standalone display)
- **Works offline**: the app shell is cached by a service worker
- Notes persist in `localStorage`; nothing leaves the device
- User input is HTML-escaped before rendering

## Architecture

```mermaid
flowchart LR
    U[User] --> UI[index.html + css/style.css]
    UI --> APP[js/app.js<br/>state · render · filters]
    APP <--> LS[(localStorage<br/>noted.notes.v1)]
    APP -->|register| SW[service-worker.js]
    SW <--> C[(Cache Storage<br/>noted-shell-v1)]
    SW <--> NET[Network]
    MF[manifest.json + icons] --> UI
```

## Workflow

```mermaid
flowchart TD
    A[Open app] --> B{Service worker installed?}
    B -- no --> C[install: pre-cache app shell]
    C --> D[activate: delete old caches]
    B -- yes --> E[Load notes from localStorage]
    D --> E
    E --> F[Render filtered list]
    F --> G[Add / toggle / delete note]
    G --> H[Save to localStorage]
    H --> F
```

## Algorithms and techniques

| Technique | Where |
|---|---|
| **Cache-first** strategy with runtime caching for static assets | `service-worker.js` (fetch handler) |
| **Network-first with offline fallback** to the cached `index.html` for page navigations | `service-worker.js` |
| **Cache versioning**: old caches deleted on `activate` | `service-worker.js` |
| Array **filter** by status and JSON serialisation for persistence | `js/app.js` |
| HTML **escaping** of user text to prevent XSS | `escapeHtml()` in `js/app.js` |

## Tech stack

| Layer | Technology |
|---|---|
| UI | HTML5, CSS3, Inter font |
| Logic | Vanilla JavaScript (ES6) |
| Offline | Service Worker API, Cache Storage API |
| Install | Web App Manifest, SVG icons |
| Storage | `localStorage` |

## Run locally

Service workers need `http://localhost` or HTTPS, so serve the folder rather than opening the file:

```bash
python -m http.server 8080
```

Open http://localhost:8080, then use the browser's **Install** button to add it as an app.

## Project structure

```
index.html          app shell
css/style.css       styles
js/app.js           notes state, rendering, filters, SW registration
service-worker.js   offline caching
manifest.json       PWA manifest
icons/              192 px and 512 px app icons
```
