# Server Architecture

## Purpose And Scope

This document defines the server-side architecture for the Lucreative online card game. It is technology-neutral: the implementation may use any language, framework, transport, database, or deployment target as long as the server keeps the authority and contract boundaries described here.

The server project owns authoritative game execution for private 2v2 matches. It creates rooms, seats players, records readiness and class selections, starts matches, runs the round state machine, validates card use, applies card effects, protects hidden information, emits ordered events, persists audit data, and exposes player-specific projections to clients.

The server does not own UI layout, screen components, animations, visual state management, or client-side rendering behavior. Client behavior is mentioned only when it affects API contracts, hidden-information boundaries, command validation, or event/projection delivery.

## Required Server Resources

The server project should be created with these resources or clear placeholders for them:

- `ruleset` fixture: versioned data for player count, team size, phase timing, initiative policy, mana schedule, class selection policy, reserve/storage behavior, hand cleanup, exhaustion/defeat policy, timeout behavior, and unresolved-rule flags.
- `card definitions`: versioned data for class/card identity, phase marker such as `L-n`, `2`, or `2-special`, cost, tags, timing, conditions, target rules, effect primitives, reveal behavior, and post-use movement.
- `protocol schema`: command, event, snapshot, projection, error, reconnect, and receiver-specific payload schemas shared with clients. The first canonical protocol contract lives in `shared/protocol/README.md`.
- `event log schema`: append-only match events with sequence, causation command, server timestamp, actor, public payload, private receiver payloads, ruleset version, card definition version, and deterministic metadata.
- `test fixtures`: scripted rooms, class selections, deck/card sets, seeded random values, simultaneous reveal cases, reaction windows, hidden zones, reconnect snapshots, timeout decisions, and multi-round simulations.
- `deployment/runtime config`: server port or listener config, environment name, persistence connection, log level, session settings, rate limits, allowed origins if applicable, clock/timer settings, and feature flags for unresolved rules.
- `seed/random policy`: deterministic random source owned by the server, with seed capture, draw/shuffle call ordering, replay metadata, and strict non-exposure of match seeds during active matches.
- `security policy`: authentication/session model, player-to-seat authorization, command idempotency, rate limits, payload redaction, abuse handling, disconnect behavior, and operational audit rules.
- `fixture validation`: startup or CI validation that ruleset/card fixtures match the protocol schema and do not reference missing effect primitives, zones, classes, or status keys.
- `migration/version policy`: storage and replay rules for old ruleset/card versions so completed event logs remain readable after balance changes.

Canonical reference inputs are the root `ARCHITECTURE.md`, the repository-root
`루크_게임_시스템_정리.md`, and reference PDFs when original rule clarification
is required. The server may expose artwork keys from card definitions, but raw
image files are not part of core game logic.

## Server-Authoritative Principles

The server is the single source of truth for rooms, matches, card zones, random outcomes, damage, status effects, victory/defeat, timers, and event order. Clients submit intent; the server validates intent and produces results.

Client commands must be minimal and declarative, for example "play this card against this target" or "submit these Rook phase cards." A client must never send final results such as damage totals, card movement outcomes, reveal contents, initiative changes, or match winners.

Hidden information exists only in the server's full internal state and persistence/audit layers. Every network response must be produced through a projection layer that masks data the receiver cannot see.

Randomness must be reproducible for audit and replay. The server records enough seed and random-call metadata to reproduce shuffles and random choices, while preventing clients from predicting future hidden outcomes.

Rules that are still uncertain must remain fixture/config decisions. Do not hard-code uncertain choices such as first-round initiative, exact exhaustion recovery, reserve/storage naming, class pool size, or health removal unless the ruleset fixture explicitly selects that behavior.

## Server Modules

The server implementation should keep these responsibilities separated:

- Gateway/session boundary: accepts connections or requests, authenticates sessions, maps users to room seats, rate-limits commands, and forwards valid envelopes to application services.
- Room service: creates rooms, join codes, seats, teams, readiness state, class-selection flow, and match start eligibility.
- Match service: owns active match lifecycle, loads ruleset/card definitions, initializes state, applies commands, emits events, and ends matches.
- Game state machine: controls legal phase transitions, pending actions, timers, round flow, and command availability.
- Card effect engine: validates costs, conditions, targets, reaction windows, block/cancel logic, primitive effects, and post-resolution card movement.
- Projection service: converts internal state and events into per-player snapshots, deltas, and reconnect payloads.
- Persistence/event log: stores room/match metadata, event logs, snapshots, versions, command results, and completed match summaries.
- Fixture registry: loads and validates rulesets, card definitions, class definitions, status definitions, and protocol-compatible display metadata.
- Operations layer: provides logs, metrics, health checks, debug replay tooling, and administrative inspection with explicit permission boundaries.

## Domain Model

`User` represents an authenticated account or temporary guest session. It has `userId`, display name, session identity, connection status, and optional roles.

`Room` is the pre-match coordination space. It has `roomId`, invite code, host or moderator permission, seats, teams, ready states, class-selection status, selected ruleset version, and optional room config.

`Seat` binds one player to one room position. It has `seatId`, `playerId`, `teamId`, order index, connection state, and readiness.

`Match` is one authoritative game execution. It has `matchId`, `roomId`, participants, fixed ruleset version, fixed card definition version, start/end timestamps, active phase, current round, result, and event-log cursor.

`Ruleset` is versioned configuration. It includes player/team counts, mana schedule, phase definitions, timers, initiative policy, class selection policy, reserve/storage policy, hand limit, exhaustion/defeat policy, reconnect policy, and timeout defaults.

`ClassDefinition` describes a playable class or character grouping. It has `classId`, display metadata, card pool references, tags, and selection eligibility.

`CardDefinition` describes a card template. It has `cardDefId`, class, card name key, phase marker, cost, tags, timing, conditions, target rules, effect primitives, visibility behavior, and movement policy.

`CardInstance` is a match-local copy of a card. It has `cardInstanceId`, `cardDefId`, owner, controller, current zone, visibility state, creation/draw order metadata, and public/private flags.

`PlayerState` stores match-local player data: player/seat/team identity, selected classes, health or exhaustion fields selected by ruleset, mana, statuses, action restrictions, and zones such as deck, hand, discard, reserve, submitted, and revealed areas.

`TeamState` stores team-level data: team members, initiative/attack order, defeated state, first actor selection, and team-level statuses if introduced.

`GameState` stores full internal match state: round, phase, pending actions, reaction window, timers, public zones, hidden zones, random state, event sequence, and command idempotency records.

`Command` is client intent with `commandId`, `clientSeq`, user/session identity, room or match target, command type, payload, and request timestamp.

`GameEvent` is the immutable server result. It has event id, sequence, type, causation command id, server timestamp, actor, public payload, optional private payloads by receiver, and replay metadata.

## Room And Match Lifecycle

Room creation issues a room id and invite code, creates seats according to the ruleset, assigns host permission, and emits `RoomCreated`.

Joining validates session identity, room existence, capacity, duplicate joins, seat availability, and optional invite code. A successful join emits `PlayerJoined` and a room projection.

Readiness, team choice, and character selection are room-level commands. Seat assignment is a server-side operation, not a client command in the current shared contract. The server validates permissions and emits room events such as `SeatAssigned`, `TeamAssigned`, `PlayerReadyChanged`, and `CharacterSelected`.

Class selection begins when room readiness criteria are met. The server enforces pick order, class pool, duplicate policy, pick count, and timeout/default behavior. Selected classes are recorded before match creation.

Match creation freezes participants, teams, selected classes, ruleset version, card definition version, initial seed metadata, initial decks, and initial zones. Later fixture changes must not affect this match.

Reconnect during an active room or match returns a receiver-specific snapshot plus the latest event sequence known to that receiver. The server must never replay private payloads to the wrong player.

Match end records final result, reason, end timestamp, last sequence, and completion summary. The room may either close or return to a post-match waiting state depending on room policy.

