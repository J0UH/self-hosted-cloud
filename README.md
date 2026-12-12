[← Profile](https://github.com/J0UH)

# Self-hosted cloud (Flintcell, working name)

A European, self-hosted alternative to Cloudflare Workers that I run most of my own stack on. It brings Workers, Durable Objects with embedded SQLite, D1, KV, R2, Queues, Workflows, crons and dynamic functions onto ordinary Linux servers you own, with predictable costs and full control over the data.

*Implementation stays private ([about these pages](https://github.com/J0UH/J0UH/blob/main/ABOUT.md)). The runtime started from a fork of [Deno's celld](https://github.com/denoland/celld) (Apache-2.0); since then I took it apart, reworked the engine around real multi-app operations and wrote the entire control plane and host layer from scratch in Rust.*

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
- **Continuous replication to object storage**: SQLite page changes stream out as SIMD-checksummed, LZ4-compressed LTX frames to local NVMe and S3-compatible storage, with compacted tiering and clean retention so storage stays bounded over time.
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

The big payoff of combining Rust, V8 isolates and hibernating SQLite cells is density. Instead of paying for a separate container, managed database and queue service for every small app, everything shares one tight runtime:

- **Idle cells cost nothing in RAM**: hibernated Durable Object cells sit at **0 MB** in memory. Active cells take around **0.35 MB** each, meaning thousands of active SQLite cells fit inside a couple of gigabytes.
- **Tiny per-app footprint**: a dedicated idle app takes roughly **15 MB** of private memory (Linux shares the binary text pages automatically). Packing apps into a shared cordon reduces that base even further, and dynamic functions take under **4 MB** while live and **0 MB** once evicted.
- **Featherweight host daemons**: the rewritten Rust host services (status metrics, operator proxies, write door and MCP server) sit in the **4 to 24 MB** range each.
- **Sub-millisecond hot paths**: warm stateless Workers answer in under a millisecond (tens of thousands of requests per second on a single modest Linux box) and warm SQLite cells respond in around **1 ms**.
- **Fast on ordinary European VPS hardware**: moving from encrypted desktop SSDs to plain `ext4` NVMe on standard European servers brought durable `fsync` writes down to **under 1 ms**.

In practice, dozens of real applications, databases, scheduled jobs, workflows and serverless functions run comfortably on one inexpensive European Linux server, with zero per-request surprise bills.

## Built to survive hard failures

Durability is the whole point of putting application state inside the runtime. Because every acknowledged write is backed by replicated LTX frames in object storage rather than relying on local disk alone, losing a node does not mean losing data.

We regularly stress the platform under load by killing active HA nodes with `SIGKILL`, wiping their local working directories, restarting the object store and pushing rolling deploys mid-traffic while verifying every write against an independent client ledger. Nodes recover cleanly from object storage with zero lost, duplicated or corrupted writes, and isolated apps keep serving through neighboring restarts and faults.

## Related work

- [MoneyOS](https://github.com/J0UH/moneyos-platform)
- [Agentic systems](https://github.com/J0UH/agentic-systems)
- [Developer platform and delivery](https://github.com/J0UH/developer-platform-delivery)

Building sovereign European infrastructure or interested in what this is becoming? [Get in touch](mailto:ju@jomena.group?subject=Self-hosted%20cloud).
