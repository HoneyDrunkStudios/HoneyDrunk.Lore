# Realtime Game Network Protocol Design

## Decision-useful summary
The RuneScape 2004 networking teardown is a compact case study in bandwidth-constrained realtime multiplayer design. The durable lesson is not "always bit-pack everything"; it is that tightly co-designed client/server systems can send very little when both sides share pathfinding rules, default states, visible ranges, and update schemas. For HoneyDrunk, this is useful when evaluating realtime games, spectator systems, or agent simulations where independent deployability is less important than latency, bandwidth, and deterministic shared state. [source: raw/2026-05-30-web-jkm-dev-how-2004-runescape-fit-a-multiplayer-rpg-into-56k-dial-up.md]

## Claims
- 2004 RuneScape fit browser-based 3D multiplayer over dial-up by treating the client and server as two halves of one tightly co-designed application, using a single TCP connection, a roughly 600 ms server tick, compact opcodes, and update packets built around deltas rather than self-describing messages. confidence: 1 reverse-engineering source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-jkm-dev-how-2004-runescape-fit-a-multiplayer-rpg-into-56k-dial-up.md]
- The walk request example sends the absolute first waypoint, waypoint deltas, and a movement-mode byte; straight paths omit intermediate tiles because client and server share collision/pathfinding assumptions and the server validates the path. confidence: 1 source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-jkm-dev-how-2004-runescape-fit-a-multiplayer-rpg-into-56k-dial-up.md]
- Player update packets make "no change" extremely cheap: tracked players commonly cost one bit per tick unless they moved or need detail updates, while newly visible players are encoded relative to the local player rather than as global coordinates. confidence: 1 source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-jkm-dev-how-2004-runescape-fit-a-multiplayer-rpg-into-56k-dial-up.md]
- RuneScape used bit packing where the savings repeated across many players/cycles, but retained byte-aligned detail blobs for less frequent richer updates because cached byte buffers are cheaper to splice for many observers. confidence: 1 source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-jkm-dev-how-2004-runescape-fit-a-multiplayer-rpg-into-56k-dial-up.md]
- The source argues verbose, self-describing web protocols are not "worse"; they buy independent deployability, readable debugging, and multi-client evolution. Tight bit-packed protocols are appropriate when both ends ship together and bytes are the binding constraint. confidence: 1 source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-jkm-dev-how-2004-runescape-fit-a-multiplayer-rpg-into-56k-dial-up.md]

## Typed entities
- game: RuneScape 2 / 2004 RuneScape
- company: Jagex
- protocol concept: bit-packed player update packet
- protocol concept: opcode
- protocol concept: relative coordinate encoding
- protocol concept: delta update
- protocol concept: fixed-length packet body
- protocol concept: variable-length packet body
- cryptographic component: ISAAC stream cipher for opcodes
- runtime constraint: 56k dial-up
- runtime constraint: Java applet sandbox
- runtime constraint: single TCP connection
- timing model: roughly 600 ms server cycle
- community/project: RuneScape Archive Project

## Explicit relationships
- RuneScape client and server use shared collision/pathfinding rules to reduce transmitted path data.
- Delta updates depend-on the client retaining a local mirror of visible players.
- Relative coordinates supersede absolute world coordinates when only local visibility matters.
- Bit packing depends-on high-frequency small fields; byte-aligned cached blobs supersede bit packing when reusable detail payloads dominate server assembly cost.
- Tight protocol co-design contradicts independent client/server deployability, but improves bandwidth efficiency under hard network limits.
- [[gamedev-production-and-community-signals]] uses this case study as production architecture signal for realtime game constraints.

## HoneyDrunk implications
- For any HoneyDrunk realtime multiplayer prototype, decide early whether client/server are tightly versioned together or independently deployed; that choice should drive protocol shape.
- Use shared simulation knowledge deliberately: defaults, visible ranges, and fixed schemas can reduce bandwidth, but only when versioning and anti-cheat needs are understood.
- Benchmark protocol choices against actual target constraints instead of defaulting to JSON/HTTP or premature bit packing.

## Confidence and quality notes
- Quality posture: useful reverse-engineering case study, not official Jagex documentation. Treat exact implementation details as historical analysis; treat the design principles as decision-useful.
- Privacy filter: no private data copied.

## 2026-06-03 compile additions

