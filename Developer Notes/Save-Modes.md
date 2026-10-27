# Save Modes


Each save is permanently associated with either Online or Offline mode, selected during save creation.

- Save modes are immutable after creation.
- Online and Offline saves maintain separate progression.
- Both save modes support the same Content Pack system.

See [Content Packs](Content-Packs.md) for pack availability, dependencies, and loading.

- Online saves use server-authoritative services for features requiring verification, including the Monthly Activity Bonus and Leaderboards.

Competitive record handling and optional telemetry are described in [Leaderboards](Leaderboards.md).

- Offline saves do not submit progression or competitive results to online services.
- Offline saves cannot be converted into Online saves.

## Online Run Connectivity

Online saves require an active connection to the server when starting a run, but do not require a continuous connection throughout gameplay.

- When starting a run, the server provides an authoritative UTC timestamp.
- The timestamp determines eligibility for time-dependent features, including the Monthly Activity Bonus.
- Once a run has started successfully, temporary or permanent connection loss does not interrupt gameplay.
- Any Experience multiplier granted at the start of the run remains active for its entire duration, regardless of subsequent connection status.
- When a run ends, its score is submitted to the Leaderboard if the player is connected to the server.
- If the player is offline when the run ends, the score is not submitted to the Leaderboard.
- Scores from runs completed while offline are not queued for later submission.

Online saves retain their Online identity regardless of temporary connection loss.

## Open Design Questions

- Whether Online saves are stored entirely server-side or synchronized between local and remote storage.
- How temporary connection losses are handled during Online runs.
- Whether Online saves can be accessed from multiple devices.
