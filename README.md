# TrueBubble

<p align="center">
  <img src="LOGO.png" width="180" alt="TrueBubble icon" />
</p>

<p align="center">
  <strong>TrueBubble</strong> is a free, ad-free spirit level app for Android - precise, clean, and built with passion.
</p>

<p align="center">
  <a href="https://spotrobotics.app/truebubble/">Presentation page</a>
</p>

<table align="center">
  <tr>
    <td><img src="screenshots/1.jpg" width="140" alt="TrueBubble screenshot 1" /></td>
    <td><img src="screenshots/2.jpg" width="140" alt="TrueBubble screenshot 2" /></td>
    <td><img src="screenshots/3.jpg" width="140" alt="TrueBubble screenshot 3" /></td>
    <td><img src="screenshots/4.jpg" width="140" alt="TrueBubble screenshot 4" /></td>
    <td><img src="screenshots/5.jpg" width="140" alt="TrueBubble screenshot 5" /></td>
  </tr>
</table>

## Features

- **Two level modes**
  - Linear level (Poziomica) — dual-axis horizontal and vertical vials with real-time pitch & roll readout
  - Bullseye level (Libella) — circular 2D level for simultaneous pitch and roll
- **Bubble customization** — 9 bubble colors including metallic gold and silver
- **High-contrast mode** — improved bubble visibility
- **Sensor calibration**
  - Auto calibration (50-sample average against a reference level)
  - Manual calibration — fine-tune Pitch and Roll offset in 0.01° steps or by direct input
- **Position lock** — remember a reference angle and compare in real time
- **Level feedback** — optional sound and vibration signal when 0° is reached
- **Dark / Light theme**
- **10 languages** — Polski, English, Español, Deutsch, Français, Português (BR), العربية, Русский, Bahasa Indonesia, 日本語
- No ads, no tracking, no internet permissions

## Download

TrueBubble is currently in **closed testing** on Google Play, so the install link only works for testers. It takes two clicks to get in:

1. **[Join the tester group](https://groups.google.com/g/truebubble)** - sign in with the same Google account you use on the Play Store, then hit "Join group".
2. **[Open the Play Store testing link](https://play.google.com/apps/testing/app.spotrobotics.truebubble)** on your phone - once you're a member, Google Play unlocks the install button for you automatically.

That's it - after the first install, TrueBubble updates itself through Google Play like any other app.

## Requirements

- Android 8.0 (API 26) or higher
- Accelerometer / gravity sensor

## Build

```bash
git clone https://github.com/moskil2/TrueBubble.git
cd TrueBubble
./gradlew assembleDebug
```

Output APK: `app/build/outputs/apk/debug/app-debug.apk`

## Changelog

### v0.2.7
- Version numbering changed to X.Y.Z (previous release 0.26 = 0.2.6)
- New sensor selection in Settings: Default (accelerometer + gyroscope + compass), No compass (accelerometer + gyroscope), Gravity, Accelerometer only - each with a short description; only sensors present on the device are listed, unavailable ones fall back to Default
- "No compass" mode avoids reading shifts caused by nearby metal or magnets
- Gravity and Accelerometer modes use the same angle convention as Default (legacy accelerometer fallback had an inverted pitch sign)
- Settings screen redesigned: sections grouped in cards with accent headers
- Menu redesigned: app card, Rate app + Check for updates, Version + Build, Website + GitHub links, expandable info tiles
- "Android compatibility" tile removed from Menu
- New texts translated into all 10 languages

### v0.22 - v0.26
- Application ID changed to `app.spotrobotics.truebubble` (Google Play release)
- Menu: Terms of service, Contact form, Rate app, version and build date
- Motion sensor paused while the app is in the background (saves battery)
- Status bar and navigation bar icons follow the theme selected in Settings
- Main screen scrolls on small screens; mini vials keep a fixed size
- Smaller app size (fixed R8/ProGuard rules, library resources limited to the 10 app languages)
- New texts translated into all 10 languages

### v0.21
- Marker lines (zero-position marks) drawn on top of bubble in both linear and bullseye modes — matches real-world vial appearance
- Manual calibration: fixed text field input (minus sign, comma, backspace now work correctly)
- Calibration button renamed to "Start auto calibration" in all languages
- "Manual Correction" section renamed to "Manual Calibration" in all languages with updated description
- Section label font size increased in calibration screen
- Mini vials in calibration enlarged, live angle readout font increased
- Minus button in manual calibration highlighted green (same as plus button)
- Gold / Silver bubble color now correctly applied in all mini vials (Libella mode and Calibration screen)

### v0.20
- Mini vials enlarged in manual calibration; live angle readout font size increased
- Section labels in calibration screen enlarged
- Minus button in manual calibration highlighted green
- Gold/Silver bubble color fixed in Libella mini vials and Calibration screen

### v0.19
- Libella (bullseye) mode: marker lines now drawn on top of bubble
- Linear level: marker lines now drawn on top of bubble
- Mini vials in Libella mode: marker lines on top
- Manual calibration text input fixed (flag-based editing prevents sensor overwrite)
- "Start auto calibration" button label updated across all 10 languages

### v0.18
- Manual calibration section renamed from "Manual Correction" to "Manual Calibration" in all languages
- Updated calibration description text in all languages
- Bubble color gold/silver fixed in Calibration screen mini vials
- isMetallicBubble state added to CalibrationViewModel

### v0.17
- Mini vials enlarged in calibration (vertical: 18×40 → 24×54 dp, horizontal: 48×18 → 62×24 dp)
- Live angle readout font: 14sp → 18sp
- Section label font: 11sp → 13sp
- Minus button green highlight in manual calibration

### v0.16
- Libella mode mini vials: isMetallic parameter added (gold/silver bubble fix)
- CalibrationScreen: isMetallic passed through OffsetAdjustRow to mini vials

### v0.15
- Gold and Silver metallic bubble styles added
- Bubble color selector expanded to 9 options
- Metallic rendering for all vial types

### v0.11
- Initial release
- Linear level + Bullseye level modes
- Auto calibration
- Manual offset correction
- 10 language support
- Dark/Light theme

## Privacy

TrueBubble does not collect any personal data. All data (calibration, settings) is stored locally on your device only. No internet connection is required or used.

## License

© TrueBubble — All rights reserved.
