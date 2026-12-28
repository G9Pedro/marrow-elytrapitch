# Parity with Elytra Pitch

Upstream: [kennethsible/elytrapitch](https://github.com/kennethsible/elytrapitch), branch `main`,
commit `fb39654e9791e5466a529627b0172717daad30e2`, MIT.

## Features

| Upstream | Here |
|---|---|
| HUD while gliding: pitch, then yaw, height above sea level, speed, direction, durability | `show` in `lib.blood` |
| Brackets within 5 degrees of the climb or dive angle | Same rule |
| Pitch in round brackets while locked | Same |
| Elytra icon above the line | `Ui.item` |
| Separate settings for first and third person | `Look` in `config.blood` |
| Toggle HUD key, default `H`, with a message | Keybind `elytrapitch:toggle_hud` |
| Pitch lock key; a lock set on the ground takes the pitch of the take-off | Keybind `elytrapitch:lock_pitch`, `InputWrite.turn_view` |
| Snap keys, only in flight, move the lock too | Keybinds `ascend`, `descend`, `glide` |
| Red bold warning under 5 percent durability, above the hotbar, while the HUD is on | Every half second instead of every frame |
| Settings screen (Mod Menu and Cloth Config) | Mod list config button, `kit_vanilla.config_screen` |
| Trinkets slots | Missing: no such mod on Marrow |

## Differences

| Upstream | Here |
|---|---|
| Speed from the game's velocity | From the way flown in the last tick; the first tick of a flight shows 0 |
| HUD numbers change each frame | Each tick (20 times a second) |
| HUD stays behind an open inventory | Not drawn there, it would lie on top of the slots |
| Lock acts with a screen open | The host ignores turning while a screen is open; the mouse does not turn you there either |
| Colour pickers | A text box with `RRGGBB` |
| Angles of any size | -90 to 90, the range a player can look |

## Options

Same names and defaults as upstream: `screenPosition`, `optimalIndicator`, `textColor`,
`textShadow`, `hudDelimiter`, `showYaw`, `showAltitude`, `showVelocity`, `showDirection`,
`showDurability`, `showElytraItem` (each with `FP` and `TP`), `ascendAngle`, `descendAngle`,
`glideAngle`, `indicatorWidth`, `durabilityThreshold`, `durabilityPercentage`, `messageColor`,
`boldMessage`.

## Better than the original

| Upstream | Here | Proof |
|---|---|---|
| Sends the warning each frame, so its own key messages are covered at once | Waits 2 seconds after its own message | Test "the durability warning comes below the threshold" |
| Yaw wrap shows 180 for 0 and 0 for 180 (`ElytraPitch.java`, `showYaw` branch) | Wraps with `wrap_degrees` | Test "yaw and direction are right" |
| `inFlight` and the locked pitch stay when the world is left mid flight | Reset when not gliding, also with no player | Test "a lock set on the ground" covers the reset |
| Messages are `Text.literal` English | Translation keys with English fallback | `assets/elytrapitch/lang/en_us.json` |
