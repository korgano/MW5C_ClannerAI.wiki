## LanceMateBehaviorConfig

![]()

This file controls a large number of variables that affect ally AI performance. The relevant ones for modders are as follows:

* Base Accuracy at Distance Metres Curve (aim accuracy)
* Lateral Movement Accuracy Modifier
* Evasion Movement Modifier
* Lethality Percent
* Shielding Percent
* Mech Part Target Weight

Default Target Weights

* Head: 2.78
* Center Torso: 14.67
* Left Torso: 15.89
* Left Arm: 7.0
* Left Leg: 10.33

## Default Aim Curve

![Default aim curve going from Y:1.2 at X:0 to Y:0.8 at X:0.8 to Y:0.4 at X:1200. ]()

The default aim curve is used across multiple AI `BehaviorConfig` files. The aim curve goes from from Y:1.2 at X:0 to Y:0.8 at X:0.8 to Y:0.4 at X:1200.

This means that allied AI receive **NO** aim bonuses in close quarters combat and below average aim at 400-600 meters, where many Clan weapons have their optimal ranges.*

**NOTE:** Optimal range and maximum range are the same for almost all weapons.

## AllyMechMasterTree
