INDIA OPEN WORLD – AYODHYA
Android APK build project (mobile-friendly workflow)

WHAT THIS IS
- The existing HTML/Three.js game prototype packaged as a Capacitor Android app.
- Includes the game logo artwork when available.
- This ZIP is an Android project source package, NOT an APK yet.

BUILD THE APK USING ONLY YOUR ANDROID PHONE
1. Extract this ZIP using ZArchiver.
2. Create/sign in to a GitHub account and create a NEW repository.
3. On GitHub in Chrome, open the new repository and upload the CONTENTS of this folder
   (including the hidden .github folder and its workflows/build-apk.yml file).
   If the GitHub mobile page hides the upload option, enable Chrome's "Desktop site".
4. Open the repository's Actions tab.
5. If asked, enable GitHub Actions. Select "Build Android APK" and tap "Run workflow".
   A push to the main branch also starts the workflow automatically.
6. Wait for the workflow to finish successfully. Open that completed run.
7. Under Artifacts, download "India-Open-World-Ayodhya-APK.zip".
8. Extract the artifact ZIP; install app-debug.apk on your Android phone.
   Android may ask you to allow installation from the browser/file manager you used.

IMPORTANT
- A successful build produces a DEBUG APK for testing, not a Play Store release.
- The game currently loads Three.js from a CDN, so an internet connection is needed
  while playing. This is still an early prototype, not a finished open-world game.
- Never share your GitHub password or account recovery codes.
