# ZoneTarget

Smart wearable (HarmonyOS watch) heart rate zone trainer. The home menu leads to a setup page (age, adjusted with the digital crown), a live workout page, history and settings. During a workout the app reads heart rate and pedometer sensors, maps the heart rate to five zones from `220 - age`, vibrates and plays a zone sound (`zone_1.mp3` to `zone_5.mp3`) on every zone change, and counts seconds per zone. Stopping shows a summary; workouts are saved in a relational store and can be listed, opened and sent to a phone app as JSON over Wear Engine P2P. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, main ability `HiWearMainAbility`, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor` `HEART_RATE`, `PEDOMETER`; `vibrator`), Wear Engine (`wearEngine` device and P2P clients), Media Kit (`AVPlayer`), Audio Kit, ArkData (`relationalStore`, `preferences`), ArkUI (`ArcButton`, `onDigitalCrown`) |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION` (both requested at runtime when a workout starts), `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch 5, Huawei Watch Ultimate 2 (README) |
| Bundle | `com.hmosdemos.wearable.zone_target` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/hiwearmainability/HiWearMainAbility.ets` | Initializes `rdbHelper` and `appSettings`, loads `pages/Index` |
| `entry/src/main/ets/pages/Index.ets` | Menu and route map: `Setup`, `Workout`, `Summary`, `History`, `WorkoutDetail`, `Settings` |
| `entry/src/main/ets/pages/Setup.ets` | Age with the crown, saves it, pushes `Workout` with the age as param |
| `entry/src/main/ets/pages/Workout.ets` | Permission request, sensor subscriptions, zone change cues, 1 s zone timer |
| `entry/src/main/ets/pages/Summary.ets` | Session result, saves the record, link to history |
| `entry/src/main/ets/pages/History.ets`, `WorkoutDetail.ets` | Saved workouts; detail page sends the record to the phone |
| `entry/src/main/ets/pages/Settings.ets` | Age (crown) and sound toggle |
| `entry/src/main/ets/model/ZoneCalculator.ets` | Zones at 50/60/70/80/90 % of max HR; below 50 % is rest (zone 0) |
| `entry/src/main/ets/model/WorkoutSession.ets`, `WorkoutRecord.ets` | Average and max HR, steps, `zoneSeconds[0..5]`, JSON form |
| `entry/src/main/ets/database/WorkoutRdbHelper.ets` | `ZoneTarget.db`, table `workouts` (zone seconds stored as JSON text) |
| `entry/src/main/ets/services/AudioService.ets` | Plays `rawfile/zone_<n>.mp3` with `AVPlayer` |
| `entry/src/main/ets/services/AppSettings.ets` | Preferences `zonetarget_settings`: `age` (default 30), `sound_enabled` |
| `entry/src/main/ets/services/WearEngineService.ets` | First connected device, `P2pClient.sendMessage` to the phone app |

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `TODO_BUNDLE_NAME` | `WearEngineService.ets` (`phoneBundleName`) | Package name of the phone app that receives the summary |
| `TODO_PHONE_FINGERPRINT` | `WearEngineService.ets` (`phoneFingerprint`) | Signing fingerprint of that phone app |

- There is no phone app in this repo; sending only works with a paired phone running a Wear Engine receiver, and the Wear Engine service must be approved for your developer account. Workouts and history work without it.
- Heart rate and steps need a physical watch worn on the wrist.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK 6.0.0(20)) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature; Wear Engine messaging needs a signature that matches your AppGallery Connect app.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Call `sensor.off` for both sensors and clear the timer when a workout stops; `stopWorkout` does both.
- Keep the placeholders; never commit real package names or fingerprints.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
