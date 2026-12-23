# MISSION 006 — TASK 006
# MVP SCOPE DEFINITION

Document ID: VOLT-M006-T006-MVP-001
Date: 2026-12-23
Owner: VOLT INDUSTRIES
Coordinator: AGENT-001
Budget: 0 UAH
Status: PROPOSED — AWAITING SCOPE REVIEW

## 1. PURPOSE

Define the minimum viable multiplayer prototype that VOLT INDUSTRIES must implement to validate the technical feasibility of a cooperative Roblox experience.

This MVP is a technical validation prototype, not a complete commercial game.

No final game concept is approved by this document.

## 2. PRODUCT VALIDATION OBJECTIVE

Prove that 2–4 players can:
- Join the same Roblox server.
- Enter a cooperative lobby.
- Ready up.
- Start a shared mission.
- Interact with shared puzzle objects.
- Complete cooperative objectives.
- Experience synchronized gameplay state.
- Win or lose as a team.
- Restart without stale state.

All critical gameplay decisions must be server-authoritative.

## 3. TARGET PLATFORM

Platform: Roblox.

Development environment: Roblox Studio.

Initial deployment: One Roblox experience, one place.

Server model: Standard Roblox public servers.

Target player count: 2–4 active players per round.

Initial test configuration:
- Two clients.
- Four clients.

Budget: 0 UAH.

Only free development tools and platform capabilities may be used.

## 4. REQUIRED MVP FEATURES

### 4.1 Player Entry
- Players can join the experience.
- Server registers player participation.
- Player list is synchronized.
- Maximum active round capacity is four players.

### 4.2 Cooperative Lobby
- Lobby displays connected players.
- Lobby displays readiness.
- Players can toggle READY / NOT READY.
- Server controls start eligibility.
- Minimum required players: two.

### 4.3 Round Start
- Server validates player count.
- Server validates readiness.
- Countdown begins only when start conditions are satisfied.
- Duplicate start requests are rejected.
- Round enters InRound state only through a valid server transition.

### 4.4 Cooperative Puzzle System
Initial prototype includes:
- At least one shared switch.
- At least one locked door.
- At least one key or access requirement.
- At least one cooperative objective requiring coordinated player actions.
- Shared objective progress.

All puzzle state is controlled by the server.

### 4.5 Mission Timer
- Server starts the mission timer.
- Clients display synchronized remaining time.
- Timer expiration triggers a server-controlled defeat state.
- Old timers cannot affect a restarted round.

### 4.6 Victory and Defeat
- Server evaluates mission completion.
- Server evaluates mission failure.
- Clients cannot declare victory or defeat.
- The outcome is synchronized to all participants.

### 4.7 Restart
- Players can return to the lobby after the round.
- Server clears old round state.
- Old timers and connections are cleaned up.
- New round starts with a clean state.

### 4.8 Disconnect Handling
- Server detects player departure.
- Readiness is updated.
- Team viability is recalculated.
- Objectives cannot remain permanently dependent on a disconnected player.
- Round is safely continued, cancelled, or failed according to server rules.

### 4.9 Basic User Interface
Required UI:
- Player list.
- Ready button.
- Lobby status.
- Countdown display.
- Mission timer.
- Objective status.
- Victory screen.
- Defeat screen.
- Restart or return-to-lobby control.

### 4.10 Mobile Interaction
- Touch-compatible interaction.
- Readable interface.
- Buttons with practical touch targets.
- No keyboard-only critical action.
- Actual mobile device test required.

## 5. SECURITY REQUIREMENTS

The server validates:
- Player participation.
- Player eligibility.
- Interaction distance.
- Target object.
- Current puzzle state.
- Interaction cooldown.
- Duplicate requests.
- Round state.
- Objective completion conditions.

The server rejects:
- Invalid arguments.
- Unauthorized interactions.
- Requests from players outside the active round.
- Repeated completion attempts.
- Client-declared victory.
- Client-declared rewards or progress.

## 6. ROUND STATE MACHINE

Required states:

1. WaitingForPlayers
2. Lobby
3. Countdown
4. InRound
5. Completed
6. Failed
7. Resetting

Only the server may authorize state transitions.

## 7. LATE JOIN POLICY

