BILL TRACKER - Android project
==============================

Build the APK
1. Install Android Studio (free): https://developer.android.com/studio
2. Unzip this folder, then in Android Studio choose File > Open and select
   the BillTracker folder. Wait for "Gradle sync" to finish (needs internet
   the first time).
3. Menu: Build > Build Bundle(s) / APK(s) > Build APK(s).
4. When it finishes, click "locate" in the popup. The file is:
   app/build/outputs/apk/debug/app-debug.apk
5. Copy the APK to your phone and open it. If asked, allow installs from
   this source.

Notes
- The app is your bill.html page inside a WebView (app/src/main/assets/bill.html).
  To change the page, edit that file and build again.
- Entries save automatically inside the app.
- Export saves a .json backup to your Downloads folder. Import opens the
  file picker.
- Needs Android 10 or newer (minSdk 29).
- Uninstalling the app deletes its saved entries, so Export first.
