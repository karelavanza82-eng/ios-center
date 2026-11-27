# iOS Control Center redesign

This source now defaults new installations to the iOS-inspired Control Center layout.

## Redesigned overlay
- Large media card with album artwork on the left, track title/artist, audio output, seek bar, and previous/play/next controls.
- Connectivity module with Airplane Mode, Bluetooth, Wi-Fi, Cellular, and Hotspot controls.
- Vertical brightness and media-volume sliders.
- Wide Low Power Mode and Do Not Disturb controls.
- Four-column circular quick-control rows using the system tile actions already supported by this project.
- The existing tile command callbacks, media-session callbacks, and brightness/audio APIs are retained.

## Notes
- Existing installations with a saved panel-style preference keep that preference. Select **iOS Control Center** in the panel-style setting if an older installation still uses another style.
- The source does not provide native tiles for every app-specific button visible in the supplied reference (for example Shazam and QR scanner). The redesigned bottom row uses the closest system tiles already implemented by this project rather than presenting nonfunctional buttons.
- The bundled signing keystore and hardcoded password were removed. To produce a signed release, configure GitHub Actions repository secrets named `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`. Without those secrets, Gradle produces an unsigned release APK.
- This archive has been source-edited and structurally checked. A full Android Gradle build was not run in this environment because the project archive does not include `gradlew`/the wrapper JAR and Gradle is not installed here.
