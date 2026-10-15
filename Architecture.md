# Architecture

Theseus-Quarry is a two-crate Cargo workspace (version `0.3.0`, edition 2024):

| Crate | Role |
|-------|------|
| `mining-telemetry-core` | Telemetry schema v1 (`SCHEMA_VERSION = 1`): the `TelemetryEnvelope`, record kinds, payload builders (`miner_perf`, `node_health`, `host_hw`, GPU scheduler and rotation events) and a synchronous `JsonlSink` |
| `telemetry-collector` | The `telemetry-collector` binary: polls sources, governs miner processes on GPU safety limits, and writes JSONL |

`AGENTS.md` keeps it at two crates on purpose: no SNN crates and no third
workspace crate for research adapters.

## Collector loop

```mermaid
flowchart TD
    START["Start: parse flags / env vars"] --> INIT["GpuScheduler::new<br/>(NVML, or fallback defaults)"]
    INIT --> FIRST{"Initial GPU poll paused?"}
    FIRST -- yes --> SUSP0["Suspend governed miners (SIGSTOP)"]
    FIRST -- no --> RES0["Resume all known miners (SIGCONT)<br/>to clear stale stops"]
    SUSP0 --> LOOP
    RES0 --> LOOP
    LOOP["Every TELEMETRY_INTERVAL s"] --> GPU["GpuScheduler::poll"]
    GPU -- "paused (thermal emergency or VRAM)" --> SUSP["Suspend miners"]
    GPU -- "allowed / throttled" --> RES["Resume tracked miners if any are paused"]
    SUSP --> POLL
    RES --> POLL
    POLL["Poll sources concurrently:<br/>node RPC + miner HTTP APIs"] --> SYS["hwmon + RAPL (sysfs)"]
    SYS --> W["JsonlWriter: one rolling {stem}.jsonl per stem"]
    W --> SIG{"SIGINT / SIGTERM?"}
    SIG -- no --> LOOP
    SIG -- yes --> END["Exit"]
```

Each tick, `main.rs` asks the GPU scheduler for a decision, applies it through
the process governor, writes a `gpu_sched` envelope when the decision changed,
then polls every source with `tokio::join!` and writes one envelope per source
that answered. A source that fails a cycle is skipped, not written as zeros.

Sources: [crates/telemetry-collector/src/main.rs](https://github.com/rmems/Theseus-Quarry/blob/3c98cc6614de665b01e827f8dd5f0542866275ee/crates/telemetry-collector/src/main.rs)

## Sources polled

| Module | What it reads | Default endpoint (flag / env var) |
|--------|---------------|-----------------------------------|
| `sources/monero.rs` | Monero node RPC (NodeHealth) | `http://127.0.0.1:18081/json_rpc` (`MONERO_NODE_RPC_URL`) |
| `sources/dynex.rs` | Dynex node `/getheight` | `http://127.0.0.1:17336` (`DYNEX_NODE_RPC_URL`) |
| `sources/quai.rs` | Quai node RPC | `http://127.0.0.1:9001` (`QUAI_NODE_RPC_URL`) |
| `sources/qubic.rs` | Qubic node `/tick-info` | `http://127.0.0.1:8099` (`QUBIC_NODE_API_URL`) |
| `sources/bzminer.rs` | BzMiner HTTP API (MinerPerf, Kaspa) | port `4014` (`KASPA_API_PORT`) |
| `sources/onezerominer.rs` | OneZeroMiner HTTP API (MinerPerf, Dynex) | port `3010` (`DYNEX_API_PORT`) |
| `sources/monero_miner.rs` | XMRig or SRBMiner-Multi HTTP API (MinerPerf, Monero), chosen by `MONERO_MINER` (default `auto`) | port `4015` (`MONERO_API_PORT`) |
| `sources/hwmon.rs` | `/sys/class/hwmon` temperatures | sysfs |
| `sources/rapl.rs` | `/sys/class/powercap/intel-rapl:0/energy_uj` energy deltas | sysfs |

HTTP requests share one `reqwest` client with a 2 s timeout. The poll interval is
`TELEMETRY_INTERVAL` (default 5 s). Kaspa and Verus have launch scripts under
`scripts/`, but the collector has no Kaspa or Verus node poller; Kaspa telemetry
comes from the BzMiner API.

Sources: [crates/telemetry-collector/src/main.rs](https://github.com/rmems/Theseus-Quarry/blob/3c98cc6614de665b01e827f8dd5f0542866275ee/crates/telemetry-collector/src/main.rs), [crates/telemetry-collector/src/sources/mod.rs](https://github.com/rmems/Theseus-Quarry/blob/3c98cc6614de665b01e827f8dd5f0542866275ee/crates/telemetry-collector/src/sources/mod.rs), [crates/telemetry-collector/src/sources/rapl.rs](https://github.com/rmems/Theseus-Quarry/blob/3c98cc6614de665b01e827f8dd5f0542866275ee/crates/telemetry-collector/src/sources/rapl.rs)

## GPU safety scheduler

`gpu_scheduler.rs` reads GPU 0 through NVML and applies a priority ladder:

1. Temperature at or above `THERMAL_EMERGENCY_C` (default 90 °C): pause mining.
2. Temperature at or above `THERMAL_THROTTLE_C` (default 80 °C): throttled.
3. VRAM used above the ceiling (total VRAM minus 4096 MB reserved): pause mining.
4. Otherwise mining is allowed.

Only the two pause cases suspend miners; "throttled" is logged and recorded in the
`gpu_sched` event but does not stop processes. Non-pause transitions wait out a
10 s cooldown to avoid thrashing, while a pause always applies at once. If NVML
fails to initialise, the scheduler falls back to default thresholds and a provider
that reports no readings, so it never pauses for lack of a GPU. The collector
refuses to start unless `0 <= THERMAL_THROTTLE_C < THERMAL_EMERGENCY_C`.

Sources: [crates/telemetry-collector/src/gpu_scheduler.rs](https://github.com/rmems/Theseus-Quarry/blob/3c98cc6614de665b01e827f8dd5f0542866275ee/crates/telemetry-collector/src/gpu_scheduler.rs)

## Process governor

`process_governor.rs` matches running processes by name against `GOVERNED_MINERS`
(default `bzminer,xmrig,onezerominer,rigel,qli-Client,hellminer,SRBMiner-MULTI`,
matched case-insensitively as substrings). It suspends them with `SIGSTOP` and
resumes them with `SIGCONT`, tracking each paused PID with its start time so a
recycled PID is never resumed by mistake, and it will not take ownership of a
process that was already stopped by something else. Failed resumes are retried on
the next tick. The release profile keeps `panic = "unwind"` so the governor's
`Drop` can still send `SIGCONT` if the collector panics.

Sources: [crates/telemetry-collector/src/process_governor.rs](https://github.com/rmems/Theseus-Quarry/blob/3c98cc6614de665b01e827f8dd5f0542866275ee/crates/telemetry-collector/src/process_governor.rs), [Cargo.toml](https://github.com/rmems/Theseus-Quarry/blob/3c98cc6614de665b01e827f8dd5f0542866275ee/Cargo.toml)

## Output files

`writer.rs` keeps one buffered handle per stem and appends to `{stem}.jsonl`
under `TELEMETRY_DATA_DIR` (default `./data/telemetry`, `~` is expanded). Files
roll daily and six rolled files are kept beside the active one.

Sources: [crates/telemetry-collector/src/writer.rs](https://github.com/rmems/Theseus-Quarry/blob/3c98cc6614de665b01e827f8dd5f0542866275ee/crates/telemetry-collector/src/writer.rs)
