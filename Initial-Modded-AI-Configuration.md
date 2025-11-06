These settings reflect the original upload of `ClannerAI` assets at the beginning of November 2025.

There two override files, which will override the game's versions of the same files, and on original file.

Overrides:
- `LanceMateBehaviorConfig`
- `AllyMechMasterTree`

New:
- `AI-Accuracy-Tuned`

## LanceMateBehaviorConfig

![LanceMateBehaviorConfig override file with new accuracy curve target weights tuned towards the center torso and legs.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-06.png?raw=true)

Differences from the vanilla `LanceMateBehaviorConfig`:

- Base Accuracy at Distance Metres Curve (aim accuracy)
- Mech Part Target Weight

Modified Target Weights

- Head: 5.0
- Center Torso: 20.0
- Left Torso: 15.0
- Left Arm: 10.0
- Left Leg: 20.0
- Right Torso: 15.0
- Right Arm: 10.0
- Right Leg: 20.00

The new target weights bias the AI to target the Center Torso and Legs to speed up time-to-kill (TTK).

## AI-Accuracy-Tuned (Base Accuracy Curve)

![New aim curve starting with Y:1.5 at X:0 going to Y:1.25 at X:400, then to Y:1.0 at X:600, then to Y:0.85 at X:800, then to Y:0.6 at X:1000, and finally to Y:0.4 at X:1200. ](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-03.png?raw=true)

The new AI accuracy curve is configured as follows:

- Starting accuracy level of 1.5, to ensure that the AI can actually hit the target at closest ranges, when it matters most.
- Gradual drop from 1.5 to 1.25 in the 0-400 meter bracket.
- From 400 to 600m, drop from 1.25 to 1.
- From 600 to 800m, drop from 1 to 0.85.
- From 800 to 1000m, drop from 0.85 to 0.6.
- From 1000 to 1200m, bottom out at 0.4, like in vanilla.

## AllyMechMasterTree

![Overview of AllyMechMasterTree override file, showing expanded behaviors.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-07.png?raw=true)

Differences from vanilla `AllyMechMasterTree`:

- Reworked `AttackTargetCommand`: Set Combat Target, Move to Target with modifiers Distance Between (set to greater than Optimal Range) and Check Evasive Maneuvers, Mech Fire at Combat Target with modifier Distance Between (set to less than or equal to Optimal Range), Run Behavior: BT_MechCombat.
- New `AttackNearbyTargets`: Sequence with modifers CheckForTarget, Is Combat Target Within Distance? (600M), Pick Combat Target; Set Combat Target; MechFaceCombatTarget; Move to Target with modifiers Distance Between (set to greater than Optimal Range) and Check Evasive Maneuvers; Mech Fire at Combat Target with modifier Distance Between (set to less than or equal to Optimal Range); Run Behavior: BT_MechCombat.

![Improved AttackTargetCommand AI behaviors, with AI nodes for closing into optimal weapons range.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-08.png?raw=true)

![New AttackNearbyTargets AI behaviors, which cause AI allies to turn towards and attack enemies within 600 meters automatically.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-09.png?raw=true)

Known Issues:

- Ally AI will not engage in evasive maneuvers.
- Ally AI may or may not move when engaging targets.
- Ally AI do not react to enemy fire.
- Ally AI may not close distance to reacquire/reengage enemies.