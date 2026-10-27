# Content Creation Tool

A public Content Creation Tool is planned to help users create Content Packs.

The tool will broadly mirror the entity structure used by the game, but its entities do not need to be identical to the game's runtime entities.

See [Content Packs](Content-Packs.md) for the runtime pack model, dependencies, and entity identifiers. See [Effects and Tags](Effects-and-Tags.md) and [Skill Tree](Skill-Tree.md) for the rules governing authored effects and nodes.

## Database

The Content Creation Tool will use an Entity Framework Core powered database while a Content Pack is being authored.

The database provides structured relationships and validation during content creation. Among other things, this should reduce mistakes such as typos in string references.

The database is an authoring implementation detail and is not itself the Content Pack format.

## DTOs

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
