## LanceMateBehaviorConfig

![Default LanceMateBehaviorConfig values.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Vanilla/mw5c-AI-01.png?raw=true)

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
* Right Torso: 15.89
* Right Arm: 7.0
* Right Leg: 10.33

## Default Aim Curve

![Default aim curve going from Y:1.2 at X:0 to Y:0.8 at X:0.8 to Y:0.4 at X:1200. ](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Vanilla/mw5c-AI-02.png?raw=true)

The default aim curve is used across multiple AI `BehaviorConfig` files. The aim curve goes from from Y:1.2 at X:0 to Y:0.8 at X:0.8 to Y:0.4 at X:1200.

This means that allied AI receive **NO** aim bonuses in close quarters combat and below average aim at 400-600 meters, where many Clan weapons have their optimal ranges.*

**NOTE:** Optimal range and maximum range are the same for almost all weapons.

## AllyMechMasterTree

![Default ally AI behavior tree with Just Wait, GoToLocation, AttackTarget, Follow, and Wait commands.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_Vanilla/mw5c-AI-04.png?raw=true)

**NOTE:** This is a non-comprehensive breakdown of how AI works in Unreal Engine 5.

The default ally AI in MW5C is quite simplistic, hence the creation of this mod repo. The AI tree generally works this way:

- Top down from selectors and sequences
- Left to right for commands coming off a selector/sequence.

For example, `AttackTargetCommand` is comprised of only **three** items:

1. Sequence with Blackboard Based Condition modifier.
2. Set combat Target with Distance Between modifier (set to Optimal Range) and Move W.R.T. (With Regard To) Target data tracker.
3. Run Behavior: BT_MechCombat