These settings reflect the upload of `ClannerAI` assets towards the end of January 2026.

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

![Overview of AllyMechMasterTree override file, showing expanded behaviors.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-01.png?raw=true)

Differences from vanilla `AllyMechMasterTree`:
- `GoToLocation` command has `Check Evasive Maneuvers` service enabled.
- `AttackTarget Command` sequence is now:
    - `SetTarget`
    - `FaceTarget`, `Move to Combat Target` (**should** be doing this if `Distance Between` is greater than optimal weapons range) with `Check Evasive Maneuvers` service enabled
    - `Run Behavior BT_MechCombat` (a set of Mech combat styles)
    - `Mech Fire at Combat Target` if `Distance Between` is less than or equal to optimal range with `Check Evasive Maneuvers` service enabled
    - `Run Behavior BT_FollowPlayer` (may not be functional).
- `Attack Nearby Targets` is now:
    - `Pick Combat Target` service with `Is Combat Target Within Distance` set to 600 meters
    - `Set Combat Target`
    - `Face Combat Target`
    - `Move to Combat Target` with `Distance Between` set to greater than optimal range and services `Check Evasive Maneuvers` and `Pick Combat Tactic - Range Based`
    - `Run Behavior BT_MechCombat` with `CheckCombatTactic` decorator (**should** detect the combat tactic set by the previous step)
    - `Mech Fire at Combat Target` with `Check Evasive Maneuvers` service and `Distance Between` set to less than/equal to optimal range
    - `Run Behavior BT_FollowPlayer` (may not be functional).
- `Folow Command ` is now `Run Behavior BT_AllyMechFightWhileFollowing` with `Is Combat Target Within Deistance` set to 600 meters (may be related to non-following behavior) and with `Check Evasive Maneuvers` service enabled

![Revised GoToLocation command with Run Behavior BT_MechGoToLocation.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-02.png?raw=true)
![A hierarchical node structure implements combat logic using Blackboard-based conditions. Key nodes include “Sequence” containers managing task flow, with child actions like “MoveToCombatTarget,” “CheckEvasiveManeuvers,” and “MechFireAtCombatTarget.”.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-03.png?raw=true)
![This segment defines a tactical sequence where the mech unit selects and engages nearby targets within a 600-meter radius.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-04.png?raw=true)
![Mech Follow behavior and wait nodes.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-05.png?raw=true)