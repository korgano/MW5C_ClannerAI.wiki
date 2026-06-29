These settings reflect the upload of `ClannerAI` assets towards the end of June 2026.

There two override files, which will override the game's versions of the same files, and on original file.

Overrides:
- `NagaArtilleryMechBehaviourConfigAsset`
- `NagaMechAIController`

New:
- `AI-Accuracy-Tuned`

## NagaArtilleryMechBehaviourConfigAsset

![LanceMateBehaviorConfig override file with new accuracy curve target weights tuned towards the center torso and legs.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Modded/mw5c-AI-Mech-2026-08.png?raw=true)

Differences from the vanilla `NagaArtilleryMechBehaviourConfigAsset`:

- Base Accuracy at Distance Metres Curve (aim accuracy)
- Mech Part Target Weight

Modified Target Weights

- Head: 0.0
- Center Torso: 20.0
- Left Torso: 10.0
- Left Arm: 10.0
- Left Leg: 20.0
- Right Torso: 10.0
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

# NagaMechAIController
No actual changes. Overriden due to incompatibility with other parts of ClannerAI.