[← Profile](https://github.com/J0UH)

# Self-hosted cloud (Flintcell, working name)

A European, self-hosted alternative to the Cloudflare Workers application platform. It runs Workers, Durable Objects with embedded SQLite, D1, KV, R2, Queues, Workflows, crons and dynamic serverless functions on Linux servers you own, with a Rust control plane and host layer written from scratch.

*Most of my own stack runs on this platform. Implementation stays private; this page covers the architecture, technology choices, measured efficiency and failure testing ([about these pages](https://github.com/J0UH/J0UH/blob/main/ABOUT.md)). The runtime engine is a reworked fork of [Deno's celld](https://github.com/denoland/celld) (Apache-2.0).*

## Why build this

Cloudflare's developer model (V8 isolates paired with single-threaded Durable Objects backed by embedded SQLite) is one of the cleanest ways to build stateful web apps, agents and APIs. The trade-off is lock-in: you cannot run the stack on your own European servers, inspect every byte of storage, control memory and disk limits directly, or hold a hard ceiling on operating costs.

The goal here is to keep that programming model while owning the full stack: the servers, the storage bucket, the runtime binary, the deployment state and the recovery path.

## Architecture

```mermaid
flowchart TB
accTitle: Self-hosted cloud architecture
accDescr: Requests enter through Caddy reverse proxy with Unix-socket hot reload, route into dedicated, shared multi-app, or dynamic-function Rust engine cordons running V8 isolates and per-cell SQLite, replicate LTX frames to local NVMe and S3-compatible object storage, and are reconciled by a Rust control plane and host layer.
  client["Clients and webhooks"] --> caddy["Caddy ingress (TLS, host routing, Unix-socket reload)"]

  subgraph host["Linux host (systemd user slice and cgroup v2 caps)"]
    caddy --> dedicated["Dedicated cordon (one app per process, optional HA pair)"]
    caddy --> shared["Shared cordon (many apps in one process, per-fleet isolation)"]
    caddy --> fn["Functions cordon (Dynamic Workers, SQLite facets)"]

    dedicated --> nvme["Local NVMe work dir (SQLite + LTX WAL)"]
    shared --> nvme
    fn --> nvme

    nvme --> store["S3-compatible object store (MinIO over private-CA TLS)"]

    subgraph rusthost["Rust host layer (#![forbid(unsafe_code)])"]
      agent["Host executor and ownership ledger"]
      status["Status service (OpenMetrics 1.0, /proc sampling)"]
      proxy["Operator proxy and write door"]
    end
  end

  ctl["Rust control plane (declarative plan/apply CLI + scoped MCP server)"] --> agent
  ctl --> proxy
  status --> ctl
```

## Technology stack

### 1. Reworked runtime engine (Rust + embedded V8)

The engine started as a fork of [Deno's celld](https://github.com/denoland/celld) and was restructured around multi-app operations, bounded storage reclamation and long-running endurance stability:

- **V8 isolates (`v8` 152.1)**: shared isolate pools using `v8::Locker` and `Send` globals, plus **Dynamic Workers** (`LOADER`) for on-demand serverless functions with strict CPU, subrequest, loaded-code (64 MiB per process) and per-isolate heap (128 MiB) limits.
- **Per-cell embedded SQLite (`rusqlite` + `sqlite-vec`)**: every Durable Object, D1 database, Queue and Workflow instance is a lightweight SQLite cell that hibernates when idle and sheds under memory pressure.
- **LTX page replication (`crc-fast` + `lz4_flex`)**: SQLite page changes stream as SIMD-checksummed (CRC-64/GO-ISO), LZ4-compressed LTX frames to local NVMe and S3-compatible object storage, with compacted L0/L1 tiering, bounded epoch retention and shape-agnostic backup/restore.
- **Allocator and cgroup discipline (`tikv-jemallocator`)**: compiled with background purge threads and live allocator stats so freed isolate and cell memory returns to the OS rather than keeping Linux cgroup hard-cap latches pinned after shedding.
- **Three workload shapes on one binary**:
  1. **Dynamic functions**: zero per-function deployment or polling overhead; isolates evict to 0 MB idle; optional SQLite facets for stateful functions and human-approved durable automations.
  2. **Shared multi-app cordons**: multiple apps hosted in one Rust engine process, each separated by its own `FleetContext`, bucket prefix, isolate pool and storage credentials instead of process-wide singletons.
  3. **Dedicated cordons**: a dedicated process (or two-node HA pair) per heavy or sensitive app inside its own systemd cgroup v2 slice (`MemoryMax`, `MemorySwapMax=0`, `CPUWeight`, FD caps).

### 2. Platform control plane and host layer (Rust, `#![forbid(unsafe_code)]`)

The entire operational layer above the engine was rewritten into a three-crate Rust workspace (Edition 2024, zero `unsafe` code, zero warnings under `clippy -D warnings`) built on Tokio, Axum, Hyper, Rustls, Rusqlite and `rustix`:

- **Declarative `plan` and `apply`**: compiles desired server state from a versioned registry, verifies SHA-256 executable digests before rollout, restarts one fleet at a time and checks live PID, kernel `memory.max` and proxy health before advancing.
- **Ownership ledger**: records every unit, socket and directory the platform created and refuses to touch anything it does not own. Claimed directories enforce `0700` permissions; file swaps are atomic; secrets are generated and stored on-host without entering intent files or CLI arguments.
- **Native observability**: a Rust status daemon exposes OpenMetrics 1.0 (`/metrics`), `/status` and `/health/processes`, sampling per-process RSS, PSS, file descriptors, sockets and threads directly from `/proc/<pid>`.
- **Scoped agent control plane**: a native Rust MCP server (stdio and HTTP with scoped bearer tokens and disconnect-safe confirmed mutations) lets coding agents inspect plans, probe storage, check routes and deploy through the exact same safety boundaries as human operators.

## Measured efficiency

Every figure below comes from recorded lab and endurance runs rather than projections. Hardware and test conditions are noted beside each number so the limits stay clear.

| Metric | Measured result | Test setup and scope |
| --- | --- | --- |
| **Warm stateless Workers** | **0.26 ms** p50 (0.93 ms p99), **54,585 req/s** at c=16 | 6-core Linux lab host over loopback (~10% CPU busy) |
| **Warm resident Durable Object** | **1.33 ms** p50 (2.14 ms p99) | Second request to an active SQLite cell |
| **Memory per resident SQLite cell** | **0.35 MB** RSS (3,995 resident cells in 1,405 MB RSS; **0 MB** hibernated) | Trivial counter + append-only table cell, capacity ramp on lab host |
| **Marginal memory per dedicated idle app** | **14.4 MiB** USS / **14.7 MiB** PSS (OLS fit across 2 to 16 processes; **~4.9 MiB** native base removable in shared cordons) | Three-repetition process sweep via Linux `smaps` (binary text pages are already shared by Linux) |
| **Marginal memory per live dynamic function** | **3.76 MB** private USS (3.65 to 3.78 MB across 50 to 200 live functions) | Sharded dispatcher retaining live V8 loader stubs; inner Worker fetch **9 to 10 ms** cold, **0 to 1 ms** warm |
| **Rust host daemons** | **13.3 MiB** RSS (`status-service`, 16 FDs), **23.7 MiB** RSS (`celld-mcp`, 10 FDs), **4.3 to 4.6 MiB** proxies and write door | Live Linux endurance run, release builds |
| **Storage `fsync` on European NVMe (ext4, no `dm-crypt`)** | **0.62 to 1.03 ms** p50 single-writer; **0.47 to 1.23 ms** p50 under 2-way concurrent `fsync` | 300-sample 4 KiB file + directory `fsync` probe on European NVMe servers (16x to 32x faster than encrypted btrfs desktop SSDs at ~20 ms) |
| **Two-node durable write ceiling (protocol overhead)** | **1.47 ms** p50 at c=1; **5.18 ms** p50 / **3,011 writes/s** at c=16 | Both nodes' work directories on tmpfs, isolating consensus and peer-hop cost from disk flush latency |

### What the storage measurements changed

Early two-node runs on a consumer SSD running LUKS + btrfs wrote *slower* than one node (116 ms vs 82 ms p50 at c=1, and 258 ms vs 85 ms at c=16). Controlled experiments ruled out CPU saturation (at most 17% busy) and peer hops: the entire gap came from serial 20 to 40 ms `fsync` flushes stacking up and tripping the 25 ms gray-follower eviction threshold.

Moving work directories to tmpfs dropped two-node durable writes to **1.47 ms** p50 (**3,011 writes/s** at c=16). Qualifying European NVMe servers on plain `ext4` without `dm-crypt` under `work` brought `fsync` p50 down to **0.47 to 1.23 ms**, making fast multi-node durability practical on standard European hardware.

## Durability, chaos testing and bugs caught

The platform is tested by deliberately breaking it while verifying every acknowledged write against an independent client ledger.

### Endurance runs

- **Initial 4-hour chaos soak**: **1,197,927** acknowledged writes across four `kill -9` events with local work-directory wipes, three object-store restarts, a full disk and unplanned crashes. **0 lost, 0 duplicated, 0 reordered, 0 corrupted.**
- **Reworked platform endurance and failover suite** (two HA nodes, shared multi-app cordon, dynamic-functions cordon, TLS object store, Caddy and Rust host daemons running together):
  - **405,452** acknowledged Durable Object writes verified live, and **405,452 / 405,452** verified again after killing **both** HA nodes with `SIGKILL` and wiping both local working directories.
  - All **6** injected faults recovered cleanly: `kill -9` node-a (21.6 s), `kill -9` + wipe node-a (17.4 s), `kill -9` + wipe node-b (19.8 s), object-store restart (10.0 s), rolling redeploy (6.2 s), and host-daemon restart with Caddy Unix-socket reload (4.2 s).
  - Concurrent surface checks in the same run: 3,236 D1 orders, 3,259 R2 uploads and byte-range reads, 1,625 Queues, 815 Workflows, 4,758 WebSocket messages across 64 reconnects, 406 alarms, 5,532 dynamic function calls and 3,353 shared-cordon requests with **0 cross-fleet leaks**.
  - **Hostile workload containment**: 461 infinite-loop CPU bombs (`while(true)`) and 461 throws contained cleanly in the functions cordon. A dedicated 450 CPU-bomb + 100 rollback leak probe held flat at 9.5 to 10.7 MiB allocated, 407 fixed VMAs, 103 fixed FDs, 42 fixed threads and 2 live isolates (zero leaks).
  - **Rust host crash and fuzz matrix**: 33 crash scenarios, 56 invariants and 1,000 fuzz walks passed with zero host-state corruption.

### Real defects found and fixed through testing

1. **Completed workflow idle-eviction leak**: finished workflows arm a 30-day retention alarm reconciled asynchronously to object storage, but the runtime discarded the confirmation instead of reporting `covered = true` back to core state. Completed workflow cells stayed permanently pinned in memory (173 to 181 pinned cells and ~1,900 open FDs within 18 minutes). Fixed via explicit `Event::AlarmObserved` reporting and runtime table ordering; post-fix idle drain dropped both nodes to 1 occupied cell and 37 to 64 FDs within 90 seconds.
2. **Storage and epoch reclamation**: fixed unbounded storage growth by pruning compacted local L0 LTX files under bundled tiering, deleting covered open-epoch L0 objects, running epoch GC at every root eviction and giving recreated stateful-function facet incarnations distinct storage names.
3. **Synchronized node-lease fencing**: reproduced synchronized lease-renewal storms under load, then bounded lease renewals by the authority they protect and added jitter.
4. **Single-node restart 503 window**: eliminated a 15-second 503 gap during one-node app restarts so restarts recover in under a second.
5. **Cgroup page-cache pressure**: Linux cgroup `MemoryCurrent` charges filesystem page cache alongside anonymous RSS, which caused a 10-second S3 stall on a tightly capped object-store cgroup during heavy writes; eliminated by right-sizing the object-store cgroup cap and bounding LTX retention.

## Current status and boundaries

- Most of my own stack runs on this platform today, and staging runs a multi-day endurance profile on the native Rust host and reworked engine releases.
- Provisioning dedicated dual-NVMe European production servers (separate drives for `work` and `bucket`) and off-host backup mirroring are the remaining infrastructure steps before broader rollout.
- Flintcell is a working name and may change.

## Related work

- [Developer platform and delivery](https://github.com/J0UH/developer-platform-delivery)
- [MoneyOS](https://github.com/J0UH/moneyos-platform)
- [Agentic systems](https://github.com/J0UH/agentic-systems)

Working on sovereign infrastructure or stateful runtimes? [Get in touch](mailto:ju@jomena.group?subject=Self-hosted%20cloud).
