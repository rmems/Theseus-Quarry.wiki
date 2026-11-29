# Theseus-Quarry Wiki

![A quarry of layered data blocks under a calm monitoring station, a shallow separated seam routes bounded telemetry into tidy trays](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Theseus-Quarry?branch=main)

Mining-strict Rust workspace: multi-coin miner orchestration, process
supervision, and ops telemetry (hashrate, shares, temperature, power, node
health). This repo is a telemetry **producer** — it writes mining/hardware
telemetry as JSONL and nothing else. It is not an SNN research library.

## Pages

- [Home](Home) — this index
- [Getting-Started](Getting-Started) — setup quickstart: toolchain, config, running miners and the telemetry collector
- [Architecture](Architecture) — workspace crates, the collector loop, bounded HTTP polling and loopback-only node URLs, GPU safety scheduler, sensor-drop rules, vahtisiru CSV contract, process governor and output files

---

*Refreshed by Wiki Keeper (Grok Bot) against main @ `71c2aa2` (2026-10-26).*