### Claims
- Turnkit's hybrid turn-based multiplayer article argues that a specialized turn-based server can own generic authority concerns such as turn enforcement, hidden-data filtering, reconnects, and event delivery while clients retain game-specific rule code. confidence: 1 self-authored product/source article, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-dev-to-kill-the-double-coding-tax-a-hybrid-approach-to-authoritative-m.md]
- The same source proposes client voting consensus for complex rules: clients validate moves in the background and the server accepts moves when enough clients agree; the source acknowledges collusion and 1v1 grief/fail-vote risks. confidence: 1 self-authored source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-dev-to-kill-the-double-coding-tax-a-hybrid-approach-to-authoritative-m.md]

### Typed entities
- product/service: Turnkit
- concept: hybrid authoritative turn-based server
- concept: turn enforcement
- concept: hidden-data filtering
- concept: client voting consensus
- threat: client collusion
- threat: grief/fail vote in 1v1 matches

### Explicit relationships
- Turn-based server authority can separate generic multiplayer rules from game-specific client rules.
- Hidden-data filtering depends-on server-side visibility rules rather than trusting clients to hide cards/hands locally.
- Client voting consensus contradicts strict server authority and depends-on social/reputation/anti-collusion controls.

### HoneyDrunk implications
- For turn-based prototypes, decide whether generic server authority plus client-side rule validation is acceptable before building duplicated client/server rules.
- Do not use client voting consensus for high-stakes competitive or economy-bearing matches without collusion controls, replay evidence, and dispute handling.

### Quality notes
- The source is self-authored by a product builder and should be treated as architecture scouting, not neutral security validation.

## Related distributed-systems note

- [[distributed-systems-patterns]] covers gossip protocol as a broader cluster-membership/failure-detection/dissemination pattern. Gossip may inform multiplayer presence or server-health designs, but it does not supersede game-specific authority, anti-cheat, or latency constraints. confidence: 1 source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-high-scalability-gossip-protocol-explained-high-scalability.md]

## 2026-09-15: Matchmaking races and stale state queues

### Typed entities

concept: concurrent matchmaking; library: WebRTC; concept: send backlog; concept: diagnostic read budget.

### Claims and evidence

- A browser-game developer reports that entry-only matchmaking gave simultaneous entrants bots. Poll-time rechecks, deterministic claim ordering, and delayed bot fallback improved matching in that project; the account does not prove atomicity under all interleavings. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-dev-to-gamedev-two-friends-pressed-play-at-the-same-time-and-both-got-.md)
- The same project accumulated stale position updates even on an unordered WebRTC channel without retransmission. Checking buffered output and skipping stale frames reduced bursts; bounded diagnostic queries and tracking rows read reduced database-budget disruption. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-dev-to-gamedev-two-friends-pressed-play-at-the-same-time-and-both-got-.md)

### Explicit relationships

Fresh realtime state depends-on bounded send queues. Matchmaking correctness depends-on atomic claims, while diagnostics uses the same finite database budget as player traffic.

### Decision and quality notes

Single-project experience, not a reusable concurrency proof. Validate simultaneous joins and claim races; dropping obsolete positions does not justify dropping reliable gameplay events. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which multiplayer tests cover simultaneous joins, atomic match claims, bot fallback timing, stale-position buffering, and diagnostic read budgets? See [[indexes/gaps]].

## 2026-09-18: Server replay and time-aware leaderboard records

### Typed entities

project: Astro; project: Cloudflare Workers; project: D1; library: Preact; concept: deterministic replay; concept: daily personal best.

### Claims and evidence

- A browser-game developer describes signed draft choices, server replay of ordered actions, rejection of illegal moves, server-calculated scores, and signed results. Matching rules, rosters, ordering, seeds, and random-number consumption are part of the replay contract; valid play does not establish human participation. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-browser-game-verifiable-leaderboards.md)
- The account separates daily bests from lifetime records and notes that discarded historical runs cannot be recovered during migration. Fetching deployed share images exposed a runtime dependency failure that a successful build had missed. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-browser-game-verifiable-leaderboards.md)

### Explicit relationships

Server-owned scoring uses deterministic replay; backward interpretation depends-on versioned rules and data. Daily ranking depends-on time-scoped records. This is a different authority model from the earlier client-voting case study, not evidence that either project changed its implementation.

### Decision and quality notes

