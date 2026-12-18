# Amaanah (أمانة)

A calm, minimal task and reminder app for students, with halal, non-musical alarms.
Plain HTML, CSS and JavaScript. No build step, no npm packages, no backend.

## Features
- Tasks with subject, due date and time, a checkbox, edit and delete.
- Today, Upcoming and Completed lists, with a daily progress bar.
- A per-task alarm: reminder date and time, sound, repeat (daily or weekly), snooze and dismiss.
- **My Sounds**: spoken reminders (six phrases, device voices), gentle voice, soft wind, vibration only.
- Upload your own audio, preview it, trim it with a waveform timeline, and use the clip as an alarm.
- Optional Adhan section, off by default, using recordings you add yourself.
- Subjects, light and dark themes, backup and restore, and notifications.

## Project structure
```
amaanah/
├── index.html            page markup
├── css/style.css         all styles
├── js/app.js             all app logic (tasks, alarms, sound engine, trimmer)
├── assets/icon.svg       app icon / favicon
├── assets/book.svg       logo emblem
├── manifest.webmanifest  lets the app be installed to a home screen
└── README.md
```

## Run it
Browsers only allow notifications on a secure origin, so serve the folder instead of double-clicking the file.

```bash
cd amaanah
python3 -m http.server 8080      # or: npx serve
```
Then open http://localhost:8080

## Publish on GitHub Pages
1. Push the folder contents to a GitHub repository.
2. Go to Settings > Pages, choose the `main` branch and the `/ (root)` folder.
3. Open the https address GitHub gives you. Use "Add to Home Screen" on your phone.

## Where data lives
Tasks, subjects and settings are in the browser's `localStorage` (key `amaanah.v1`).
Uploaded sounds are in IndexedDB (database `amaanah`). Both stay on the device and are per origin,
so a new address starts empty. Use Settings > Backup to move tasks (audio is not included).

## Good to know
- Alarms ring while the app is open in a tab or installed app. Web pages cannot wake when closed.
  Reliable background alarms would need a native Android or iOS wrapper.
- No Adhan, nasheed or rain recordings are bundled. Add recordings you trust under My Sounds.
- YouTube and Instagram audio cannot be extracted by a web page. Upload a file you have permission to use.
- Fonts (Amiri, Cormorant Garamond, Nunito) load from Google Fonts. Offline, fallback fonts are used.
