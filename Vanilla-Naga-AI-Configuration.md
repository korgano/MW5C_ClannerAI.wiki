## NagaArtilleryMechBehaviourConfigAsset

![Default LanceMateBehaviorConfig values.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Vanilla/mw5c-AI-05-naga.png?raw=true)

This file controls a large number of variables that affect ally AI performance. The relevant ones for modders are as follows:

* Base Accuracy at Distance Metres Curve (aim accuracy)
* Lateral Movement Accuracy Modifier
* Evasion Movement Modifier
* Lethality Percent
* Shielding Percent
* Mech Part Target Weight

Default Target Weights

* Head: 1.0
* Center Torso: 19.0
* Left Torso: 18.0
* Left Arm: 8.0
* Left Leg: 14.0
* Right Torso: 18.0
* Right Arm: 8.0
* Right Leg: 14.0

## Default Aim Curve

![Default aim curve going from Y:1.2 at X:0 to Y:0.8 at X:0.8 to Y:0.4 at X:1200. ](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Vanilla/mw5c-AI-02.png?raw=true)

The default aim curve is used across multiple AI `BehaviorConfig` files. The aim curve goes from from Y:1.2 at X:0 to Y:0.8 at X:0.8 to Y:0.4 at X:1200.

This means that allied AI receive **NO** aim bonuses in close quarters combat and below average aim at 400-600 meters, where many Clan weapons have their optimal ranges.*

**NOTE:** Optimal range and maximum range are the same for almost all weapons.