Single-project experience. Replay legality does not establish bot resistance; migration and deployed-artifact checks require local cases. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which leaderboard tests cover versioned replay, invalid actions, bot limits, daily versus lifetime records, migration loss, and deployed share-image rendering? See [[indexes/gaps]].


## 2026-10-03: Turn-based clients separate board geometry and speculative presentation

### Typed entities

concept: normalized board coordinates; concept: client sequence; concept: authoritative reconciliation; concept: cached canvas.

### Claims and evidence

The authored client guide proposes cached static-board rendering with a dynamic overlay, a common normalized coordinate system for hit tests, enlarged touch/snap tolerance, and visual lift during dragging. Immutable move intents carry client sequence identifiers; speculative local feedback is confirmed or rolled back against authoritative server state. Audio buffers and throttling keep effects out of the render-critical path. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-building-low-latency-turn-based-game-clients-canvas-rendering-coordina.md)

### Explicit relationships

Input geometry uses normalized coordinates; speculative presentation depends-on authoritative reconciliation. See [[distributed-systems-patterns]].

### Decision and quality notes

Community design guide, not measured target-client performance. Canvas superiority, constant-time lookup, and frame-time examples depend on implementation; duplicate/out-of-order acknowledgements and reconnect semantics need additional protocol tests. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Do HoneyDrunk board clients handle touch transforms, rejected moves, duplicate/stale acknowledgements, reconnects, and target-device frame budgets? See [[indexes/gaps]].


## 2026-10-17: Shared-screen games separate authoritative state from role projections

### Typed entities

project: Nocturne au musee; project: Supabase; library: Next.js; library: Three.js; concept: optimistic concurrency; concept: idempotent action; concept: role projection.

### Claims and evidence

- The browser-game author describes server-side action application with a conditional versioned SQL save; conflicting writes reload state and replay the action. Only a public projection is broadcast on a private listen-only channel; player-specific documents are returned through an identity-checked route. Duplicate gestures carry IDs that the server counts once. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-an-escape-game-on-the-tv-played-with-phones-keeping-5-screens-in-sync.md)
- Playback is represented by start time, offset, pause state, and rate, with server time used to compute position after reload. The author describes purchase-checked video access followed by temporary signed-URL redirects, and Three.js rooms loaded on entry. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-an-escape-game-on-the-tv-played-with-phones-keeping-5-screens-in-sync.md)

### Explicit relationships

Client rendering uses projected authoritative state; action replay depends-on concurrency and deduplication rules; private information depends-on route and channel authorization. See [[distributed-systems-patterns]].

### Decision and quality notes

Self-reported architecture, not a security or synchronization audit. A redirect exposes its signed destination to the recipient; it does not hide a bearer URL. Clock estimation, lost broadcasts, reconnects, replay side effects, authorization expiry, and signed-link reuse remain unverified. Feed category says Unity, but the captured implementation is browser/Three.js. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which shared-screen game tests cover conflicting actions, duplicate IDs, lost broadcasts, clock drift, role isolation, and signed-video access expiry? See [[indexes/gaps]].


## 2026-11-01: Rollback snapshot completeness is a testable simulation invariant

### Typed entities

project: Mushroom Wars 2; concept: CopyFrom; concept: snapshot completeness; concept: confirmed-state hash; concept: value-type state. file: raw/2026-10-31-rss-one-forgotten-field-out-of-a-hundred-hunting-a-desync-in-mushroom-wars.md.

### Claims and evidence

- The developer attributes a desync to a new unit field omitted from handwritten CopyFrom: discarded predicted state survived restoration. Client-state hash mismatch rates exposed the regression when manual gameplay could not reliably reproduce its timing. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-one-forgotten-field-out-of-a-hundred-hunting-a-desync-in-mushroom-wars.md)
- The reported repair combines randomized copy-equality tests, including private base-class fields and nested reference data, with moving blittable fields into a value-type struct copied by assignment. Remaining reference fields still need explicit deep-copy coverage. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-one-forgotten-field-out-of-a-hundred-hunting-a-desync-in-mushroom-wars.md)

### Explicit relationships

Incomplete snapshots caused divergent simulation; full value-state copying fixed one omission path; regression detection uses hashes and copy invariants. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Same developer and incident as the later rollback overview, not independent confirmation. The printed reflection sketch lacks the stated base-class traversal and helper implementations; it is not a drop-in complete test. Struct assignment is shallow for references. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which snapshot tests cover private inherited fields, nested references, aliasing, restored RNG state, newly added fields, and replay hashes after every rollback? See [[indexes/gaps]].


