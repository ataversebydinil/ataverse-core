# ATAVERSE Core (`ataverse_core`) Architecture

Native **Blood** (`.blood`) backend core for **ATAX 4**, built on the Skipo Blood stack (`GutBLOOD -> KrnlBLOOD -> FrnlBLOOD -> KloksBLOOD -> FloksBLOOD -> SkipoBLOOD`).

## Core Design Principles

1. **Platform-Independent Domain Logic**: Pure Blood modules with explicit side effects (`needs`) and typed error contracts (`fails`).
2. **Explicit Working Brain Isolation**: Every host request carries an explicit `working_brain_id` and `principal_id`; no global active brain fallback is permitted.
3. **Deterministic Service Startup**: Core services initialize in strict dependency order with explicit readiness tracking:
   1. `pandora` (`pandora.v1` — Account Registry, Vault, Scoped Grants)
   2. `mycelium` (`mycelium` Alpha/Beta/Omega — Service Discovery & Coordination)
   3. `hydra` (`hydra` — Folder -> Head -> Shard Storage)
   4. `gaia` (`gaia.v1` — Logical Workspaces & Filesystems)
   5. `karma` (`karma.v2` — Generalized Compute Execution)
   6. `ferna` (`ferna.v1` — Coding & Development Environments)
   7. `christos` (`christos.v1` — Long-Term & Working Brains, 64D Semantic Space)
   8. `techne` (`techne.v1` — Workflow DAG Engine & Distributed Dispatch)
   9. `agora` (`agora.v1` — Messaging, Plan Mode, Boards, Polls, Approvals)
4. **Stable Host ABI**: Uniform `HostRequest` / `HostResponse` envelope supporting Native, WebAssembly (`wasm32-unknown-unknown`), Cloudflare Workers, Vercel Edge, and ATAX Remote hosts.
5. **KrnlBLOOD Compliance**: Every `.blood` module stays <= 200 lines with zero hidden I/O.

## Modules

- `core_contract.blood` — Core identity, host targets, service kinds, and health states.
- `host_abi.blood` — Stable host request/response envelope and boundary validation.
- `service_registry.blood` — Canonical 9-service dependency-ordered bootstrap registry.
- `core_tests.blood` — Unit and negative-path verification contracts.

## Verification

```sh
blood check
blood test --engine vm
```
