# Bill Tracker

A single-file bill page: daily income/outcome entries with a summary table
(day, week, month, 6 months, year). Entries save automatically in the browser.
Export/Import keeps a JSON backup.

## Use it online (GitHub Pages)
1. Repo **Settings > Pages**.
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
3. After a minute the page is live at `https://<your-username>.github.io/<repo-name>/`.

## Get an APK (GitHub Actions)
1. Open the **Actions** tab and enable workflows if asked.
2. Choose **Build APK > Run workflow**.
3. When it finishes, open the run and download **bill-tracker-apk** under Artifacts.
4. Unzip it and install `app-debug.apk` on your phone.

The workflow also runs whenever `index.html` or `android/` changes.

## Files
- `index.html` - the app (edit this to change the page)
- `android/` - Android Studio project that wraps the page
- `.github/workflows/build-apk.yml` - builds the APK
