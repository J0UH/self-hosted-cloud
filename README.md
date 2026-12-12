[← Profile](https://github.com/J0UH)

# Self-hosted cloud (Flintcell, working name)

I run most of my own software on a cloud platform I built around a fork of [Deno's celld](https://github.com/denoland/celld) (Apache-2.0). Dozens of applications, databases, scheduled jobs and background tasks fit comfortably on one inexpensive European Linux server.

I wanted the programming model of Cloudflare Workers and Durable Objects, with the freedom to choose the machines, control the data and know what I'd spend every month.

*Implementation stays private ([about these pages](https://github.com/J0UH/J0UH/blob/main/ABOUT.md)). Since forking celld, I took the runtime apart, reworked how it runs and isolates multiple applications, and wrote the entire control plane and host layer from scratch in Rust.*

## Why I built it

Cloudflare's programming model is hard to beat for stateful apps, APIs and AI agents: lightweight V8 isolates paired with single-threaded Durable Objects that each carry their own SQLite database. What I wanted was that same developer experience on European hardware I own, without cloud lock-in, opaque data residency or unpredictable metered bills.

Getting there meant pulling the runtime apart, understanding every layer from V8 isolate pools and SQLite replication down to Linux cgroups and disk flushes, and rebuilding it into a full platform that runs cleanly on a single server or across HA nodes. What runs today is a very different piece of infrastructure from the fork it started as.

## How it works

```mermaid
flowchart TB
accTitle: Self-hosted cloud architecture
accDescr: Requests enter through Caddy reverse proxy with Unix-socket hot reload, route into dedicated, shared multi-app, or dynamic-function Rust engine cordons running V8 isolates and per-cell SQLite, replicate compressed LTX frames to local NVMe and S3-compatible object storage, and are managed by a native Rust control plane and host layer.
  client["Clients and webhooks"] --> caddy["Caddy ingress (TLS, host routing, hot reload)"]

  subgraph host["Linux server (systemd user slice and cgroup v2 limits)"]
    caddy --> dedicated["Dedicated cordon (one app per process, optional HA pair)"]
    caddy --> shared["Shared cordon (many apps in one process, per-app isolation)"]
    caddy --> fn["Functions cordon (Dynamic Workers, optional SQLite state)"]

    dedicated --> nvme["Local NVMe (SQLite + LTX WAL)"]
    shared --> nvme
    fn --> nvme

    nvme --> store["S3-compatible object storage (MinIO over private TLS)"]

    subgraph rusthost["Rust host layer (zero unsafe code)"]
      agent["Host executor and ownership ledger"]
      status["Native status and OpenMetrics daemon"]
      proxy["Operator proxy and write door"]
    end
  end

  ctl["Rust control plane (declarative plan/apply CLI + scoped MCP server)"] --> agent
  ctl --> proxy
  status --> ctl
```

### The rebuilt runtime engine (Rust + V8)

- **V8 isolates and dynamic functions**: Workers run in shared V8 isolate pools, and on-demand dynamic functions execute inside isolated Worker loaders with strict CPU, subrequest and heap limits. A runaway loop or uncaught error stays contained inside its isolate without affecting anything else on the host.
- **Per-cell embedded SQLite**: every Durable Object, D1 database, Queue and Workflow gets its own embedded SQLite database (`rusqlite` with `sqlite-vec`). Cells hibernate when idle and wake automatically on the next request.
- **Continuous replication**: SQLite page changes stream out as SIMD-checksummed, LZ4-compressed LTX frames to local NVMe and S3-compatible storage, with compacted tiering and bounded retention so storage stays under control over time.
- **Allocator and cgroup discipline**: built with `tikv-jemallocator` background purging and live allocator telemetry so freed memory actually returns to the OS instead of staying pinned against Linux cgroup limits.
- **Three ways to run workloads on one box**:
  1. **Dynamic functions** for lightweight HTTP handlers, webhooks and agent-written glue code, with optional SQLite facets for stateful functions and zero idle overhead when evicted.
  2. **Shared multi-app cordons** that pack many apps into a single engine process while keeping each app's runtime context, isolate pool, bucket prefix and credentials separate.
  3. **Dedicated cordons** that give heavy or sensitive apps their own OS process (or a two-node HA pair) inside strict systemd cgroup v2 memory, CPU and file-descriptor caps.

### The Rust control plane and host layer

Everything above the engine is written from scratch in Rust (three-crate workspace, Edition 2024, `#![forbid(unsafe_code)]`) on Tokio, Axum, Hyper, Rustls and Rusqlite:

- **Declarative `plan` and `apply`**: servers reconcile from a versioned registry, verify SHA-256 binary digests before touching a process, roll one app at a time and check live health and cgroup limits before moving on.
- **Strict ownership**: the host layer tracks every unit, socket and directory it created and refuses to overwrite anything outside its ledger. Secrets stay on the server and never enter intent files or command arguments.
- **Built-in observability and agent access**: a lightweight native daemon serves OpenMetrics (`/metrics`) and live `/proc` process telemetry, and a scoped Rust MCP server lets coding agents inspect plans, check routes and deploy through the exact same guardrails as a human operator.

## How light and cheap it runs

The big payoff of combining Rust, V8 isolates and hibernating SQLite cells is density. Instead of paying for a separate container, managed database and queue service for every small app, everything shares one tight runtime.

In my capacity tests, a simple active cell used about 350 KB of memory. When it went idle, the runtime could evict it and load it again on demand. That's how I can afford to give small applications their own persistent state without keeping a separate database server running for each one.

- **Small per-app footprint**: a dedicated idle app takes roughly 15 MB of private memory (Linux shares the binary text pages automatically). Packing apps into a shared cordon reduces that base further, and dynamic functions take under 4 MB while live and 0 MB once evicted.
- **Lightweight Rust host services**: the status daemon, operator proxies, write door and MCP server each sit in the 4 to 24 MB range.
- **Fast hot paths**: warm stateless Workers answer in under a millisecond on a modest Linux host, and warm SQLite cells respond in around 1 ms. Plain `ext4` NVMe on standard European VPS hardware keeps durable `fsync` writes under 1 ms.

In practice, dozens of real applications, databases, scheduled jobs, workflows and serverless functions run comfortably on one inexpensive European Linux server, with no per-request surprise bills.

## Built to survive hard failures

Every committed SQLite change is captured for replication. On a single node, writes wait for durable storage in the bucket. With multiple nodes, another machine can persist the change first, allowing the application to continue while the upload completes.

I've tested recovery by taking running nodes offline, removing their local data and bringing them back under load. In those tests, the applications recovered with every acknowledged write intact, and isolated apps kept serving through neighboring restarts and faults.

## Related work

- [MoneyOS](https://github.com/J0UH/moneyos-platform)
- [Agentic systems](https://github.com/J0UH/agentic-systems)
- [Developer platform and delivery](https://github.com/J0UH/developer-platform-delivery)

Building sovereign European infrastructure or interested in what this is becoming? [Get in touch](mailto:ju@jomena.group?subject=Self-hosted%20cloud).
