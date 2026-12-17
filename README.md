# Übergabekühlschrank – Prototyp

A department-based "fridge" for work guides (Bar, Küche, Service). New staff open a guide and follow it step by step; admins write guides, attach a phone video and set a review date. Built as a test prototype for the user test of our riskiest assumption: **will experienced staff take the time to write guides, and can newcomers work from them?**

## How to run it

**On a laptop:** double-click `index.html`. It opens in your browser. Nothing to install.

**On a phone or tablet (for the user test):** the file has to be online once:
1. On github.com, open this repository → *Settings* → *Pages*.
2. Under *Branch* choose `main` and `/ (root)`, click *Save*.
3. After about a minute the app is at `https://<your-github-name>.github.io/uebergabekuehlschrank/`. Open that link on the test phone and use "Zum Home-Bildschirm" so it opens like an app.

All guides and videos are stored **only on the device that created them** (in the browser). Nothing is sent anywhere. Use the same phone/tablet for authors and followers.

## How to use it

- Top right: switch between **Mitarbeiter** (read only) and **Admin** (create, edit, delete). This is a demo switch, not real security.
- Admin → **+ Neue Anleitung** → title, department, one step per line, optional video, review date → *Speichern*.
- Guides past their review date show **⚠️ Überfällig**. Admin → *Als geprüft markieren* pushes the date 90 days forward.
- Admin view of a guide shows **"Erstellt in …"**: how long the author needed. Use this for the user test.
- After the test: Admin → home page → **Alle Daten löschen** removes every guide and video from the device.

## Changing things without coding

Open `index.html` in any text editor and look for the block marked `Settings (safe to change)` near the top of the script:
- `DEPTS` – department names and emojis
- `MAX_VIDEO_MB` – largest allowed video
- `REVIEW_DAYS` – default days until a guide must be checked

The three example guides are under `Sample data`. They are made up.

## Limits of the prototype

- No login: anyone holding the device can switch to Admin.
- No syncing: guides on one phone are not visible on another.
- Clearing the browser's site data deletes all guides.
- When `index.html` is opened directly from disk, some browsers (especially Safari) can't save videos. The app shows an error instead. Use the GitHub Pages link for the test.
- Very long videos may not fit on phones with little free storage (the app shows an error).

See [USERTEST.md](USERTEST.md) for the user-test script.
