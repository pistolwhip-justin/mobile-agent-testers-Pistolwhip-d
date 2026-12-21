# Mission: validate Ads Pistolwhip'd Phase 1 on Android

This app has no launcher activity or app screens. Its only user-facing control is the Android Quick Settings tile named **Mute Ads**. Do not report the absence of a launcher screen as a defect; navigate Android system UI to test the tile.

## Device and setup

- App package: `com.pistolwhip.ads`
- System app name: `Ads Pistolwhip'd`
- Quick Settings tile: `Mute Ads`
- Run only Android personas.
- The first installation may require adding the tile manually through Quick Settings > Edit.

## Required flow

1. Start from the Android home screen after the APK is installed.
2. Pull down Quick Settings twice and open the tile editor.
3. Find **Mute Ads**, add it to the active tile area, and return to Quick Settings.
4. With Notification access not yet granted, tap **Mute Ads**.
   - Expected: Quick Settings collapses and Android opens its Notification access special-access screen.
   - Expected: the Ads Pistolwhip'd listener is visible and can be enabled.
   - If the tap does nothing, the wrong settings screen opens, or the system throws an error, capture screenshots and report exact steps.
5. Enable Notification access for **Ads Pistolwhip'd**. Confirm any Android warning dialog. Return to Quick Settings.
6. The tile should remain inactive until the user taps it again.
7. Tap **Mute Ads** a second time.
   - Expected: tile visibly changes to active/lit state.
   - Expected: subtitle says **Enabled** on Android versions that show tile subtitles.
8. Tap it again.
   - Expected: tile visibly returns to inactive/grey state and subtitle says **Disabled**.
9. Reopen Quick Settings, leave and return to Settings, and repeat the enable/disable cycle to check state persistence.
10. If possible, revoke Notification access in Settings > Special app access > Notification access, return to Quick Settings, and confirm the tile never falsely appears active while access is missing. Tap it to confirm it routes back to the access settings page.

## Advertisement-muting behavior

The APK's detector classifies a playing media session as an advertisement when its known duration is under 61,000 ms, or any string metadata value equals `Advertisement` (case-insensitive). The app mutes the shared system media stream and restores the captured prior volume after the ad is no longer detected.

Do not claim that real advertisement muting passed unless the test setup can produce a media session with known advertisement metadata/duration and you observe actual audio mute and restoration. The emulator workflow may not have a suitable real ad source. Record this as **not exercised** rather than inferring success from tile state or screenshots.

## Evidence requirements

- Take a screenshot after each important action and inspect it before continuing.
- Record Android version, emulator/device profile, language, font scale, and theme.
- For each issue include screenshot numbers, reproduction steps, actual result, expected result, and severity.
- Distinguish confirmed behavior from model interpretation.
- Report permission handoff, tile state, and mute/restore as separate acceptance items.
- Do not create an issue solely for a speculative finding; the project maintainer reviews evidence and confirms it first.