A player joining during an active round:
- Must not alter the active round.
- Must not receive authority over current objectives.
- Waits for the next round or remains a spectator.
- Is registered for normal participation only after a valid lobby transition.

## 8. EXPLICITLY EXCLUDED FEATURES

The following are outside MVP scope:

- Global matchmaking queues.
- Cross-server party matchmaking.
- Skill-based matchmaking.
- Reserved-server party routing.
- External backend.
- Paid APIs or subscriptions.
- Persistent player progression.
- DataStore-based economy.
- MemoryStore matchmaking.
- Trading.
- Player marketplace.
- Complex inventory.
- Paid game passes.
- Developer products.
- Large open world.
- Multiple chapters.
- Large-scale destruction physics.
- Advanced character classes.
- Complex AI enemies.
- Full commercial marketing systems.

## 9. ACCEPTANCE CRITERIA

AC-001: Two clients can join the same server.

AC-002: Both clients see the correct player list.

AC-003: Ready status is synchronized.

AC-004: Round cannot start with fewer than two eligible players.

AC-005: Round starts only after valid server-side conditions.

AC-006: Both players can interact with shared puzzle objects.

AC-007: Puzzle changes replicate consistently.

AC-008: Client-only manipulation cannot complete an objective.

AC-009: Duplicate interaction requests do not corrupt state.

AC-010: Player departure is handled safely.

AC-011: Victory is evaluated by the server.

AC-012: Defeat is evaluated by the server.

AC-013: Restart clears previous round state.

AC-014: Old timers cannot affect a new round.

AC-015: Core interactions work with touch input.

AC-016: Four-client test is completed.

AC-017: Network simulation test is completed.

AC-018: No critical errors remain in the tested gameplay loop.

No acceptance criterion is passed until supported by actual test evidence.

## 10. DEVELOPMENT PRIORITY

Priority 1:
- Server/client foundation.
- Player registration.
- Round state machine.

Priority 2:
- Lobby.
- Player list.
- Ready system.
- Countdown.

Priority 3:
- Shared puzzle objects.
- Server validation.
- Objective synchronization.

Priority 4:
- Mission timer.
- Victory and defeat.
- Restart.

Priority 5:
- Disconnect handling.
- Mobile UI.
- Network and multiplayer QA.

## 11. ZERO-BUDGET REQUIREMENT

Total approved budget: 0 UAH.

No paid:
- Subscriptions.
- APIs.
- Hosting.
- External databases.
- Plugins.
- Advertising.
- AI services.

Any future paid tool requires a separate decision after actual studio revenue exists.

## 12. APPROVAL STATUS

MVP scope: PROPOSED.

Architecture: APPROVED WITH CHANGES.

Technical implementation: NOT STARTED.

Acceptance tests: NOT STARTED.

Final game concept: NOT APPROVED.

Production authorization: NOT GRANTED.

## 13. DOCUMENT CONTROL

This document defines the proposed technical MVP scope.

Changes require:
- Documented reason.
- Impact assessment.
- Updated acceptance criteria where necessary.
- Explicit approval.

## 14. REFERENCES

Architecture audit:
MISSION_006_TASK_006_ARCHITECTURE_AUDIT.md

Initial technical feasibility audit:
MISSION_006_TASK_006_TECHNICAL_FEASIBILITY_AUDIT.md

## 15. INDEPENDENT SCOPE REVIEW — 2026-12-23

Review status: CHANGES REQUIRED — AMENDMENT PROPOSED.

### 15.1 SERVER CAPACITY AND ROUND CAPACITY

For the initial MVP:

- Maximum server player capacity: 4.
- Maximum active round participants: 4.
- The server maintains a frozen participant roster when a round starts.
- Players joining during an active round do not enter that round.
- Late joiners wait for the next lobby.
- A departing participant is removed from the active roster.
- The server recalculates whether the current round remains viable.

Server capacity and active round capacity are separate concepts, even though both are initially limited to four.

### 15.2 FIRST COOPERATIVE PUZZLE

The initial prototype must contain one mandatory cooperative puzzle requiring two distinct players.

Mechanic:

1. Player A occupies and maintains a pressure plate.
2. Player B activates a separate console while the pressure plate is active.
3. The server validates that two different eligible players are performing the required actions.
4. The server validates player proximity and puzzle state.
5. The pressure plate must remain active during the required interaction window.
6. If the conditions are fulfilled, the server unlocks the door.
7. If the pressure plate is released before completion, the incomplete interaction resets.
8. Duplicate or unauthorized requests cannot complete the puzzle.

