# MISSION 006 — TASK 006
# SUBTASK 004 — MVP SYSTEM ARCHITECTURE & IMPLEMENTATION BLUEPRINT

Date: 2026-12-23
Studio: VOLT INDUSTRIES
Project: Category C — Co-op Escape Survival
Document status: PLANNING
Budget: 0 UAH

---

## 1. OBJECTIVE

Define the complete technical architecture for the initial cooperative
Roblox prototype before implementation begins.

This document defines:
- Server-side systems.
- Client-side systems.
- Shared modules.
- Remote communication.
- Workspace structure.
- Gameplay state ownership.
- System dependencies.
- Implementation sequence.
- Security requirements.
- Testing requirements.

This is an engineering blueprint, not implementation authorization.

## 2. APPROVED MVP BASELINE

- Target players: 2–4.
- Initial server capacity target: 4.
- One Roblox experience.
- One initial place.
- Standard Roblox multiplayer servers.
- One cooperative puzzle.
- One pressure plate.
- One separate console.
- One locked door.
- Server-authoritative gameplay state.
- Lobby and Ready system.
- Round timer.
- Victory, Defeat and Cancelled states.
- Automatic Lobby return after 10 seconds.
- Disconnect recovery.
- Basic mobile-compatible UI.
- Zero external backend dependencies.
- Budget: 0 UAH.

## 3. HIGH-LEVEL ARCHITECTURE

### 3.1 SERVER

Primary location: ServerScriptService.

The server owns:
- Round state.
- Participant roster.
- Ready state.
- Countdown.
- Puzzle completion.
- Door unlock decisions.
- Mission timer.
- Victory and defeat decisions.
- Disconnect handling.
- Round cleanup.

### 3.2 SHARED COMMUNICATION

Primary location: ReplicatedStorage.

Contains:
- RemoteEvents.
- Shared configuration modules.
- Shared constants.
- Client-visible data definitions.

No client is allowed to authoritatively change server gameplay state.

### 3.3 CLIENT

Primary locations:
- StarterPlayer/StarterPlayerScripts.
- StarterGui.

The client owns:
- User input.
- UI rendering.
- Local visual feedback.
- Local sound and presentation.
- Sending player requests to the server.

The client does not own:
- Puzzle completion.
- Round results.
- Door unlock decisions.
- Participant eligibility.
- Authoritative timer state.

## 4. SERVER SYSTEMS

### 4.1 RoundService

Responsibilities:
- Maintain round state.
- Control state transitions.
- Start and finish rounds.
- Manage round timer.
- Trigger round cleanup.
- Prevent invalid transitions.

### 4.2 LobbyService

Responsibilities:
- Track connected players.
- Track Ready status.
- Validate start conditions.
- Manage lobby countdown.
- Maintain eligible participant roster.

### 4.3 PlayerService

Responsibilities:
- Handle PlayerAdded.
- Handle PlayerRemoving.
- Track active participants.
- Handle character availability.
- Detect insufficient participant count.
- Request round cancellation when required.

### 4.4 PuzzleService

Responsibilities:
- Track pressure plate state.
- Track console activation.
- Validate distinct player identities.
- Validate player proximity.
- Validate interaction timing.
- Prevent duplicate completion.
- Notify RoundService when the objective is complete.

### 4.5 InteractionService

Responsibilities:
- Validate world interactions.
- Check player eligibility.
- Check object state.
- Apply server-side cooldowns.
- Reject unauthorized interactions.

### 4.6 RoundTimerService

Responsibilities:
- Maintain authoritative round timing.
- Stop timers on round termination.
- Prevent old timers affecting a new round.
- Use round identifiers or equivalent cancellation guards.

### 4.7 CleanupService

Responsibilities:
- Clear temporary puzzle state.
- Reset doors and switches.
- Stop active round processes.
- Clear obsolete participant data.
- Prepare the next round.

## 5. CLIENT SYSTEMS

### 5.1 InputController

Responsibilities:
- Receive keyboard, gamepad and touch input.
- Send supported user requests.
- Avoid direct authoritative world modifications.

### 5.2 UIController

Responsibilities:
- Display Lobby.
- Display player list.
- Display Ready status.
- Display countdown.
- Display objectives.
- Display mission timer.
- Display final round result.

### 5.3 InteractionController

Responsibilities:
- Display interaction prompts.
- Provide local interaction feedback.
- Support touch interaction.
- Send interaction requests where required.

