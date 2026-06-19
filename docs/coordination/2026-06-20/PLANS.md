# Lucreative Server Multi-Agent Execution Plan

Date: 2026-06-20

## Request Summary

Create a step-by-step execution plan from `server/ARCHITECTURE.md` and run the planning work through a multi-agent workflow.

The server is currently documentation-first. There is no committed application toolchain, build command, test suite, or active source implementation in this workspace. The first execution target is therefore a coordinated implementation plan, not direct product-code changes.

## Workflow Decision

Use the multi-agent workflow because the requested server work spans multiple domains:

- shared protocol and schema contracts
- ruleset, card, class, and status fixtures
- authoritative room and match lifecycle
- game state machine
- card effect engine
- projection and hidden-information masking
- persistence, replay, gateway, security, operations, and QA

The workflow also applies because the user explicitly requested multi-agent execution.

## Current Repository State Notes

- `server/ARCHITECTURE.md` is the primary server architecture input.
- `shared/protocol/README.md` is the canonical command, event, and error-name source.
- `shared/README.md` describes shared contract boundaries.
- No application build or test toolchain is committed yet.
- A normal `git status --short` check from this workspace did not find a Git repository, so commit-agent pre-cleanup cannot be performed in this checkout as-is.
- `docs/coordination/` output must remain uncommitted according to repository workflow rules.

## Agents Used In This Planning Run

| Agent | Role | Scope | Result |
| --- | --- | --- | --- |
| Faraday | Explorer | Server domain implementation breakdown | Completed |
| Poincare | Explorer | Protocol, fixture, and testing breakdown | Completed |

## Execution Principles

- Keep the server authoritative for rooms, matches, card zones, random outcomes, timers, validation, event order, damage, statuses, and victory.
- Keep client commands minimal and declarative.
- Never trust client-calculated damage, movement, reveal contents, random choices, timers, or winners.
- Put unresolved rules in versioned fixtures, not scattered conditionals.
- Generate all receiver-visible data through projection code.
- Treat event logs as the audit source; snapshots are optimization only.
- Keep protocol names aligned with `shared/protocol/README.md`.

## Agent Ownership Model

| Agent | Branch | Primary Ownership | Writes |
| --- | --- | --- | --- |
| commit-agent | `develop` only | pre-cleanup, final integration, final commit | approved integrated changes only |
| protocol-schema-agent | `work/2026-06-20-protocol-schema` | protocol envelopes, event envelopes, snapshots, errors, version negotiation | shared protocol/schema files |
| fixture-agent | `work/2026-06-20-fixtures` | ruleset, class, card, status, zone, effect primitive fixtures | fixture files and validation specs |
| domain-agent | `work/2026-06-20-domain` | domain types, reducer boundaries, deterministic random policy | server domain modules |
| room-agent | `work/2026-06-20-room` | room creation, joining, seats, teams, readiness, character selection | room service modules |
| match-agent | `work/2026-06-20-match-state` | match lifecycle, preparation, Rook, phase 2, cleanup, match end | match/state-machine modules |
| effects-agent | `work/2026-06-20-effects` | card effect primitives, target validation, reaction windows, movement | card effect engine modules |
| projection-agent | `work/2026-06-20-projection` | snapshots, event deltas, receiver-specific masking | projection modules |
| persistence-agent | `work/2026-06-20-persistence` | event log, snapshots, replay, idempotency records | persistence/replay modules |
| gateway-agent | `work/2026-06-20-gateway` | session boundary, transport adapter, command ack/reject, reconnect | gateway/session modules |
| security-ops-agent | `work/2026-06-20-security-ops` | rate limits, non-leaky errors, admin boundary, health/logs/metrics | security and ops modules |
| qa-agent | `work/2026-06-20-qa` | unit, integration, state-machine, replay, security, fixture validation tests | test modules and QA result docs |
| evaluation-agent | `work/2026-06-20-evaluation` | review diffs against plan and architecture | evaluation result docs |

Each work agent must assume other agents may be editing adjacent areas. No agent may revert user or other-agent changes. Only the commit agent may commit to `develop`.

## Stage 0: Repository And Toolchain Baseline

Owner: commit-agent, then domain-agent

Dependencies: none

Tasks:

1. Confirm actual Git root and active branch.
2. If a Git repository is available, confirm or switch to `develop`.
3. Inspect pending changes before any product-code work.
4. Choose server implementation stack and package/test tooling.
5. Add canonical install, build, test, and run commands to project documentation when source code is introduced.

