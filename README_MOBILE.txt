MRP LABEL STUDIO PRO - MOBILE KIT v4.0
======================================
Turns your web app into an installable phone app (Android + iPhone). No Play Store needed.

FILES
-----
index.html, config.js, manifest.webmanifest, sw.js, .nojekyll, icons/  (upload ALL)

STEP 1 - Put your URL in config.js
-----------------------------------
Open config.js and set:
  APP_URL    = your Apps Script Web app URL (ends with /exec)
  APP_NAME   = your brand / app name
  THEME_COLOR, ACCENT = your colours
  MODE       = "frame" (recommended) or "redirect"
To use your own logo: replace icons/icon-192.png, icon-512.png, maskable-512.png
(same names, same sizes). Also edit "name" / "short_name" in manifest.webmanifest.

STEP 2 - Upload to GitHub
-------------------------
1. github.com > New repository (e.g. "label-studio"). Public is needed for free Pages.
   (The repo only holds this launcher - no data, no passwords.)
2. Add file > Upload files > drag ALL files and the icons folder > Commit.
3. Settings > Pages > Source: Deploy from a branch > main > / (root) > Save.
4. After ~1 minute your app is live at:  https://<your-username>.github.io/label-studio/

STEP 3 - Install on phones
--------------------------
Android (Chrome): open the link > menu (3 dots) > "Install app" / "Add to Home screen".
iPhone (Safari) : open the link > Share > "Add to Home Screen".
It opens full screen with your icon and splash.

OPTIONAL - Real Android APK (no Play Store)
--------------------------------------------
pwabuilder.com > paste your GitHub Pages link > Package for stores > Android > Download.
Share the APK by WhatsApp / Drive; users tap it and allow "Install unknown apps".

PRINTING FROM MOBILE
--------------------
- Print button: opens your phone's print screen -> any Wi-Fi / Mopria / AirPrint printer,
  or a Bluetooth thermal printer that has an Android print service app.
- Share button: sends the label PDF to printer apps (e.g. your printer brand's app).
  If your phone blocks sharing inside the app, the PDF downloads - open it and print/share.
- Some phones print better from the browser: tap the small round arrow (bottom-right)
  to open the app in Chrome / Safari.
- Set the label size and DPI to match the printer (Inspector > Size / Output).

UPDATES
-------
App updates happen in Apps Script (new deployment version) - phones get them automatically.
Edit config.js in GitHub only if the Web app URL changes.
