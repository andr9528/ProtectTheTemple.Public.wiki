# Effects and Tags

## Tags and Effect Targeting

Tags are used to identify groups of content that effects can target.

Tags cannot be created directly through the Content Creation Tool. Some tags are provided by the game by default, while others are made available based on game and Content Pack data.

Tags generated from game and Content Pack data include:

- All Damage Types.
- All Resource Types.
- All Gods.

The following tags are available by default:

- `Attack Speed`
  - Targets the speed of basic attacks, which are used by most Towers.
- `Attack Range`
  - Targets the range of basic attacks.
- `Ability Range`
  - Targets the range of ability effects.
- `Rate of Casting`
  - Targets how frequently abilities can be used.
  - This should behave similarly to Ability Haste in League of Legends rather than directly reducing cooldown by a percentage. This prevents cooldowns from reaching a 100% reduction.
- `Damage`
  - Targets all Damage Types.

This allows effects to target specific combinations of content without directly referencing every affected entity.

For graph generation and node requirements, see [Skill Tree](Skill-Tree.md). For how creators author and export this content, see [Content Creation Tool](Content-Creation-Tool.md).

For example, effects could:

- Increase Piercing damage dealt by Apollo Towers.
- Increase Wood gathering rate.
- Increase the range of Artemis Towers.

### Effect Tags

A `Blessing` can contain `0..*` effects.

Each effect independently specifies the set of tags used to determine what that effect targets. Tags therefore belong to the individual effect rather than describing the Blessing as a whole.

For example, a single Blessing could contain one effect targeting:

```text
Apollo
Piercing
```

and another effect targeting:

```text
Artemis
```

The first effect would target applicable content matching both the Apollo and Piercing tags, while the second effect would independently target applicable Artemis content.

This allows the different effects belonging to the same Blessing to target completely different sets of content.

### God Tags and Blessings

The God granting a Blessing does not restrict which God tags its effects may use.

For example, a Blessing granted by Apollo may contain an effect targeting the Artemis tag. This allows relationships between Gods to be represented through Content Pack data rather than requiring special-case game logic.

This can also be combined with Blessing requirements to create cross-God combination Blessings. A Blessing granted by one God could require that the player already has a particular Blessing from another God, while its individual effects can target either or both Gods as appropriate.

Possible relationships include Apollo and Artemis, Hera and Zeus, Ares and Aphrodite, Odin and Frigg, or relationships between Gods from other Pantheons. These are examples of what the system can support rather than requirements for specific Blessings.

The source of a Blessing, its requirements, and the targets of its effects are therefore separate concepts:

- The Blessing's God determines who grants the Blessing.
- The Blessing's requirements determine when it can be offered or otherwise become available.
- Each effect's tags determine what that individual effect applies to.

### God Tags and Perks

Perks can partially apply to content belonging to other Pantheons.

This cross-Pantheon behaviour only applies to effects that do not target a God tag.

For example, an effect targeting only Piercing damage can apply to compatible Piercing content regardless of which Pantheon provides it.

An effect that additionally targets Apollo is restricted to compatible Apollo content and therefore does not carry over to equivalent content belonging to another Pantheon.

### Skill Node Targeting and Rarity

The breadth of the tags targeted by a Skill Node's effects can be used as part of balancing the Skill Tree.

Effects without a God tag can potentially benefit compatible content from every Pantheon. Skill Nodes containing these broadly applicable effects can therefore be less common and may be more appropriate for higher rarities.

The majority of Skill Nodes can instead use God tags alongside other tags to provide more focused bonuses. For example, a region of the Skill Tree associated with Apollo may primarily contain effects targeting combinations such as Apollo and Piercing.

This allows broadly useful cross-Pantheon bonuses to exist without requiring every Pantheon to provide large numbers of equivalent generic bonuses, which could otherwise cause bonuses to accumulate too quickly as additional Pantheons are installed.

## Gameplay Presentation Notes

### Blessing God Selection

God selection for Blessings could be visualized as a single-wheel slot machine. The size of each section would correspond to the number of tokens belonging to that god.

While the wheel is spinning, the currently pointed-at god could be shown beside it.

The player should also be able to open a view showing the current number of tokens belonging to each god.
