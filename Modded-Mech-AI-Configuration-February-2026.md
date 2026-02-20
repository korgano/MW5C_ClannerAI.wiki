These settings reflect the upload of `ClannerAI` assets towards the end of January 2026.

There two override files, which will override the game's versions of the same files, and on original file.

Overrides:
- `LanceMateBehaviorConfig`
- `AllyMechMasterTree`
- `EQS_RangedCircle`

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
    - `Set Combat Target`
    - [`Mech Fire At Combat Target While Moving`](./Task-Move-Mech-Fire.md) with `Check Evasive Maneuvers` service enabled
    - `Run Behavior BT_MechCombat` (a set of Mech combat styles) with `BTDecorator_CheckCombatTactic` set to default on `Ranger` (maintain distance from enemy)
    - `Run Behavior BT_FollowPlayer`.
- `Attack Nearby Targets` is now:
    - `Pick Combat Target` service with `Is Combat Target Within Distance` set to 600 meters
    - `Set Combat Target` with experimental service `Pick Combat Tactic - Range Based`
    - `Mech Fire At Combat Target While Moving`
    - `Run Behavior BT_MechCombat` (a set of Mech combat styles) with `BTDecorator_CheckCombatTactic`
    - `Run Behavior BT_FollowPlayer` 
- `Folow Command ` is now `Run Behavior BT_AllyMechFightWhileFollowing` with `Check Evasive Maneuvers` service enabled

![Revised GoToLocation command with Run Behavior BT_MechGoToLocation.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-02.png?raw=true)
![This segment implements a combat tactic where the AI will move towards a target while checking for evasive maneuvers, and then ultimately execute a combat action based on the current situation. The overall flow is controlled by a “Mech Fire At Combat Target While Moving” task that utilizes a “Move W.R.T Combat Target” behavior to position itself before initiating the combat sequence.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-06.png?raw=true)
![This section focuses on identifying and targeting combat targets within a defined range, utilizing a “Pick Combat Target” task that selects enemies if they are within 600 meters. The overall logic then transitions to executing actions like movement and combat maneuvers, triggering a “CheckCombatTactic” decorator for tactical decision-making.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-07.png?raw=true)
![Mech Follow behavior and wait nodes.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-05.png?raw=true)

## EQS_RangedCircle

As detailed on the [EQS_[Tactic]Circle](./EQS_[Tactic]Circle.md) page, the combat radius for engaging targets is controlled by the `OnCircle` portion of the query graph. Movement behavior is also controlled by changing the number of points on the circle around the target.

`EQS_RangedCircle` is invoked by the `BT_CombatTactic_Ranger` behavior tree.

Differences from vanilla `EQS_RangedCircle` values for `OnCircle`:

- `Circle Radius` now uses `Optimal Range` data binding.
- Number of points on the circle increased from `8` to `12`.

![EQS_RangedCircle overview.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/EQS/mw5c-eqs-03.png?raw=true)
![EQS_RangedCircle with OnCircle highlighted to show changes to circle radius and number of points.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/EQS/mw5c-eqs-04.png?raw=true)