## 2026-11-01: Cross-platform rollback needs reproducible state and bounded history

### Typed entities

project: Mushroom Wars 2; concept: lockstep; concept: rollback history; concept: canonical input order; concept: deterministic math; concept: dispute replay. file: raw/2026-11-01-rss-ten-years-of-rollback-netcode-in-a-cross-platform-rts-without-fixed-po.md.

### Claims and evidence

- The developer describes fixed-tick client simulation with input relay, periodic snapshots, and replay for late inputs. Canonical player/sequence ordering, rollback-owned randomness, stable iteration, and complete snapshots are necessary; platform physics/time and randomized hashes can introduce divergence. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-ten-years-of-rollback-netcode-in-a-cross-platform-rts-without-fixed-po.md)
- The account reports plain-float cross-platform deployment under constrained compilers/math, but also hardware divergence and fast-math/Burst caveats. It proposes quantity-specific integer units as another option; neither floats nor integers establish whole-system determinism by themselves. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-ten-years-of-rollback-netcode-in-a-cross-platform-rts-without-fixed-po.md)
- Confirmed-tick state hashes detect divergence; a headless replay can arbitrate two-client disputes. The repeated omitted-field incident is the same evidence as the October 31 copy article, not independent confirmation; one-tick rollback self-checking is suggested continuous validation. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-ten-years-of-rollback-netcode-in-a-cross-platform-rts-without-fixed-po.md)

### Explicit relationships

Rollback correctness depends-on complete state, stable input ordering, bounded history, and repeatable numeric behavior; confirmed replay uses independent authority for disputes.

### Decision and quality notes

Single developer retrospective. The sample silently drops too-old input and leaves initialization/missing snapshots, duplicate commands, trust, bounded storage, and resimulation budget incomplete. Do not promote its cost numbers or raw-byte hashing as universal: padding, layout, endianness, floats, and schema need canonicalization. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which cross-device replay tests cover input deduplication, same-tick order, old-input recovery, snapshot boundaries, canonical hashes/RNG, arithmetic bounds, and bounded catch-up cost? See [[indexes/gaps]].


## 2026-11-14: Reconnect event logs still require deterministic state and authority

### Typed entities

project: Cannon King: Wind Tank Battle; concept: per-match sequence; concept: acknowledged replay; concept: idempotent input; decision: reconnect validation.
file: raw/2026-11-14-rss-i-built-a-worms-like-mobile-game-alone-48-tanks-destructible-terrain-a.md.

### Claims and evidence

- The developer describes an ordered per-match event log with shot sequence numbers, duplicate-safe application and replay after the last acknowledged sequence. Inputs plus a seed are said to drive deterministic simulation; replay reuse is a design claim, not independently observed cross-device behavior. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-i-built-a-worms-like-mobile-game-alone-48-tanks-destructible-terrain-a.md)

### Explicit relationships

Reconnect uses ordered acknowledged events; correctness depends-on complete deterministic state, duplicate handling and input authority. See [[gamedev-production-and-community-signals]] and the existing rollback/snapshot evidence on this page.

### Decision and quality notes

No implementation or failure trace is supplied. A log alone does not define authoritative ordering, concurrent turn admission, snapshot/version restoration, timeouts or cheating resistance. Existing cross-device replay gaps apply; this account adds no independent validation of another game's netcode. Source-specific claims remain provisional; recaptures and derived queries add no independent support.


## 2026-11-15: Deterministic battle replay requires authoritative inputs and reward settlement

### Typed entities

project: Seraph Legion; library: TypeScript game-core; concept: seeded simulation; concept: authoritative reward ledger. file: raw/2026-11-15-rss-how-we-made-battles-deterministic-and-server-verified-in-a-telegram-mi.md.

### Claims and evidence

- The developer describes a pure TypeScript simulator shared by client and server, with a battle-start seed, teams and data tables determining the turn log. The server replays battle/finish reports and computes ledger rewards. A prototype migration importer accepting clamped client progress was reportedly exploited; the account says it was sealed by default and supplemented with anomaly review. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-how-we-made-battles-deterministic-and-server-verified-in-a-telegram-mi.md)

### Explicit relationships

