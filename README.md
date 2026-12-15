# TuneRoom Android Build Starter

**Design direction:** dark Spotify-inspired theme with black surfaces, charcoal room cards, and bright green accents.

This project wraps the TuneRoom web prototype in a native Android shell using Capacitor. It is designed so the source can be prepared from an Android phone and the APK can be built by GitHub Actions in the cloud.

## Current status
- Includes room UI, room-code flow, chat, Spotify embed selection, and Quick Guess game.
- Firebase values in `www/index.html` are placeholders. Replace them with your own Firebase Web App config and enable Realtime Database before testing rooms across devices.
- Spotify mode is the option where everyone presses Play in their own embedded Spotify player. This does not synchronize audio playback.
- This is a prototype, not a production-ready public app. Before public release, add authentication and restrictive Firebase rules, validation, moderation/reporting, privacy policy, and abuse protections.

## Phone-only APK build (cloud build)
1. Create a GitHub account and a new repository at https://github.com.
2. Upload the contents of this folder to the repository, including the hidden `.github` folder.
3. In `www/index.html`, replace the placeholder Firebase settings with your own project configuration. Do not put private server credentials in client code.
4. Commit the changes.
5. In the repository, open **Actions** and allow workflows if prompted.
6. Select **Build TuneRoom Android APK** and tap **Run workflow**.
7. When it completes, open the workflow run and download the `TuneRoom-debug-apk` artifact.
8. Download the APK to your Android phone and install it. Android may ask you to permit installation from that source.

## Firebase setup
1. Open https://console.firebase.google.com/ and create a project.
2. Add a Web App and copy the web configuration.
3. Create a Realtime Database.
4. Paste the web config into the `firebaseConfig` object in `www/index.html`.
5. Configure authentication and secure database rules before inviting anyone. Never use unrestricted public read/write rules for a public app.

## Before Play Store release
A debug APK is for testing. Google Play release generally needs a signed release Android App Bundle (AAB), Play Console developer account, current target SDK compliance, privacy disclosures, and policy review. The cloud workflow here builds a debug APK only.
