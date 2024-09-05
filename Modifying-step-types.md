Sometimes, the default behavior of a step is almost what you want, but not exactly. For example: say you want to click a dungeon entrance, then your standard `INTERACT_OBJECT` step would give a success at the moment it red clicks the entrance, but you wouldn't want that to be your completion condition. You'd need to wait to be sure you end up in the right place to call the step a success, making you need to write a custom completion condition. This kind of completion where you wait until you land in some region of space is very common and would make you need to write a lot of custom completion conditions, if it weren't for **modifiers**.

## Modifiers
Modifiers are functions you can call on a `TStep` type that will change it's behavior when it is being solved. Say in the example in the introduction you have your `INTERACT_OBJECT` step named `step`, then to edit it to make it wait until it is in the right region, you would call `step.CustomWaitTile(tile, range)` where it would wait until it reaches said tile within the specified range. If in the case of a dungeon, the coordinates are separated by long distances, you'd set it high, and if you are crossing something like an agility obstacle, you'd not want to set the range too high.

### List of all current modifiers

* `TStep.CustomizeNPC`
  * What does it do: It uses a user specified `TRSNPCV2` for the NPC related steps, rather than an NPC from the database.
  * Works on step types: `INTERACT_OBJECT`, `KILL`
  * Parameters: `npc: TRSNPCV2`
  * When to use: whenever the database doesn't include the NPC, or the coordinates or wander range are not properly setup. Or perhaps if there are many NPC's in the area and you need to use colors to find the right one.

