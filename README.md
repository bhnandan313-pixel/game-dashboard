# Chrono-Orbit â€” 60 Seconds to Impact

Browser arcade game (`game-dashboard`) built as a single HTML/JS page, also packaged for Android with Capacitor.

## âœ¨ Features

- Self-contained game in `index.html` â€” just open and play
- Capacitor setup (`capacitor.config.json`) to wrap it as an Android app

## ðŸ› ï¸ Tech Stack

- Vanilla HTML / CSS / JavaScript
- Capacitor (Android wrapper)

## ðŸš€ Setup Guide

### Play in the browser (no build step)

```powershell
git clone https://github.com/bhnandan313-pixel/game-dashboard.git
cd game-dashboard
start index.html
```

Or serve it locally:

```powershell
npx serve .
# or
python -m http.server 8000
```

### Android app (Capacitor)

Prerequisites: Node.js 18+ and the Android SDK (via Android Studio).

```powershell
npm install
npm run sync:web    # copies index.html into www/
npm run cap:sync    # syncs the web build into the Android project
npx cap open android
```

Then build/run from Android Studio, or generate a debug APK:

```powershell
cd android
gradlew assembleDebug
```

## ðŸ“ Project Structure

```
index.html              # The game (Chrono-Orbit)
capacitor.config.json   # Capacitor configuration
package.json            # Scripts: sync:web, cap:sync
```

---

*Made by [Nandan B H](https://github.com/bhnandan313-pixel)*
