# Sub Tracker (Android APK)

## 1. Build the APK (free, no installs)
1. Make a free GitHub account and a new private repo.
2. Upload everything in this folder (keep the .github and keystore folders).
3. Open the Actions tab, pick "Build APK", press Run workflow.
4. When it finishes (about 5 minutes), open the run and download "sub-tracker-apk".
5. Unzip it, send app-debug.apk to your phone and install it (allow "install unknown apps").

## 2. Turn on Gmail scanning (Google Cloud, free)
1. console.cloud.google.com: create a project.
2. APIs & Services > Library: enable "Gmail API".
3. OAuth consent screen: User type External. Add the scope .../auth/gmail.readonly.
   Under Test users, add your own Gmail address (and up to 99 others).
4. Credentials > Create credentials > OAuth client ID:
   - Type Android. Package name: com.subtracker.app
     SHA-1: 7D:F4:D7:82:D8:CD:45:87:4E:96:66:C5:B8:5C:80:FB:BA:42:FD:D5
   - Type Web application (no redirect needed). Copy its Client ID.
5. Open www/index.html, replace PASTE_WEB_CLIENT_ID with that Web client ID, commit, and rebuild.

Expect a "Google hasn't verified this app" screen while it is in testing. Tap Advanced to continue.
Supabase is not needed: everything stays on the phone.
