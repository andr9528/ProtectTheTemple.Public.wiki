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

### Respeccing

When removing allocated Skill Points, any other allocated nodes that no longer satisfy their Parent Requirements are automatically refunded.

This process continues recursively until all remaining allocated nodes satisfy their requirements.

Nodes with multiple parents remain allocated as long as their `Any`, `All`, or `Minimum` requirements are still satisfied.

All refunded Skill Points retain their original Damage Type.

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

## Monthly Activity Bonus

Players receive an Experience multiplier throughout their first run of each day, encouraging regular play without requiring consecutive daily activity.

- The multiplier increases based on the number of distinct days played during the current calendar month.
- The multiplier reaches its maximum after 14 active days.
- Consecutive activity is not required. Missing a day does not reset or reduce progress.
- Once the maximum multiplier is reached, it remains available on the first run of every subsequent day that month.
- The multiplier applies throughout the first run, regardless of whether the player wins or loses.
- The daily bonus is consumed when the first run begins, preventing players from intentionally losing to preserve the bonus.
- Additional runs on the same day award Experience at the normal rate.
- Monthly activity progress resets at the beginning of each calendar month.
- Daily activity and bonus eligibility reset at 00:00 UTC.
- Monthly activity progress resets at 00:00 UTC on the first day of each calendar month.
- All players share the same daily and monthly reset times, regardless of their local time zone.
- A run's daily bonus eligibility and multiplier are determined when the run begins and remain unchanged throughout that run, even if a daily or monthly reset occurs while playing.
- Daily and monthly reset times are determined using an authoritative server-provided UTC timestamp, rather than the player's local system clock.

The multiplier applies to Experience earned toward Damage Type Skill Points.

### Save Mode Eligibility

The Monthly Activity Bonus is available exclusively to Online saves.

Offline saves do not receive the multiplier or contribute toward monthly activity progress.

Daily and monthly reset times are determined using an authoritative server-provided UTC timestamp.

### Values to Determine

- Starting Experience multiplier.
- Multiplier increase per active day.
- Maximum Experience multiplier.

## Statistics Sharing Bonus

Players using Online saves may voluntarily share gameplay statistics to help improve statistical analysis and Leaderboard integrity.

As a small token of appreciation, players who enable statistics sharing receive an additional Experience bonus.

- Statistics sharing is entirely optional.
- Players who enable statistics sharing receive 5% increased Experience gain.
- The bonus applies to all runs played while statistics sharing is enabled.
- The bonus is independent of the Monthly Activity Bonus.
- Players may enable or disable statistics sharing without affecting their existing progression.
- Players who decline statistics sharing retain access to all normal Online features, including Leaderboards.
- The Statistics Sharing Bonus stacks additively with the Monthly Activity Bonus.
- Statistics sharing is configured individually for each Online save.
- Players may enable or disable statistics sharing between runs, but cannot change the setting during an active run.
- The Statistics Sharing Bonus applies to all Experience earned while the setting is enabled, regardless of whether the Monthly Activity Bonus is active.

The Experience bonus is intended as a small reward for contributing useful gameplay data, rather than a significant progression advantage.

The 5% bonus is provisional and may be adjusted during balancing.

## Save Modes

When creating a new save, players must choose between Online and Offline mode.

Both modes provide access to the same core gameplay mechanics, progression systems, and installed Content Packs.

The selected mode is permanent for that save and cannot be changed afterward.

### Online Saves

- Require an active server connection when starting a run.
- Can continue an active run if the connection is lost.
- Have access to all enabled Content Packs, including custom Content Packs.
- Qualify for the Monthly Activity Bonus.
- Can participate in competitive Leaderboards, provided the player is connected when the run ends.

### Offline Saves

- Can be played without an internet connection.
- Have access to all enabled Content Packs, including custom Content Packs.
- Use the same core gameplay and progression mechanics as Online saves.
- Do not qualify for the Monthly Activity Bonus.
- Cannot participate in competitive Leaderboards.

Offline saves are intended to provide the complete core gameplay experience without requiring an internet connection, while Online saves provide additional features that depend on server-side services.
