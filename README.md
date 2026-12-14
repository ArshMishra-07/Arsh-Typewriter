# Vintage Typewriter Keyboard — Android IME Project

A complete Android Studio Kotlin project implementing a mechanical vintage typewriter `InputMethodService` with real `SpeechRecognizer` voice typing (English & Hindi), synthesized mechanical key acoustics, and a 5-step setup wizard.

## Option 1: Build Real APK in the Cloud (No PC / No Android Studio Needed)

1. Extract `VintageTypewriterIME-Android.zip`.
2. Create a GitHub repository and upload all extracted files (including `.github/workflows/build-apk.yml`).
3. Open the **Actions** tab in your GitHub repository and run **Build Vintage Typewriter Android APK**.
4. Download the generated `VintageTypewriterKeyboard-debug-apk` artifact (`app-debug.apk`) and install it on your Android phone.

## Option 2: Build in Android Studio

1. Open the extracted folder in **Android Studio (Ladybug or newer)**.
2. Allow Gradle sync to download AndroidX & Material dependencies.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)** (or press **Run ▶** with USB Debugging enabled).

## Enabling System-Wide on Android

1. Open the installed app and follow the 5-step Setup Wizard (`MainActivity.kt`).
2. Tap **Enable Keyboard** to toggle **Vintage Typewriter Keyboard** ON in Android System Settings.
3. Tap **Switch Keyboard** to select **Vintage Typewriter Keyboard** in the system input picker.
4. Tap **Enable Voice Typing Microphone** in Step 4 when you want live speech-to-text across Google Search, WhatsApp, Instagram, and Chrome.
