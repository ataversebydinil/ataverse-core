# ATAVERSE Core (`ataverse_core`) Architecture

Native **Blood** (`.blood`) backend core for **ATAX 4**, built on the Skipo Blood stack (`GutBLOOD -> KrnlBLOOD -> FrnlBLOOD -> KloksBLOOD -> FloksBLOOD -> SkipoBLOOD`).

## Core Design Principles

1. **Platform-Independent Domain Logic**: Pure Blood modules with explicit side effects (`needs`) and typed error contracts (`fails`).
2. **Explicit Working Brain Isolation**: Every host request carries an explicit `working_brain_id` and `principal_id`; no global active brain fallback is permitted.
3. **Deterministic Service Startup**: Core services initialize in strict dependency order with explicit readiness tracking:
   1. `pandora` (`pandora.v1` — Account Registry, Vault, Scoped Grants)
   2. `mycelium` (Alpha/Beta/Omega — Service Discovery & Coordination)
   3. `hydra` (Folder -> Head -> Shard Storage)
   4. `gaia` (`gaia.v1` — Logical Workspaces & Filesystems)
   5. `acorn` (`acorn.v1` — JavaScript Execution Engine)
   6. `karma` (`karma.v2` — Compute Execution, Client & Server)
   7. `poseidon` (`poseidon.v1` — Independent Local-Model Hosting & Inference Server)
   8. `indra` (`indra.v1` — Model Catalogue, Intelligence Scoring & Inference Routing)
   9. `ferna` (`ferna.v1` — Coding & Development Environments)
   10. `christos` (`christos.v1` — Long-Term & Working Brains, 64D Semantic Space)
   11. `klev` (`klev.v1` — Workflow Decomposition)
   12. `techne` (`techne.v1` — Workflow DAG Engine & Distributed Dispatch)
   13. `agora` (`agora.v1` — Messaging, Plan Mode, Boards, Polls, Approvals)
4. **Stable Host ABI**: Uniform `HostRequest` / `HostResponse` envelope supporting Native, WebAssembly (`wasm32-unknown-unknown`), Cloudflare Workers, Vercel Edge, and ATAX Remote hosts.
5. **KrnlBLOOD Compliance**: Every `.blood` module stays <= 200 lines with zero hidden I/O.

## Workflow-First MCP Boundary

Techne is the single MCP execution surface for Ataverse. MCP clients should express an intention or submit a complete workflow graph to Techne; they should not call Hydra, Ferna, Agora, Indra, or other module capabilities individually and relay every intermediate result through the model context.

- `workflow_dispatch.blood` defines the shared, authenticated workflow-only dispatch boundary. It accepts only the canonical `techne` service key and supported `workflow.*` operations.
- Each host implements `TechneWorkflowDispatcher` and binds it to the shared KloksBLOOD `TechneService`. The host adapter is transport glue; it must not reimplement workflow validation, persistence, execution, or provider routing.
- Core derives the required MCP scope from the canonical workflow operation; hosts cannot downgrade authorization by supplying a weaker scope. Core checks bootstrap readiness, explicit principal/Working Brain context, Google approval grants, and the workflow-only service/operation allowlist before dispatch.
- `workflow.compose_from_intent` is the assisted authoring path. It delegates decisions to Indra, which owns provider selection, Gravity placement, Pandora credentials, and inference. Google Gemini is the initial preferred provider; Poseidon-hosted models remain eligible through Indra as they become available.
- Workflow drafts must be validated by Techne before persistence. Clarification questions and suggested changes are returned to the client; saving or executing side-effecting nodes remains subject to the appropriate explicit approval.
- Ataverse Cloud and every Ataverse Remote host must use this same boundary and shared Techne implementation. Platform-specific hosts must not expose parallel direct-capability MCP tools.
- The separately approved Cloud-to-running-Remote direct MCP connection remains supported as a transport/session capability; it is not a substitute for workflow composition and does not expose arbitrary module capabilities through the Cloud MCP surface.
- Remote-local execution must bind the same Techne workflow engine to an on-device executor and bypass cloud decomposition only. `remote_workflow_executor.blood` defines that adapter contract; the legacy plan-counting helper fails closed until a real adapter is supplied. A host must not report a local workflow as completed merely because its node list was counted.

The existing `AtaverseCoreRuntime.dispatch_mcp_request` is an authorization-envelope operation, not a Techne service dispatcher. New host integrations should use `dispatch_mcp_workflow` with a concrete `TechneWorkflowDispatcher` adapter.

## Service Shards

The shared shard vocabulary is defined in KloksBLOOD's `service-shard.v1` contract. It supplies stable, non-secret identity only; each service retains its own data model and lifecycle:

| Service | Shard | Meaning |
| --- | --- | --- |
| Hydra | Storage shard | One provider-backed storage resource attached to a Head |
| Indra | Model shard | One model, with provider and optional Poseidon instance in its identity |
| Agora | Conversation shard | One direct or group conversation |
| Karma | Compute-site shard | One compute site exposed by a Karma Server |

A provider is not an Indra shard. A Poseidon instance can host multiple Indra model shards. An Agora direct conversation and group conversation are both conversation shards; the conversation kind remains domain metadata. A Karma worker is an execution process inside a Karma Server, not a compute-site shard or a server.

## Karma Client / Server

- A **Karma compute-site shard** identifies a site and references its eligible Karma resource candidates.
- A **Karma Server** is the site-facing execution service for that shard. It advertises health, workload capabilities, transport address, and capacity.
- A **Karma Client** sends work to a selected site's server and consumes execution receipts.
- A single ATAX Remote installation may compose both roles: its local client can use its co-located server, or a peer machine / Cloudflare server. Its server can also accept work from other clients.
- Gravity remains the sole placement authority. The selected site and exact resource candidate must be forwarded to the server; the server must not silently make a second placement decision.
- Existing Karma workers, leases, lifecycle, durable receipts, artifact verification, and Pandora scoped grants remain authoritative. Server capacity snapshots are advisory; admission requires an atomic capacity reservation.
- Mycelium Omega and Krnl supply peer addressing and transport. ATAX Remote is a host/container that composes Karma roles; it is not the Karma Server abstraction.

## Indra / Poseidon Boundary

Poseidon is independently deployable on local computers, GPU hosts, ATAX Remote machines, and private cloud hosts. It hosts and serves local models. Indra discovers Poseidon model snapshots, exposes each model as an Indra model shard, scores candidates, and delegates placement to Gravity. A remote Poseidon client/transport must invoke the selected Poseidon instance without coupling Poseidon to Indra. One Poseidon instance may host multiple model shards.

## Modules

- `core_contract.blood` — Core identity, host targets, service kinds, and health states.
- `host_abi.blood` — Stable host request/response envelope and boundary validation.
- `service_registry.blood` — Canonical thirteen-service dependency-ordered bootstrap registry.
- `workflow_dispatch.blood` — Shared workflow-only MCP authorization and dispatch contract.
- `workflow_dispatch_tests.blood` — Workflow-operation allowlist and scope-mapping tests.
- `remote_workflow_executor.blood` — Host adapter contract for real on-device execution through the shared Techne engine, without cloud decomposition.
- `core_tests.blood` — Unit and negative-path verification contracts.
- Service implementations and domain contracts remain in their dedicated KloksBLOOD modules; the core registry does not duplicate them.

## Verification

```sh
blood check
blood test --engine vm
```
