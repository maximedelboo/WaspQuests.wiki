Sometimes, the default behavior of a step is almost what you want, but not exactly. For example: say you want to click a dungeon entrance, then your standard `INTERACT_OBJECT` step would give a success at the moment it red clicks the entrance, but you wouldn't want that to be your completion condition. You'd need to wait to be sure you end up in the right place to call the step a success, making you need to write a custom completion condition. This kind of completion where you wait until you land in some region of space is very common and would make you need to write a lot of custom completion conditions, if it weren't for **modifiers**.

## Modifiers
Modifiers are functions you can call on a `TStep` type that will change it's behavior when it is being solved. Say in the example in the introduction you have your `INTERACT_OBJECT` step named `step`, then to edit it to make it wait until it is in the right region, you would call `step.CustomWaitTile(tile, range)` where it would wait until it reaches said tile within the specified range. If in the case of a dungeon, the coordinates are separated by long distances, you'd set it high, and if you are crossing something like an agility obstacle, you'd not want to set the range too high.

### List of all current modifiers

* `TStep.CustomizeNPC`
  * What does it do: It uses a user specified `TRSNPCV2` for the NPC related steps, rather than an NPC from the database.
  * Works on step types: `INTERACT_NPC`, `KILL``, 'USE_ON_NPC'
  * Parameters: `npc: TRSNPCV2`
  * When to use: whenever the database doesn't include the NPC, or the coordinates or wander range are not properly setup. Or perhaps if there are many NPC's in the area and you need to use colors to find the right one.
* `TStep.CustomizeObject`
  * What does it do: It uses a user specified `TRSObjectV2` for the object related steps, rather than an object from the database.
  * Works on step types: `INTERACT_OBJECT`
  * Parameters: `object: TRSObjectV2`
  * When to use: whenever the database doesn't have the object you want. Happens pretty often in quests, for any 'non-static' object like a lever that can be in two positions or a door that cannot be opened or closed.
* `TStep.CustomizeColor`
  * What does it do: It uses a user specified color whenever interacting with an object or NPC.
  * Works on step types: `INTERACT_NPC`, `KILL`, `INTERACT_OBJECT`, 'USE_ON_NPC'
  * Parameters: `colorarray: TCTS2ColorArray`
  * When to use: Useful when using NPC's or objects that are in the database but the color information on them is really bad.
* `TStep.CustomWaitTile`
  * What does it do: Waits until reaching a specified range around a specified coordinate. Step will be a success when reaching it and failure when not reaching it.
  * Works on step types: `INTERACT_NPC`, `CLICK_TILE`, `INTERACT_OBJECT`, 'USE_ON_NPC', `WALK`, `CONVERSATION`
  * Parameters: `coord: TPoint; waitRange: Integer = 5`
  * When to use: Whenever you want to be sure that you have reached a certain spot after a step. Whenever you can: use this! It will make your script a lot more robust!
* `TStep.CustomWaitItem`
  * What does it do: Waits until you have a certain item in your inventory.Step will be a success when obtaining it and failure when not obtaining it.
  * Works on step types: `INTERACT_NPC`, `KILL`, `INTERACT_OBJECT`, 'INTERACT_INVENTORY', `CONVERSATION`, `QUERY`, `COMBINE`, `WAIT`, `CLICK_TILE`, `USE_ONE_NPC`, `CUSTOM`
  * Parameters: `item: TRSItem; maxTime: Integer = 5000`
  * When to use: Makes obtaining items at any part in the quest more robust. Works on almost any step, except the ones that have this functionality by default, like a `LOOT` step.



