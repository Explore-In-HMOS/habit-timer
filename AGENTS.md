# HabitTimer

Smart wearable (HarmonyOS watch) habit stopwatch. The home screen lists five built-in habits (Reading, Exercise, Meditation, Study, Practice); picking one opens a timer with start/pause and reset. Paused sessions are added to the habit's today and total durations, which are stored with ArkData Preferences and reset at the first launch of a new day. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) that switches between list and timer views |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`preferences`), Ability Kit, Basic Services Kit (`BusinessError`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_use_arkdata_kit` (`AppScope/app.json5`) |
| Third-party packages | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Habit list and timer view; creates the two services and polls elapsed time |
| `entry/src/main/ets/services/HabitService.ets` | Timer (`setInterval`, 1 s), start/pause/reset, daily reset, callbacks to the UI |
| `entry/src/main/ets/services/PreferencesService.ets` | Wrapper over `preferences.getPreferences` (`habit_timer_prefs`); objects stored as JSON strings |
| `entry/src/main/ets/models/HabitModel.ets` | `Habit`, `TimerState`, `StorageKeys`, `DEFAULT_HABITS` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |

## How the timer works

- Elapsed time is derived from `Date.now() - startTime`; the interval only refreshes the UI.
- Durations are written to the habit only on pause. The 10-second "auto-save" in `HabitService` only logs, so a session that is never paused is lost.
- A running timer is never restored after restart (`init` forces `isRunning: false`), and the timer stops when the app goes to the background.
- Habits are fixed in `DEFAULT_HABITS`; there is no UI to add or edit them. Changing the list does not affect devices that already stored `habits`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Runs on a watch or the emulator; no sensors are used. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Clear the timer interval (`HabitService.destroy`) when the page goes away.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
