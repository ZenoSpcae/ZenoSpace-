# Privacy Policy — ZenoSpace

Last updated: December 21, 2026

ZenoSpace (`com.gamesboost`) is a non-root Android gaming utility developed independently. We do not operate a personal data server and do not sell, rent, or trade user data.

## Data Processed Locally on Your Device
- Installed app/game package names to display your game carousel and apply manual settings you select.
- Device metrics (CPU/battery temperature, RAM usage, FPS, display resolution, refresh rate) shown inside the local overlay.
- App preferences (theme, UI Lite, sidebar layout, and local lyric timing cache) stored in Android `SharedPreferences`.

## Permissions & Features
- **Overlay (`SYSTEM_ALERT_WINDOW`)**: Displays the floating sidebar and Dynamic Island capsule over games.
- **Notification Access (optional)**: Reads currently playing Spotify track metadata (title, artist, playback state) solely to display lyrics and playback controls inside the local Dynamic Island. No notifications are uploaded.
- **Audio Output Analysis (optional)**: Uses Android `Visualizer` on audio output solely to align Spotify lyrics in real time. ZenoSpace does not record microphone audio and does not upload audio.
- **Screen Recording (`MediaProjection`, optional)**: Requires Android system consent every time you start recording. Recorded videos are saved strictly to local storage (`ZenoSpace/screenrecorder/` or `Movies/ZenoSpace/screenrecorder/`).
- **Shizuku (optional)**: Used only when you explicitly tap manual boost, refresh rate, or resolution controls.
- **AI Copilot (optional)**: Offline mode runs locally on your device. If you voluntarily enter your own Gemini API key, prompts you submit are sent directly to Google's Gemini API using your key.

## Third-Party Services
ZenoSpace checks for app updates from GitHub Releases (`github.com/ZenoSpcae/ZenoSpace-`). Third-party services you choose to use (such as Spotify or Google Gemini via your own API key) are governed by their own privacy policies.

## Children's Privacy
ZenoSpace is a general utility app and does not knowingly collect personal information from children.

## Contact
For questions or issues regarding this Privacy Policy, please open an issue at:
https://github.com/ZenoSpcae/ZenoSpace-/issues
