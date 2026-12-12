# iPod web app (no Mac needed)

A full-screen web app that turns the phone into an iPod: click wheel, menus, music, video, photos, podcasts, audiobooks, extras, themes and settings. It runs in Safari and installs to the Home Screen, so there is no Xcode, no Mac and no App Store.

## Put it on the phone (from Windows)
1. Upload this whole folder to any free static host that gives you an https address, for example:
   - Netlify: sign in at app.netlify.com, open "Sites" and drag the folder onto the drop area.
   - GitHub Pages: make a repository, upload the files, then Settings > Pages > deploy from the main branch.
   Only the app is hosted. Your music, photos and videos stay on the phone.
2. On the iPhone open the https address in Safari.
3. Tap Share, then "Add to Home Screen". Launch it from the new iPod icon (this is the full-screen mode the case layout expects).
4. Open it once while online. After that it works offline.

## First run
- Extras > Import: pick songs, podcasts, audiobooks, videos, photos from the Files app (multi-select works).
- Settings > Case Calibration: line the window and wheel up with the printed case. Turn on Alignment Guides to see outlines.
- Lock it to the app: Settings > Accessibility > Guided Access (triple-click Home to exit).
- Turn off Auto-Lock (Settings > Display & Brightness) if you want it to stay awake.

## Limits of a web app on iOS (honest list)
- It cannot read the iPhone Music library, only files you import into it.
- It cannot pair Bluetooth or change system volume. Use Settings > Bluetooth, then Control Centre. Inside the app, Enhanced mode has its own volume, EQ, mono and balance. Direct mode uses the iPhone volume buttons and is safer for lock-screen playback.
- No haptic ticks and no system brightness control (brightness is software dimming).
- Alarms and timers only ring while the app is open. No battery level.
- iOS may clear web storage if the app is unused for a long time. Use Backup & Restore now and then.
