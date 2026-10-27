# Difficulty System

The game has five named difficulties, repeated across an unlimited number of difficulty loops. Each loop increases monster HP scaling while retaining the same five difficulty names.

## Difficulty Names and Loops

The five difficulties, in ascending order, are:

1. Normal
2. Hard
3. Expert
4. Master
5. Divine

Difficulty loops start at `0`. A difficulty is displayed using its name and loop number, for example `Normal^0`, `Divine^0`, or `Normal^1`. The number indicates the loop, not an exponent applied to monster stats.

Each loop contains all five difficulties in the same order. The difficulty order continues from `Divine^0` to `Normal^1`, then from `Divine^1` to `Normal^2`, and so on.

## Unlocking Difficulty Loops

- All five difficulties in loop `0` are unlocked by default.
- Completing wave 30 on the `Divine` difficulty of a loop unlocks **all five difficulties** in the next loop.
- Completing wave 30 on another difficulty does not unlock a new loop.
- Players may select any unlocked difficulty, including difficulties from previously unlocked loops.
- A difficulty is considered defeated when the player successfully completes wave 30 on that difficulty. Continuing into Endless mode is not required.

## Monster HP Scaling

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

## Saved Difficulty Progression

The game tracks two separate progression values:

- **Highest Unlocked Difficulty:** The highest difficulty the player is allowed to select. Unlocking a new loop advances this to its `Divine` difficulty, because all five difficulties become available together.
- **Highest Defeated Difficulty:** The highest difficulty on which the player has successfully completed wave 30.

Both values persist between game sessions and must not decrease when the player completes a lower difficulty.

Difficulty and completed-wave records are also used by [Leaderboards](Leaderboards.md).

## Open Design Questions

- Whether difficulty also modifies monster damage, movement speed, or other attributes.
- Whether higher difficulties provide additional rewards beyond the indirect Skill experience opportunities from increased monster HP.
- Whether Endless mode introduces additional scaling beyond the selected difficulty.
