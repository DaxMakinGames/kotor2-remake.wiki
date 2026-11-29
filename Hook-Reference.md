Every hook the game offers, 50 in all. **Modifiers** change a value before the game uses it: every mod that hooked one gets it in load order. **Events** tell every listening mod that something happened. See [Hooks explained](https://github.com/DaxMakinGames/kotor2-remake/guides/hooks.md) for how to use them.

## Game flow

| Hook | Kind | What it's for |
|---|---|---|
| [game_started](Hook-game_started) | event | A game has begun: a new one, once character creation finishes, or a saved one, once it has finished loading. |
| [level_loaded](Hook-level_loaded) | event | A level has finished loading and the player is in it. |
| [level_leaving](Hook-level_leaving) | event | The player is about to leave a level for another one. |
| [heartbeat](Hook-heartbeat) | event | Every six-second round of play, the original game's own heartbeat. Not during conversations. |
| [paused](Hook-paused) | event | The pause menu has opened or closed. |
| [run_finished](Hook-run_finished) | event | The end of what's playable: the demo's end screen, as the story leaves for the Ebon Hawk. |
| [can_load](Hook-can_load) | modifier | Whether the player may load a save mid-game: the pause menu's Load button, and the game-over screen's Load Checkpoint. |

## Combat and survival

| Hook | Kind | What it's for |
|---|---|---|
| [attack_bonus](Hook-attack_bonus) | modifier | The attack bonus for one attack roll, the d20 roll plus this against the target's defense. |
| [defense](Hook-defense) | modifier | Someone's defense, what an attack roll must reach to hit them. |
| [damage_dealt](Hook-damage_dealt) | modifier | Damage about to be taken, after resistances. Every kind passes here: blows, shots, grenades, Force powers and scripts. |
| [can_attack](Hook-can_attack) | modifier | Whether an attack happens at all, asked before the roll. Return false to hold it back. |
| [attack_made](Hook-attack_made) | event | An attack roll has been made against a creature, and whether it hit. |
| [deflect_chance](Hook-deflect_chance) | modifier | The chance that a ranged hit is turned aside by its target. |
| [deflected](Hook-deflected) | event | A bolt was turned aside, with the damage it would have done. |
| [damaged](Hook-damaged) | event | Someone has taken damage. |
| [died](Hook-died) | event | A creature has died (not a party member going down). |
| [player_down](Hook-player_down) | event | The player has fallen. Unless a mod steps in, a companion can come and revive them. |
| [regen_rate](Hook-regen_rate) | modifier | How fast health comes back out of combat, in points per second. |
| [shield_rate](Hook-shield_rate) | modifier | How fast the player's shield recharges, in points per second. |
| [heal_amount](Hook-heal_amount) | modifier | How much a medpac or repair kit heals. |
| [enemy_think](Hook-enemy_think) | modifier | Seconds between the enemies' decisions: who to fight, where to move, when to throw. |
| [npc_scene](Hook-npc_scene) | modifier | The scene a creature in a level is made from: a mining droid, a droid, a person, or a mod's own kind. |
| [npc_spawned](Hook-npc_spawned) | event | A creature has been placed in a level and its model built: anyone but the player and companions. |

## Character and progress

| Hook | Kind | What it's for |
|---|---|---|
| [xp_award](Hook-xp_award) | modifier | Experience about to be given, for a kill or by the story. |
| [skill](Hook-skill) | modifier | A character's total in a skill, used everywhere the game checks one: locks, computers, crafting, conversation. |
| [force_cost](Hook-force_cost) | modifier | What a Force power costs to use. |
| [level_up](Hook-level_up) | event | Someone has taken a level. |
| [item_added](Hook-item_added) | event | Items have gone into the party's inventory. |
| [item_removed](Hook-item_removed) | event | Items have left the party's inventory: used, sold, broken down or taken by a script. |
| [can_equip](Hook-can_equip) | modifier | Whether someone may put an item on. |
| [crafting_cost](Hook-crafting_cost) | modifier | The components or chemicals an item takes to make at a workbench or lab station. |

## Story and world

| Hook | Kind | What it's for |
|---|---|---|
| [conversation_started](Hook-conversation_started) | event | A conversation has begun. |
| [conversation_ended](Hook-conversation_ended) | event | A conversation has ended, after its last scripts ran. |
| [global_changed](Hook-global_changed) | event | One of the story's global numbers or booleans has changed. This is how the original scripts record progress. |
| [door_opened](Hook-door_opened) | event | A door has opened, by anyone or any script. |
| [container_opened](Hook-container_opened) | event | The player has opened a container: a footlocker, a corpse, a crate. |
| [script_run](Hook-script_run) | event | One of the original game's scripts is about to run. |
| [journal_updated](Hook-journal_updated) | event | A quest's entry in the journal changed (a script's AddJournalQuestEntry moved it to another state). |

## Companions and alignment

| Hook | Kind | What it's for |
|---|---|---|
| [influence_change](Hook-influence_change) | modifier | How much a companion's influence moves when a conversation or script changes it (ModifyInfluence). |
| [influence_changed](Hook-influence_changed) | event | A companion's influence moved, after it was kept within 0 to 100. The game also says "Influence gained" or "lost" on screen. |
| [alignment_change](Hook-alignment_change) | modifier | How far an alignment shifts: the player's, or a companion's (their own, or following the player's when influence pulls them). |
| [alignment_changed](Hook-alignment_changed) | event | An alignment shifted. |
| [dark_stage](Hook-dark_stage) | modifier | How deep the dark side's marks show on the player's face: 0 for none, 1 to 4 for the four textures heads.2da gives each head (evil, very evil and so on). |

## Stores and minigames

| Hook | Kind | What it's for |
|---|---|---|
| [store_price](Hook-store_price) | modifier | What an item costs to buy at a store, or what the store pays for it. |
| [store_bought](Hook-store_bought) | event | The player bought an item. |
| [store_sold](Hook-store_sold) | event | The player sold an item. |
| [minigame_started](Hook-minigame_started) | event | A minigame has begun: "turret" (the Ebon Hawk's gun on Peragus), "swoop" (the races on Telos and Nar Shaddaa) or "pazaak" (once the side deck is picked and the first card is dealt). |
| [minigame_finished](Hook-minigame_finished) | event | A minigame has ended. |

## Lightsabers and forms

| Hook | Kind | What it's for |
|---|---|---|
| [form_bonus](Hook-form_bonus) | modifier | One of a form's numbers, as it applies right now: a lightsaber form (Shii-Cho to Juyo) or a Force form (Force Channel to Force Mastery). |
| [form_changed](Hook-form_changed) | event | Someone took up a form, or let one go. |
