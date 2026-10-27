# Developer Notes

This page collects implementation-oriented notes for **Protect The Temple**. The Concept pages describe how the game is intended to work from a gameplay perspective, while this page records current technical plans and implementation ideas.

These notes are expected to evolve as development progresses.

The notes are written mostly by Ai, from extensibly described ideas and/or thoughts, to help give it some structure.

## Save Modes

Each save is permanently associated with either Online or Offline mode, selected during save creation.

- Save modes are immutable after creation.
- Online and Offline saves maintain separate progression.
- Both save modes support the same Content Pack system.
- Online saves use server-authoritative services for features requiring verification, including the Monthly Activity Bonus and Leaderboards.
- Offline saves do not submit progression or competitive results to online services.
- Offline saves cannot be converted into Online saves.

### Online Run Connectivity

Online saves require an active connection to the server when starting a run, but do not require a continuous connection throughout gameplay.

- When starting a run, the server provides an authoritative UTC timestamp.
- The timestamp determines eligibility for time-dependent features, including the Monthly Activity Bonus.
- Once a run has started successfully, temporary or permanent connection loss does not interrupt gameplay.
- Any Experience multiplier granted at the start of the run remains active for its entire duration, regardless of subsequent connection status.
- When a run ends, its score is submitted to the Leaderboard if the player is connected to the server.
- If the player is offline when the run ends, the score is not submitted to the Leaderboard.
- Scores from runs completed while offline are not queued for later submission.

Online saves retain their Online identity regardless of temporary connection loss.

### Open Design Questions

- Whether Online saves are stored entirely server-side or synchronized between local and remote storage.
- How temporary connection losses are handled during Online runs.
- Whether Online saves can be accessed from multiple devices.

## Content Packs

Content Packs are the unit used to provide game content. Official content and third-party content should use the same underlying system where practical.

A `ContentPack` has a stable string `Id` and a display name. Content belonging to the pack references the pack it originates from.

Example official pack:

```text
Name: Guard the Temple: Greeks
Id:   GuardTheTemple.Greeks
```

The `GuardTheTemple` prefix is reserved for official content. Third-party creators may use their own namespace, for example:

```text
TheirDeveloperHandle.WhatEverPantheonTheyAreMaking
```

The pack ID must be unique.

### Enabled Content

The game-side `ContentPack` can have an `Enabled` value. Because loaded entities know which Content Pack they originate from, this can be used to control whether the content belonging to a pack is available in the game.

Dependency behaviour when enabling or disabling packs still needs to be defined.

#### Skill Tree Points and Disabled Content Packs

When disabling a Content Pack, any allocated Skill Nodes that become invalid because of the removed nodes are also automatically refunded.

This validation continues recursively until all remaining allocated nodes satisfy their Parent Requirements.

Nodes with multiple parents remain allocated if their requirements can still be satisfied through other enabled nodes.

Re-enabling a Content Pack does not automatically restore previously refunded allocations.

### Declared Content

A `ContentPack` contains booleans indicating which supported entity types are included by the pack and therefore which JSON files are expected to exist.

This allows the loader to distinguish between a pack intentionally containing no entities of a given type and a pack declaring content whose JSON file is missing.

Some currently expected content entities are:

- `ContentPack`
- `ContentPackDependency`
- `Blessing`
- `Tower`
- `SkillNode`
- `God`
- `Monster`

More entity types will be added as the game's data model develops.

## Content Pack Dependencies

A `ContentPack` can have multiple `ContentPackDependency` entities.

Each dependency belongs to the pack declaring it and references another Content Pack by its string ID.

Dependencies make content from the referenced pack available to the dependent pack. They also participate in entity ID resolution.

Version requirements, dependency loading order and behaviour when dependencies are disabled or missing still need to be defined.

## Entity IDs and References

Entities are connected through string IDs rather than serialized object relationships.

For example, a `SkillNode` can reference its parent Skill Node through an ID.

Every entity ultimately has a globally unique, fully qualified ID containing the ID of the Content Pack it originates from.

For example:

```text
GuardTheTemple.Greeks.Zeus.LightningMastery
```

This prevents two unrelated Content Packs that both define `Zeus.LightningMastery` from being inherently incompatible.