### 5.4 ClientStateController

Responsibilities:
- Receive server state updates.
- Update the local interface.
- Ignore obsolete round updates.
- Never independently determine victory or defeat.

## 6. PROPOSED EXPLORER STRUCTURE

ReplicatedStorage
  Remotes
    ReadyRequest
    StartRoundRequest
    StateUpdate
    RoundResult
  Shared
    GameConfig
    GameStates
    PuzzleConfig

ServerScriptService
  Bootstrap
  Services
    RoundService
    LobbyService
    PlayerService
    PuzzleService
    InteractionService
    RoundTimerService
    CleanupService

StarterPlayer
  StarterPlayerScripts
    ClientBootstrap
    Controllers
      InputController
      UIController
      InteractionController
      ClientStateController

StarterGui
  MainUI
    LobbyPanel
    PlayerList
    ReadyButton
    ObjectivePanel
    TimerPanel
    ResultPanel

Workspace
  Lobby
  Map
    SpawnPoints
    PressurePlate
    Console
    LockedDoor
  RoundObjects

This is the proposed logical hierarchy.
Actual Instance classes and exact object placement must be verified during implementation.

## 7. REMOTE COMMUNICATION CONTRACT

### 7.1 ReadyRequest

Direction: Client to Server.

Purpose:
- Request a Ready state change.

Server validation:
- Player is connected.
- Lobby is accepting Ready changes.
- Player is not already participating in an active round.
- Request format is valid.

### 7.2 StartRoundRequest

Direction: Client to Server.

Purpose:
- Request round start.

Server validation:
- Lobby state permits starting.
- At least two eligible players are connected.
- All required participants are Ready.
- Participant count does not exceed the approved limit.
- No round is already active.

The client cannot force the server to start a round.

### 7.3 StateUpdate

Direction: Server to Clients.

Purpose:
- Publish authoritative lobby and round state.
- Update participant information.
- Update objective status.
- Update timer display.

### 7.4 RoundResult

Direction: Server to Clients.

Purpose:
- Publish Victory, Defeat or Cancelled.
- Display final result.
- Trigger the ten-second result display.

No client-to-client communication is permitted.

## 8. ROUND STATE MACHINE

Approved states:

1. WaitingForPlayers
2. Lobby
3. Countdown
4. InRound
5. Completed
6. Failed
7. Cancelled
8. Resetting

All state transitions are controlled by the server.

Invalid transitions must be rejected.

A new round must receive a new round identifier so that delayed work from an earlier round cannot modify the new round.

## 9. COOPERATIVE PUZZLE FLOW

1. Server verifies that the round is InRound.
2. Player A occupies the pressure plate.
3. Server validates Player A position and eligibility.
4. Player B activates the separate console.
5. Server verifies Player B is a different eligible player.
6. Server verifies proximity and interaction conditions.
7. Server verifies that the pressure plate is still active.
8. Server unlocks the door.
9. Server marks the puzzle completed.
10. Server rejects duplicate completion attempts.

If the pressure plate is released before successful completion, the incomplete interaction resets.

The server must never accept a client-only declaration of puzzle completion.

## 10. SECURITY ARCHITECTURE

Every client-originated request must be validated.

Validation categories:
- Player identity.
- Player eligibility.
- Current round state.
- Object identity.
- Object state.
- Interaction distance.
- Interaction timing.
- Request frequency.
- Duplicate requests.
- Expected data types and values.

ProximityPrompt events must also be validated server-side.

The server must not trust client-controlled prompt properties or client-reported puzzle results.

Critical game logic must remain server-side.

## 11. DISCONNECT AND RECOVERY

When a player disconnects:
- Remove the player from connected-player tracking.
- Update active participant status.
- If fewer than two active participants remain, cancel the round.
- Invalidate active puzzle interactions.
- Stop round timers.
- Clear temporary round state.
- Publish the Cancelled result.
- Return remaining players to Lobby after 10 seconds.

A disconnected player cannot remain in the active participant roster.

## 12. TIMER AND CLEANUP SAFETY

Each round must have a unique identifier.

Every delayed task or timer callback must verify that it still belongs to the current round.

Round termination must:
- Stop the active timer.
- Invalidate pending puzzle operations.
- Reject new gameplay interactions.
- Clear temporary state.
- Prevent stale callbacks from affecting a later round.

