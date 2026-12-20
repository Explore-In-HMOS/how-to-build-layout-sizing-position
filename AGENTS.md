# How To Build Layout Sizing Position

HarmonyOS smart watch codelab: a layout calibration screen for round displays that walks through 8 ArkUI layout modules (Size, Sizing, MarginType, BottomOffset, Position, Offset, Location, Safe Area). A test component reacts to sliders in a bottom panel, a Canvas overlay draws the round bezel and bounding boxes, and a status dot reports whether the component is clipped by the circle. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; shared `@Observed LayoutState` through `@Provide`/`@Consume` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkUI (components, `CanvasRenderingContext2D`), Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.VIBRATE` (declared; no vibrator call in the code) |
| Tested on | Huawei Watch 4 and Watch 5 series (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `struct CalibrationPage` (the README calls the file `CalibrationPage.ets`): 230 px round stage, gesture layers, panel toggle |
| `entry/src/main/ets/model/LayoutState.ets` | All module values, `currentModule` (1 to 8, starts at 3), clip status |
| `entry/src/main/ets/components/TestComponent.ets` | The test box, one layout attribute set per module |
| `entry/src/main/ets/components/BottomPanel.ets` | Sliders and margin-type buttons per module, hint text |
| `entry/src/main/ets/components/DebugOverlay.ets` | Canvas bezel circle, dashed guides, safe-area ring for module 8 |
| `entry/src/main/ets/components/TopBar.ets` | Module name, `n/8`, clip status dot |
| `entry/src/main/ets/utils/GeometryUtils.ets` | `checkClipping`, `getSafeAreaPadding`, `clampToScreen` |

## Interaction

- Vertical swipe (more than 40 px) on the stage: up for the previous module, down for the next.
- Tap toggles the bottom panel; with it hidden a gear icon brings it back.
- Long press (1.5 s) resets to defaults and module 1.
- The three gesture layers are full-size transparent `Column`s with `HitTestMode.Transparent`; keep that mode or lower layers stop receiving events.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a round watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