### Short IDs

Within a Content Pack, references may use shorter IDs when the target can be resolved unambiguously from the pack itself or its dependencies.

For example, a pack depending on `GuardTheTemple.Greeks` may reference:

```text
Zeus.LightningMastery
```

instead of:

```text
GuardTheTemple.Greeks.Zeus.LightningMastery
```

A Content Pack cannot declare a new entity with a short ID that is already made available through one of its dependencies.

### Dependency Resolution

The same entity may be exposed through multiple dependency paths without creating an ambiguity.

For example, if two dependencies both ultimately expose:

```text
GuardTheTemple.Greeks.Zeus.LightningMastery
```

then the short reference:

```text
Zeus.LightningMastery
```

still resolves to one underlying entity and is valid.

If multiple dependencies expose the same short ID but the matches originate from different entities, the short ID is ambiguous.

For example:

```text
GuardTheTemple.Greeks.Zeus.LightningMastery
OtherDeveloper.Greeks.Zeus.LightningMastery
```

If both are accessible dependencies, a reference to:

```text
Zeus.LightningMastery
```

is invalid. The creator must use the fully qualified ID of the intended entity.

In general, a short ID is valid when all matches ultimately resolve to the same fully qualified ID. If multiple distinct fully qualified IDs match, a fully qualified reference is required.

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

## Skill Tree Generation

The Skill Tree should be generated from the relationships defined by the Skill Nodes rather than being manually laid out as a complete tree.

Despite being presented to the player as a Skill Tree, the underlying structure is a graph because a `SkillNode` can reference multiple Parent Nodes.

The base game is currently expected to provide one central Skill Node that is always unlocked. The remainder of the Skill Tree expands outward from this node through Parent Node relationships.

Content Packs can add additional branches and connections by defining Skill Nodes and connecting them to existing accessible nodes through their Parent Node references.

### Multiple Parent Nodes

A `SkillNode` can define multiple Parent Nodes.

This allows different branches of the Skill Tree to split and later reconnect. It also allows nodes to exist between otherwise distinct regions of the Skill Tree.

For example, a node representing an Apollo and Artemis synergy could reference nodes from both the Apollo and Artemis regions as its parents. The generated layout can use these relationships to position the crossover node between those regions.

Multiple Parent Nodes also allow several possible routes to lead toward the same part of the Skill Tree rather than every node having exactly one possible path from the central node.

### Parent Requirements

A Skill Node with multiple parents defines how many of those Parent Nodes must be unlocked before the node itself can be unlocked.

The supported requirements should include:

- **Any**
  - At least one Parent Node must be unlocked.
  - This allows multiple alternative paths to reach the same node.
- **All**
  - Every Parent Node must be unlocked.
  - This allows branches to converge and can be used for nodes requiring investment into multiple regions.
- **Minimum**
  - A specified minimum number of Parent Nodes must be unlocked.
  - For example, a node with four parents could require any three of them.

A node with only one Parent Node effectively behaves the same regardless of the Parent Requirement.

### Generated Layout

Parent relationships should be used when generating the visual position of Skill Nodes.

Nodes with a single parent can generally continue outward from their parent and the branch they belong to.

Nodes with multiple parents can be positioned relative to all of their parents. This should naturally allow crossover nodes to appear between the regions they connect.

As a result, the structure defined by Content Packs can naturally produce recognizable regions for individual Gods as well as crossover regions between them without requiring Content Pack creators to manually define coordinates for every node.

The precise layout algorithm has not yet been defined.

### Validation

Because Skill Nodes can have multiple parents, the resulting structure must be validated as a graph rather than a simple tree.

The Content Creation Tool should prevent invalid relationships such as circular dependencies between Skill Nodes.

All Parent Node references must resolve according to the normal Content Pack entity ID and dependency rules.

Runtime Skill Tree allocation validation must also ensure that every allocated node continues to satisfy its Parent Requirements.

When a node is removed, whether through manual respeccing or disabling a Content Pack, dependent allocations must be revalidated recursively.

Only allocations that no longer satisfy their requirements are refunded. Nodes that remain valid through alternative parent connections retain their allocations.

