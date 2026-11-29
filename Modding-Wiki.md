> [!WARNING]
> **Early access**
> Peragus and the Harbinger, the Ebon Hawk and Telos are rebuilt, and things are **expected to be broken**: missing
> features, bugs, rough edges. The project is an **engine recreation** of KOTOR 2: the original game's levels,
> scripts and rules running as they did, without modernizing its systems more than needed. Mod support follows the
> same idea. Its API is locked for 1.0: new hooks can be added, but nothing a mod relies on is removed or changed.
> See [Current limitations](Modding-Limitations).

Mods for the KOTOR 2 remake can change how the game plays, not just how it looks. A mod can make fights harder or
easier, add game modes like Ironman, add new items and outfits, change the original game's scripts, keep its own
saved state, and add to the world: characters of its own, scenes, new levels and planets on the galaxy map. All of
that works without touching the game's files.

## Where to start

- **[Installing mods](Using-Mods)**: where to put a mod, and the Mods screen.
- **[Your first mod](Your-First-Mod)**: start from the Starter Mod, or write one in ten lines.
- **[Recipes](Modding-Recipes)**: short, complete mods for the common jobs, tested by the game.
- **[Bring a KOTOR mod over](Bring-a-KOTOR-Mod-Over)**: what carries over from the original game's mods, and how.
- **[Packing and sharing](Packing-and-Sharing-Mods)**: one `.zip` players drop in.
- **[Current limitations](Modding-Limitations)**: what mods can't do yet.
- **[Hooks explained](Hooks-Explained)**: how a mod changes the game.
- **[Hook reference](Hook-Reference)**: every hook, with its arguments and an example.

## What a mod can do

| Kind of mod | How | Guide |
|---|---|---|
| Harder or easier play | Change damage, accuracy, healing, XP and Force costs as the game uses them | [Making a game mode](Making-a-Game-Mode) |
| A game mode (Ironman, survival) | New-game choices, events, your own saved state | [Settings and choices](Mod-Settings-and-New-Game-Choices), [Saving](Saving-a-Mods-State) |
| New items, armor and outfits | Add items beside the game's own, with icons and textures | [Adding items](Adding-Items), [Outfits](Outfits-and-Textures) |
| Different story logic | Replace or wrap one of the original game's script functions | [Script functions](Replacing-Script-Functions) |
| Texture overhauls | A `textures` folder that replaces the game's textures by name | [Texture overhauls](Texture-Overhauls) |
| New models, sounds, conversations | Folders that replace the game's by name | [Recipes](Modding-Recipes), [Bring a KOTOR mod over](Bring-a-KOTOR-Mod-Over) |
| Replacing data | Ship files at the game's paths, such as `res://data/tuning.tres` | [Packing](Packing-and-Sharing-Mods) |
| Characters and scenes | Characters of your own, with a model, voice and conversation, and scenes with them | [Characters and scenes](Characters-and-Scenes) |
| New levels and planets | Levels of your own, planets on the galaxy map, doors that lead to them | [New levels and planets](New-Levels-and-Planets) |

## The examples

- **[Hardcore](Example-Hardcore)**: tougher fights and an Ironman mode. It uses most of the combat hooks.
- **[Prequel Robes](Example-Prequel-Robes)**: nine new robes added beside the game's own.
- **Starter Mod**: a template to copy and edit, in the `mods` folder beside the game (and the examples folder beside
  this wiki). It starts switched off. The two above are described here but aren't in the download.

> [!NOTE]
> **The rule every mod follows**
> Mods **add** and **hook**; they never edit the game's files. That's what lets several mods run together and be
> switched off cleanly.