## 13. MOBILE SUPPORT

The interface must support:
- Touch interaction.
- Readable text.
- Accessible interaction buttons.
- Clear Ready state.
- Clear objective state.
- Readable timer.
- Result visibility.

Mobile usability is not considered passed until tested on an actual mobile device.

## 14. DEPENDENCY ORDER

1. Shared configuration and state definitions.
2. Remote communication structure.
3. PlayerService.
4. LobbyService.
5. RoundService.
6. RoundTimerService.
7. InteractionService.
8. PuzzleService.
9. CleanupService.
10. Client controllers.
11. User interface.
12. Integrated multiplayer testing.

Dependencies must be respected during implementation.

## 15. REQUIRED TESTING

- Two clients join one server.
- Four clients join one server.
- Ready state replicates correctly.
- Server rejects invalid start requests.
- Round state replicates correctly.
- Two distinct players complete the puzzle.
- One player cannot complete the puzzle alone.
- Invalid distance requests are rejected.
- Duplicate requests do not corrupt puzzle state.
- Pressure plate release resets incomplete interaction.
- Player disconnect triggers correct recovery.
- Timers cannot affect a later round.
- Victory and Defeat work.
- Cancelled state works.
- Automatic Lobby return works.
- Touch interaction works.
- No critical errors in the tested loop.

## 16. DEFERRED SYSTEMS

Not included in this initial architecture:
- Global matchmaking.
- Cross-server party routing.
- MemoryStoreService.
- TeleportService.
- DataStoreService persistence.
- External database.
- External APIs.
- Trading.
- Persistent inventory.
- Complex progression.
- Paid services.
- Large-scale destruction.
- Advanced NPC AI.

## 17. OFFICIAL TECHNICAL REFERENCES

Roblox Creator Hub:

Client-server security:
https://create.roblox.com/docs/scripting/security/client-server-boundary

Security tactics:
https://create.roblox.com/docs/scripting/security/security-tactics

Remote events and callbacks:
https://create.roblox.com/docs/scripting/events/remote

RemoteEvent reference:
https://create.roblox.com/docs/reference/engine/classes/RemoteEvent

Proximity prompts:
https://create.roblox.com/docs/ui/proximity-prompts

Players reference:
https://create.roblox.com/docs/reference/engine/classes/Players

Client-server runtime:
https://create.roblox.com/docs/projects/client-server

## 18. CURRENT APPROVAL STATUS

Architecture blueprint: DOCUMENT CREATED — PENDING REVIEW.

MVP Scope: APPROVED WITH OBSERVATIONS.

Implementation planning: AUTHORIZED.

Prototype implementation: NOT YET AUTHORIZED.

Production authorization: NOT GRANTED.

Budget: 0 UAH.

## 19. INDEPENDENT ARCHITECTURE AUDIT — 2026-12-23

Review status: CHANGES REQUIRED — ARCHITECTURE AMENDMENT.

### 19.1 INTERACTION AUTHORITY

The initial cooperative puzzle uses server-side ProximityPrompt.Triggered
handling for console activation.

The server validates:
- Current round state.
- Player membership in the active participant roster.
- Character availability and eligibility.
- Server-observed player distance.
- Console identity and current state.
- Pressure plate activation state.
- Duplicate interaction attempts.
- Interaction cooldown and timing.

The pressure plate is an anchored world object.

Its active state must be determined and validated by server-side logic.
A client cannot report that the pressure plate is active and have that
report accepted as authoritative evidence.

ProximityPrompt properties and client-side prompt visibility are not
security boundaries.

### 19.2 AUTOMATIC ROUND START

There is no permanent host and no client-controlled round authority.

The server automatically starts the lobby countdown when:
- At least two players are connected.
- All connected players are Ready.
- The current state is Lobby.

If a connected player becomes Not Ready or disconnects before the
countdown completes, the countdown is cancelled or recalculated by
the server.

StartRoundRequest is removed from the required RemoteEvent contract.

ReadyRequest remains a client-to-server request and must be validated.

### 19.3 VICTORY AND DEFEAT CONDITIONS

Victory:
- The cooperative puzzle is completed.
- The locked door is unlocked by the server.
- An active participant reaches the designated exit zone.
- The server validates the exit condition.
- The server transitions the round to Completed.

Defeat:
- The authoritative mission timer expires before Victory.
- The server transitions the round to Failed.