## Game State Machine

Every phase has explicit entry events, legal commands, timeout handling, completion guards, and exit events. Commands that do not match the current phase, pending action, actor, target, or reaction window are rejected.

The MVP round flow is:

1. Preparation phase.
2. Rook phase, also called phase 1.
3. Phase 2.
4. Cleanup phase.

Preparation phase should handle round start events, delayed start-of-round effects, mana grant, draw, optional reserve/storage decisions, and transition to the Rook phase. The default mana schedule is data-driven and currently uses the design values `2, 3, 4, 5, 7, 10`. First round draw count and later round draw count must be ruleset values.

Rook phase handles simultaneous face-down submission and simultaneous reveal. Each player submits at least the required number of cards according to ruleset. Submitted cards remain hidden until all submissions or timeout. Non-Rook cards return according to ruleset. Revealed `L-n` cards resolve in ascending `n` order, then the match transitions to phase 2.

Phase 2 handles attacking-team actions, defending-team actions, normal `2` card use, and conditional `2-special` reaction windows. The server chooses or validates the acting player according to initiative and team order, opens reaction windows from pending actions, resolves cancels/blocks before effects, and advances through both teams before cleanup.

Cleanup phase handles end-of-round effects, hand limit reduction, mana cleanup, exhaustion/recovery/victory checks, initiative update, and transition to either next round preparation or match end.

Timers belong to the server. Timeout behavior must be fixture-defined, such as automatic pass, default selection, random legal choice, or command rejection after expiry.

## Card Effect Engine

Card definitions must express effects as server-supported primitives rather than arbitrary client logic. MVP primitives should include:

- `DealDamage(amount, target)`
- `ApplyStatus(statusKey, duration, target)`
- `CancelCard(targetAction)`
- `MoveCard(sourceZone, targetZone, selector)`
- `Draw(count, player)`
- `GainMana(amount, timing, target)`
- `Discard(selector)`
- `Reveal(selector)`
- `Shuffle(zone, owner)`
- `OpenReactionWindow(criteria, duration)`
- `ModifyCost(selector, amount, duration)`

Resolution order is:

1. Validate declaration: phase, actor, ownership, zone, status restrictions, timing, targets, and condition text mapped to structured rules.
2. Pay cost: mana and any additional costs.
3. Create reaction window if matching `2-special` cards or ruleset reactions can respond.
4. Resolve cancel/block effects before the original effect.
5. Apply uncancelled primitives in deterministic order.
6. Move cards according to definition and ruleset.
7. Emit resulting events and any next pending action.

Targets are validated at declaration time and again at resolution time. If a target becomes invalid, the server follows the card definition or ruleset policy: fizzle, partial resolution, retarget, or fail.

Status effects must be structured data. For example, stun should prevent matching future declarations until the configured duration expires; exhaustion should affect action eligibility and defeat policy according to the ruleset.

## Command And Event Handling

Commands are client intent and must include `commandId`, `clientSeq`, session identity, and room or match target. The server must apply idempotency: duplicate `commandId` returns the previous result or a duplicate rejection without reapplying effects.

Canonical command and event names are defined in `shared/protocol/README.md`.
Server documents and client documents should not introduce alternative names for
the same protocol intent.

Core room commands:

- `CreateRoom`
- `JoinRoom`
- `LeaveRoom`
- `ChooseTeam`
- `SetReady`
- `SelectCharacter`
- `StartMatch`

Core match commands:

- `SubmitRookCards`
- `ChooseActingPlayer`
- `PlayCard`
- `ChooseTarget`
- `UseReactionCard`
- `PassReaction`
- `DiscardToHandLimit`
- `Concede`
- `RequestSnapshot`
- `ResumeEventStream`

Server-internal room operations:

- `AssignSeatToPlayer`, which emits `SeatAssigned`
- `AutoAssignTeams`, which emits `TeamAssigned`

Core events:

