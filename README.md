# SANZAR Android Releases

Official signed release APK distribution for **SANZAR** (com.sanzar.karayel).

## Latest Release: v2.3.3 (versionCode 13)
- **Download:** [sanzar-v2.3.3.apk](https://github.com/sayimarafat-git/SANZAR-Release/releases/download/v2.3.3/sanzar-v2.3.3.apk)
- **SHA-256:** d0e3a911503521e869d020ab7afa8136598179ad852c415d9968b7ca6a56d889
- **Checksum file:** [sanzar-v2.3.3.apk.sha256](./sanzar-v2.3.3.apk.sha256)
- **Manifest:** [latest.json](./latest.json)

### What's New in v2.3.3
- **Strict Unlock Study Mode**: Removed the "Pause Today" button from the Unlock Study notification shade and made the background service notification silent (IMPORTANCE_MIN) so Unlock Study is monitored and controlled strictly from Settings.
- **One-to-One Inbox Push Notifications**: Added real-time Firebase Cloud Messaging (FCM) notifications for direct Inbox messages carrying the sender name and message text (MessagingStyle), with automatic suppression when you are already viewing that conversation.
- **Deep-Link Tap**: Tapping an Inbox notification opens directly to that conversation (/chats?conv=<id>).
- **Web Desktop Notifications**: Added real-time top-centered in-app notification pill and OS desktop notifications for laptop/web users.
