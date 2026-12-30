# TrafficPilot AI V6.0.0 — Android Automation Starter

এটি AutoPilot-ধাঁচের নিরাপদ Android Automation MVP source project।

## অন্তর্ভুক্ত
- Home dashboard এবং automation task list
- New Automation form (URL + optional keyword)
- Browser screen (WebView): Open / Scroll / Read
- Website monitor: HTTP status ও keyword উপস্থিতি পরীক্ষা
- WorkManager দিয়ে periodic monitoring schedule
- Run history / result status
- VPN & proxy settings screen (provider/system settings hand-off)

## গুরুত্বপূর্ণ
এটি source project, APK নয়। Android Studio-তে build করতে হবে।
VPN UI কোনো VPN সার্ভার সরবরাহ করে না। বাস্তব VPN-এর জন্য অনুমোদিত provider-এর Android SDK / WireGuard tunnel profile এবং তাদের integration দরকার। এই starter কেবল Android VPN settings খুলতে পারে; নিজে tunnel তৈরি করে না।
Proxy screen-ও configuration guidance মাত্র; proxy routing implement করে না।
Browser automation-এ ইচ্ছাকৃতভাবে ad-click, artificial traffic, identity spoofing, CAPTCHA bypass বা IP rotation নেই। Monitoring কেবল আপনার নিজের/অনুমোদিত সাইটে ব্যবহার করুন।

## Build
1. Android Studio-তে এই ফোল্ডার Open করুন।
2. Gradle Sync করুন (JDK 17)।
3. Android 8.0+ ডিভাইসে Run করুন।
4. `New Automation` থেকে নিজের/অনুমোদিত ওয়েবসাইটের URL দিন।
5. `Run once` বা `Schedule` ব্যবহার করুন।
6. `Browser` ট্যাবে URL খুলে manualভাবে scroll/read করুন।

## Build APK
Android Studio > Build > Build Bundle(s) / APK(s) > Build APK(s)

## Privacy
URL এবং keyword task local SharedPreferences-এ রাখা হয়। কোনো account/password বা VPN private key এই starter-এ সংরক্ষণ করা হয় না.


## WebView Auto Download (V6.0.0 update)
- Browser screen now has Auto Scroll, Auto Read, and Auto Download toggles.
- Auto Download scans visible links with a clear "download" label and only follows HTTPS links on the same host as the starting website.
- Downloads are handed to Android DownloadManager and appear in the system Downloads notification/list.
- It does not click ad/promotional buttons, generic buttons, popups, or third-party links.
- Use only on sites you own or are authorized to access. Some sites use JavaScript buttons, POST forms, login-gated downloads, or cross-domain CDNs; those are intentionally not auto-clicked by this conservative implementation.


## Cloud APK build (Android phone only)
1. Upload/extract all project files into the root of a GitHub repository (do not upload the ZIP as one file).
2. Open the repository's Actions tab.
3. Select "Build TrafficPilot AI APK" and tap "Run workflow", or push to main.
4. Wait for the workflow to finish successfully.
5. Open the completed run and download the `TrafficPilotAI-debug-apk` artifact.
6. Extract the artifact ZIP and install `app-debug.apk` on your Android phone. Allow installs from the browser/file manager if Android asks.
