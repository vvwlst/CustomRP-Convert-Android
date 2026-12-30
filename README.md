<div align="center">

# 🎮 CustomRP for Android

**Custom Discord Rich Presence, right from your phone.**

![Version](https://img.shields.io/badge/version-1.6-5865F2?style=for-the-badge)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-%2B%20C%2B%2B-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

*Unofficial Android conversion of [CustomRP](https://www.customrp.xyz/) · Built for fun*

</div>

---

## ✨ Features

- 🔐 No account token, uses the official Discord Social SDK
- 📝 Activity type, name, details, state, URLs and party size
- ⏱️ Timer modes, including a custom time
- 🖼️ Large and small images
- 🔘 Up to 2 buttons
- 💾 `.crp` presets
- 🔁 Auto-connect and periodic resend
- 📱 32-bit and 64-bit support, dark mode on Android 10+

## 🚀 Setup

1. Create an app in the [Discord Developer Portal](https://discord.com/developers/applications) and copy the Application ID.
2. Install the APK on a phone where Discord is logged in.
3. Enter the Application ID, fill in your presence, then tap **Hubungkan / Update**.
4. Set battery usage to **Unrestricted** for CustomRP and Discord.

> The app interface is in Indonesian.

## 📜 Changelog

### 1.6 (current)
- Version number bumped to 1.6

### Later changes
- Added a **No Timer** option
- Added a separate purple ▶ icon image to imitate the Streaming look
- Streaming type was added, rejected by Discord, then removed

### Stability update (still numbered 1.0)
- Wake lock and battery optimization exemption request
- Status resent every 30 seconds and when the network returns
- Persistent notification and new app icon

### Build adjustments
- 32-bit and 64-bit support, Android 8 and up
- Built with GitHub Actions, fixed the `build.ninja` error

### Initial conversion (1.0)
- Rebuilt the Windows (C#) app for Android with Kotlin and C++

## ⚠️ Limitations

- No real Streaming status or purple icon on the profile picture
- Discord may still show a timer even with **No Timer**
- Friends cannot see the status while the phone is offline
- The system may still kill the app
- Not included: start on boot, multi-language, asset list, pipe selection, update checker, analytics

## ❤️ Credits

- Original app: [CustomRP](https://www.customrp.xyz/) by **maximmax42** (MIT License)
- Android conversion by **Whatevrrr**

<div align="center">

**Thanks to CustomRP ♥️**

</div>