The client cannot declare Victory or Defeat.

The exit zone must be a defined Workspace object and its activation
must be validated by server-side logic.

### 19.4 TIMER OWNERSHIP

RoundService owns round state transitions.

RoundTimerService owns timer execution and expiration notification.

RoundService:
- Starts the timer through RoundTimerService.
- Receives timer expiration.
- Decides the resulting state transition.
- Requests timer cancellation when a round ends.

RoundTimerService:
- Maintains the active timer.
- Uses a round identifier to reject stale callbacks.
- Stops when the round ends or is cancelled.
- Does not independently change the round state.

There must be only one authoritative mission timer per active round.

### 19.5 SERVER CAPACITY CONFIGURATION

The initial Place maximum player count target is four.

This value must be configured through the appropriate Roblox
experience/place settings in Creator Dashboard.

It must not be treated as a runtime script assignment to Players.MaxPlayers.

The configured value must be verified during implementation.

### 19.6 SHARED AND SERVER-ONLY MODULES

ReplicatedStorage/Shared may contain only data and modules intended
to be visible to clients, such as:
- Non-sensitive configuration.
- UI constants.
- Shared state names.
- Presentation definitions.

Authoritative validation and gameplay logic must remain in
ServerScriptService or another server-only container.

No secret, permission rule, or authoritative puzzle decision may
depend on a client-visible module.

### 19.7 UPDATED REMOTE CONTRACT

Required RemoteEvents:

ReadyRequest:
Client to Server.
Requests a Ready state change.

StateUpdate:
Server to Clients.
Publishes authoritative lobby and round state.

RoundResult:
Server to Clients.
Publishes Victory, Defeat or Cancelled.

Console activation is handled by the server-side ProximityPrompt
event, not by a client-authoritative puzzle completion request.

The server validates every client-originated request and applies
per-player rate limiting.

### 19.8 UPDATED ROUND FLOW

WaitingForPlayers
-> Lobby
-> Countdown
-> InRound
-> Completed / Failed / Cancelled
-> Resetting
-> Lobby

The server owns every transition.

The result display lasts 10 seconds before Resetting.

If active participants drop below two during InRound,
the server immediately marks the round Cancelled.

### 19.9 ADDITIONAL ACCEPTANCE CRITERIA

ARCH-001: Console activation is validated by server-side logic.

ARCH-002: Pressure plate state cannot be authoritatively declared by a client.

ARCH-003: Lobby countdown starts automatically when at least two
connected players are all Ready.

ARCH-004: Countdown is cancelled or recalculated when readiness
conditions cease to be valid.

ARCH-005: No permanent host is required to start a round.

ARCH-006: Victory requires server-validated exit-zone activation
after the cooperative puzzle is completed.

ARCH-007: Defeat occurs when the authoritative mission timer expires
before Victory.

ARCH-008: RoundService is the sole owner of round state transitions.

ARCH-009: RoundTimerService is the sole owner of mission timer execution.

ARCH-010: Place maximum player count is configured and verified
through Roblox place settings.

ARCH-011: Client-visible modules contain no authoritative gameplay logic.

ARCH-012: The required RemoteEvent contract contains only
ReadyRequest, StateUpdate and RoundResult.

### 19.10 APPROVAL STATUS

Architecture blueprint: AMENDMENT ADDED — PENDING VERIFICATION.

MVP Scope: APPROVED WITH OBSERVATIONS.

Implementation planning: AUTHORIZED.

Prototype implementation: NOT YET AUTHORIZED.

Production authorization: NOT GRANTED.

Budget: 0 UAH.

This amendment supersedes conflicting architecture decisions
in Sections 3–18.

## 20. ARCHITECTURE CONSISTENCY AUDIT — 2026-12-23

Audit status: CORRECTIONS DEFINED — PENDING VERIFICATION.

### 20.1 FINAL ROUND STATE TRANSITIONS

WaitingForPlayers:
- Enter when fewer than two connected players are available.
- Transition to Lobby when at least two players are connected.

Lobby:
- Players may change their Ready status.
- Countdown may start only when at least two connected players exist
  and every connected player is Ready.

Countdown:
- The server owns the countdown.
- Any player roster or Ready-state change cancels the current countdown.
- After recalculation, a fresh full countdown may start only when
  at least two connected players remain and all are Ready.