## Difficulty System

The game has five named difficulties, repeated across an unlimited number of difficulty loops. Each loop increases monster HP scaling while retaining the same five difficulty names.

### Difficulty Names and Loops

The five difficulties, in ascending order, are:

1. Normal
2. Hard
3. Expert
4. Master
5. Divine

Difficulty loops start at `0`. A difficulty is displayed using its name and loop number, for example `Normal^0`, `Divine^0`, or `Normal^1`. The number indicates the loop, not an exponent applied to monster stats.

Each loop contains all five difficulties in the same order. The difficulty order continues from `Divine^0` to `Normal^1`, then from `Divine^1` to `Normal^2`, and so on.

### Unlocking Difficulty Loops

- All five difficulties in loop `0` are unlocked by default.
- Completing wave 30 on the `Divine` difficulty of a loop unlocks **all five difficulties** in the next loop.
- Completing wave 30 on another difficulty does not unlock a new loop.
- Players may select any unlocked difficulty, including difficulties from previously unlocked loops.
- A difficulty is considered defeated when the player successfully completes wave 30 on that difficulty. Continuing into Endless mode is not required.

### Monster HP Scaling

Monster HP scales additively as difficulty increases. Each step adds a percentage of the monster's **Base HP**, rather than multiplying the previous difficulty's adjusted HP.

The increase per difficulty step depends on the loop of the **difficulty being entered**:

```text
HP increase per step = 10% + (5% × TargetLoop)
```

- `Normal^0` starts at `100%` of Base HP.
- Each step within loop `0` adds `10` percentage points to the HP multiplier.
- Each step entering or within loop `1` adds `15` percentage points.
- Each step entering or within loop `2` adds `20` percentage points.
- This pattern continues, increasing the step size by `5` percentage points per loop.
- The transition from `Divine^0` to `Normal^1` therefore adds `15` percentage points, not `10`.

Example multipliers:

| Difficulty | Monster HP multiplier |
| --- | ---: |
| Normal^0 | 100% |
| Hard^0 | 110% |
| Expert^0 | 120% |
| Master^0 | 130% |
| Divine^0 | 140% |
| Normal^1 | 155% |
| Hard^1 | 170% |
| Expert^1 | 185% |
| Master^1 | 200% |
| Divine^1 | 215% |
| Normal^2 | 235% |
| Hard^2 | 255% |
| Expert^2 | 275% |
| Master^2 | 295% |
| Divine^2 | 315% |

Difficulty-adjusted monster HP is calculated from Base HP. This preserves the distinction between the Base HP used by wave generation and the actual HP monsters have during a run.

### Saved Difficulty Progression

The game tracks two separate progression values:

- **Highest Unlocked Difficulty:** The highest difficulty the player is allowed to select. Unlocking a new loop advances this to its `Divine` difficulty, because all five difficulties become available together.
- **Highest Defeated Difficulty:** The highest difficulty on which the player has successfully completed wave 30.

Both values persist between game sessions and must not decrease when the player completes a lower difficulty.

### Open Design Questions

- Whether difficulty also modifies monster damage, movement speed, or other attributes.
- Whether higher difficulties provide additional rewards beyond the indirect Skill experience opportunities from increased monster HP.
- Whether Endless mode introduces additional scaling beyond the selected difficulty.

## Competitive Leaderboards

### Overview

- Players can compare their best performances against other players using the same combination of active Content Packs.
- Each unique combination of Content Packs has its own leaderboard, allowing players using unbalanced or intentionally overpowered packs to compete primarily against others using that same set.
- A player's best leaderboard performance is tracked separately for each Content Pack combination.

### Leaderboard Identification

- A leaderboard is identified by a unique hash of the active Content Pack identifiers.
- Content Pack identifiers must be sorted before calculating the hash, so the hash remains identical regardless of load order.
- Content Pack versions are **not** included in the hash. This intentionally allows players using different versions of the same packs to share a leaderboard, increasing the likelihood of finding other players to compete against.
- As a trade-off, changes to a Content Pack's balance may affect the comparability of records made before and after an update.
- All active Content Packs, including dependencies, should be represented in the set.

### Leaderboard Records

Each record contains:

- **Steam ID:** Uniquely identifies the player.
- **Content Pack Hash:** Identifies the leaderboard associated with the active Content Pack combination.
- **Highest Defeated Difficulty:** The difficulty completed in the recorded run, including its loop.
- **Highest Completed Wave:** The highest wave successfully completed in that same run, including Endless waves.
- **Achievement Timestamp:** The date and time when the performance was achieved, stored in UTC.

- The difficulty, wave, and timestamp must all refer to the **same run**. Achievements from separate runs must not be combined into a single record.
- A player retains their best record for each Content Pack combination, based on the ranking rules below.

### Ranking Rules

Records are sorted in the following order:

1. **Highest Defeated Difficulty**, descending. Higher difficulty tiers and loops rank above lower ones.
2. **Highest Completed Wave**, descending. When the difficulty is equal, the player who completed more waves ranks higher.
3. **Achievement Timestamp**, ascending. When both difficulty and wave are equal, the earlier achievement ranks higher.

- Difficulty is compared using its progression order across loops, rather than by its display name.
- Only **completed** waves count. Reaching a wave without completing it does not increase the record.
- Achievement timestamps are displayed after the wave count on the leaderboard.

#### Example Leaderboard

| Rank | Player | Difficulty | Completed Wave | Achieved (UTC) |
| --- | --- | --- | --- | --- |
| 1 | Player A | Divine² | 42 | 07-10-2026 14:30 |
| 2 | Player B | Master² | 67 | 05-10-2026 09:15 |
| 3 | Player C | Divine¹ | 103 | 01-10-2026 18:45 |
| 4 | Player D | Expert¹ | 35 | 28-09-2026 12:00 |

*Illustrative records from players using the same Content Pack combination.*

### Leaderboard Integrity and Moderation

The Leaderboard system should discourage cheating through reasonable validation and moderation rather than attempting to make cheating entirely impossible.

The primary objective is to make cheating sufficiently difficult and unrewarding that most players have little incentive to attempt it.

- Submitted Leaderboard scores may be automatically checked for suspicious results.
- Suspicious scores are flagged for moderation rather than automatically deleted.
- Moderators may review, verify, and remove scores determined to be illegitimate.
- Exceptionally high waves completed in unrealistically short periods should be flagged.
- Statistical comparisons should account for the active Content Pack combination.
- Legitimate but unusually strong runs should not be penalized simply for outperforming other players.

The exact validation thresholds and moderation procedures remain to be determined.

#### Run Duration

Run duration is measured exclusively during the Defence Phase.

- Timing begins when a Defence Phase starts.
- Timing stops when that Defence Phase ends.
- Time spent in the Economy Phase does not contribute to run duration.
- Total run duration is the sum of all Defence Phase durations during that run.
- Individual Defence Phase durations may be collected as optional gameplay statistics.

This ensures that players are compared based on active combat time rather than time spent making strategic decisions between waves.

### Optional Gameplay Statistics

Players using Online saves may optionally share anonymized gameplay statistics to help establish expected run performance and identify suspicious Leaderboard submissions.

Participation is voluntary and can be disabled by the player.

#### Statistical Baselines

Expected wave completion times are calculated using a trimmed arithmetic mean.

- Recorded completion times are sorted from fastest to slowest.
- The fastest 5% and slowest 5% of observations are excluded.
- The arithmetic mean is calculated from the remaining 90%.
- Statistics are grouped by active Content Pack combination, Difficulty, and Wave.
- Statistical baselines are used to identify potentially suspicious Leaderboard submissions, not to automatically determine cheating.

The minimum sample size required for a reliable baseline and the threshold for flagging suspicious results remain to be determined.

#### Statistics Sharing Configuration

Statistics sharing is configured independently for each Online save.

- The setting may only be changed when no run is active.
- The setting remains unchanged throughout an active run.
- When enabled, the player receives the Statistics Sharing Experience Bonus and contributes gameplay statistics.
- When disabled, no optional gameplay statistics are collected or submitted.
- The setting does not affect Leaderboard eligibility.
- Offline saves do not support statistics sharing or its associated Experience bonus.

### Collected Statistics

For each completed wave, the system may collect:

