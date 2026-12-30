KASHLEAF ANDROID PROJECT — DIRECT APK INSTALLATION

This project wraps the current Kashleaf HTML app in a lightweight Android WebView app.
It preserves the existing HTML interface and uses Android's WebView storage for browser-side state.

BUILD
A GitHub Actions workflow builds the debug APK using Java 17 and Gradle 8.9.
The resulting artifact is app-debug.apk.

IMPORTANT
- The app needs internet for Supabase login/cloud sync, live currency-rate requests and remote font loading.
- No AI API is added by this Android wrapper.
- This is a debug APK for testing/direct sharing. A release APK should be signed with a private signing key before wider distribution.