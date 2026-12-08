# ZRXD Hub — Lightning Edition

A compact ZRXD UI integration based on the user's older Bmonkie core.

## Build

- Main script: `releases/ZRXD_Hub_Lightning.lua`
- Base source: `Bmonkie` on `main`
- UI: native Roblox Instances; the external Banana UI library is removed
- Theme: black / red / white, no tab icons
- Window: compact, draggable title bar, floating ZRXD show/hide button, Right Ctrl hotkey
- UI controls: smooth toggle and tab transitions

## Preserved Bmonkie UI API

The native compatibility layer implements:
- `CreateWindow`, `AddTab`, `AddLeftGroupbox`
- `AddToggle`, `AddDropdown`, `AddSlider`
- `AddButton`, `AddInput`, `AddLabel` / `SetText`
- `ToggleUI`, `Notify`

Default values are now sent through their callbacks when controls are created. This matters for Bmonkie globals initialized by UI callbacks, including selected weapon, Fast Attack, and Bring Mobs.

## Level Farm fixes in this build

- Quest visibility checks fall back to `Main.Quest` when a stale/hidden `TrackedQuestFrame` exists.
- Quest title lookup prefers the active `Main.Quest` title and then falls back to the tracked quest frame.
- Target mob matching is case-insensitive and checks for a HumanoidRootPart.
- Weapon resolution checks both the equipped Character and Backpack. The equip helper also accepts an already-equipped tool.

These are source-level fixes; live behavior still needs executor/game testing.

## Added from the newer hub

- Auto New World (Second Sea)
- Auto Third World (Bartilo / access check)
- Frozen Dimension status and gate shortcut
- Leviathan Spy information button

## Stack Farming tab

The Stack Farming tab is a compact shortcut panel connected to existing Bmonkie workers:
- Level, nearest mob, boss, all-boss, and material farming
- Factory, Pirate Raid, Elite Hunter, Bone, Chest, Berry, and Cake Prince

These are mirrored toggles for existing workers, not a port of the newer hub's independent Stack Farming scheduler.

## Auto Secret Quest status

The newer hub's Auto Secret Quest engine is **not integrated** in this build. In its source, `StartAutoSecretQuest` is a closure created by the large `Features.initializeFarmingAndQuests` Runtime graph and depends on that graph's local services/state. A standalone toggle would be misleading, so the UI labels this engine as not wired rather than pretending it runs.

## Verification notes

- Static checks: balanced Lua blocks/delimiters, UI compatibility methods present, external Banana UI dependency absent.
- Not executed in Roblox or an executor in this environment. Live game remotes, executor-specific APIs, teleport/movement, and farm combat remain unverified.
- Existing gameplay code still contains executor-specific APIs and game/server HTTP lookups from the original Bmonkie source.

Raw script:
`https://raw.githubusercontent.com/MrCutLAST/KhfreshHub/zrxd-lightning-integration-20261208/releases/ZRXD_Hub_Lightning.lua`
