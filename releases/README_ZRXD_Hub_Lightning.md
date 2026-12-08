# ZRXD Hub — Lightning Edition

This branch contains a UI integration build based on the user's older Bmonkie core.

## Build

- Main script: `releases/ZRXD_Hub_Lightning.lua`
- Base source: `Bmonkie` from branch `main`
- UI: native Roblox Instances, implemented as a compatibility layer inside the script
- Branding: ZRXD ϟ / white + blue gradient
- UI hotkey: Right Ctrl

## Preserved UI API

The compatibility layer implements the APIs used by Bmonkie:
- `CreateWindow`, `AddTab`, `AddLeftGroupbox`
- `AddToggle`, `AddDropdown`, `AddSlider`
- `AddButton`, `AddInput`, `AddLabel` / `SetText`
- `ToggleUI`, `Notify`

The original Bmonkie gameplay functions and callbacks are retained; the former Banana UI loader is removed.

## Added from the newer hub

- Auto New World (Second Sea)
- Auto Third World (uses Bartilo quest progress and Flamingo access check)
- Frozen Dimension status
- Auto teleport/open Leviathan Gate
- Leviathan Spy information button

The newer hub's full Auto Secret Quest / Stack Farming internals were not transplanted because they depend on a separate obfuscated Runtime state graph. They are not represented as working features in this build.

## Important verification notes

- Structural checks confirm the old UI API calls are covered and the remote Banana UI library is no longer loaded.
- The build has not been executed inside Roblox or an executor in this environment. Live-game behavior, executor compatibility, server remotes, and the new progression actions therefore remain unverified.
- Existing game/server HTTP calls and the old queued chest script dependency remain in the Bmonkie core; only the external UI-library dependency was removed.

Use the raw script URL from this branch. Do not assume a successful static check proves every gameplay routine works in the current game update.
