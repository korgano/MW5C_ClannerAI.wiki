Everything on this page is experimental. It is subject to change.

Feel free to make a better version and show it off!

## Check Enemy Health

This Decorator attempts to check enemy health and pass on to AI behavior tree.

![The blueprint appears designed to validate targets, attempt casting them into a specific mech class, and then inspect their validity or component state — possibly to determine if they’re alive or have a health component before proceeding with combat logic.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-CheckEnemyHealth-01.png?raw=true)
![This is a visual Blueprint script within Unreal Engine 5, implementing a Behavior Tree decorator node named BTDecorator_CheckEnemyHealth. It evaluates whether an enemy’s current health percentage falls below a specified threshold to determine if the AI should proceed with its next action.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-CheckEnemyHealth-02.png?raw=true)

## Check For Hit

This service attempts to check for a TakeAnyDamage Event from the Mech's AI controller and send the value to a Blackboard key.

The intent for this is to help provide information/a trigger for the AI to change its targeting when it takes damage.

If possible, this should be duplicated/expanded to include other Damage Events.

![This blueprint implements a damage detection system for AI controllers, triggering logic when any actor takes damage and verifying if the attacker is a specific enemy type. It uses conditional branching to evaluate damage parameters, updating a blackboard value to communicate damage intensity and source to other systems or behaviors in real time.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-CheckForIt.png?raw=true)

## Pick Combat Tactic - Range Based

This service attempts to auto-set combat tactics for AI controlled Mechs. If the AI's optimal range component has a value exceeding 180 meters, it will choose the Ranged combat tactic.

Ranged combat involves remaining at distance and firing weapons.

For close range combat, check Mech weight. If Heavy or Assault, use Juggernaut (tank) tactic. If anything else, use Skirmisher tactic (hit and run).

**NOTE:** The distance values being used for this function and the one in `Pick Combat Tactic` are very odd. The configuration seen here **should** be equivalent to 180 meters.

![In this Unreal Engine 5 blueprint, a behavior tree node evaluates combat tactics based on distance thresholds and random deviation parameters to dynamically select the most optimal strategy. The logic branches conditionally—validating current tactics and triggering new ones when necessary—while managing target proximity through custom range-based calculations.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-PickTarget-Range-01.png?raw=true)
![This blueprint implements a tactical decision system that determines whether long-range or close-range combat is more optimal by comparing enemy distance against a configurable threshold. It uses conditional branching to assign the appropriate combat tactic based on real-time target positioning, dynamically adjusting behavior for varying engagement ranges.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-PickTarget-Range-02.png?raw=true)
![This blueprint assigns combat roles based on unit type, prioritizing heavy and assault units as tanks, while defaulting to mobile skirmisher behavior for all other classes.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-PickTarget-Range-03.png?raw=true)

## Sort By Class

An attempt to do target sorting by Mech weight class, with a fallback to firing if not a Mech.

![In this Unreal Engine 5 Blueprint, a behavior tree logic is constructed to manage mech combat actions, including target validation, controller detection, and casting mechanics.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-SortByClass-01.png?raw=true)
![This Unreal Engine 5 Blueprint implements a dynamic weight-based selection system for mech combat units, determining attack priority based on target size—light, medium, or heavy—through a branching sequence structure. ](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-SortyByClass-02.png?raw=true)
![This Unreal Engine 5 Blueprint defines an AI behavior tree that manages mech combat interactions by validating target actors and checking their combat readiness through conditionals.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-SortByClass-03.png?raw=true)
![This Unreal Engine 5 Blueprint implements a targeted combat system where the AI evaluates known enemies’ awareness components to determine viable targets for engagement.](https://github.com/korgano/MW5C_ClannerAI/blob/main/Media/AI_WIP/mw5c-AI-SortByClass-04.png?raw=true)