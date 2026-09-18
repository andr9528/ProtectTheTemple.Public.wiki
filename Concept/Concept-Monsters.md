# Monsters

See [Damage Types](Concept-Damage-Types) for details about Resistances.

- **Flying**: Flying monsters still follow the **Defence** path, but some towers will not be able to hit them.
- **Regeneration**: Monsters with Regeneration, recovers part of their missing health once a second.
- **Fast**: Faster than average monster.
- **Slow**: Slower than average monster.
- **Stunner**: Completely halts movement of nearby *Worshippers* instead of only slowing. Effect lasts for a few seconds, and is constantly re-applied while close by.
- **Jumper** Jumps into the air, counting as a **Flying** monsters for a short while.

## Wave Generation

Each wave has a total Base Monster HP budget. Monsters are randomly selected
to fill this budget, with monsters having higher Base HP being more likely to
be selected.

Difficulty modifiers affect the monsters' actual Health rather than their
Base HP. This prevents increased monster Health from also changing the Base
Monster HP budget used to generate the wave.

The player can see the total Base Monster HP being spawned for each wave.
Monster information, including Base HP, can be viewed through the Codex.

The exact monster composition of an upcoming wave is not revealed.

See [Run Structure](Concept-Run-Structure) for the overall wave structure.

## Greek

### Nemean Lion

Swift tough monsters.

- 100% Piercing Resistance
- 25% Hack Resistance
- -25% Fire Resistance
- -25% Cold Resistance
- -75% Lightning Resistance
- Fast

### Hydra

Slow moving regenerating monster. If missing health is mostly caused by Hack damage, then increase effectiveness of regeneration by 100%.

- -25% Hack Resistance
- -60% Fire Resistance
- -60% Cold Resistance
- -40% Lightning Resistance
- 25% Nature Resistance
- Regeneration.
- Slow.

### Gorgon

- 25% Piercing Resistance.
- -75% Hack Resistance
- Stunner
- Fast

### Centaur

Fast moving monster, which periodically charges ahead, significantly increasing movement speed for a short time. At low health will loss a significant amount of its speed.

- -50% Piercing Resistance.
- 40% Hack Resistance
- 40% Blunt Resistance
- 40% Nature Resistance

## Norse

## Egyptian

### Phoenix

Falls to the ground as an egg upon death, to be revived again in some time, if not killed again in time.

- -50% Piercing Resistance.
- While Flying 50% Hack Resistance, While an egg -50% Hack Resistance
- 100% Fire Resistance
- -100% Cold Resistance
- 25% Lightning Resistance
- 25% Nature Resistance
- Flying
- Slow

### Anubite

Fast moving monster, which periodically jumps ahead, avoiding towers that are unable to target air.

- 50% Fire Resistance
- -50% Cold Resistance
- -25% Lightning Resistance
- -25% Nature Resistance
- Fast
- Jumper

## Other
