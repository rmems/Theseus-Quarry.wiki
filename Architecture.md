# Architecture

Theseus-Quarry is a two-crate Cargo workspace (version `0.3.0`, edition 2024):

| Crate | Role |
|-------|------|
| `mining-telemetry-core` | Telemetry schema v1 (`SCHEMA_VERSION = 1`): the `TelemetryEnvelope`, record kinds, payload builders (`miner_perf`, `node_health`, `host_hw`, GPU scheduler and rotation events), a synchronous `JsonlSink`, and `csv_contract`, an offline copy of vahtisiru's frozen hardware-telemetry CSV contract (see below) |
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
    POLL["Poll sources concurrently:<br/>node RPC + miner HTTP APIs<br/>(1 MiB cap, per-tick probe budget)"] --> SYS["hwmon + RAPL (sysfs)"]
    SYS --> W["JsonlWriter: one rolling {stem}.jsonl per stem"]
    W --> SIG{"SIGINT / SIGTERM?"}
    SIG -- no --> LOOP
    SIG -- yes --> END["Exit"]
```

Each tick, `main.rs` asks the GPU scheduler for a decision, applies it through
the process governor, writes a `gpu_sched` envelope when the decision changed,
then polls every HTTP source with `tokio::join!` (node sources whose URL failed the loopback check are skipped) and writes one envelope per source
that answered. A source that fails a cycle is skipped, not written as zeros.

Sources: [crates/telemetry-collector/src/main.rs](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/crates/telemetry-collector/src/main.rs)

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
| `sources/hwmon.rs` | AMD `k10temp` CPU temperatures (`Tctl`, `Tccd1`, `Tccd2`) from `/sys/class/hwmon` | sysfs |
| `sources/rapl.rs` | CPU package power from `/sys/class/powercap/intel-rapl:0/energy_uj` energy deltas | sysfs |

Node URLs pass a loopback check at startup (see [Bounded HTTP polling](#bounded-http-polling)).
The poll interval is `TELEMETRY_INTERVAL` (default 5 s). Kaspa and Verus have launch
scripts under `scripts/`, but the collector has no Kaspa or Verus node poller; Kaspa
telemetry comes from the BzMiner API.

Sources: [crates/telemetry-collector/src/main.rs](https://github.com/rmems/Theseus-Quarry/blob/71c2aa2/crates/telemetry-collector/src/main.rs), [crates/telemetry-collector/src/sources/mod.rs](https://github.com/rmems/Theseus-Quarry/blob/71c2aa2/crates/telemetry-collector/src/sources/mod.rs), [crates/telemetry-collector/src/sources/rapl.rs](https://github.com/rmems/Theseus-Quarry/blob/71c2aa2/crates/telemetry-collector/src/sources/rapl.rs)

## Bounded HTTP polling

PR [#30](https://github.com/rmems/Theseus-Quarry/pull/30) (RM-1472, `71c2aa2`)
moved every miner and node HTTP read behind `sources/http_poll/`:

- **Two clients.** Miner APIs use a `reqwest` client with a 2 s timeout
  (`CLIENT_REQUEST_TIMEOUT`). Node RPC uses a separate client with the same
  timeout and **redirects disabled**, so a loopback node cannot send the next
  request to another host.
- **Body cap.** Responses larger than 1 MiB (`MAX_RESPONSE_BODY_BYTES`) are
  rejected before JSON parsing, by `Content-Length` or while streaming.
- **Content type.** A `Content-Type` that is present must be `application/json`
  or `*+json`; a missing one is allowed if the body parses as a JSON object.
  Bodies that are not a JSON object are skipped.
- **Per-tick probe budget.** Adapters that make several requests in a row
  (Monero node, Quai node, OneZeroMiner) share a `ProbeBudget` of
  `TELEMETRY_INTERVAL - 500 ms`; each request gets the smaller of the remaining
  budget and 2 s, and stops when the budget runs out.
- **Typed skips.** A failed read is logged as `HTTP poll skipped` with a class
  (`http_send`, `http_status`, `wrong_content_type`, `oversize_body`,
  `invalid_json`, `not_json_object`). Connection and status failures log at
  debug; the others log at warn. The source is skipped for that tick, not
  written as zeros.
- **Loopback-only node URLs.** `--node-rpc-loopback-only` /
  `NODE_RPC_LOOPBACK_ONLY` (default `true`) requires node RPC/API URLs to
  target `127.0.0.1`, `localhost`, or `::1`. A URL that fails the check (or
  cannot take the API path) disables only that node source with an error log;
  the GPU governor and miner polls keep running. Setting it to `false` logs a
  warning and allows any host.
- **Query strings kept.** Dynex `/getheight` and Qubic `/tick-info` are appended
  to the URL path, so a base like `http://host?token=abc` keeps its query.

Tests in `sources/http_poll/tests.rs` use wiremock for oversize, slow, and
wrong-content-type responses.

