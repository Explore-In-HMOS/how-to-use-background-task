# How to run code in the background

HarmonyOS smart watch codelab for a transient background task. The single screen shows the chosen delay and an `ArcButton` "Set Timer"; it opens a custom dialog with 5 s, 15 s and 30 s choices. Picking one calls `backgroundTaskManager.requestSuspendDelay`, starts a `setTimeout` and shows a "Task Executed" toast when it fires. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, state management V2 (`@ComponentV2`, `@Local`, `@Param`) |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no `targetSdkVersion`); hvigor model 5.1.0 |
| Kits | Background Tasks Kit (`backgroundTaskManager`), ArkUI (`ArcButton`, `PromptAction` custom dialog and toast), Basic Services Kit |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_use_background_task` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Hosts `TimerView` |
| `entry/src/main/ets/views/TimerView.ets` | Status text, `ArcButton`, opens the dialog; `startTimer()` requests the suspend delay and schedules the toast |
| `entry/src/main/ets/components/CustomDialog.ets` | 5s / 15s / 30s buttons and Close; closes itself through `closeCustomDialog(id)` |

## How the background task works

- `requestSuspendDelay(reason, callback)` returns a token; the callback clears the timer when the system ends the delay.
- `startTimer()` calls `cancelSuspendDelay(token.requestId)` right after `setTimeout`, so the transient task is released before the timer fires. Move the cancel into the timeout callback if the timer must survive the app going to the background.
- Transient tasks are short (the system grants a limited delay); do not use them for long work.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
