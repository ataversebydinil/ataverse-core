# Service Shards — ATAVERSE / KloksBLOOD Contract

The shared identity contract is `service-shard.v1` in KloksBLOOD. ATAVERSE core consumes this vocabulary but does not reimplement service-owned domain logic.

A shard is the independently addressable composition unit owned by a service. The shared reference is intentionally small and non-secret:

- `service_id`
- `shard_id`
- `kind`

## Canonical meanings

| Service | Shard kind | Identity source | Domain meaning |
| --- | --- | --- | --- |
| Hydra | `Storage` | `HydraShard.shard_id` | Provider-backed storage resource attached to a Head |
| Indra | `Model` | `IndraModelRecord.candidate_key()` | One model, including provider and optional Poseidon instance identity |
| Agora | `Conversation` | `Conversation.id` | One direct or group chat with its own participants, messages and collaboration state |
| Karma | `ComputeSite` | `KarmaComputeShard.shard_ref` | One compute site exposed through a language-capable Karma Server (`karma.server.v2`) |

## Service-specific invariants

### Hydra
Keep the existing Folder -> Head -> Shard model, Main Head authority, sync and integrity policies. The common shard ref is an identity view; it does not replace `HydraShard` or alter Head relationships.

### Indra and Poseidon
A provider is not an Indra shard. A provider can publish many model shards. The shard key includes the host instance when one exists, so the same model hosted on two Poseidon instances is two independently routable model candidates.

Poseidon is an independent model-hosting and inference-serving server. One Poseidon instance can host multiple local models. Indra discovers public Poseidon snapshots, assigns each model a shard identity, scores it with the existing evidence-provenance system and routes through Gravity. Poseidon does not depend on Indra and does not own model selection policy.

### Agora
Both Direct and Group conversations are Agora conversation shards. `ConversationKind` is domain metadata, not a separate shard class. Message, membership, plans, boards, polls, approvals, retention and authorization remain owned by the conversation and Agora service.

### Karma & Acorn (`karma.server.v2`)
A compute-site shard identifies a site such as one Linux host, one Mac host, one Daytona sandbox pool, one GitHub CI runner pool, or one Cloudflare deployment. It may expose more than one existing Karma resource candidate.

- **Language/environment capability is primary**: `KarmaServerDescriptor` advertises `supported_languages` (`javascript`, `python`, `blood`, `typescript`, etc.) with canonical normalization (`js`/`node`/`acorn` -> `javascript`, `py`/`python3` -> `python`). `KarmaSiteRegistry` filters candidates by language compatibility **before** Gravity scores them; both Karma Client and Karma Server reject unsupported runtimes.
- **Acorn JavaScript Engine**: `kloks_blood.acorn` is a first-class pure-Blood service in `KloksBLOOD` plugged into Karma Server via `KarmaLanguageEngine` (`AcornLanguageEngine` + `LanguageEngineServerHandler`). Additional language engines plug into the same trait.
- Karma Server is the site-facing service boundary; Karma Client submits requests to a selected server.
- Karma Worker remains the execution process with existing concurrency, capability and lease semantics. A worker is not a server.
- One ATAX Remote installation may host both Karma Client and Karma Server. Its client can consume its local server or another peer's server; its server may accept requests from other clients.
- Gravity selects the site and exact candidate from the language-eligible set. The selected candidate is forwarded to the server unchanged; do not rerun placement silently on the server.
- Pandora remains the scoped credential authority. Workload requests carry references, not provider secrets.
- Mycelium Omega and Krnl provide peer addressing and transport. Do not create a parallel P2P or HTTP transport stack.
- Server capacity advertised in a shard snapshot is advisory; execution admission needs an atomic capacity reservation.

## Techne Decomposed Workflow Orchestration (`techne.klev.beta.karma.v1`)

Techne replicates the ATAX MCP server decomposition/dispatch/reassembly pipeline strictly by composing existing services with zero duplicated infrastructure:

1. **Klev** decomposes a `TechneWorkflowPlan` into ordered chunks (`cleave_symmetric_span`), respecting language boundaries.
2. **Mycelium Beta** acts as the durable ledger/job queue (`enqueue_job`, `claim`, `submit_receipt`, `hub_append_outbox_event`).
3. **Karma Client + Gravity + Karma Server (Acorn / language engines)** claims chunk jobs from Mycelium Beta, applies language-first filtering + Gravity placement, executes on the matching Karma Server, and records durable receipts + `chunk.completed` outbox events.
4. **Techne** reassembles ordered chunk outputs and emits the `workflow.completed` outbox event.

## Other service boundaries

Reuse established ownership rather than inventing universal client/server wrappers:

- Pandora owns account, credential and grant access.
- Provider Services own provider-specific APIs and provider clients.
- Gravity owns placement.
- Mycelium Alpha owns local service discovery/routing; Mycelium Beta owns durable application/worker coordination; Mycelium Omega owns cross-application peer bridging.
- Krnl owns protocol and transport contracts/adapters.
- Acorn owns JavaScript execution; Klev owns workflow decomposition; Ferna and Techne consume Karma execution through Karma Client rather than reaching provider adapters or workers directly.
- Gaia uses either direct storage ports or Hydra-managed storage; it must not duplicate Hydra shard behavior.

The shared identity does not flatten service-specific lifecycle, persistence, authorization, availability, capabilities, or transport.
