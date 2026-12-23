# UPI Voice Payment Announcer (Native Android Project)

A complete, offline-first native Android application built with **Kotlin**, **Jetpack Compose**, **Material 3**, **Room**, **DataStore**, **NotificationListenerService**, **Android TextToSpeech**, and **CameraX + ML Kit Barcode Scanning**.

## Architecture

- **Presentation (`ui/`)**: Material 3 Jetpack Compose screens (`DashboardScreen`, `PaymentHistoryScreen`, `VoiceSettingsScreen`, `SupportedAppsScreen`, `QrScannerScreen`, `PermissionsSetupScreen`, `AboutPrivacyScreen`) driven by `MainViewModel` (`StateFlow`).
- **Domain / Parser (`parser/`)**:
  - `UpiNotificationParserEngine`: Modular `UpiAppParserStrategy` registry (Google Pay, PhonePe, Paytm, BHIM, Amazon Pay, WhatsApp, Banking apps, generic UPI). Strictly rejects outgoing, failed, pending, reversed, rejected, and collect-request alerts.
  - `NumberToWords`: Indian numbering system converter for natural Hindi (`पाँच सौ रुपये`) and English (`five hundred rupees`) announcements.
  - `UpiQrParser`: Safe `upi://pay` URI analyzer rejecting non-payment QR codes.
- **Services (`service/`, `receiver/`, `tts/`)**:
  - `UpiNotificationListenerService`: Legitimate listener with group-summary deduplication, trusted-app gating, Room uniqueness checks, and brief `PARTIAL_WAKE_LOCK` for screen-off announcements.
  - `AnnouncementKeeperService`: Foreground service for reliable shop-counter background operation.
  - `BootCompletedReceiver`: Requests listener rebind after reboot/update.
  - `UpiVoiceSpeaker`: Offline-preferring `TextToSpeech` engine supporting Hindi, English, Both, speed, pitch, volume, and repeat.
- **Persistence (`data/`)**: Room Database (`payment_records`, `trusted_apps`) + DataStore Preferences. Zero full raw notification text stored; `allowBackup="false"` and cloud backup excluded.

## Security & Platform Limitations

- **NO `INTERNET` permission** is declared for core payment detection, voice announcements, or local history.
- **NO `BIND_ACCESSIBILITY_SERVICE`**, **NO `READ_SMS`**, and **NO screen scraping**.
- **Bank settlement warning**: Notifications are informational only and do not prove final bank settlement.
- OEM battery managers (MIUI, ColorOS, FunTouch, One UI) may stop background listeners unless the user enables **Unrestricted Battery** / **Auto-Start** in system settings.

## Build & Install Instructions

1. Open the `android/` directory in **Android Studio Ladybug (2024.2.1+)**.
2. Allow Gradle sync to download dependencies (JDK 17, compileSdk 35, minSdk 29 / Android 10).
3. Run unit tests: `./gradlew testDebugUnitTest`
4. Build debug APK: `./gradlew assembleDebug`
5. Install on device: `adb install app/build/outputs/apk/debug/app-debug.apk`
6. On first launch, open **Permissions & Setup** to grant **Notification Access**, disable **Battery Optimization**, and download offline **Hindi/English TTS voice data**.
