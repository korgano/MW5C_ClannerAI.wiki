EQS_[Tactic]Circle is an `Environment Query` run by `Behaviors` called by `BT_AllyMechMasterTree`.

The purpose of these queries is to determine what targets are in proximity to the AI and bring them into range.

The queries are located under `Game/AI/Mech/Behaviors/Combat`:

- EQS_BruteForceCircle
- EQS_MechTankCircle
- EQS_RangedCircle

**NOTE:** This functions are also used by the AI, so be cautious when changing them.

## OnCircle Defaults
All queries are made up of a multipart query graph. The two known groupings are `Donut` and `OnCircle`.

![EQS_BruteForceCircle with one Donut section and an OnCircle section in the query graph.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/EQS/mw5c-egs-01.png?raw=true)

`OnCircle` is the one that controls the engagement range between combatants, so we will focus on that data. The settings are as follows:

- Circle Radius
  - Data Binding
- Point on Circle Spacing Method
  - `By Number Of Points`
- Number Of Points
- Arc Direction
  - `between two contexts…`
- Arc Angle: 360.0
- Circle Center
  - `MWContext_CombatTarget`
- Ignore Any Context Actors when Gener… 
- Circle Center ZOffset
- Trace Data 
  - `trace disabled`
- Projection Data
  - `navmesh trace`
- Option Name

![EQS_MechTankCircle with OnCircle highlighted.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/EQS/mw5c-eqs-02.png?raw=true)

The default values for `Circle Radius` are as follows:

- EQS_BruteForceCircle: 15000
- EQS_MechTankCircle: 12000
- EQS_RangedCircle: 12000

## Changing Circle Radius
The easiest and most useful change that can be made to `OnCircle` is configure `Circle Radius` to use a data binding. Data bindings provide the function with data polled from another function.

The list of data bindings is as follows:

- None
- Combat Range Override
- Engagement Range
- Half Optimal Range
- Kel AI Data Provider - Leash Radius
- Kel Bombardment Zone - Data Provider Radius
- Minimum Range
- Optimal Range
- Query Params
- Random number
- VTOL Min Elevation
- VTOL Optimal Elevation

`Optimum Range` is the same as the maximum range value for all vanilla weapons.

![EQS_RangedCircle with OnCircle highlighted to show changes to circle radius and number of points.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/EQS/mw5c-eqs-04.png?raw=true)

## Changing Maneuvering Profile
By default, the AI has a choice of 8 points along the circle to move to. Changing this number up or down will change how far the AI will move on the circle.