InRound:
- The server freezes the active participant roster.
- New arrivals cannot join the current round.
- A departing participant is removed from the active roster.
- The round continues if at least two active participants remain.
- The round is Cancelled if fewer than two active participants remain.

Completed:
- Enter only after server-validated exit activation.

Failed:
- Enter when the authoritative mission timer expires before Victory.

Cancelled:
- Enter when the active participant count drops below two.

Resetting:
- Clear all temporary round state.
- Stop and invalidate old timers and delayed callbacks.
- Reset puzzle objects and door state.
- Clear the previous active participant roster.
- Transition to Lobby if at least two connected players remain.
- Otherwise transition to WaitingForPlayers.

### 20.2 PLAYER ARRIVAL AND DEPARTURE POLICY

A newly connected player starts as Not Ready.

If a player joins during Countdown:
- Cancel the current countdown.
- Recalculate the connected player roster.
- Start a fresh full countdown only when all connected players are Ready
  and at least two players are connected.

If a player leaves during Countdown:
- Cancel the current countdown.
- Recalculate the connected player roster.
- Start a fresh full countdown only when all remaining players are Ready
  and at least two players remain.

After InRound begins:
- The active participant roster is frozen.
- New arrivals cannot replace departing participants.
- New arrivals wait for the next Lobby.
- Departing players are removed from the active participant roster.
- The round continues with two or more remaining active participants.
- The round is Cancelled when fewer than two active participants remain.

### 20.3 FINAL COOPERATIVE PUZZLE INTERACTION RULES

The initial puzzle requires two distinct active participants.

Player A:
- Occupies the pressure plate.
- Must remain on the plate until Player B successfully activates
  the separate console.

Player B:
- Must be a different active participant from Player A.
- Activates the console through its server-handled ProximityPrompt.

Server validation:
- The round is InRound.
- Both players belong to the frozen active participant roster.
- Both characters are available and eligible.
- Player A is still occupying the pressure plate.
- Player B is within the valid console interaction distance.
- The console and puzzle are not already completed.
- The request is not a duplicate or unauthorized interaction.

If Player A leaves the pressure plate before successful console
activation, the incomplete puzzle interaction resets.

If validation succeeds:
- The server marks the puzzle Completed.
- The server unlocks the door.
- Further console activation attempts cannot change the completed state.

The client cannot authoritatively activate the plate, complete the puzzle,
or unlock the door.

### 20.4 ADDITIONAL ACCEPTANCE CRITERIA

CONS-001: Every round state has defined entry and exit conditions.

CONS-002: A player joining during Countdown causes the current countdown
to be cancelled and conditions to be recalculated.

CONS-003: A player leaving during Countdown causes the current countdown
to be cancelled and conditions to be recalculated.

CONS-004: A fresh full countdown starts only when at least two connected
players are all Ready.

CONS-005: The active participant roster is frozen when InRound begins.

CONS-006: New arrivals cannot replace participants during an active round.

CONS-007: The round continues after a departure if at least two active
participants remain.

CONS-008: The round is Cancelled when fewer than two active participants
remain.

CONS-009: Player A must maintain pressure plate activation until
Player B successfully activates the console.

CONS-010: Player B must be a different eligible participant from Player A.

CONS-011: Releasing the pressure plate before successful console
activation resets the incomplete interaction.

CONS-012: A completed puzzle cannot be completed again through duplicate
or repeated interaction requests.

CONS-013: Resetting clears old puzzle state, timers, callbacks and roster.

CONS-014: Resetting returns to Lobby or WaitingForPlayers according
to the current connected player count.

### 20.5 AUDIT DECISION

State machine consistency: CORRECTIONS DEFINED.

Player roster consistency: CORRECTIONS DEFINED.

Cooperative puzzle consistency: CORRECTIONS DEFINED.

Architecture consistency audit: PENDING VERIFICATION.

MVP Scope: APPROVED WITH OBSERVATIONS.

Implementation planning: AUTHORIZED.

Prototype implementation: NOT YET AUTHORIZED.

Production authorization: NOT GRANTED.

Budget: 0 UAH.

This section supersedes conflicting state transition, player arrival,
player departure and puzzle interaction descriptions in Sections 3–19.

## 21. FINAL SECURITY AND ROUND LIFECYCLE AMENDMENT

Date: 2026-12-23

Status: FINAL CORRECTIONS — PENDING VERIFICATION.