Deliverables:

- repository status note
- toolchain decision
- documented development commands

Risks:

- current checkout did not expose a Git repository from `D:\Works\lucreative_cardgame_server`
- no test/build toolchain exists yet

## Stage 1: Protocol And Fixture Foundation

Owners: protocol-schema-agent, fixture-agent

Dependencies: Stage 0 toolchain decision

Tasks:

1. Define versioned protocol schema boundary from `shared/protocol/README.md`.
2. Model command envelopes with `commandId`, `clientSeq`, session context, target id, type, and payload.
3. Model event envelopes with sequence, causation command, timestamp, actor, public payload, private receiver payloads, and replay metadata.
4. Model snapshot, projection delta, reconnect, resume, and error response payloads.
5. Lock command, event, and error naming governance.
6. Define schemas for rulesets, classes, cards, statuses, phases, zones, effect primitives, target rules, display keys, and protocol versions.

Deliverables:

- protocol schema draft or placeholder package
- fixture schema draft
- naming governance notes
- version compatibility notes

Validation:

- every command, event, and error name maps to `shared/protocol/README.md`
- server-only operations are not exposed as client commands

Risks:

- protocol drift while schema generation is not yet available
- server-only operations accidentally becoming public API

## Stage 2: MVP Ruleset And Data Fixtures

Owners: fixture-agent, qa-agent

Dependencies: Stage 1

Tasks:

1. Create MVP ruleset fixture for private 2v2 matches.
2. Include player/team counts, phase flow, timers, initiative policy, timeout policy, hand cleanup, recovery/defeat flags, and reserve/storage settings.
3. Encode mana schedule as data: `2, 3, 4, 5, 7, 10`.
4. Create minimal class, card, and status fixtures.
5. Represent card phase markers: `L-n`, `2`, and `2-special`.
6. Map card behavior to structured effect primitives.
7. Add unresolved rule flags for initiative, exhaustion/health, reserve/storage, class selection, failed special cards, and invalid target handling.

Deliverables:

- versioned MVP ruleset fixture
- minimal class/card/status fixture set
- unresolved rule registry

Validation:

- fixture validation catches missing classes, cards, statuses, zones, and unsupported primitives
- unresolved rules are fixture fields, not hard-coded branches

Risks:

- original card text may not map cleanly to MVP primitives
- ambiguous rules may block complete gameplay coverage

## Stage 3: Core Domain Model And Reducer Boundary

Owner: domain-agent

Dependencies: Stages 1 and 2

Tasks:

1. Implement domain types for `User`, `Room`, `Seat`, `Match`, `Ruleset`, `ClassDefinition`, `CardDefinition`, `CardInstance`, `PlayerState`, `TeamState`, `GameState`, `Command`, and `GameEvent`.
2. Define stable id types for rooms, matches, players, teams, classes, cards, statuses, zones, commands, and events.
3. Define deterministic random policy: seed capture, random-call ordering, shuffle/draw metadata, and active-match seed hiding.
4. Define pure reducer boundary: validated command plus current state produces events and next pending action.

Deliverables:

- domain type modules
- reducer interface
- deterministic random interface

Validation:

- domain unit tests compile and cover id/version shape
- reducer has no transport or persistence dependency

Risks:

- leaking gateway or database concerns into pure domain types
- insufficient random metadata for replay

## Stage 4: Room Service

Owner: room-agent

Dependencies: Stage 3

Tasks:

1. Implement room creation with room id, invite code, seats, host permission, and `RoomCreated`.
2. Implement join and leave validation for session, room existence, capacity, duplicate joins, invite code, and seat availability.
3. Implement server-side seat assignment through `AssignSeatToPlayer`, emitting `SeatAssigned`.
4. Implement `ChooseTeam`, `SetReady`, and `SelectCharacter`.
5. Implement class-selection start, pick order, duplicate policy, pick count, timeout/default behavior, and match-start eligibility.

Deliverables:

- room service module
- room command validation tests
- room event emission tests

Validation:

- invalid room commands map to canonical error codes
- seat assignment is not exposed as a client command

Risks:

- class-selection policy remains unresolved
- host/moderator permission rules may need later tightening

## Stage 5: Match Lifecycle And State Machine

Owners: match-agent, qa-agent

Dependencies: Stages 3 and 4

Tasks:

1. Freeze participants, teams, selected classes, ruleset version, card definition version, initial seed metadata, decks, and zones at match start.
2. Implement preparation phase: round start, delayed effects, mana grant, draw, reserve/storage hooks, and transition to Rook.
3. Implement Rook phase: simultaneous hidden submission, timeout handling, simultaneous reveal, non-Rook return policy, `L-n` ascending resolution, and transition to phase 2.
4. Implement phase 2: acting-team and defending-team action order, acting player selection, normal `2` card use, `2-special` reaction windows, cancel/block precedence, and progression to cleanup.
5. Implement cleanup: end-of-round effects, hand limit, mana cleanup, exhaustion/recovery/victory checks, initiative update, next round, or match end.
6. Reject commands that do not match current phase, actor, pending action, target, sequence, or reaction window.

Deliverables:

- match lifecycle reducer
- phase handlers
- state-machine tests

Validation:

- scripted phase transition tests
- simultaneous Rook reveal order tests
- timeout branch tests with fixed clock

Risks:

- initiative and recovery rules are unresolved
- simultaneous action behavior can become nondeterministic without strict ordering

## Stage 6: Card Effect Engine

Owner: effects-agent

Dependencies: Stages 2 and 5

Tasks:

1. Implement MVP primitives: `DealDamage`, `ApplyStatus`, `CancelCard`, `MoveCard`, `Draw`, `GainMana`, `Discard`, `Reveal`, `Shuffle`, `OpenReactionWindow`, and `ModifyCost`.
2. Validate declarations for phase, actor, ownership, zone, visibility, status restrictions, timing, targets, and structured conditions.
3. Implement cost payment.
4. Implement reaction window opening and response eligibility.
5. Resolve cancel/block effects before original effects.
6. Apply primitives in deterministic order.
7. Move cards according to definition and ruleset.
8. Handle target invalidation by fixture-selected policy.

Deliverables:

- card effect engine
- primitive unit tests
- reaction/cancel/block tests

Validation:

- invalid declarations do not mutate state
- target validation runs at declaration and resolution
- movement policy is fixture-driven

Risks:

- condition text may require additional structured rule language
- failed conditional `2-special` behavior is unresolved

## Stage 7: Projection And Hidden-Information Boundary

Owner: projection-agent

Dependencies: Stages 3, 5, and 6

Tasks:

1. Implement receiver-specific snapshots.
2. Implement receiver-specific event deltas.
3. Mask opponent hands, deck order, unrevealed submissions, hidden reserve/storage cards, future random outcomes, and active match seeds.
4. Deliver private event payloads only to authorized receivers.
5. Include current phase, timers, public board state, receiver private zones, visible statuses, legal command hints if available, and latest acknowledged sequence.

Deliverables:

- projection service
- snapshot projection tests
- event delta projection tests

Validation:

- hidden information never appears in unauthorized projections
- same event can produce different receiver payloads

Risks:

- private payloads can leak through reconnect replay
- error responses can leak hidden state if too specific

## Stage 8: Persistence, Event Log, And Replay

Owner: persistence-agent

Dependencies: Stages 5 and 7

Tasks:

1. Implement append-only event log model.
2. Persist room metadata, participant/seat mapping, match metadata, frozen fixture versions, command idempotency records, periodic snapshots, completed summaries, and replay metadata.
3. Keep snapshots as recovery optimization, not audit source.
4. Implement replay from event log plus frozen fixtures and recorded random metadata.
5. Compare replayed state with live state or snapshots.

Deliverables:

- persistence interface
- event log schema
- replay tool or test helper
- replay tests

Validation:

- replay reproduces final state from fixed fixtures
- fixture version changes do not affect completed match logs

Risks:

- missing random-call ordering prevents reproducible replay
- snapshots may accidentally become the authoritative audit source

## Stage 9: Gateway, Session, And Network Boundary

Owner: gateway-agent

Dependencies: Stages 4, 5, 7, and 8

Tasks:

1. Implement transport-independent command handling.
2. Validate session, room, match, seat, command envelope, and rate limits before application services.
3. Return accepted, rejected, duplicate, rate-limited, and resync-required acknowledgements.
4. Emit ordered projection events or deltas.
5. Implement `RequestSnapshot` and `ResumeEventStream`.
6. Detect sequence gaps and issue receiver-specific resync snapshots.
7. Ensure server clocks and timers are authoritative.

Deliverables:

- gateway/session boundary
- command acknowledgement types
- reconnect/resume implementation

Validation:

- duplicate `commandId` does not reapply effects
- stale or unauthorized commands map to canonical error codes

