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

### Unique Nodes

Unique nodes provide effects that cannot normally be obtained elsewhere, or
effects that are otherwise exceptionally rare.

Unlike ordinary Skill Tree nodes, their primary purpose is not to provide
larger numerical bonuses. Instead, they unlock content, introduce new
mechanics, or fundamentally alter existing mechanics.

Unique nodes can, for example, unlock additional Towers for use during runs.
Their placement within the Skill Tree allows these Towers and other unique
mechanics to be gated behind different amounts and types of progression.

Unlike other nodes, a Unique node can require a connected node of any specific
rarity to be unlocked before it becomes available. This allows the required
rarity to determine how deeply into progression a Unique effect is gated.

For example, a Unique node requiring a connected Legendary node will be
significantly harder to reach than one requiring only a connected Rare node.

Some Unique nodes may significantly change how a mechanic works rather than
being strictly beneficial, allowing them to enable different strategies and
play styles.

### Path Generation

General progression can unlock additional ways of influencing Path Growth and
the selection of Path Tiles.

These perks should primarily provide additional information, choices or ways
of manipulating Path Tile offers rather than directly determining the generated
path.

## Skill Points

Skill Points are divided by Damage Type:

- Piercing
- Hack
- Blunt
- Fire
- Nature
- Cold
- Lightning

Experience towards a Damage Type's Skill Points is earned by dealing Base
Damage of that Damage Type to Monsters.

Base Damage is used rather than modified damage so that bonuses obtained
through the Skill Tree do not themselves increase the rate at which further
Skill Points are earned.

Higher difficulties provide Monsters with more Health, creating more
opportunities to deal Base Damage and therefore potentially earn more Skill
experience during a run.

Skill Tree nodes can require one or more types of Skill Points. Their costs
should reflect the mechanics or Damage Types associated with the node.
