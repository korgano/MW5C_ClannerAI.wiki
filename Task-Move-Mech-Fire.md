`Mech Fire At Combat Target While Moving` is a custom version of the existing `Mech Fire At Combat Target` task.

This version exists for several reasons:

1. `Mech Fire At Combat Target` is a separate task from `Move To`, complicating the behavior tree.
2. `Mech Fire At Combat Target` does not have any check for optimal range.
3. Integrating a move component into the task allows for efficient order of operations.

## Blueprint Functionality

![Begining of Mech Fire At Combat Target While Moving, focusing on target validation and ending function if no valid target present.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/Tasks/mw5c-task-move-mech-fire-01.png?raw=true)

* Event Receive Execute: The blueprint starts with an `Event Receive` node. This is triggered when another actor sends it a specific message or event.
* Cast To MechAIController: The blueprint then attempts to cast the received object to a `MechAIController` type. This checks if the sent object actually is a controller for a mech AI.
  * Get MechAIController: The `Cast To MechAIController` node uses a `Get MechAIController` function to retrieve the MechAIController instance from the input object.
* Get Combat Target: Accepts the `MechAIController`as input, and outputs a combat target. **NOTE:** There are two of these nodes in this blueprint.
* Is Valid: A crucial `Is Valid` node follows the cast. It verifies whether the cast was successful – meaning the received object truly was a combat target for the `MechAIController`.
* Finish Execute: If **not** a valid combat target for `MechAIController`, the bueprint uses a `Finish Execute` node to complete the execution process.
* Optimal Range Component: The node accepts the `MechAIController` as its target, then accesses the `Optimal Range Component`, used for calculating maximum weapon range.
* Sequence: If the `MechAIController`, the blueprint proceeds to this node. `Sequence` allows for chaining multiple execution steps together in a specific order.
* Then 0 - Then 1 - Then 2 - Then 3: The sequence contains three `Then` pins. These pins represent the states within the overall logic.
* 0 - Move With Respect To Combat Target: Boolean set in the behavior tree. It aims to move the actor in a way that mimics a combat target.
* 1 - Move to Actor: Node controlling the movement of the AI.
  * Target: `MechAIController`.
  * Goal: `Get Combat Target` output.
  * Acceptance Radius: finish move if AI controlled mech gets close enough. Set to 1/2 optimum (maximum) range.
  * Use Pathfinding: use navigation data to calculate path (otherwise Mech will go in straight line).
  * Can Strafe: Enables strafing movement.
  * Filter Class: navigation filter for pathfinding adjustments. Set to `Nav Filter AIController Default`.
  * Allow Partial Path: use incomplete path when goal can't be reached.
* Get Optimal Range: The node accepts the output of `OptimalRangeComponent`, and outputs the number as a float. This value is used by `Move to Actor` (after being multiplied by 0.5) and `Is Combat Capable Within Range` nodes.
* 2 - Set Focus: Takes in `MechAIController` as the target, and `Get Combat Target` output as the `New Focus`.
* Is Combat Capable Within Range: Accepts `MechAIController`, `MinRangeInMeters`, and/or `MaxRangeInMeters`. Outputs a boolean (true/false) based on configuration. Set to accept `Get Optimal Range` output for `MaxRangeInMeters`.
* Branch: If true, proceed to final step of sequence 2. If false, do nothing.
* Set Combat Target Interaction: Accepts `MechAIController` as input. Has dropdown with three options:
  * None
  * Fire at
  * Melee
3 - Finish Execute: declares end of the sequence.

![Detail view Mech Fire At Combat Target While Moving focusig on Move With Respect To Combat Target and Move to Actor.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/Tasks/mw5c-task-move-mech-fire-02.png?raw=true)
![Overview of Mech Fire At Combat Target While Moving once target validated.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/Tasks/mw5c-task-move-mech-fire-03.png?raw=true)

## Behavior Tree Considerations
`Mech Fire At Combat Target While Moving` can **NEVER** be immediately followed by `Run Behavior: BT_FollowPlayer`.

What will happen is that the Mechs will move toward the designated target and begin opening fire. Then, when the `Finish Execute` node triggers, the `BT_FollowPlayer` behavior executes, pulling the Mechs into formation with the player unit and out of weapons range of the target.

**Always** have a task separating the two in your AI sequence.