The client cannot declare the pressure plate active or the puzzle completed without server validation.

### 15.3 UPDATED ACCEPTANCE CRITERIA

AC-019: Server player capacity is configured to a maximum of four.

AC-020: Active round roster contains no more than four participants.

AC-021: Active round roster is frozen when the round begins.

AC-022: Late joiners cannot enter an already active round.

AC-023: The cooperative puzzle requires two distinct eligible players.

AC-024: The server validates both player actions before unlocking the door.

AC-025: Releasing the pressure plate before puzzle completion resets the incomplete interaction.

### 15.4 REVIEW DECISION

Structural validation: PASSED.

Scope completeness: AMENDMENT REQUIRED.

MVP approval: PENDING.

Production authorization: NOT GRANTED.

Budget: 0 UAH.

## 16. DISCONNECT AND ROUND RECOVERY POLICY

### 16.1 MINIMUM PLAYER REQUIREMENT

A valid active round requires at least two connected active participants.

If a player disconnects and the active participant count drops below two:

- The server immediately cancels the active round.
- The current round is not counted as a victory or defeat.
- All active puzzle interactions are invalidated.
- All round timers are stopped.
- Temporary round state is cleared.
- Remaining connected players see the cancellation result for 10 seconds and then return to the Lobby, following Section 16.2.
- A new round can begin after the minimum player requirement is met again.

The client cannot prevent or override this server decision.

### 16.2 ROUND END AND LOBBY RETURN

After a round reaches Victory, Defeat, or Cancelled:

- The server marks the round as finished.
- The server stops all active round timers.
- The server rejects new gameplay interactions.
- The final result is displayed for 10 seconds.
- The server automatically returns connected players to the Lobby.
- A new round starts only through the normal lobby Ready and Start procedure.

No player vote or permanent host is required.

### 16.3 ADDITIONAL ACCEPTANCE CRITERIA

AC-026: If active participants drop below two, the server cancels the round and returns remaining connected players to the Lobby.

AC-027: After Victory, Defeat, or Cancelled, the server automatically returns connected players to the Lobby after 10 seconds.

### 16.4 FINAL SCOPE REVIEW

MVP scope review: PENDING FINAL AUDIT.

Production authorization: NOT GRANTED.

Budget: 0 UAH.


## 17. FINAL MVP SCOPE APPROVAL — 2026-12-23

Decision authority: AGENT-001 — Chief AI Coordinator.

### 17.1 FINAL DECISION

MVP Scope: APPROVED WITH OBSERVATIONS.

The scope is sufficiently defined to proceed to detailed implementation planning.

### 17.2 APPROVED SCOPE

- 2–4 cooperative players.
- Maximum server capacity: 4.
- Server-authoritative round management.
- Lobby and Ready system.
- Defined round state machine.
- Cooperative pressure plate and console puzzle.
- Server-side interaction validation.
- Mission timer and victory/defeat states.
- Disconnect and round recovery policy.
- Automatic Lobby return after 10 seconds.
- Basic mobile-compatible interface.
- Required multiplayer and network tests.

### 17.3 ACCEPTANCE CRITERIA STATUS

AC-001 through AC-027: DEFINED — NOT YET IMPLEMENTATION TESTED.

Their presence in this document does not constitute proof of successful implementation.

### 17.4 REMAINING OBSERVATIONS

- Actual Roblox server capacity configuration must be verified during implementation.
- Cooperative puzzle timing and interaction distances must be tuned during prototyping.
- Mobile usability must be tested on an actual mobile device.
- Public-server player availability and matchmaking remain product risks.
- No production release is authorized by this decision.

### 17.5 AUTHORIZATION

MVP scope approval: GRANTED.

Detailed implementation planning: AUTHORIZED.

Prototype implementation: NOT YET AUTHORIZED BY THIS DOCUMENT.

Production authorization: NOT GRANTED.

Budget: 0 UAH.

### 17.6 SUPERSEDING DECISION

This section is the final scope decision and supersedes the interim approval statuses in Sections 15 and 16.

Previous audit findings remain preserved as historical records.
