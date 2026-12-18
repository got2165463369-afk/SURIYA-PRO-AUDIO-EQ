# SURIYA PRO AUDIO EQ — Android

Android WebView wrapper for the SURIYA PRO AUDIO EQ web app.

## Build APK
GitHub Actions builds a debug APK automatically on every push to `main`, or manually from **Actions → Build Android APK → Run workflow**.

After a successful run, download the artifact named **SURIYA_PRO_AUDIO_EQ_APK**. Extract the ZIP and install `app-debug.apk` on Android. If prompted, allow your browser/file manager to install unknown apps.

## Included
- 10-band graphic EQ
- Audio file picker and in-app playback
- Spectrum analyzer
- Tone filters, compressor, delay, master volume
- Sine / pink-noise test and presets

**Important:** Audio is processed only for playback inside this app. This APK does not equalize all Android system audio and does not control an external DSP. DSP integration requires the exact device model and protocol. Start test tones at low volume.
