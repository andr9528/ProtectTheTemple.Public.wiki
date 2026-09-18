# Description

## Inspiration Source

Parts of the game are inspired by other games, including but not limited to.

- [Nordhold](https://store.steampowered.com/app/3028310/Nordhold).
- [Path of Exile](https://store.steampowered.com/app/238960/Path_of_Exile).
- [Age of Mythology Retold](https://store.steampowered.com/app/1934680/Age_of_Mythology_Retold).

## Genre

The game is a Tower Defence Rougelite. It uses different **Pantheons** (Greek, Egyptian, Norse, etc.) as the basis for towers, effects, looks, etc.

### Pantheons

The following order of Pantheon is the order that Pantheon will be added. Others not listed here might get added in the future.

- Greek
- Norse
- Egyptian

## Gameplay

During a run, there are two phases, **Economy** and **Defence**, just like in Nordhold.
Before starting a run, the player will be asked to select a **Pantheon**. The selected pantheons has a few minor effects on a run.

- It effect which buildings are in the town.
- It slightly boost towers matching the **Pantheon**.
- It effects the visual look of the town and tiles generated at the start up **Defence** phase.
  - Temperate Landscape for Greek.
  - Desert Landscape for Egyptian.
  - Snowy Landscape for Norse.

A standard run consists of 30 waves, with a boss appearing every 5 waves.
Wave 30 contains the final boss. After defeating it, the player can either
complete the run or continue into Endless mode.

See [Run Structure](Concept-Run-Structure) for details about waves, victory,
path growth and other rules governing a run.

### Economy

During **Economy** phase, you are able to construct towers by the path, construct collection sites by the path, buildings in the town, hire new workers, assign or re-assign works to jobs, upgrade buildings or towers, etc.

### Defence

At the start of the **Defence** phase a new path tile is generated connected to one of the path openings.

If that new tile would result in a tile with not available new tiles after it, then i will form an exit *Underworld Passage* creating a secondary tile elsewhere, up against other existing path tiles. The secondary tile will hold an *Underworld Passage* entrance, where from the path can continue being build. Monsters that travel through an *Underworld Passage* will recover some amount of their missing health upon exiting the *Underworld Passage*.

Flying Monsters will not enter the *Underworld Passage*, and instead just fly strait over all other terrain from the entrance *Underworld Passage* to the exit *Underworld Passage*, and therefore also not gain any benefits from exiting the *Underworld Passage*.

During **Defence** phase, you are able to construct towers by the path and upgrade them. *Monsters* will spawn at the end of the paths, and attempt to reach the town, wherein a Temple to the Gods stands tall, and must be protected at all costs.

Damage dealt to the Temple persists between waves and can be repaired through
Town Buildings.

Towers can be repositioned until they have participated in a Defence phase.
After this, their position is permanent, although they can still be sold.

See [Run Structure](Concept-Run-Structure) for further details.

Before each Defence phase, the path is extended. The player is offered a
limited choice between randomly generated Path Tiles, with previously rejected
tiles providing additional options.

See [Run Structure](Concept-Run-Structure) for details about Path Growth.

## Implementation

Many parts of the game should be implemented using a Data Driven Approach, which should enable easy modding.

Things that should be implemented as a data driven element include the following.

- [Monsters](Concept-Monsters)
- [Blessings](Concept-Blessings)
- [Towers](Concept-Buildings-Towers)
- [Perks](Concept-Progression)
