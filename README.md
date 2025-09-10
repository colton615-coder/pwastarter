# Colt iOS PWA (No Xcode)

An installable, offline-first Progressive Web App you can deploy on **GitHub Pages** and add to your iPhone Home Screen. No Xcode, no App Store — just Safari + GitHub.

## ✅ Features
- Bottom tab bar (Home, Budget, Tasks, Stats, Settings)
- Offline support via Service Worker (pre-caches app shell)
- Local persistence via IndexedDB
- Quick expense entry + monthly chart (no external libs)
- Data export/import (JSON)
- iOS PWA meta (full-screen, status bar, touch icon, safe-area)

## 🚀 One-time Deploy (GitHub Pages)
1. Create a repo (e.g., `ios-pwa-starter-colt`) and upload these files.
2. In repo **Settings → Pages**: Source = `main` branch, root folder `/`.
3. Open the published URL in **Safari** on your iPhone.
4. Tap **Share → Add to Home Screen**.
5. Launch from the Home Screen for full-screen PWA mode.

## 📲 iOS Tips
- To enable web push (iOS 16.4+), you must accept notifications after installing to Home Screen.
- Storage is device-local. Export JSON regularly in **Settings** to back up.

## 🛠 Local Edits (optional)
- Edit UI colors in `styles.css`.
- Change app name in `index.html` `<title>` and `manifest.webmanifest`.
- Bump `CACHE` version in `sw.js` when you update assets to force refresh.

## 🔒 Privacy
All data stays on-device. No trackers, no analytics, no servers.

---

Built for **Colt**. If you need a more advanced module (charts, budgets, reminders), we can evolve this without breaking your data.