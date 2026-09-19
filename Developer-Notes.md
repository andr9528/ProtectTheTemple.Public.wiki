# Developer Notes

This page collects implementation-oriented notes for **Protect The Temple**. The Concept pages describe how the game is intended to work from a gameplay perspective, while this page records current technical plans and implementation ideas.

These notes are expected to evolve as development progresses.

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
