# I Am Your Beast VR EventTap — tuning state (0.1.0-beta)

## Status

- **Built and installed offline, not yet playtested.** No in-game capture exists yet, so every
  intensity/decay/cooldown number in `mapping.json` is a first-pass design value (own design, clean-room).
- First playtest run: start the LibreHaptics Player (LH Native, UDP 19800) and the game, play 2-3 min,
  then read `<game>/BepInEx/eventforge/*events.jsonl` / `BepInEx/LogOutput.log` to see which hooks fired.

## Target

- **I Am Your Beast VR** Steam appid 3844740, `I Am Your Beast VR.exe`, folder `I Am Your Beast VR`, Unity IL2CPP,
  BepInEx 6.0.0-be.788, `IAmYourBeastEventTap.dll`.
- Plugin guid `dev.chris.eventforge.iamyourbeast`, active game `pc-IAmYourBeast`, variant `LhNative`.
- 8 hooks / 8 rules / 8 effect tags.

## Hooks (from `src/generation.json`)

| event id | category | score |
|---|---|---|
| `HUDDamageIndicator.IncreaseDamage` | damage | 0.92 |
| `AirStrikePlant.Detonate` | impact | 0.75 |
| `BNG.Revolver.OnShoot` | combat | 0.73 |
| `PlayerMeleeArmed.OnMeleeHitVR` | combat | 0.73 |
| `PlayerWeaponArmed.FinishEquip` | item | 0.73 |
| `PlayerWeaponArmed.IncreaseKillsWithWeapon` | combat | 0.73 |
| `BNG.AmmoDispenser.GrabAmmo` | combat | 0.66 |
| `UILevelFailed.RestartLevel` | progression | 0.62 |

## Rebuild / re-tune

- Mapping only (no rebuild): edit `mapping.json` and copy it to
  `<game>/BepInEx/config/EventForge/IAmYourBeastEventTap/mapping.json` (hot reload).
- Ship a changed default mapping: embed it (`eventforge gen ... --default-mapping mapping.json` or update
  `src/DefaultMapping.g.cs` + `src/mapping.default.json`), then
  `EVENTFORGE_GAME_DIR=<game dir> ./scripts/build_release.sh <version>`.
- A hook that never fires while the game clearly does the action is a wrong hook, not a tuning problem:
  pick another candidate from `dev/events.json` and regenerate.

## Open items

- First playtest capture: hook fire counts per rule, parameter ranges (`eventforge analyze`), then tune.
- Intensity ladder confirmed by vest feel; add `mutex`/`cooldown_ms` if sibling hooks double-fire.
