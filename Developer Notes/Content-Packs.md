# Content Packs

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

## Enabled Content

The game-side `ContentPack` can have an `Enabled` value. Because loaded entities know which Content Pack they originate from, this can be used to control whether the content belonging to a pack is available in the game.

Dependency behaviour when enabling or disabling packs still needs to be defined.

See [Skill Tree](Skill-Tree.md) for how invalidated node allocations are recursively refunded.

### Skill Tree Points and Disabled Content Packs

When disabling a Content Pack, any allocated Skill Nodes that become invalid because of the removed nodes are also automatically refunded.

This validation continues recursively until all remaining allocated nodes satisfy their Parent Requirements.

Nodes with multiple parents remain allocated if their requirements can still be satisfied through other enabled nodes.

Re-enabling a Content Pack does not automatically restore previously refunded allocations.

## Declared Content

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

## Game-side Loading

The game will need to discover Content Packs, read their declarations, resolve dependencies, load their JSON data and assets, and resolve string references into the runtime model.

The precise loading pipeline has not yet been defined.

Pack exports are described in [Content Creation Tool](Content-Creation-Tool.md); effect targeting for loaded content is covered in [Effects and Tags](Effects-and-Tags.md).

Validation should distinguish between invalid content and intentionally absent content. Examples include:

- A Content Pack declares an entity type but its JSON file is missing.
- A referenced entity cannot be found.
- A short entity ID resolves to multiple different fully qualified IDs.
- A Content Pack attempts to define an ID already provided through an accessible dependency.
- A required Content Pack dependency is missing.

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
