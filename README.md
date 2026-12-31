# XENO Monetization Hub

Autonomous benchmark showcase and monetization funnel for **XENO**, **XPv4**, and **xeno-lang**.

## Stack & Milestones
- **xeno-lang (v2.5.0)**: **XENO-MIND** with zero-dep `xl-mind` CLI/MCP server (`xl-mind-mcp`), auditable QUBO optimization (`N<=32` certified B&B via `xl_qubo_bnb.h`, `N<=256` decomp/LNS via `xl_qubo_decomp.h`), verifiable `14.6 KiB` 0-import Fiat-Shamir WASM PoT v2 scoring (`xeno_pot_v2.wasm`), zero-materialization C99/AVX2 kernels, XPv4 dual-bound pruning, and token-lean CI — live demo at [bahira.github.io/xeno-lang/xeno_mind_demo.html](https://bahira.github.io/xeno-lang/xeno_mind_demo.html) · [PyPI `xl-lang 2.5.0`](https://pypi.org/project/xl-lang/2.5.0/).
- **SPEAR (`bahira/superspear`)**: 24h Custom Kernel Sprints (€490), Pro 24-Kernel 0-Import WASM32 SIMD128 Pack (€39), Dataset Calibration (€300+), and self-hostable HTTP MCP API (€19/mo) — live bench at [bahira.github.io/superspear/#usecases](https://bahira.github.io/superspear/#usecases) · [Master Infographic](https://bahira.github.io/superspear/#infographic).
- **xeno-audit-cli**: Standalone CLI audit tool, pre-agentic gh CLI telemetry collector, and CI parity runner.
- **Monetization & Control Plane**: Automated queue orchestration via Google Sheets + GitHub Actions and static showcase publishing.

## Honest Limits

- Under `-ffast-math` + `libmvec` AVX2 at `128 MiB` R+W, SPEAR C99 narrows to `1.13x–1.63x` (memory-bandwidth bound); large C99 speedups (`6.62x–14.32x`) apply under strict IEEE builds.
- CUDA, Triton, and WGSL emitters are static/lint-verified only (`gpu_runtime=unverified`).
- All open-source code stays MIT-licensed; commercial fees cover packaged bundles, bespoke engineering sprints, and dataset calibrations.
