# Damage Types

Towers deal damage with one or more types of elements.

- Piercing
- Hack
- Blunt
- Fire
- Nature
- Cold
- Lightning

Towers will typically deal part of it damage as *Piercing*/*Hack*/*Blunt*, and then possible some other type(s).

All **Monsters** have a defined resistance for each **Damage Type**.

- A resistance of 0%, means neither a resistance or weakness to that type.
- A resistance of 50%, means they take 50% less damage from that type.
- A resistance of -50% means they take 50% more damage from that type.
- A resistance can newer go above 100%, but can go below -100%.

If a monster does not specify a damage type, then a resistance of 0% is implied.
