A game mode is usually a handful of modifiers, a setting or two, and maybe a new-game choice. Here's how the common
ones are put together. [Hardcore](Example-Hardcore) is a complete one.

## Harder

| Change | Hook |
|---|---|
| Enemies hit harder | [damage_dealt](Hook-damage_dealt) where the victim is the player or the party |
| Enemies hit more often | [attack_bonus](Hook-attack_bonus) where the attacker is hostile |
| No healing over time | [regen_rate](Hook-regen_rate) → 0 |
| Weaker medpacs | [heal_amount](Hook-heal_amount) |
| Slower shields | [shield_rate](Hook-shield_rate) |
| Costlier Force powers | [force_cost](Hook-force_cost) |
| Quicker enemies | [enemy_think](Hook-enemy_think) |

## Easier (story mode)

The same hooks the other way. You take half damage, hit 3 more often, and regenerate in combat too:

```gdscript
extends KotorMod

func _party(n) -> bool:
	return n is Node and (n.is_in_group(&"player") or Kotor.party.has(n))

func _mod_ready() -> void:
	hook(&"damage_dealt", func(d: int, ctx: Dictionary) -> int: return maxi(d / 2, 1) if _party(ctx["victim"]) else d)
	hook(&"attack_bonus", func(b: int, ctx: Dictionary) -> int: return b + 3 if _party(ctx["attacker"]) else b)
	hook(&"xp_award", func(xp: int, _ctx: Dictionary) -> int: return roundi(xp * 1.5))
```

## Ironman

- A new-game choice: `add_new_game_choice(&"ironman", ...)`.
- Hide loading: [can_load](Hook-can_load) returns false.
- End the run when you fall: [player_down](Hook-player_down) calls `Kotor.all_is_lost()`.

## Survival

- **Hunger and fatigue** live in [save_data()](Saving-a-Mods-State).
- **[heartbeat](Hook-heartbeat)** and **[level_leaving](Hook-level_leaving)**
  lower them.
- **[skill](Hook-skill)** and **[attack_bonus](Hook-attack_bonus)** drop as they
  fall.
- **Ration items** are added with [add_item](Adding-Items). Using one raises the values; listen for
  [item_removed](Hook-item_removed).
- **A HUD bar:** add a `CanvasLayer` scene from your mod when [level_loaded](Hook-level_loaded) fires.

## Randomizer

A seed chosen as a new-game choice and stored in `save_data()`, so reloading gives the same layout. Shuffle starting
gear and stats on `game_started`. Shuffling loot and enemies needs the `container_loot` and `creature_spawn` hooks,
which are planned. Never move items or creatures marked `plot`: the story needs them where they are.
