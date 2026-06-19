# Shared Protocol Contract

This file is the first canonical shared protocol deliverable for the server and
client projects. It names the commands and events both architecture documents
must reference until a generated schema replaces it.

## Naming Rules

- Commands are client intent sent to the server.
- Events are server-authored facts emitted after validation or state changes.
- Server-only operations are not protocol commands unless they are explicitly
  exposed to clients or admin tools.
- Display terminology may change independently from protocol names.

## Command Envelope

Every client command should include:

- `commandId`
- `clientSeq`
- authenticated session context
- `roomId` or `matchId`
- command type
- command payload

The server response should distinguish accepted, rejected, duplicate,
rate-limited, and resync-required outcomes.

## Canonical Error Codes

This section is the canonical source for protocol error-code names. Server and
client documents may classify which codes are internal, displayable, retryable,
or security-sensitive, but they must not introduce alternative names for the
same rejection reason.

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

## Canonical Client Commands

Room and setup commands:

- `CreateRoom`
- `JoinRoom`
- `LeaveRoom`
- `ChooseTeam`
- `SetReady`
- `SelectCharacter`
- `StartMatch`

Match commands:

- `SubmitRookCards`
- `ChooseActingPlayer`
- `PlayCard`
- `ChooseTarget`
- `UseReactionCard`
- `PassReaction`
- `DiscardToHandLimit`
- `Concede`

Recovery commands:

- `RequestSnapshot`
- `ResumeEventStream`

`AssignSeat` is not a client command. Seat placement is a server-side operation
that may run during room creation, join, reconnect, host moderation, or automatic
team balancing. Its protocol-visible result is `SeatAssigned`.

## Canonical Server Events

Room and setup events:

- `RoomCreated`
- `PlayerJoined`
- `PlayerLeft`
- `SeatAssigned`
- `TeamAssigned`
- `PlayerReadyChanged`
- `CharacterSelectionStarted`
- `CharacterSelected`
- `MatchStarted`

Snapshot and recovery events:

- `SnapshotIssued`
- `PlayerDisconnected`
- `PlayerReconnected`

Match events:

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

## Server-Internal Operations

These names may appear in server implementation notes, but they are not client
commands:

- `AssignSeatToPlayer`: binds a player to a room seat and emits `SeatAssigned`.
- `AutoAssignTeams`: chooses team membership and emits `TeamAssigned`.
- `ApplyTimeoutDefault`: applies a ruleset timeout branch and emits the normal
  event for the resulting action.

## Schema Follow-Up

When implementation begins, replace or extend this README with generated schema
files such as `shared/protocol/schema.*`. The schema should preserve these
canonical names or record any migration in both server and client documents.