### 21.1 RESULT DISPLAY AND RESET TIMING

After Completed, Failed or Cancelled:

- The server publishes the authoritative round result.
- The result remains visible for 10 seconds.
- The server does not reset the round before this period ends.
- After 10 seconds, the server enters Resetting.
- Resetting clears temporary round data and invalidates old callbacks.
- The server returns to Lobby or WaitingForPlayers.

The 10-second result period is owned by the server.
Clients may display the result but cannot control the reset timing.

### 21.2 PRESSURE PLATE VALIDATION

The pressure plate must be an anchored server-owned world object.

The server must determine occupancy through server-side spatial
validation of eligible character positions relative to the plate.

The implementation must not rely exclusively on:
- Client-reported occupancy.
- Client-side touch detection.
- A client-fired RemoteEvent claiming the plate is active.
- A single Touched event as proof of legitimate occupancy.

The server must revalidate occupancy when the console is activated.

### 21.3 PLAYER MOVEMENT VALIDATION

Player characters may be subject to client network ownership.

Therefore, server-observed character position alone must not be
treated as unquestionable proof of legitimate movement.

The server-side validation design must consider:
- Previous observed position.
- Elapsed time between observations.
- Plausible movement distance.
- Character availability and alive state.
- Network latency and legitimate movement variation.
- Unexpected teleportation or impossible displacement.

Movement validation must use reasonable tolerances.
It must not automatically punish a player solely because of
temporary network latency.

If movement is suspicious or position validation is inconclusive,
the server must reject the critical puzzle interaction rather than
accept an unverified plate occupancy claim.

This is a risk-mitigation measure, not a guarantee that all
character movement exploits can be eliminated.

### 21.4 PRESSURE PLATE SECURITY TESTS

SEC-001: Client cannot activate the pressure plate by changing
only its local state.

SEC-002: Client cannot complete the puzzle by firing an invented
or unauthorized RemoteEvent.

SEC-003: A client-fired Touched event alone cannot establish
authoritative pressure plate occupancy.

SEC-004: Server revalidates pressure plate occupancy when
the console is activated.

SEC-005: Implausible character displacement is rejected
or flagged by server-side validation.

SEC-006: Normal movement with simulated network latency does not
cause systematic false rejection.

SEC-007: A player who leaves the pressure plate before console
activation cannot complete the puzzle.

SEC-008: A completed puzzle rejects repeated activation attempts.

### 21.5 ROUND LIFECYCLE TESTS

LIFE-001: Completed result remains visible for 10 seconds
before Resetting.

LIFE-002: Failed result remains visible for 10 seconds
before Resetting.

LIFE-003: Cancelled result remains visible for 10 seconds
before Resetting.

LIFE-004: Old delayed callbacks cannot change a newer round.

LIFE-005: Resetting clears the previous puzzle and participant state.

### 21.6 FINAL AUDIT STATUS

State machine consistency: APPROVED WITH OBSERVATIONS.

Player roster consistency: APPROVED.

Cooperative puzzle consistency: APPROVED WITH SECURITY TESTS REQUIRED.

Network ownership risk: DOCUMENTED.

Result lifecycle: DEFINED.

Architecture consistency audit: PENDING FINAL VERIFICATION.

MVP Scope: APPROVED WITH OBSERVATIONS.

Implementation planning: AUTHORIZED.

Prototype implementation: NOT YET AUTHORIZED.

Production authorization: NOT GRANTED.

Budget: 0 UAH.

This amendment supersedes conflicting result timing,
pressure plate validation and movement security descriptions
in Sections 3–20.

## 22. FINAL EXPLORER STRUCTURE AND SCRIPT TYPE CORRECTION

Date: 2026-12-23

Status: FINAL STRUCTURE DEFINED — PENDING VERIFICATION.

### 22.1 FINAL REMOTE EVENT STRUCTURE

ReplicatedStorage
  Remotes
    ReadyRequest (RemoteEvent)
    StateUpdate (RemoteEvent)
    RoundResult (RemoteEvent)

StartRoundRequest is NOT part of the final architecture.

It must not be created in Roblox Studio.

The server starts the countdown automatically when the
approved readiness conditions are satisfied.

The historical references to StartRoundRequest in earlier
sections describe superseded planning and are not implementation
instructions.

### 22.2 FINAL SERVER SCRIPT STRUCTURE