Risks:

- trusting client clocks or client sequence too much
- accepting client-authored game results

## Stage 10: Security And Operations

Owner: security-ops-agent

Dependencies: Stages 7 and 9

Tasks:

1. Enforce command authorization by session, seat, room, match, phase, actor, card ownership, visibility, zone, cost, condition, target, status, pending action, and sequence.
2. Add rate limits for connection, room, and match commands.
3. Map public errors to canonical non-leaky codes.
4. Separate admin/debug APIs from player APIs.
5. Add health checks, structured logs, metrics, replay/debug tooling, and audit inspection.

Deliverables:

- security policy implementation
- non-leaky error mapper
- health/log/metric endpoints or hooks
- admin/debug boundary notes

Validation:

- hidden-information failures do not reveal private details
- admin views require explicit permission

Risks:

- debug tools can expose hidden active match data
- specific rejection messages can leak opponent choices

## Stage 11: QA, Evaluation, And Integration

Owners: qa-agent, evaluation-agent, commit-agent

Dependencies: All implementation stages

Tasks:

1. Add unit tests for fixture loading, command validation, costs, targets, statuses, primitives, movement, reaction windows, and projection masking.
2. Add state-machine tests for preparation, Rook, phase 2, cleanup, victory checks, timeouts, and multi-round flow.
3. Add integration tests for scripted 2v2 command sequences with fixed seeds.
4. Add security tests for hidden zones, seeds, private payloads, and non-leaky errors.
5. Add replay tests against frozen fixtures.
6. Add fixture compatibility tests for each supported ruleset/card version.
7. Run build, test, lint, fixture validation, replay, and representative scenario checks once commands exist.
8. Evaluation agent reviews diffs against this plan, `server/ARCHITECTURE.md`, `shared/README.md`, and `shared/protocol/README.md`.
9. Commit agent integrates only approved changes into `develop`.

Deliverables:

- QA result document
- evaluation result document
- final integration summary

Validation:

- every implemented stage has targeted tests
- hidden-information boundaries are explicitly tested
- replay and fixture validation are CI candidates

Risks:

- early CI may only have placeholder commands until toolchain exists
- ignored coordination docs can be lost if final summaries are not preserved elsewhere

## Critical Path

1. Stage 0: repository and toolchain baseline
2. Stage 1: protocol and fixture schemas
3. Stage 2: MVP fixtures
4. Stage 3: domain model and reducer boundary
5. Stage 4: room service
6. Stage 5: match state machine
7. Stage 6: card effect engine
8. Stage 7: projection masking
9. Stage 8: persistence and replay
10. Stage 9: gateway/session boundary
11. Stage 10: security and operations
12. Stage 11: QA, evaluation, and commit integration

## Parallelization Plan

Can run in parallel after Stage 1:

- fixture-agent creates MVP data while domain-agent defines domain types against schema.
- qa-agent starts fixture and protocol validation tests from schema.

Can run in parallel after Stage 3:

- room-agent implements room flow.
- match-agent prepares match initialization interfaces.
- qa-agent builds scripted test fixture catalog.

Can run in parallel after Stage 5:

- effects-agent implements primitives.
- projection-agent prepares snapshot and delta masking against current state shape.
- persistence-agent drafts event log schema.

Can run in parallel after Stage 7:

- gateway-agent implements command transport boundary.
- security-ops-agent implements non-leaky error and rate-limit policy.
- qa-agent implements projection/security/replay tests.

## Required Result Documents

Each subagent must write a result document under `docs/coordination/2026-06-20/`:

- `work-agent-protocol-schema.md`
- `work-agent-fixtures.md`
- `work-agent-domain.md`
- `work-agent-room.md`
- `work-agent-match-state.md`
- `work-agent-effects.md`
- `work-agent-projection.md`
- `work-agent-persistence.md`
- `work-agent-gateway.md`
- `work-agent-security-ops.md`
- `qa-agent-server.md`
- `evaluation-agent-server.md`

Each result document must include:

- role
- branch
- changed files
- implementation summary
- commands run
- validation result
- unverified items
- remaining risks
- commit status

## Initial Next Actions

1. Resolve Git root/branch visibility before implementation work.
2. Select the server implementation stack and test tooling.
3. Start Stage 1 with protocol schema and fixture schema agents.
4. Keep unresolved game rules in fixtures and document them as explicit flags.
5. Do not start gateway or persistence work until the reducer, event envelope, projection shape, and idempotency model are stable.
