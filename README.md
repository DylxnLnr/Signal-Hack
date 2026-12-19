# Signal Hack

A Watch Dogs-inspired [Kerosene](https://github.com/ACDevkit/Kerosene) addon for GTA VI story mode. Look at a nearby vehicle or human NPC to bring up a small contextual menu beside the reticle.

![Version](https://img.shields.io/badge/version-0.1.0-blue)
![Kerosene](https://img.shields.io/badge/Kerosene-addon-orange)
![Platform](https://img.shields.io/badge/platform-Windows-blue)

## Features

- Automatically targets the vehicle or human NPC under the camera reticle. Player peds are excluded.
- Context menu appears only while hack mode is enabled and a valid target is in view.
- Vehicle actions: door locks, engine, emergency stop, repair, tracker removal, and deletion of an empty ambient vehicle.
- NPC actions: freeze, unfreeze, kill or delete living NPCs; revive or delete dead NPCs.
- PC and controller shortcuts, mouse-wheel navigation, keyboard navigation, and left-click selection.
- Deletion checks protect mission NPCs, mission vehicles, and occupied vehicles.

## Requirements

- GTA VI story mode with Kerosene and ViceHook installed.
- A Kerosene build that supports the addon's ABI 1.3 API.
- For building from source: Windows and Visual Studio 2022 C++ Build Tools with the x64 C++ toolchain.

## Installation

1. Download [`SignalHack-0.1.0.zip`](https://github.com/DylxnLnr/Signal-Hack/raw/refs/heads/main/SignalHack-0.1.0.zip).
2. Extract the archive.
3. Copy `SignalHack.asi` into the game's `mods` folder, next to `Kerosene.asi`.
4. Start the game, or reload plugins with Insert.
5. Open **Kerosene > Addons > Signal Hack** to see the status and rebind the shortcut.

To uninstall, close the game and remove `SignalHack.asi` from the `mods` folder. The addon does not replace Kerosene, ViceHook, game files, or themes.

## Controls

| Input | Action |
| --- | --- |
| `G` | Toggle hack mode on PC |
| `L1 + Square` | Toggle hack mode on controller |
| `Up` / `Down`, D-pad, or mouse wheel | Select the previous or next menu item |
| Left mouse click, `Enter`, or `Cross` | Activate the selected item |
| `Escape` or `Circle` | Close hack mode |
| `WASD` | Move while the contextual menu is open |

The activation shortcut can be rebound in the addon's **Shortcut** section or under **Settings > Hotkeys > Addon Hotkeys**.

## Available actions

### Vehicles

| Menu item | Effect | Notes |
| --- | --- | --- |
| Lock / Unlock | Toggles the vehicle's door lock state. | |
| Engine On / Off | Toggles the engine. | |
| Emergency Stop | Sends the vehicle's forward speed to zero. | |
| Repair Vehicle | Requests the game's vehicle repair native. | |
| Remove Tracker | Sends removal requests for known tracker types. | Retries after 1.5 and 5 seconds; the addon cannot confirm the resulting game state. |
| Delete Empty Car | Deletes an empty ambient vehicle. | Refuses mission vehicles and vehicles with a driver or passenger. |

### NPCs

| Target | Menu items | Notes |
| --- | --- | --- |
| Living human NPC | Freeze, Unfreeze, Kill, Delete NPC | Mission NPCs are protected from deletion. |
| Dead human NPC | Revive NPC, Delete NPC | Revival behavior depends on the game's native handling. Mission NPCs are protected from deletion. |

## Targeting and limitations

- The camera centre ray checks up to 70 metres, but the addon accepts targets only within 50 metres of the player.
- A target is retained for up to 0.24 seconds after a brief ray miss to reduce menu flicker.
- Only vehicles and human NPCs are supported; players and non-human peds are ignored.
- The contextual menu and reticle are hidden when hack mode is off or no supported target is available.
- Tracker removal is best-effort: the addon issues requests and retries, but cannot read back tracker state.
- NPC revive uses the game's native revive and health functions; the result can vary by NPC and game build.

## Build from source

The repository includes the addon source, Kerosene API header, ViceHook headers, export definition, and licenses.

1. Install Visual Studio 2022 C++ Build Tools with the x64 C++ toolchain.
2. Open a Visual Studio Developer Command Prompt, or ensure `vswhere.exe` is available at its standard Visual Studio location.
3. Run `build.bat` from the repository root.

The script produces `SignalHack.asi` beside `SignalHack.cpp`. Copy the compiled addon into the game's `mods` folder to install it.

## Package contents

```text
SignalHack-0.1.0/
|-- SignalHack.asi
|-- README.md
|-- README.txt
`-- source/
    |-- SignalHack.cpp
    |-- build.bat
    |-- include/
    |   `-- kerosene_addon.h
    `-- sdk/
        |-- KEROSENE-LICENSE
        `-- vicehook/
            |-- LICENSE
            |-- ViceHook.def
            `-- inc/
                |-- main.h
                |-- nativecaller.h
                |-- natives.h
                `-- types.h
```

## Third-party code and licenses

- The Kerosene addon API header is from [Kerosene](https://github.com/ACDevkit/Kerosene); see [`sdk/KEROSENE-LICENSE`](sdk/KEROSENE-LICENSE).
- The bundled ViceHook headers and export definition are from [ViceHook](https://github.com/0x000NULL/vicehook); see [`sdk/vicehook/LICENSE`](sdk/vicehook/LICENSE).
- The Signal Hack source does not currently declare a separate license. The bundled SDK files remain under their respective licenses.
