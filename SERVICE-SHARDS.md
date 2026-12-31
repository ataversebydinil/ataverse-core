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
| Karma | `ComputeSite` | `KarmaComputeShard.shard_ref` | One compute site exposed through a Karma Server |

## Service-specific invariants

### Hydra
Keep the existing Folder -> Head -> Shard model, Main Head authority, sync and integrity policies. The common shard ref is an identity view; it does not replace `HydraShard` or alter Head relationships.

### Indra and Poseidon
A provider is not an Indra shard. A provider can publish many model shards. The shard key includes the host instance when one exists, so the same model hosted on two Poseidon instances is two independently routable model candidates.

Poseidon is an independent model-hosting and inference-serving server. One Poseidon instance can host multiple local models. Indra discovers public Poseidon snapshots, assigns each model a shard identity, scores it with the existing evidence-provenance system and routes through Gravity. Poseidon does not depend on Indra and does not own model selection policy.

### Agora
Both Direct and Group conversations are Agora conversation shards. `ConversationKind` is domain metadata, not a separate shard class. Message, membership, plans, boards, polls, approvals, retention and authorization remain owned by the conversation and Agora service.

### Karma
A compute-site shard identifies a site such as one Linux host, one Mac host or one Cloudflare deployment. It may expose more than one existing Karma resource candidate.

- Karma Server is the site-facing service boundary.
- Karma Client submits requests to a selected server.
- Karma Worker remains the execution process with existing concurrency, capability and lease semantics. A worker is not a server.
- One ATAX Remote installation may host both Karma Client and Karma Server. Its client can consume its local server or another peer's server; its server may accept requests from other clients.
- Gravity selects the site and exact candidate. The selected candidate is forwarded to the server; do not rerun placement silently on the server.
- Pandora remains the scoped credential authority. Workload requests carry references, not provider secrets.
- Mycelium Omega and Krnl provide peer addressing and transport. Do not create a parallel P2P or HTTP transport stack.
- Server capacity advertised in a shard snapshot is advisory; execution admission needs an atomic capacity reservation.

## Other service boundaries

Reuse established ownership rather than inventing universal client/server wrappers:

- Pandora owns account, credential and grant access.
- Provider Services own provider-specific APIs and provider clients.
- Gravity owns placement.
- Mycelium Alpha owns local service discovery/routing; Mycelium Beta owns durable application/worker coordination; Mycelium Omega owns cross-application peer bridging.
- Krnl owns protocol and transport contracts/adapters.
- Ferna and Techne remain consumers of Karma execution and should integrate through Karma Client rather than reach provider adapters or workers directly.
- Gaia uses either direct storage ports or Hydra-managed storage; it must not duplicate Hydra shard behavior.

The shared identity does not flatten service-specific lifecycle, persistence, authorization, availability, capabilities, or transport.
