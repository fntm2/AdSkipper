# AdSkipper

A small Android app that automatically taps YouTube's **Skip Ad** button for you — including the new **icon-only skip button** that has no text.

AdSkipper is not an ad blocker. It does not modify, patch, proxy, or repackage YouTube. It uses an Android `AccessibilityService` limited to the official YouTube app (`com.google.android.youtube`) to find YouTube's own skip button and tap it, exactly like a finger tap. Everything runs on-device.

![platform](https://img.shields.io/badge/platform-Android%208.0%2B-3ddc84)
![kotlin](https://img.shields.io/badge/Kotlin-2.0-7f52ff)
![permissions](https://img.shields.io/badge/permissions-none-blue)

## Features

- Skips skippable YouTube ads automatically, using YouTube's own button
- Handles the classic **"Skip Ad"** text button and the new **icon-only Next button** (forward-to-end triangle + bar) that has no text on it
- Visual icon recognition via template matching, so it works even when the button exposes no text or accessibility label
- Configurable skip delay (0–15 s, default 5 s)
- Works with English and Persian button labels, plus localized `Next` labels
- No permissions at all — no `INTERNET`, no ads, no analytics, no tracking, no data collection
- Tiny codebase: one activity, one accessibility service, one icon matcher

## How it works

The service listens for window content/state changes from YouTube only, then inspects the accessibility tree and, when an ad is suspected, the screen itself. Detection is layered:

1. **View ids** containing `skip_ad` or `ad_skip` (for example `skip_ad_button`)
2. **Text / content description** matching `Skip`, `Skip ad`, `Skip ads`, or Persian labels such as `رد کردن` / `رد شدن از تبلیغ`
3. **Gated "Next" labels and skip-style ids**: YouTube's new control is an icon button, sometimes labelled `Next`. A `Next` label (or a `skip_next` / `skip_button` style view id) is only treated as a skip button while an ad cue is present (`Ad`, `Sponsored`, `Fewer interruptions`, etc.) or an ad session is active — so regular "Next video" controls are never clicked.
4. **Visual icon recognition** (Android 11+): while an ad is suspected, the service takes a screenshot through the accessibility API and template-matches the skip icon from `assets/skip_icon_template.png` at multiple positions and scales. This layer needs no text at all.

Click behavior:

- The delay counts from the moment the ad is first detected; if the button appears after the delay already passed, it is tapped immediately.
- A visual match must be seen **twice in a row at the same spot** (~0.5 s apart), sit on a dark pill background, and exceed the correlation threshold before anything is tapped. This prevents one-frame false positives.
- `performAction(ACTION_CLICK)` is tried first, then the nearest clickable parent. Otherwise a tap gesture is dispatched at the button's screen coordinates.
- A ~2 s cooldown prevents duplicate taps, and pending clicks are cancelled when the button disappears.

## Requirements

- Android 8.0 (API 26) or newer on the phone
- Android 11 (API 30) or newer for visual icon recognition; older versions fall back to view-id/text detection
- Official YouTube app installed
- To build: JDK 17 or 21, Android SDK Platform 34, Build-Tools 34.0.0

## Build

From the project root:

```bash
./gradlew assembleDebug
```

On Windows:

```powershell
.\gradlew.bat assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

`local.properties` is not committed (it contains your SDK path). Android Studio creates it automatically; for command-line builds create it yourself:

```properties
sdk.dir=C\:\\Users\\<you>\\AppData\\Local\\Android\\Sdk
```

## Install

With a connected device and USB debugging enabled:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Or copy `app-debug.apk` to the phone and open it with a file manager.

## Set up on the phone

1. Open **AdSkipper** and tap **Open accessibility settings**.
2. Go to **Downloaded apps** (or **Installed services**) and select **AdSkipper**.
3. Turn the service **on** and confirm the system warning.
4. On Android 13+, if the toggle is greyed out, see below.
5. Set AdSkipper's battery usage to **Unrestricted** (Settings > Apps > AdSkipper > Battery) so Android does not stop the service.

### Android 13 and newer: Allow restricted settings

Sideloaded apps are blocked from enabling accessibility services until restricted settings are allowed:

1. Open **Settings > Apps > AdSkipper** (or long-press the app icon > App info).
2. Open the three-dot menu in the top-right corner.
3. Tap **Allow restricted settings** and confirm.
4. Return to **Settings > Accessibility > Downloaded apps > AdSkipper** and enable the service.

Menu names vary slightly by manufacturer (Samsung, Xiaomi, etc.).

### Updating from an older version

After installing a new APK, toggle AdSkipper **off and on again** in accessibility settings so the system reloads its service config (screenshot and gesture capabilities).

## Usage

- The main screen shows whether the service is currently enabled.
- Use the **Skip delay** slider to choose how long AdSkipper waits after detecting an ad (default 5 s, range 0–15 s). The value is saved automatically.
- Open YouTube and play a video with a skippable ad. AdSkipper taps the skip / Next icon for you.

### Verify with logcat

```bash
adb logcat -s AdSkipper
```

Useful lines:

- `Skip icon sighting #1 ...` / `Skip icon sighting #2 ...` — visual detection progress
- `Clicking skip node ...` — view-based detection (includes view id, text, description, bounds)
- `Skip button clicked` — a tap was dispatched

## Privacy

- The app declares **no permissions at all**, including no `INTERNET` permission.
- The accessibility service is restricted to `com.google.android.youtube` in `accessibility_service_config.xml`.
- Screenshots are captured only while YouTube is showing an ad cue, are processed locally in memory, and are never stored or transmitted.
- The only persisted data is the delay setting in local `SharedPreferences`.

## Project structure

```
app/src/main/
  AndroidManifest.xml
  assets/
    skip_icon_template.png        # icon-only skip button template
  java/com/adskipper/app/
    MainActivity.kt               # status, delay slider, settings shortcuts
    AdSkipAccessibilityService.kt # detection + click logic
    SkipIconMatcher.kt            # screenshot template matching
  res/
    layout/activity_main.xml
    xml/accessibility_service_config.xml
    values/strings.xml
    values/colors.xml
    values/themes.xml
```

Root: Gradle Kotlin DSL (`build.gradle.kts`, `settings.gradle.kts`), Gradle wrapper 8.10, AGP 8.6.1, Kotlin 2.0.21.

## Troubleshooting

- **Service not listed / greyed out**: allow restricted settings (Android 13+) as described above, then reopen accessibility settings.
- **Updated the app but it behaves like the old version**: toggle the service off and on again to reload its capabilities.
- **Service on but nothing happens**: make sure the official YouTube app is installed, the service is enabled, and the ad is skippable. YouTube UI changes can affect detection.
- **Clicks happen too early or too late**: adjust the delay slider.
- **Visual recognition not finding the button**: check that the phone is Android 11+ and the service was toggled after updating. Screenshots are only taken while an ad cue is visible, at most about twice per second.
- **Debugging**: `adb logcat -s AdSkipper`.

## Limitations

- Unskippable ads cannot be skipped.
- YouTube changes its UI regularly; detection may need updates (especially the icon template).
- Some manufacturers aggressively restrict accessibility services or battery usage.
- The app is intended for personal, sideloaded use.

## Disclaimer

AdSkipper is not affiliated with, endorsed by, or sponsored by YouTube or Google. It does not block or remove ads; it only taps YouTube's own skip control. Use at your own risk and in accordance with YouTube's terms of service.