- The active Content Pack combination, identified by its existing Content Pack hash.
- The wave number and difficulty.
- The time required to complete the wave.

These statistics can be aggregated to establish expected completion times for different wave and difficulty combinations.

### Suspicious Score Detection

When a player submits a Leaderboard score, the system may compare the run's total duration against expected completion times derived from previously collected statistics.

- Expected completion times should be calculated using statistics from runs with the same active Content Pack combination.
- Scores significantly faster than the expected completion time may be flagged for moderation.
- Statistical outliers are not automatically considered illegitimate.
- Insufficient statistical data should not be treated as evidence of cheating.
- Players who decline statistics collection remain eligible for the Leaderboards.

Statistical collection and Leaderboard participation are independent features. Players are not required to share optional gameplay statistics to submit competitive scores.

### Open Design Questions

- How should manipulated or fabricated leaderboard submissions be detected or prevented?
- Should the client submit records directly, or should the server verify some or all of a run's results?
- Should the leaderboard distinguish between verified and unverified records?

## Content Creation Tool

A public Content Creation Tool is planned to help users create Content Packs.

The tool will broadly mirror the entity structure used by the game, but its entities do not need to be identical to the game's runtime entities.

### Database

The Content Creation Tool will use an Entity Framework Core powered database while a Content Pack is being authored.

The database provides structured relationships and validation during content creation. Among other things, this should reduce mistakes such as typos in string references.

The database is an authoring implementation detail and is not itself the Content Pack format.

### DTOs

The Content Creation Tool works with DTOs representing the data required to define game content.

These DTOs do not necessarily contain every property present on the equivalent game-side runtime entities. Their purpose is to contain the information that Content Pack creators need to define.

This creates a separation between:

1. The authoring model used by the Content Creation Tool.
2. The serialized model exported as Content Pack files.
3. The runtime model used internally by the game.

These models may resemble each other without being required to remain identical.

## Export Format

The Content Creation Tool exports a Content Pack as multiple JSON files rather than one large serialized object graph.

There is a separate JSON file for each entity type that the Content Creation Tool can affect and that the `ContentPack` declares as being present.

The exported Content Pack also contains assets and localization data required by its entities.

The exact directory and file structure has not yet been defined.

## Localization

Display-facing text should support translation through the Content Creation Tool.

For example, the `Name` associated with a `ContentPack` may ultimately be a translation key rather than directly containing text such as:

```text
Guard the Temple: Greeks
```

Translations would then be included in the exported Content Pack.

The same localization system can be used by other entities containing player-facing text.

## Assets

Content Packs can include assets required by their entities.

Entities reference those assets rather than embedding them directly into their JSON data. For example, a `Tower` can reference the asset containing its 3D model.

The Content Creation Tool should include referenced assets in the resulting Content Pack when exporting it.

The supported asset types, asset ID/path format and final directory structure still need to be defined.

## Game-side Loading

The game will need to discover Content Packs, read their declarations, resolve dependencies, load their JSON data and assets, and resolve string references into the runtime model.

The precise loading pipeline has not yet been defined.

Validation should distinguish between invalid content and intentionally absent content. Examples include:

- A Content Pack declares an entity type but its JSON file is missing.
- A referenced entity cannot be found.
- A short entity ID resolves to multiple different fully qualified IDs.
- A Content Pack attempts to define an ID already provided through an accessible dependency.
- A required Content Pack dependency is missing.

## Gameplay Presentation Notes

### Blessing God Selection

God selection for Blessings could be visualized as a single-wheel slot machine. The size of each section would correspond to the number of tokens belonging to that god.

While the wheel is spinning, the currently pointed-at god could be shown beside it.

The player should also be able to open a view showing the current number of tokens belonging to each god.

## Open Design Questions

The following implementation details have deliberately not been finalized yet:

- Dependency version requirements.
- Dependency loading order.
- Behaviour when enabling a Content Pack whose dependencies are disabled.
- Behaviour when disabling a Content Pack required by another enabled pack.
- Localization key format and exported translation file structure.
- Asset reference format and directory structure.
- Exact JSON file names and Content Pack directory layout.
- Runtime loading and validation pipeline.
