# DraftView Android APK build

This project is prepared to build a debug Android APK using GitHub Actions (free for eligible public repositories and within GitHub Actions usage limits).

## Build from a phone
1. Create a GitHub repository and upload the contents of this folder (not the ZIP file itself).
2. Open the repository's **Actions** tab.
3. Select **Build DraftView Android APK** and tap **Run workflow** (or push to `main`).
4. When the workflow finishes successfully, open its run, scroll to **Artifacts**, and download `DraftView-debug-apk`.
5. Extract the downloaded artifact ZIP and install `app-debug.apk` on your Android phone. Allow installation from your browser/file manager if Android asks.

## Notes
- This produces a debug APK for personal installation, not a Play Store release.
- The app uses Capacitor to package the existing Vite build into an Android WebView.
- If the project requires a Gemini API key, configure it safely before building. Never commit a real API key to a public repository.
