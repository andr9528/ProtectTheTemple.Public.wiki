# Leaderboards

## Competitive Leaderboards

### Overview

- Players can compare their best performances against other players using the same combination of active Content Packs.
- Each unique combination of Content Packs has its own leaderboard, allowing players using unbalanced or intentionally overpowered packs to compete primarily against others using that same set.
- A player's best leaderboard performance is tracked separately for each Content Pack combination.

### Leaderboard Identification

- A leaderboard is identified by a unique hash of the active Content Pack identifiers.

The Content Pack identity and dependency model is described in [Content Packs](Content-Packs.md).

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

Eligibility and connection rules for Online saves are documented in [Save Modes](Save-Modes.md).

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
