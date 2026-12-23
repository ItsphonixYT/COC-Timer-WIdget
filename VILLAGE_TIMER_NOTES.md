# Village Timer — fork notes (23 Dec 2026)

Rebranded fork of **Clash Trackers** by Killersparrow1
(https://github.com/Killersparrow1/clash-Trackers), used under the MIT License.
Original `LICENSE` and copyright notice retained; see `NOTICE` for game-art/data,
ClashKing, font and library credits, plus the fork addendum.

## Changes made
- App name: **Village Timer** (EN/HI/RU `app_name`; no "Clash of Clans" in the title).
  Suggested Play Store title: "Village Timer – Upgrade Tracker".
- `applicationId`: `com.animesh.villagetimer` (namespace/package in code left
  unchanged to avoid breaking the build; applicationId is what Play Store sees).
- Launcher icon background colour changed to dark green (#14532D).
- Unofficial-fan disclaimer + fork-credit strings added (EN + Hindi):
  not affiliated with/endorsed by Supercell; Fan Content Policy link.
- Differentiating improvement: expanded Hindi localisation — navigation,
  events tab, notifications, progress/stats labels and disclaimer now in Hindi
  (the upstream Hindi file covered only ~279 of ~875 strings).
- No paid features / no in-app purchases. Future monetisation: **ads only**,
  per Supercell's Fan Content Policy. No ad SDK or ad IDs added yet.

## Build status
- **No APK/AAB produced yet.** This machine had no Java/Android SDK. Temurin
  JDK 21 + 25, Gradle 9.6.0 and Android SDK platform 37 / build-tools 37 were
  downloaded into `~/workspace/.toolchain/`, but Gradle could not download
  dependencies/toolchain through this machine's authenticated proxy
  (daemon dispatch fails with proxy system properties set; without them,
  downloads fail). XML resources validated with a parser.
- On a normal machine / Android Studio / GitHub Actions, build with:
  `./gradlew assembleDebug` (debug APK) and `./gradlew bundleRelease`
  (release AAB; unsigned until own keystore is configured).
- Project requires compileSdk/targetSdk 37, AGP 9.4.1, Kotlin 2.2.10.
- Release signing: create own keystore, keep it OUTSIDE the repo
  (`~/.android-signing/.../keystore.properties`); without it release builds unsigned.

## Remaining for Play Store (nothing published, no money spent)
1. Google Play developer account — one-time US$25, identity verification.
2. New personal account: closed test with ≥12 testers opted in ≥14 continuous
   days before production access.
3. Signed release AAB with own upload key; enrol in Play App Signing.
4. Privacy policy URL + Data safety form (app reads village export/clipboard;
   optional online data with user's own API key — declare accurately).
5. Store listing: own screenshots, description with unofficial-fan disclaimer,
   no Supercell logos/trademark in title or icon.
6. Content rating questionnaire, target-audience and ads declarations
   (declare ads once AdMob is added).
7. Consider removing/justifying sensitive permissions (accessibility
   "Clash Companion", overlay, Shizuku) — Play review scrutinises these;
   upstream has Play-Protect-safe build types that disable the companion.
8. Add AdMob (own ad unit IDs) only when ready; keep app free, no IAP.
