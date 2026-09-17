# Getting Started

## 1. Toolchain

Requires **rustup** (not only a distro `rustc`). `rust-toolchain.toml` pins
the latest stable channel with `rustfmt`, `clippy`, `rust-src`, and
`rust-analyzer`. GPU NVML features need NVIDIA drivers on the host where used.

```bash
./scripts/setup-rust.sh
source "$HOME/.cargo/env"   # ensure ~/.cargo/bin is first on PATH
cargo build --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Workspace version `0.3.0`, edition 2024.

## 2. Configuration

Secrets live outside git, in the canonical config directory:

```bash
mkdir -p ~/.config/theseus-quarry
cp .env.example ~/.config/theseus-quarry/mining.env       # wallets, pools, threads
cp binaries.env.example ~/.config/theseus-quarry/binaries.env  # RPC passwords, binary paths
chmod 600 ~/.config/theseus-quarry/*.env
# edit both files with real values
```

Load precedence in `scripts/load-env.sh`: `~/.config/theseus-quarry/mining.env`
and `binaries.env`, then a gitignored repo-root `.env` as a local override.
There is also an optional `ocean.env` for the Ocean stack (TBD: not detailed
in this wiki yet). Never commit real env files.

## 3. Miner binaries

Miner binaries, full nodes, and chain data (often 100GB+) are **not shipped** —
place them under `binaries/` yourself. Orchestration targets: **Dynex, Quai,
Qubic, Kaspa, Monero, Verus**. Each coin has a launch script under
`scripts/mine-*.sh`, e.g.:

```bash
./scripts/mine-monero.sh   # logs to data/logs/monero.log
```

Scripts run pre-flight checks (wallet set, binary present, API port free)
before launching the miner.

## 4. Telemetry collector

`telemetry-collector` is the sole JSONL writer. It polls miner local HTTP APIs
(miner performance), node RPC (node health), and sysfs (host hardware),
writing multi-stem JSONL under `TELEMETRY_DATA_DIR` (default `./data/telemetry`):

```bash
export TELEMETRY_DATA_DIR=./data/telemetry
cargo run -p telemetry-collector
```

Telemetry schema v1: every line is a versioned envelope (`schema_version`,
`timestamp`, `source`, `kind`, optional `host`/`run_id`) plus a kind-specific
payload. Kinds: `miner_perf`, `node_health`, `host_hw`, `status`, `gpu_sched`,
`rotation`. Miner stems are `{coin}_miner_telemetry`; node stems are
`{coin}_telemetry`. The field names and units are owned by the
`mining-telemetry-core` crate (`crates/mining-telemetry-core`).

## 5. CI

GitHub Actions `CI` runs `fmt`, `clippy -D warnings`, `test --workspace`, and a
release-profile collector build on `ubuntu-latest`; `Docker` builds the
`.devcontainer/Dockerfile` and smoke-tests in the image. CI needs no mining
binaries or secrets. License: MIT.