- `RoomCreated`
- `PlayerJoined`
- `PlayerLeft`
- `SeatAssigned`
- `TeamAssigned`
- `PlayerReadyChanged`
- `CharacterSelectionStarted`
- `CharacterSelected`
- `MatchStarted`
- `SnapshotIssued`
- `PlayerDisconnected`
- `PlayerReconnected`
- `RoundStarted`
- `PhaseChanged`
- `ManaGranted`
- `CardsDrawn`
- `RookSubmissionOpened`
- `RookCardsSubmitted`
- `RookCardsRevealed`
- `ActingPlayerRequested`
- `CardPlayed`
- `TargetRequested`
- `ReactionWindowOpened`
- `ReactionUsed`
- `ReactionWindowClosed`
- `CardCancelled`
- `DamageDealt`
- `StatusApplied`
- `CardsMoved`
- `CleanupRequested`
- `MatchEnded`

Command rejection is not a game event unless a ruleset explicitly models failed
actions. The canonical source for protocol error-code names is
`shared/protocol/README.md`.

Client-displayable rejection codes are:

- `INVALID_PHASE`
- `NOT_YOUR_TURN`
- `INSUFFICIENT_MANA`
- `INVALID_TARGET`
- `CONDITION_NOT_MET`
- `CARD_NOT_VISIBLE_OR_OWNED`
- `DUPLICATE_COMMAND`
- `STALE_SEQUENCE`
- `RATE_LIMITED`
- `UNAUTHORIZED`
- `ROOM_NOT_FOUND`
- `MATCH_NOT_FOUND`
- `RESYNC_REQUIRED`

Server-internal errors may have implementation-specific exception names,
diagnostic fields, or logs, but public command responses must map to the
canonical names above before they cross the protocol boundary. Hidden-information
failures should generally map to `CARD_NOT_VISIBLE_OR_OWNED`,
`CONDITION_NOT_MET`, or `INVALID_TARGET` without leaking private details.

## Projection Responsibilities

The server must not send internal `GameState` directly. It must build projections for each receiver.

Projection rules:

- A player sees their own hand and any private cards they are allowed to inspect.
- Opponent hand, deck order, unrevealed submitted cards, hidden reserve/storage cards, and future random outcomes are masked.
- Public events can be broadcast, but private event payloads must be delivered only to authorized receivers.
- The same event type may have different payloads by receiver. For example, `CardsDrawn` can include actual card instance ids for the drawing player and only a count for opponents.
- Snapshots include current phase, timers, public board state, the receiver's private zones, visible statuses, legal command hints if implemented, and latest acknowledged sequence.

Clients may show optimistic local indicators, but only server events can confirm authoritative card movement, damage, status, reveal, phase change, or victory.

## Persistence And Event Log

The MVP may run active matches in memory, but durable storage must cover enough data to inspect, replay, and recover important match state.

Persist:

- user or guest session references needed by rooms
- room metadata and participant/seat mapping
- match metadata and frozen ruleset/card versions
- append-only match event log
- command idempotency records for active matches
- periodic snapshots at round start, phase transition, or configured event intervals
- completed match result summaries
- ruleset and card definition versions used by persisted matches

Event logs should replay to the same final state when combined with the frozen fixtures and recorded random metadata. Snapshots are an optimization for reconnect and recovery; they must not replace the event log as the audit source.

## Network API Boundary

The server may expose commands over WebSocket, WebTransport, HTTP, TCP, or another transport. The contract should remain transport-independent:

- client sends command envelope
- server validates envelope/session
- server returns command acknowledgement or rejection
- server emits ordered events or projection deltas
- client detects sequence gaps and requests resync
- server sends receiver-specific snapshot and resumes event delivery

The protocol schema should define command envelopes, event envelopes, snapshot payloads, error responses, sequence numbers, correlation ids, receiver ids, and version negotiation.

The gateway must not trust client clocks. Server timestamps and server timers define phase expiry, reaction windows, disconnect grace periods, and automatic actions.

## Security And Anti-Cheat

The server must validate every command against session, room, match, seat, phase, actor, card ownership, card visibility, zone, cost, condition, target, status restriction, pending action, and sequence requirements.

