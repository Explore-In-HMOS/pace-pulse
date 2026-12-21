# Pace Pulse

Smart wearable (HarmonyOS watch) running tracker. The start page sets a distance goal (1-42 km) and a heart rate threshold (150-200 bpm); a session subscribes to the pedometer and heart rate sensors and tracks steps, estimated distance, pace and time. It vibrates at each kilometer and at the goal, and has an alert page with a Lottie heartbeat for when the heart rate passes the threshold. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder, MVVM |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor`, `vibrator`), Ability Kit, ArkUI (`ArcButton`), Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION`, `ohos.permission.VIBRATE` |
| Third-party packages | `@ohos/lottie` ^2.0.0 (root `oh-package.json5`) |
| Tested on | Huawei Watch 5 (README) |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/MainPage.ets` | Page loaded by `EntryAbility`: permission check, root `Navigation`, `routeMap` |
| `pages/StartPage.ets` | Goal and threshold sliders, starts the session |
| `pages/RunningPage.ets` | Distance, progress ring and live metrics; End button |
| `pages/HeartRateAlertPage.ets` | Lottie animation on a `Canvas`; polls the state every second and pops when it is back to `running` |
| `viewmodels/RunViewModel.ets` | `runViewModel` singleton: session state, sensor handlers, milestones, threshold logic, change callbacks |
| `services/PedometerService.ets` | Pedometer subscription; distance is steps x 0.75 m |
| `services/HeartRateService.ets` | Heart rate subscription |
| `services/VibrationService.ets` | Vibration patterns (`SHORT`, `LONG`, `FINISH`, `HR_ALERT`) |
| `services/NavigationService.ets` | Shared `NavPathStack` |
| `utils/PermissionManager.ets`, `utils/GlobalContext.ets` | Permission check and request; saved ability context |
| `components/` | `LiveMetricsComponent`, `MetricCard` |
| `entry/src/main/resources/rawfile/heartBeat.json` | Lottie animation |

## Known gaps in the code

- **Route names differ:** `RunState.currentPage` is `start`, `running` or `heartRateAlert`, and `MainPage` pushes that value as is, but `routeMap` only knows `StartPage`, `RunningPage` and `HeartRateAlertPage`. Those pushes render an empty destination.
- `MainPage` pushes a destination on every state change, so each pedometer update adds an entry to the stack.
- `checkPermissions()` does not wait for the permission dialog; on first launch the check that follows fails and the loading view stays until the app is reopened.
- `PedometerResponse.steps` is used directly as session steps. No baseline is taken at session start, although the sensor reports a running total.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` and fetches `@ohos/lottie`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a physical watch for real step and heart rate data. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Unsubscribe both sensors when a session ends (`RunViewModel.stopSession()`), and destroy the Lottie animation in `aboutToDisappear`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