Server settlement uses deterministic replay and depends-on server-owned battle inputs and versioned rules. See [[procedural-world-persistence]] and [[distributed-systems-patterns]].

### Decision and quality notes

Preserved source assertion: replay verification defeats result forgery completely at almost no cost. superseded-by: [[realtime-game-network-protocol-design#2026-11-15: Deterministic battle replay requires authoritative inputs and reward settlement]], 2026-11-15T09:12:44-05:00; reasoning: replay only checks supplied simulation inputs, while the same account documents a separate reward-writing bypass. Treat replay as one control, with authorization, expiry, duplicate settlement and ledger integrity still unproved. Shared-IP signals alone do not establish abuse; do not copy player identifiers. Open question: Which adversarial battle suite verifies immutable server-owned seeds/teams/rules, replay cost, expiration, concurrent finish calls, duplicate-safe rewards and migration-route authorization? See [[indexes/gaps]].


## 2026-11-28: Server-owned snake ticks still need immutable collision evaluation

### Typed entities

project: Snake Duel; library: Socket.IO; concept: authoritative tick; concept: pending direction; concept: collision snapshot; concept: volatile full-state delivery; file: raw/2026-11-28-rss-two-snakes-one-clock-the-tick-loop-behind-my-real-time-snake-duel.md.

### Claims and evidence

- The developer describes server-owned ticks using self-rescheduling timeouts, a single pending input direction checked against the last committed direction, wrapping coordinates and volatile full-state snapshots. Clients render received state; this trades latency and dropped intermediate frames for server-owned movement. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-two-snakes-one-clock-the-tick-loop-behind-my-real-time-snake-duel.md)
- Static-review inference: the displayed body loop mutates alive flags while later checks skip already-dead opponents. In a head-swap case not caught by the same-destination precheck, snake 0 can die on snake 1's current head, after which snake 1 skips snake 0's body and survives. This contradicts the claimed mutual, order-independent collision resolution. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-two-snakes-one-clock-the-tick-loop-behind-my-real-time-snake-duel.md)
- The source allows following one's own vacating tail but not an opponent's tail, and falls back to board center after bounded random food-placement attempts. It does not prove that fallback is unoccupied; server authority alone also does not validate room admission, input ownership, rate limits or reconnect behavior. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-two-snakes-one-clock-the-tick-loop-behind-my-real-time-snake-duel.md)

### Source interpretation resolution

Preserved source framing (paraphrased): The source says checking both snakes before movement removes processing-order advantage and makes swapping heads mutually fatal.

superseded-by: [reviewed interpretation](#resolution-2026-11-28-snake-collisions); timestamp: 2026-11-28T09:04:27-05:00; reason: The shown loop changes alive during evaluation and skips opponents killed earlier in that same loop; unchanged coordinates alone do not make the read state immutable.

<a id="resolution-2026-11-28-snake-collisions"></a>

Selected interpretation: Retain server authority as an architectural description, but require collision candidates from one immutable tick snapshot and apply outcomes together before asserting symmetry. confidence: 1 source, last-confirmed 2026-11-28 (static/source review, not runtime verification). [captured source](../raw/2026-11-28-rss-two-snakes-one-clock-the-tick-loop-behind-my-real-time-snake-duel.md)

### Explicit relationships

Authoritative ticks use server-owned state; simultaneous collisions depend-on immutable pre-tick occupancy and batched death application. Snapshot delivery depends-on eventual successful receipt. See [[distributed-systems-patterns]].

### Decision and quality notes

Static analysis of an abbreviated devlog excerpt, not the deployed server. No gameplay/security execution. Flagged collision-order and food fallback assumptions; unrestricted anti-cheat wording is not accepted as a security guarantee. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which tick tests verify symmetric head swaps and body deaths, vacating/growing tails, full-board food exhaustion, invalid player input, timer drift and recovery after dropped snapshots? See [[indexes/gaps]].

## Two-character simulation across play modes

The Greak 2 team describes a shared character simulation for solo, local co-op and online play. Online play uses Photon Fusion with state authority on the host, player-specific input authority and client prediction. Interaction state is stored in simulation variables so it can be rolled back. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-designing-greak-2-alliance-of-the-storms-for-solo-local-and-online-co.md)

Entities: Greak 2 and Photon Fusion (projects), state authority and input authority (concepts).

Evidence limit: Developer account for a particular two-character game. Target-device performance and acceptable latency depend on the scene and workload.
