# I Am Your Beast VR EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 8 rules -> 8 effect tags) for **I Am Your Beast VR** (`pc-IAmYourBeast`, Steam appid 3844740).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `BNG.Revolver.OnShoot` | — | `IAmYourBeastGunfire` | Gun fire | WEAPON_RECOIL | `0.35` | Torso/`front` | 170 | 70 | — |
| 2 | `PlayerMeleeArmed.OnMeleeHitVR` | — | `IAmYourBeastMeleeHit` | Melee hit landed | CRITICAL_IMPACT | `0.50` | Torso/`front` | 200 | 100 | — |
| 3 | `PlayerWeaponArmed.IncreaseKillsWithWeapon` | — | `IAmYourBeastKillConfirm` | Kill confirmed | CRITICAL_IMPACT | `0.55` | Torso/`front` | 200 | 150 | — |
| 4 | `HUDDamageIndicator.IncreaseDamage` | — | `IAmYourBeastDamage` | Damage taken | CRITICAL_IMPACT | `0.75` | Torso/`front` | 220 | 120 | — |
| 5 | `UILevelFailed.RestartLevel` | — | `IAmYourBeastDeath` | Player death / level fail | PLAYER_VITALS | `0.60` | Torso/`both` | 700 | 1000 | — |
| 6 | `PlayerWeaponArmed.FinishEquip` | — | `IAmYourBeastEquip` | Weapon equipped | WEAPON_RECOIL | `0.30` | Torso/`front` | 120 | 150 | — |
| 7 | `BNG.AmmoDispenser.GrabAmmo` | — | `IAmYourBeastGrabAmmo` | Grab ammo | UI_FEEDBACK | `0.25` | Torso/`front` | 120 | 150 | — |
| 8 | `AirStrikePlant.Detonate` | — | `IAmYourBeastExplosion` | Air strike / explosion | ENVIRONMENT | `0.70` | Torso/`both` | 450 | 300 | — |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `IAmYourBeastGunfire` | `BNG.Revolver.OnShoot` | WEAPON_RECOIL | combat, gunfire |
| `IAmYourBeastMeleeHit` | `PlayerMeleeArmed.OnMeleeHitVR` | CRITICAL_IMPACT | combat, melee |
| `IAmYourBeastKillConfirm` | `PlayerWeaponArmed.IncreaseKillsWithWeapon` | CRITICAL_IMPACT | combat, kill |
| `IAmYourBeastDamage` | `HUDDamageIndicator.IncreaseDamage` | CRITICAL_IMPACT | damage |
| `IAmYourBeastDeath` | `UILevelFailed.RestartLevel` | PLAYER_VITALS | death |
| `IAmYourBeastEquip` | `PlayerWeaponArmed.FinishEquip` | WEAPON_RECOIL | item, equip |
| `IAmYourBeastGrabAmmo` | `BNG.AmmoDispenser.GrabAmmo` | UI_FEEDBACK | item |
| `IAmYourBeastExplosion` | `AirStrikePlant.Detonate` | ENVIRONMENT | impact, explosion |
