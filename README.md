# కోన సీమ Fonts — Android app

The font page as an Android app (Android 10 or newer).
Fonts load from Google Fonts, so the phone needs internet the first time.
Saved PNGs go to **Pictures/Konaseema** in your gallery.

## Get the APK without installing anything (GitHub, free)
1. Create a new repository on github.com and upload everything in this folder
   (on the website use "Add file > Upload files" and drag the whole folder in).
   If the `.github` folder doesn't upload, open the **Actions** tab, choose
   "set up a workflow yourself", and paste in the contents of
   `.github/workflows/build-apk.yml`.
2. Open the **Actions** tab. The "Build APK" job runs by itself (about 5 minutes).
3. Open the finished run and download **KonaseemaFonts-apk** at the bottom.
   Unzip it and copy `app-debug.apk` to your phone.
4. On the phone, open the APK and allow "Install unknown apps" when asked.

## Or build on your laptop
Open this folder in Android Studio, wait for it to sync, then
**Build > Build App Bundle(s) / APK(s) > Build APK(s)**.
