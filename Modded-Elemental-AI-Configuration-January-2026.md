These settings reflect the upload of `ClannerAI` assets towards the end of January 2026.

There two override files, which will override the game's versions of the same files, and on original file.

Overrides:
- `PlayerSquadElementalBehaviorConfig`
- `ClanElemental_LegacyCombat`

## PlayerSquadElementalBehaviorConfig

![PlayerSquadElementalBehaviorConfig override file with improved AI-Accuracy-Tuned aim curve. ](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Elemental-01.png?raw=true)

Only one modification was done. `Base Accuracy at Distance Metres Curve (aim accuracy)` was configured to use the improved AI accuracy curve.

## AI-Accuracy-Tuned (Base Accuracy Curve)

![New aim curve starting with Y:1.5 at X:0 going to Y:1.25 at X:400, then to Y:1.0 at X:600, then to Y:0.85 at X:800, then to Y:0.6 at X:1000, and finally to Y:0.4 at X:1200. ](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-03.png?raw=true)

The new AI accuracy curve is configured as follows:

- Starting accuracy level of 1.5, to ensure that the AI can actually hit the target at closest ranges, when it matters most.
- Gradual drop from 1.5 to 1.25 in the 0-400 meter bracket.
- From 400 to 600m, drop from 1.25 to 1.
- From 600 to 800m, drop from 1 to 0.85.
- From 800 to 1000m, drop from 0.85 to 0.6.
- From 1000 to 1200m, bottom out at 0.4, like in vanilla.

## ClanElemental_LegacyCombat

![ClanElemental_LegacyCombat override file with expanded AI behavior tree. ](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Elemental-02.png?raw=true)

Differences from vanilla `ClanElemental_LegacyCombat`:

- Selector with `Can Attack Cockpit` decorator has `CheckEnemyHealth` decorator applied. Elementals **should** only engage in cockpit attacks if enemy is at 20 health.*
- Added selector that checks `Distance Between`. If less than or equal to optimal weapon range, Elemental **should** close distance and attack cockpit.*

![Improved Can Attack Cockpit selector and sequence for Elementals.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Elemental-03.png?raw=true)
![Distance Between selector that should allow Elementals to attack cockpits within weapons range.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Elemental-04.png?raw=true)
![ClanElemental_LegacyCombat search for enemy behavior.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Elemental-05.png?raw=true)

\* **NOTE:** It is unclear if this functions as intended.