# Crimson Desert Authority Research

An unofficial, documentation-only study of how Crimson Desert turns a UI action into a gameplay state change. Public co-op work and our mod captures support separate client and gameplay-server roles. “Server for one” describes the stock play model; it does not establish the exact handoff, process boundary, or transport for every action. This project is separate from First Mate and cargo transfer development.

## Terminology

- **Backup copy:** the preserved, separately launched installation that does not receive updates like the main installation. It is not evidence of disconnected play. Record install track, executable build and observed connectivity separately.
- **Client/presentation:** displays prompts, receives input and shows feedback.
- **Gameplay authority:** the code that validates and commits a gameplay change. It could run in the same process, in another local process, or remotely for a particular action. Different actions may use different paths.

## Public evidence

- The author of the [Native Server co-op alpha](https://github.com/ByJunter/CrimsonDesertMultiplayer-NativeServer) documents a second player joining through the game's internal server on build 1.0.0.2976. This is a build-specific, third-party demonstration, not an official multiplayer feature or a verification of First Mate or cargo behavior on our backup build.
- Pearl Abyss identifies [BlackSpace as the engine behind Crimson Desert](https://crimsondesert.pearlabyss.com/en-us/News/Notice/Detail?_boardNo=40). The publisher's [Black Desert franchise release](https://www.pearlabyss.com/en-US/Board/Detail?_boardNo=12862) discusses BlackSpace in connection with its newer titles. These statements do not establish that Black Desert Online runs the identical engine or that the two titles share the same interaction implementation.

## Early modding tool lineage

Black Desert's archive tools were an early starting point for Crimson Desert modders. In a [March 2026 archive research thread](https://reshax.com/topic/18908-need-help-extracting-paz-pamt-files-from-crimson-desert-blackspace-engine/page/2/), a contributor reports trying existing Black Desert tools and encountering errors. The same discussion points to new Crimson Desert tooling; [MrIkso's CrimsonDesertTools](https://github.com/MrIkso/CrimsonDesertTools) is a dedicated example. The evidence supports a shared starting point for tooling and format research, not broad drop-in compatibility, direct source-code descent for every tool, or an identical runtime interaction sequence.

## Evidence ledger

| Case | Observed on the backup installation | Not established |
|---|---|---|
| First Mate | A custom prompt appeared and animated on press without an observed NPC response. In one timing capture, an event identified by the observer as NPC registration preceded client option insertion by 11.1 s. | The probe label alone does not identify where authority ran. Neither the event ordering nor the silent request probes prove registration or rejection of the custom action, exact spawn timing, or the transport. |
| Native pier cargo | A stock ship-to-horse transfer matched the action trace and a destination inventory increase. | The first authoritative write, where distance was validated, and whether a remote service was required. |

These captures are build-specific and do not yet locate the authoritative validation or commit for either mod. Raw logs, personal information, game assets, executables and unpublished mod code are not included.

## Document the sequence on both sides

This is a sequence study, not a list of client hooks. For each stock action and build, maintain a timeline with one row per observed event. An example **recording template**, not a claim about the actual order:

| Event to look for | Side | What would count as evidence |
|---|---|---|
| Prompt available and input received | Client | Record prompt state and input independently. |
| Action handed off | Client → server | Correlate the observed handoff with the action. A button animation is not evidence of delivery. |
| Request received and checked | Server | Distinguish receipt from validation. Record accept, reject, defer, or unknown only when supported by the observation. |
| Gameplay state committed | Server / state owner | Record the first verified gameplay state change and identify the owner where possible. |
| Result reflected back | Server → client / client | Distinguish returned result or replicated state from a speculative or locally rendered UI change. |

Record an event index, clock source, relative monotonic timestamp, actor or transaction correlation within the run, state before/after, and an evidence reference. Mark stages **observed**, **inferred**, or **not captured**. Report partial order when clocks cannot be aligned; do not infer causation from timestamps alone. A UI change may precede a commit, a result may arrive as a state update rather than a separate reply, and a rejected or deferred action may never commit.

Keep spawn/registration and action execution as separate timelines. For First Mate, track actor registration, option registration, prompt exposure, and then the activation sequence. For cargo, distinguish advisory UI checks from validation by the state owner, source/destination changes, and UI refresh. Compare the two only after documenting each on its own.

## Verification plan

1. Leave both mods paused. The goal is not to prove client/server roles exist again, but to trace where each action is validated and committed on our build. Start with stock actions: one known-good pier cargo transfer and one routine NPC action with an observable outcome. Calibrate each observer against a known success before interpreting silence.
2. For each run, record the build, install track, connectivity state, relevant settings, monotonic event order and observational coverage. Correlate input, request observed, decision observed (accepted/rejected/unknown), world state before and after, and UI refresh. Reopen the relevant screen to distinguish a durable gameplay result from a presentation change. If persistence is part of the feature, verify it separately.
3. Track NPC existence, option registration and prompt visibility separately. NPC visibility is not a reliable clock for actor creation. To distinguish preparation before spawn from registration during spawn, the observer must cover both events and confirm it can reliably see the same actor instance.
4. Compare the same ordinary action on the same build under normal conditions and with connectivity unavailable only if supported and safe to do so. Record only local observations. Success without connectivity can establish that the tested action does not require a reachable remote service in that run; it cannot distinguish a direct call, an in-process queue, or local IPC. Failure without connectivity does not by itself establish remote gameplay authority.
5. Do not forge or replay requests, bypass checks, probe hosted servers or publish offsets, packet contents or identifiers. Keep tests on authorized installations. Use a single session with repeated ordinary actions where feasible rather than repeatedly reloading saves.

## Ghidra research pass

Use the address library as a build-specific index of candidate functions, not as a specification of what the game does. A symbol label or a static cross-reference is a lead, not proof that an action reaches it. A function called “server” also does not, on its own, identify a network boundary.

1. Work from the preserved backup executable, record its build and fingerprint, and match the library revision to that exact build. Keep the imported binary unmodified.
2. In Ghidra, compare the caller/callee relationships for the stock NPC interaction and cargo control against the timeline above. Keep the presentation, dispatch, gameplay validation, state update, and feedback candidates separate; do not assume each action passes through all five.
3. Compare that static map with the existing authorized local traces first. Ghidra's [static/dynamic mapping guide](https://ghidra.re/ghidra_docs/GhidraClass/Debugger/A6-MemoryMap.html) explains why the running module and analyzed executable must match. Mark any gap the current trace cannot resolve rather than treating silence as rejection.
4. The first useful observation point is the one that reduces the largest ambiguity: for First Mate, can the observer see a successful stock NPC action reach gameplay handling? For cargo, can it separate seeing a request from seeing the source/destination change actually commit? No new runtime hook, packet capture, or mod deployment is needed to build the static map.

## Documentation for future retrieval

The research repository is the source of truth; no AI service or vector database is required yet. Store future findings as one short Markdown record per build, interaction, and claim. Use stable filenames such as `findings/<build>/<interaction>/<claim-id>.md` and link related records rather than mixing versions. Each record should repeat its scope even if retrieved out of context.

| Field | What to capture |
|---|---|
| Claim ID and title | Stable key and a plain-language statement. |
| Scope | Executable build, install track, observed connectivity, interaction, stock or modded. |
| Side and sequence | Client, server/gameplay authority, boundary, or unknown; one event per row with order and correlation when known. |
| Evidence and status | Source links or sanitized excerpts; distinguish observed, inferred, and unknown. Record what the probe covered. |
| Limits and relations | Counterexamples, missing steps, separate controls, and links to records that update or supersede this one. |

A future retrieval system should cite the Markdown record, prefer the requested build, flag contradictions, and answer “not verified” when evidence only covers another build or another side. Keep proposed sequences and external mod observations labeled as such; they must not become verified facts just because a model retrieved them. Keep private captures, identifiers, and proprietary data out of the public corpus.

## Deployment gate

Publish conclusions per action and per build, not for the engine as a whole. Promote a claim only when a second controlled run confirms it. Before either mod resumes deployment, demonstrate the intended stock and modded gameplay outcome, identify where validation is observed (or mark it unknown), distinguish a committed change from visual feedback, and recheck after a build update. A prompt, button animation or successful compile alone does not pass.
