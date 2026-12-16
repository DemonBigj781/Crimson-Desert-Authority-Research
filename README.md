# Crimson Desert Authority Research

An unofficial, documentation-only study of how Crimson Desert turns a UI action into a gameplay state change. Public co-op work and our mod captures support separate client and gameplay-server roles. “Server for one” describes the stock play model; it does not establish the exact handoff, process boundary, or transport for every action. This project is separate from First Mate and cargo transfer development.

## Terminology

- **Backup copy:** the preserved, separately launched installation that does not receive updates like the main installation. It is not evidence of disconnected play. Record install track, executable build and observed connectivity separately.
- **Client/presentation:** displays prompts, receives input and shows feedback.
- **Gameplay authority:** the code that validates and commits a gameplay change. It could run in the same process, in another local process, or remotely for a particular action. Different actions may use different paths.

## Public evidence

- The author of the [Native Server co-op alpha](https://github.com/ByJunter/CrimsonDesertMultiplayer-NativeServer) documents a second player joining through the game's internal server on build 1.0.0.2976. This is a build-specific, third-party demonstration, not an official multiplayer feature or a verification of First Mate or cargo behavior on our backup build.
- Pearl Abyss identifies [BlackSpace as the engine behind Crimson Desert](https://crimsondesert.pearlabyss.com/en-us/News/Notice/Detail?_boardNo=40). The publisher's [Black Desert franchise release](https://www.pearlabyss.com/en-US/Board/Detail?_boardNo=12862) discusses BlackSpace in connection with its newer titles. These statements do not establish that Black Desert Online runs the identical engine or that the two titles share the same interaction implementation.

## Evidence ledger

| Case | Observed on the backup installation | Not established |
|---|---|---|
| First Mate | A custom prompt appeared and animated on press without an observed NPC response. In one timing capture, an event identified by the observer as NPC registration preceded client option insertion by 11.1 s. | The probe label alone does not identify where authority ran. Neither the event ordering nor the silent request probes prove registration or rejection of the custom action, exact spawn timing, or the transport. |
| Native pier cargo | A stock ship-to-horse transfer matched the action trace and a destination inventory increase. | The first authoritative write, where distance was validated, and whether a remote service was required. |

These captures are build-specific and do not yet locate the authoritative validation or commit for either mod. Raw logs, personal information, game assets, executables and unpublished mod code are not included.

## Verification plan

1. Leave both mods paused. The goal is not to prove client/server roles exist again, but to trace where each action is validated and committed on our build. Start with stock actions: one known-good pier cargo transfer and one routine NPC action with an observable outcome. Calibrate each observer against a known success before interpreting silence.
2. For each run, record the build, install track, connectivity state, relevant settings, monotonic event order and observational coverage. Correlate input, request observed, decision observed (accepted/rejected/unknown), world state before and after, and UI refresh. Reopen the relevant screen to distinguish a durable gameplay result from a presentation change. If persistence is part of the feature, verify it separately.
3. Track NPC existence, option registration and prompt visibility separately. NPC visibility is not a reliable clock for actor creation. To distinguish preparation before spawn from registration during spawn, the observer must cover both events and confirm it can reliably see the same actor instance.
4. Compare the same ordinary action on the same build under normal conditions and with connectivity unavailable only if supported and safe to do so. Record only local observations. Success without connectivity can establish that the tested action does not require a reachable remote service in that run; it cannot distinguish a direct call, an in-process queue, or local IPC. Failure without connectivity does not by itself establish remote gameplay authority.
5. Do not forge or replay requests, bypass checks, probe hosted servers or publish offsets, packet contents or identifiers. Keep tests on authorized installations. Use a single session with repeated ordinary actions where feasible rather than repeatedly reloading saves.

## Deployment gate

Publish conclusions per action and per build, not for the engine as a whole. Promote a claim only when a second controlled run confirms it. Before either mod resumes deployment, demonstrate the intended stock and modded gameplay outcome, identify where validation is observed (or mark it unknown), distinguish a committed change from visual feedback, and recheck after a build update. A prompt, button animation or successful compile alone does not pass.
