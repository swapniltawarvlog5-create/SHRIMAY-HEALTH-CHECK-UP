# Shrimay Medical — BP & Diabetes Android App (APK Builder)

## Mobile mein APK kaise banaye aur install karein (₹0 Free — GitHub Actions)

1. GitHub (`swapniltawarvlog5-create`) par ek naya **Public ya Private Repository** banayein (e.g., `shrimay-bp-diabetes-app`).
2. Is ZIP ko unzip karein aur andar ki saari files (`package.json`, `capacitor.config.json`, `www/`, aur `.github/` folder) repository mein upload/push kar dein.
3. GitHub repo mein **Actions** tab kholein — **"Build Shrimay BP & Diabetes APK"** workflow apne aap run hoga (ya manually **Run workflow** click karein).
4. 2–3 minute mein green tick aane ke baad workflow par click karein aur neeche **Artifacts** section se **`Shrimay-BP-Diabetes-APK`** download kar lein.
5. Download hui ZIP ko extract karein -> `app-debug.apk` ko apne mobile mein transfer (ya WhatsApp par khud ko bhej kar) install kar lein!

## Extra: Bina APK ke Turant Install (PWA)
Aap chahein to `www/index.html` ko GitHub Pages par host karke mobile Chrome mein kholein -> 3 dots menu -> **"Add to Home screen"** kar dein. App icon mobile par aa jayega!
