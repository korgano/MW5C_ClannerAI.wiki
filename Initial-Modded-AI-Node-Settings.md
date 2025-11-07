**NOTE:** Any entry with a True/False denotes a check box.

True is checked, false is empty.

`|` denotes a multi-option entry.

## AttackTarget Command 

### Node Name: Blackboard Based Condition

Flow Control
- Notify Observer: On Result Change
- Observer aborts: Both

Blackboard
- Key Query: Is Set
- Blackboard Key: Attack

Description
- Nodes aborted by mode: Lower Priority
- Nodes aborted by mode: Self

### Node Name: Set Combat Target

Default
- Blackboard Key: TargetActor

Task
- Tick Interval
- Interval: -1.0
- Ignore Restart Self: False

Description
- Show Property Details: True

### Distance Between #1

Node Name: Distance Between

Flow Control
- Observer aborts: None

Kel BTDecorator Distance Between
- Location 1: SelfActor
- Location 2: TargetActor

Test Distance: Optimal Range
- Data Binding: Optimal Range
- Test Condition: >

Condition
- Inverse Condition: False

### Node Name: Move To

Node
- Acceptable Radius: 10.0  | None
- Acceptable Radius Key: Throttle (Grayed Out)
- Filter Class: None | None
- AllowStrafe: True | Attack
- AllowReversing: True
- AllowBreaking: True
- Ignore Elevation: False
- ReachIncludesAgentRadius: True | None
- ReachIncludesGoalRadius: True | None
- StartFromPreviousPath: False | None

Advanced
- AllowPartialPath: True | None
- TrackMovingGoal: True | None
- RequireNavigableEndLocation: True | None
- ProjectLocation: True | None

Blackboard
- Observed Blackboard Value Tolerance: 4.75 | None (Grayed out)
- Blackboard Key: Route

Task
- Ignore Restart Self: False

### Node Name: Check Evasive Maneuvers

- Show Property Details: True
- Show Event Details: False

Service
- Interval: 0.5
- Random Deviation: 0.1

Advanced
- Call Tick on Search Start: True? (Box ticked before label)
- Restart Timer on Each Activation: False

### Distance Between #2

Node Name: Distance Between

Flow Control
- Observer aborts: None

Kel BTDecorator Distance Between
- Location 1: SelfActor
- Location 2: TargetActor

Test Distance: Optimal Range
- Data Binding: Optimal Range
- Test Condition: <=

Condition
- Inverse Condition: False

### Node Name: Mech Fire At Combat Target

Default
- Move with Respect to Target: True

Task
- Tick Interval
- Interval: -1.0
- Ignore Restart Self: False

Description
- Show Property Details: True

### Node Name: Run Behavior

Node
- Behavior Asset: BT_MechCombat_Mobile

Task
- Ignore Restart Self: False

## AttackNearbyTargets

### BTDecorator_CheckForTarget_

Flow Control
- Observer aborts: Lower Priority

Description
- Show Property Details: True
- Node Name: Blank

Condition
- Inverse Condition: False

- Nodes aborted by mode: Lower Priority

### Node Name: Is Combat Target Within Distance?

Flow Control
- Observer aborts: None

Default
- Distance in Meters: 600.0

Description
- Show Property Details: True

Condition
- Inverse Condition: False

### Node Name: Pick Combat Target

MWBTService Pick Combat Target
- BB Target Selection Strategy: TargetSelectionStrategy

Service
- Interval: 0.5
- Random Deviation: 0.1

Advanced
- Call on Search Start: True | True
- Restart Timer on Each Activation: True

### BTTask_MechFaceCombatTarget

Task
- Tick Interval: -1.0
- Ignore Restart Self: False

Description
- Show Property Details: True
- Node Name: Blank