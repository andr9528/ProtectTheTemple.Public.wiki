# Run Structure

A standard run consists of 30 waves, split between Economy and Defence
phases. The player may save and exit during a run and resume it later.

## Waves and Victory

A boss appears every 5 waves, with the boss on wave 30 acting as the
final boss of the standard run.

Defeating wave 30 completes the standard run. After defeating the final
boss, the player may either end the run successfully or continue into
Endless mode. Once Endless mode has been entered, the run ends when the
player is defeated.

## Monster Wave Generation

Each wave is generated from a total **Base Monster HP** budget.

Monsters are randomly selected until the wave's Base Monster HP budget
has been filled. Monsters with higher Base HP are more likely to be
selected. Difficulty modifiers affect the monsters' actual health rather
than their Base HP, allowing the same wave-generation rules to be used
across difficulties without difficulty-related health modifiers also
changing the intended composition budget.

The player can view the total Base Monster HP budget for a wave. A Codex
provides information about discovered or otherwise available monsters,
including their Base HP, allowing the player to understand the possible
scale and composition of an upcoming wave without revealing its exact
contents.

## Temple

Monsters attempt to reach and damage the Temple in the town. Damage
dealt to the Temple persists between waves.

The Temple can be repaired through Town Buildings during Economy phases,
requiring the player to decide whether resources should be spent on
repairing previous damage or improving the economy and defences.

The condition of the Temple may also affect the gods' willingness to
provide aid. Poor protection of the Temple may alter the weighting used
when selecting which god offers a [Blessing](Concept-Blessings), and
some Blessings may require the Temple to be in sufficiently good
condition before they can be offered.

The exact reactions may differ between gods rather than every god
responding identically to Temple damage.

## Tower Placement Commitment

Towers may be placed and repositioned freely until they have contributed
to a Defence phase.

Once a Defence phase has begun with a tower placed, that tower's
position becomes permanent. The tower can no longer be moved, but it may
still be sold.

This allows placement mistakes to be corrected before committing a tower
while making positioning a lasting strategic decision once the tower has
been used.

## Path Growth

Before starting a Defence phase, the path is extended with a new Path Tile.

The player is normally offered two randomly generated Path Tiles and can choose
one of them. The selected tile is added to the path, while the unselected tile
is stored as a Previous Offer.

Instead of selecting one of the newly generated Path Tiles, the player can
discard both and choose between previously stored offers. If fewer than two
Previous Offers are available, all available offers are shown. If none are
available, a random Path Tile is generated instead.

While selecting from Previous Offers, the player can discard the shown options
and draw again from the remaining Previous Offers, or abandon the selection
and generate a random Path Tile.

When a Path Tile is selected from Previous Offers, any other Path Tile shown
alongside it is permanently discarded.

At any point where Path Tiles are being offered, the player may instead discard
the available options and generate a random Path Tile.

Path generation remains subject to rules controlling how frequently paths can
fork and how many branches can be created by a fork.

## Run Duration

There is currently no fixed target duration for a complete run. A failed
run may end relatively early, while a successful run that continues into
Endless mode may last multiple hours.

Because runs can become long, the player must be able to save and exit
and later resume the current run.