Anti-cheat rules:

- Never accept client-calculated damage, card movement, reveal contents, random choice, victory state, or timer expiry.
- Never expose active match seed values, deck order, hidden card ids, hidden submitted cards, or private opponent choices.
- Rate-limit connection, room, and match commands.
- Bind commands to authenticated session and assigned seat.
- Reject stale commands that do not match the current phase or pending action.
- Use command idempotency to prevent duplicate submissions and replay attacks.
- Make error messages non-leaky. For hidden information, prefer generic rejection text when specific details would reveal an opponent card or choice.

Administrative or debug access must be separate from player APIs and should require explicit roles. Audit views may show hidden information only outside active player sessions.

## Server Testing Strategy

Unit tests should cover ruleset loading, card fixture validation, command validation, effect primitives, cost payment, target validation, status restrictions, card movement, reaction windows, cancel/block behavior, and projection masking.

State-machine tests should cover preparation to Rook phase, simultaneous submission, reveal ordering by `L-n`, phase 2 team action order, reaction timing, cleanup hand limit, mana cleanup, exhaustion recovery, victory checks, timeout branches, and multi-round transitions.

Integration tests should run scripted command sequences with fixed seeds and verify final state, event sequences, snapshots, and reconnect behavior.

Security tests should assert that opponent hands, deck order, unrevealed submissions, hidden reserve/storage cards, and private payloads never appear in unauthorized projections or error responses.

Replay tests should rebuild state from persisted events and frozen fixtures, then compare it with the live state or snapshot.

Fixture compatibility tests should run representative scenarios against each supported ruleset/card version.

## Implementation Order

1. Create fixture schemas for ruleset, class definitions, card definitions, status definitions, effect primitives, zones, and protocol versions.
2. Implement domain types and a pure reducer that turns validated commands plus current state into events.
3. Implement the state machine for room setup, class selection, match start, preparation, Rook phase, phase 2, cleanup, and match end.
4. Implement the card effect engine with MVP primitives, structured conditions, target validation, reaction windows, cancel/block resolution, and card movement.
5. Implement projection generation for snapshots and event deltas, including receiver-specific private payloads.
6. Implement persistence for match metadata, events, snapshots, command idempotency, and completed results.
7. Add gateway/session handling and the transport-specific API adapter.
8. Add security controls, rate limits, disconnect/timeout behavior, and non-leaky error responses.
9. Add replay/debug tooling and operational logs/metrics.
10. Expand fixtures and tests as unresolved rules are decided.

## Contracts Shared With Client Project

The client and server must share or generate from one canonical contract:

- protocol version and compatibility policy
- command names, envelopes, payload schemas, and idempotency rules
- event names, sequence behavior, public/private payload rules, and projection delta shape
- snapshot shape for initial load and reconnect
- stable ids for player, team, room, match, card definition, card instance, class, status, zone, and phase
- error codes and user-display mapping
- phase names, timing states, pending action states, and legal-command hints if provided
- card display metadata keys and artwork keys if the client uses server-provided card definitions
- ruleset version and card definition version visible to clients
- hidden-information masking requirements

The first shared protocol deliverable is `shared/protocol/README.md`. If a generated schema package is introduced later, this server document should link to it rather than duplicating full payload definitions.

## Unresolved Rule Inputs That Affect Server Design

The server should keep these decisions data-driven until the game rules are finalized:

- first-round initiative and later-round initiative rotation
- whether health is authoritative, exhaustion-only is authoritative, or both are used
- exhaustion recovery timing and mana/card handling during recovery
- reserve/storage/bag terminology and whether the reserve zone is enabled
- class pool size, pick count, duplicate policy, and pick order
- exact timeout defaults for simultaneous submissions and reactions
- whether failed conditional special cards are discarded, returned, or rejected before play
- exact handling when targets become invalid before resolution

These should be represented in ruleset fixtures and covered by tests, not embedded as one-off conditionals scattered through the server code.