Sources: [sources/http_poll/mod.rs](https://github.com/rmems/Theseus-Quarry/blob/71c2aa2/crates/telemetry-collector/src/sources/http_poll/mod.rs), [fetch.rs](https://github.com/rmems/Theseus-Quarry/blob/71c2aa2/crates/telemetry-collector/src/sources/http_poll/fetch.rs), [budget.rs](https://github.com/rmems/Theseus-Quarry/blob/71c2aa2/crates/telemetry-collector/src/sources/http_poll/budget.rs), [loopback.rs](https://github.com/rmems/Theseus-Quarry/blob/71c2aa2/crates/telemetry-collector/src/sources/http_poll/loopback.rs), [skip.rs](https://github.com/rmems/Theseus-Quarry/blob/71c2aa2/crates/telemetry-collector/src/sources/http_poll/skip.rs)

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
that reports no readings, so it never pauses for lack of a GPU. A temperature or
power value that wasn't read this tick is `None` and is left out of the
`gpu_sched` JSONL event; it is never written as 0, and the NVML-absent fallback no
longer reports a made-up 50 °C / 100 W (PR #31, `cf4294c`). The ladder outcome
didn't change; `poll` is now split into `current_snapshot()` and `decide()`
(`0cbafa4`). The collector
refuses to start unless `0 <= THERMAL_THROTTLE_C < THERMAL_EMERGENCY_C`.

Sources: [crates/telemetry-collector/src/gpu_scheduler.rs](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/crates/telemetry-collector/src/gpu_scheduler.rs)

## Sensor readings: what is dropped, never zeroed

PR [#31](https://github.com/rmems/Theseus-Quarry/pull/31) (RM-629, merged 2026-10-21) changed the host sensors so a missing or
untrustworthy reading is omitted instead of recorded as a number:

- **hwmon** resolves `Tctl` / `Tccd1` / `Tccd2` by their `temp*_label` files,
  because the index-to-label mapping differs across k10temp CPU families. Values
  must be plain integer millidegrees and fall inside −40 to 150 °C. The legacy
  fixed index is used only when the chip publishes no labels at all; on a
  labeled chip that lacks a label (no `Tccd2` on an 8-core part), that channel is
  simply absent (`fc73c18`, `a32b124`).
- **RAPL** emits nothing on the first sample (it used to emit 0 W). A counter
  that goes backwards is unwrapped with `max_energy_range_uj` when that file is
  readable, otherwise treated as a reset and dropped; non-positive elapsed time
  and results above 2000 W are dropped too.

```mermaid
flowchart LR
    RAW["sysfs / NVML reading"] --> OK{"Read this tick,<br/>right unit,<br/>plausible range?"}
    OK -- yes --> REC["Field written to JSONL"]
    OK -- no --> OMIT["Field omitted (None),<br/>never 0"]
```

Sources: [crates/telemetry-collector/src/sources/hwmon.rs](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/crates/telemetry-collector/src/sources/hwmon.rs), [crates/telemetry-collector/src/sources/rapl.rs](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/crates/telemetry-collector/src/sources/rapl.rs)

## vahtisiru CSV contract (offline conformance only)

`mining_telemetry_core::csv_contract` pins vahtisiru's frozen five-column header,
`timestamp_ms,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w`, audited at
vahtisiru commit `4feb196b`. There is no Cargo dependency on vahtisiru either way.
The module writes no files and isn't wired into the collector: Theseus-Quarry
stays a JSONL-only producer. It holds a golden header test, vendored vahtisiru
fixtures with a conformance test, a permissive reader (`parse_csv`, which skips
and counts malformed rows the way vahtisiru does), and a strict row builder
(`ContractRow::from_samples`) that refuses missing, non-finite, out-of-range,
seconds-as-milliseconds, or stale (beyond `max_skew_ms`) inputs. The column map
from each CSV column to its Quarry source, with units and open questions about
the live host, is in `docs/contract-audit-rm-629.md`.

Sources: [crates/mining-telemetry-core/src/csv_contract.rs](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/crates/mining-telemetry-core/src/csv_contract.rs), [docs/contract-audit-rm-629.md](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/docs/contract-audit-rm-629.md)

## Process governor

`process_governor.rs` matches running processes by name against `GOVERNED_MINERS`
(default `bzminer,xmrig,onezerominer,rigel,qli-Client,hellminer,SRBMiner-MULTI`,
matched case-insensitively as substrings). It suspends them with `SIGSTOP` and
resumes them with `SIGCONT`, tracking each paused PID with its start time so a
recycled PID is never resumed by mistake, and it will not take ownership of a
process that was already stopped by something else. Failed resumes are retried on
the next tick. The release profile keeps `panic = "unwind"` so the governor's
`Drop` can still send `SIGCONT` if the collector panics.

Sources: [crates/telemetry-collector/src/process_governor.rs](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/crates/telemetry-collector/src/process_governor.rs), [Cargo.toml](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/Cargo.toml)

## Output files

`writer.rs` keeps one buffered handle per stem and appends to `{stem}.jsonl`
under `TELEMETRY_DATA_DIR` (default `./data/telemetry`, `~` is expanded). Files
roll daily and six rolled files are kept beside the active one.

Sources: [crates/telemetry-collector/src/writer.rs](https://github.com/rmems/Theseus-Quarry/blob/0182cc2c75ab99a45b598792f9ba51af960e83f1/crates/telemetry-collector/src/writer.rs)