ServerScriptService
  Bootstrap (Script, RunContext = Server)
  Services
    RoundService (ModuleScript)
    LobbyService (ModuleScript)
    PlayerService (ModuleScript)
    PuzzleService (ModuleScript)
    InteractionService (ModuleScript)
    RoundTimerService (ModuleScript)
    CleanupService (ModuleScript)

Bootstrap is the server entry point.

It loads the required server modules and initializes
their services.

All authoritative gameplay decisions and validation remain
inside server-only modules.

### 22.3 FINAL CLIENT SCRIPT STRUCTURE

StarterPlayer
  StarterPlayerScripts
    ClientBootstrap (LocalScript)
    Controllers
      InputController (ModuleScript)
      UIController (ModuleScript)
      InteractionController (ModuleScript)
      ClientStateController (ModuleScript)

ClientBootstrap is the client entry point.

It loads and initializes client controllers.

Client controllers handle input, UI and presentation.
They do not own authoritative gameplay state.

### 22.4 FINAL SHARED MODULE STRUCTURE

ReplicatedStorage
  Shared
    GameConfig (ModuleScript)
    GameStates (ModuleScript)
    PuzzleConfig (ModuleScript)

Shared modules may contain only non-sensitive configuration,
presentation data and definitions required by both sides.

They must not contain secrets or authoritative permission logic.

### 22.5 FINAL WORKSPACE STRUCTURE

Workspace
  Lobby
    LobbySpawn
  Map
    SpawnPoints
    PressurePlate
    Console
      ProximityPrompt
    LockedDoor
    ExitZone
    RoundObjects

ExitZone is a required world object.

The server validates exit activation only after the cooperative
puzzle is completed and the door is unlocked.

The client cannot declare a successful exit.

PressurePlate must be anchored and validated by server-side
spatial checks.

### 22.6 SCRIPT TYPE RULES

Server entry point:
- Bootstrap is a Script.
- RunContext is explicitly Server.
- Location is ServerScriptService.

Client entry point:
- ClientBootstrap is a LocalScript.
- Location is StarterPlayerScripts.

Server service modules:
- All service modules are ModuleScripts.
- They remain in ServerScriptService or another server-only container.

Client controller modules:
- All controller modules are ModuleScripts.
- They remain in the client-side StarterPlayerScripts hierarchy.

Shared modules:
- All shared configuration modules are ModuleScripts.
- They are stored in ReplicatedStorage/Shared.
- No authoritative server logic is stored there.

### 22.7 IMPLEMENTATION AUTHORITY

Section 22 is the authoritative final Explorer structure.

It supersedes conflicting Explorer and script organization
descriptions in Sections 3–21.

Section 19 remains authoritative for the RemoteEvent contract.

Section 20 remains authoritative for state transitions,
player roster and cooperative puzzle rules.

Section 21 remains authoritative for security and result lifecycle.

### 22.8 FINAL STRUCTURE ACCEPTANCE CRITERIA

STRUCT-001: Final RemoteEvent structure contains ReadyRequest,
StateUpdate and RoundResult only.

STRUCT-002: StartRoundRequest is excluded from implementation.

STRUCT-003: Server Bootstrap is a Script with RunContext Server.

STRUCT-004: ClientBootstrap is a LocalScript in StarterPlayerScripts.

STRUCT-005: Server services are ModuleScripts in a server-only container.

STRUCT-006: Client controllers are ModuleScripts in StarterPlayerScripts.

STRUCT-007: Shared configuration consists of non-sensitive ModuleScripts.

STRUCT-008: Workspace contains the required ExitZone.

STRUCT-009: Workspace contains PressurePlate and Console with ProximityPrompt.

STRUCT-010: Server-only gameplay authority is not exposed through
client-visible modules.

### 22.9 FINAL CORRECTION STATUS

StartRoundRequest conflict: CORRECTED IN FINAL STRUCTURE.

ExitZone omission: CORRECTED IN FINAL STRUCTURE.

Script type ambiguity: CORRECTED.

Final Explorer structure: PENDING VERIFICATION.

Architecture consistency audit: PENDING FINAL QA.

MVP Scope: APPROVED WITH OBSERVATIONS.

Implementation planning: AUTHORIZED.

Prototype implementation: NOT YET AUTHORIZED.

Production authorization: NOT GRANTED.

Budget: 0 UAH.

