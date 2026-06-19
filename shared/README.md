# Shared Resources And Contracts

This directory summarizes the resources and contracts that must stay aligned
between the Lucreative server and client projects. It is intentionally small
until generated schemas, fixtures, or shared packages are introduced.

## First Protocol Deliverable

The canonical location for the first shared protocol deliverable is
`shared/protocol/README.md`. Until generated schemas exist, that file is the
source of truth for command names, event names, envelope expectations, and
server/client naming alignment.

## Canonical Inputs

All paths in this section are relative to the repository root before project
split. After project split, copy these inputs into each project that needs them
rather than treating the paths as valid inside every separated project.

- `루크_게임_시스템_정리.md`: shared rule source and terminology reference.
- `1.pdf` and `2.pdf`: reference PDFs for rule clarification.
- `로고/`: source artwork used by the client and referenced by stable asset keys.
- `server/ARCHITECTURE.md`: server-authoritative behavior and validation rules.
- `client/ARCHITECTURE.md`: receiver-visible UI behavior and rendering rules.

`루크_게임_시스템_정리.md` is a root-level repository file and should be copied
into both separated projects when they need rule or terminology context. `로고/`
is a root-level repository directory and should be copied into the separated
client project; server projects only need it if asset validation tooling reads
raw image files.

## Shared Contract Areas

- Protocol: command envelopes, event envelopes, snapshots, sequence handling,
  reconnect messages, receiver-specific payloads, and compatibility versioning.
- Ruleset: phase names, timing states, mana schedule, initiative policy, class
  selection policy, card zone names, status keys, timeout defaults, and unresolved
  rule flags.
- Identifiers: stable ids for room, match, player, team, class, card definition,
  card instance, status, zone, phase, command, and event.
- Terminology: internal stable keys, Korean display names, aliases for evolving
  terms, and localized error-code text.
- Fixtures: shared example rooms, snapshots, events, hidden-information cases,
  card definitions, class selections, reaction windows, reconnect states, and
  multi-round simulations.
- Asset metadata: artwork keys, card frame fields, role/class display metadata,
  and fallbacks for missing assets.

## Canonical Command And Event Names

The server and client architecture documents must reference the same protocol
names. The current canonical list is maintained in
`shared/protocol/README.md`.

Client commands are player or room intent sent to the server. `AssignSeat` is
not a client command in the current contract; seat placement is a server-side
operation that emits `SeatAssigned`.

## Boundary Rules

- Server owns rule authority, hidden state, random results, timers, validation,
  card effects, victory/defeat, and audit logs.
- Client owns display, input composition, local selection state, animation,
  accessibility, localization, and rendering of server-approved view models.
- Shared contracts should be generated from one schema when implementation
  begins. If generation is not available, both projects must review manual type
  changes together.
- The client may use shared ruleset and card metadata for labels and affordances,
  but server validation remains authoritative.
