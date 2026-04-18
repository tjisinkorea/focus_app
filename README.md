# Focus — Desktop App (macOS + Windows)

A native task, habit & Pomodoro tracker built with Electron.

---

## Requirements

**Node.js** must be installed.
- Download: https://nodejs.org  (choose the LTS version)

---

## Step 1 — Add your audio files

Copy your MP3s into the `src/` folder:

```
focus-app/
  src/
    index.html      ← already here
    nature.mp3      ← add this
    mantra.mp3      ← add this
```

---

## Step 2 — Install dependencies (once)

Open a terminal / command prompt in this folder and run:

```
npm install
```

Downloads Electron (~120 MB). Only needed once.

---

## Step 3 — Test immediately (optional)

```
npm start
```

Launches the app without building anything.

---

## Step 4 — Build

### Windows (.exe installer):
```
npm run build:win
```
Find **Focus Setup 3.0.0.exe** in the `dist/` folder.
Double-click to install. Creates a Start Menu shortcut and optional Desktop shortcut.

### macOS (.dmg):
```
npm run build:mac
```
Find **Focus-3.0.0.dmg** in the `dist/` folder.
Open DMG, drag Focus.app to Applications.

### Both platforms at once:
```
npm run build:both
```

---

## Troubleshooting

**Windows: SmartScreen warning ("Windows protected your PC")**
Click "More info" → "Run anyway".
This appears because the app isn't signed with a paid certificate.

**macOS: "Cannot be opened because the developer cannot be verified"**
Right-click Focus.app → Open → Open anyway.

**Audio not playing after build**
Make sure `nature.mp3` and `mantra.mp3` are inside `src/` before running the build command.

**App won't start**
Run `npm start` from terminal to see error output.
