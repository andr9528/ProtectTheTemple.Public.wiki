# Skill Tree

## Skill Tree Generation

The Skill Tree should be generated from the relationships defined by the Skill Nodes rather than being manually laid out as a complete tree.

Despite being presented to the player as a Skill Tree, the underlying structure is a graph because a `SkillNode` can reference multiple Parent Nodes.

The base game is currently expected to provide one central Skill Node that is always unlocked. The remainder of the Skill Tree expands outward from this node through Parent Node relationships.

Content Packs can add additional branches and connections by defining Skill Nodes and connecting them to existing accessible nodes through their Parent Node references.

See [Content Packs](Content-Packs.md) for pack dependencies and entity reference resolution, and [Effects and Tags](Effects-and-Tags.md) for the targeting rules of node effects.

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
