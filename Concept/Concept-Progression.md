# Meta-Progression

The Games Meta-progression consists of two things.

1. Upgrades in town buildings.
2. A skill tree, similar to the passive skill tree of [Path of Exile](https://store.steampowered.com/app/238960/Path_of_Exile).

All Meta-progression is bough with [Tribute](Concept-Resources), collected by *Worshippers*.

## Upgrades

## Skill Tree

The skill tree is divided into section, for each [Pantheon](Concept-Description) that exists.

### Perks

Perks bought in one section, has the strongest effect on things related to that **Pantheon** the perk is in. E.g a perk that grants *+1*, will only grant *+0.75* to things outside the **Pantheon** of the perk.

Perks can come in multiple rarities, as listed below.

- Common, grey.
- Uncommon, green.
- Rare, blue,
- Epic, purple.
- Legendary, Orange.
- Unique, Golden.

A normal stat perk can come in al up to legendary rarity, and will at minimum have a legendary rarity.
Normal stat perks nodes, with multiple rarities are indicated with concentric rings of the matching colours.
The ring will be using dashed lines, if the rarity has not been unlocked yet, and solid line when unlocked.
A normal stat perk does not have to start with a common node, and could e.g just start at epic.
Stat perk nodes are defined via a static bonus for the lowest rarity that is part of it
Higher rarities will then have a multiplier to that value, which ramps up in size the higher the rarity.
An example node configuration can be seen below. Note that what stat it would effect is irrelevant for this example.

- Common: 6%
- Uncommon: 1.2x -> 6% x 1.2 = 7.2%
- Rare: 1.5x -> 6% x 1.5 = 9%
- Epic: 1.9x -> 6% x 1.9 = 11.4%
- Legendary: 2.4x -> 6% x 2.4 = 14.4%

Say you then choose to unlock all five rarities of this perk, you would then get 6% + 7.2% + 9% + 11.4% + 14.4% of what ever stat benefit it gave.

To unlock a perk node of a particular rarity, a previous node of the desired rarity has to be unlocked.
Lines between nodes will indicate the highest unlocked rarity via their colour.

Unique perk node, are unique in that they can ask for any specific rarity connection, as a requirement for unlocking.
This means a Unique node asking for a Legendary node, will be miles harder to unlock, than e.g. one requiring a Rare connected node.
