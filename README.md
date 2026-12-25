# atelier-yumia-mods

A collection of mods for **Atelier Yumia: The Alchemist of Memories & the Envisioned Land** (Steam version).

## YumiaCamera

A mod that allows you to customize the camera, controls, and various visual settings through a configuration file.

The following features are available:

- **Field Camera:** Field of view (FOV), camera distance, rotation speed and acceleration, rotation target height, downward camera angle, stick dead zone, and behavior when looking upward.
- **Battle:** Camera FOV and distance, and the option to swap the Guard and Switch buttons.
- **Photo Mode:** Prevents the character from disappearing when the camera gets too close.
- **Map:** Scroll the map using the right stick, display fishing spots, keep fast travel locations visible when zoomed out, and increase the maximum zoom-out range.
- **Housing:** Move outside the designated area, hide the character, and remove restrictions on which bases can have facilities and how many can be placed.
- **Shop:** Skip dialogue after completing a trade.
- **Graphics:** Adjust the screen vignette intensity.

Configuration changes are applied immediately, even while the game is running.

The mod also fixes certain game crashes that can occur in specific situations.

### Installation

Download the latest version from the [Releases page](https://github.com/WolfHeck/atelier-yumia-mods/releases).

For a standard installation, rename the prebuilt `YumiaCamera.dll` to `dinput8.dll` and place it in the game directory (the folder containing `Atelier_Yumia.exe`), together with `YumiaCamera.ini`.

If you are using **Ultimate ASI Loader** (a mod loader that loads `.asi` files), rename `YumiaCamera.dll` to `YumiaCamera.asi` instead.

Use this second method when running the mod alongside other ASI Loader-based mods, such as AtelierYumiaFix.

For Steam Deck or Linux, add the following to the game's Steam launch options:

```text
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

The mod's status and loading information are recorded in `YumiaCamera.log` in the game directory. This log can be useful for troubleshooting, especially if a game update causes certain features to stop working.

### Configuration

Edit the values in `YumiaCamera.ini`.

For multiplier settings, `1.0` represents the game's original value. For settings that accept `0` or `1`, setting the value to `1` enables the feature.

#### Field Camera (`[Field]`)

| Setting | Default | Range | Description |
|---|---:|---:|---|
| `FovMultiplier` | 1.0 | 0.2–3.0 | Field of view multiplier. |
| `DistanceMultiplier` | 1.0 | 0.1–10.0 | Camera distance multiplier. |
| `RotationSpeedMultiplier` | 1.0 | 0.1–10.0 | Camera rotation speed multiplier. |
| `RotationAcceleration` | 0.0 | 0–5.0 | Camera acceleration while continuously rotating. At `1.0`, the maximum speed is doubled. |
| `RotationAccelerationTime` | 1.0 | 0.1–5.0 | Time in seconds required to reach maximum rotation speed. |
| `RotationInertiaTime` | 0.0 | 0–1.0 | Time in seconds the camera takes to stop after releasing the stick. |
| `TargetHeightMultiplier` | 1.0 | 0–2.0 | Camera rotation target height multiplier. Set to `0` to target the character's feet. |
| `LookDownLimitExtension` | 0 | 0–90 | Extends the maximum downward camera angle, in degrees. |
| `DisableLookUpRaise` | 0 | 0 or 1 | Prevents the character from moving out of the frame when looking upward. |
| `StickDeadZoneMultiplier` | 1.0 | 0–1.0 | Controller stick dead zone multiplier. Lower values make the camera respond to smaller stick movements. |

#### Battle (`[Battle]`)

| Setting | Default | Range | Description |
|---|---:|---:|---|
| `FovMultiplier` | 1.0 | 0.2–3.0 | Battle camera field of view multiplier. |
| `DistanceMultiplier` | 1.0 | 0.1–10.0 | Battle camera distance multiplier. Higher values may cause the camera to clip through walls during special move animations. |
| `SwapGuardAndSwitch` | 0 | 0 or 1 | Swaps the controller's Guard (LT) and Switch (RT) buttons. |

**Note:** If you use the FOV setting from AtelierYumiaFix at the same time, the effects will stack. Set the FOV multiplier in one of the mods to `1.0` to avoid this.

#### Photo Mode (`[PhotoMode]`)

| Setting | Default | Range | Description |
|---|---:|---:|---|
| `KeepCharacterVisible` | 0 | 0 or 1 | Prevents the character from disappearing when the camera gets too close. |

#### Map (`[Map]`)

| Setting | Default | Range | Description |
|---|---:|---:|---|
| `RightStickScrollSpeed` | 0.0 | 0–5.0 | Map scrolling speed when using the right stick. Set to `0` to disable. |
| `ShowFishingSpots` | 0 | 0 or 1 | Displays fishing spots on the map. Reopen the map for the change to take effect. |
| `KeepFastTravelVisible` | 0 | 0 or 1 | Keeps fast travel locations visible when zooming out on the map. |
| `ZoomOutMultiplier` | 1.0 | 1.0–10.0 | Allows the map to zoom out further. A value of `2.0` doubles the zoom-out range. The limit is reached when the entire map fits on screen. |

#### Housing (`[Housing]`)

| Setting | Default | Range | Description |
|---|---:|---:|---|
| `MoveOutsideArea` | 0 | 0 or 1 | Allows you to move outside the designated area while in Housing Mode. |
| `HideCharacter` | 0 | 0 or 1 | Hides the character while in Housing Mode. |
| `IgnoreBaseType` | 0 | 0 or 1 | Allows facilities such as greenhouses and storage units to be placed at any base, with no placement limit. |

#### Shop (`[Shop]`)

| Setting | Default | Range | Description |
|---|---:|---:|---|
| `SkipTradeTalk` | 0 | 0 or 1 | Allows dialogue after a trade to be skipped using the confirm button. |

#### Graphics (`[Graphics]`)

| Setting | Default | Range | Description |
|---|---:|---:|---|
| `VignetteStrength` | 1.0 | 0–2.0 | Vignette intensity multiplier. Set to `0` to disable the effect. |

## Development

### Requirements

- Visual Studio 2022 Build Tools (Desktop development with C++)
- mise

### Building and Installing

Create a `mise.local.toml` file in the repository root and set `YUMIA_DIR` to your game installation directory. This file is excluded from Git.

```toml
[env]
YUMIA_DIR = "C:/Program Files (x86)/Steam/steamapps/common/Atelier Yumia"
```

Then run the following commands. During the build process, the `safetyhook` dependency (a function hooking library) is downloaded from GitHub.

Run these commands from a shell where `mise` is available:

```bash
# Install project dependencies
mise install

# Build only (generates build/yumia-camera/Release/YumiaCamera.dll)
mise run build

# Build and install into the game directory
mise run install

# Remove the mod from the game directory
mise run uninstall
```

The `mise run install` command uses the `YUMIA_CAMERA_LOADER` setting in `mise.toml` to determine the output filename:

- `dinput8`: Installs as `dinput8.dll`.
- `asi`: Installs as `YumiaCamera.asi`.

The existing `YumiaCamera.ini` file will not be overwritten if it is already present.

## Credits

**Original project:** [grassfieldk](https://github.com/grassfieldk/atelier-yumia-mods)

A huge thank you to **grassfieldk** for creating the original YumiaCamera mod and making the source code available. This project is based on that original work.

Some of the analysis related to changing the field and battle camera FOV, as well as preventing the character from disappearing at certain camera angles in Photo Mode, is based on research from [AtelierYumiaFix](https://github.com/Lyall/AtelierYumiaFix) by **Lyall** (MIT License).

Thanks to both developers for their work and contributions to the Atelier Yumia modding community.
