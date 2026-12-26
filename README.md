# XENO Monetization Hub

Autonomous benchmark showcase and monetization funnel for **XENO**, **XPv4**, and **xeno-lang**.

## Stack & Milestones
- **xeno-lang (v0.4 / v0.5)**: Zero-materialization C99/AVX2 kernels, XPv4 dual-bound pruning, and token-lean CI.
- **SPEAR (`bahira/superspear`)**: 24h Custom Kernel Sprints (€490), Pro 24-Kernel 0-Import WASM32 SIMD128 Pack (€39), Dataset Calibration (€300+), and self-hostable HTTP MCP API (€19/mo) — live bench at [bahira.github.io/superspear/#usecases](https://bahira.github.io/superspear/#usecases) · [Master Infographic](https://bahira.github.io/superspear/#infographic).
- **xeno-audit-cli**: Standalone CLI audit tool, pre-agentic gh CLI telemetry collector, and CI parity runner.
- **Monetization & Control Plane**: Automated queue orchestration via Google Sheets + GitHub Actions and static showcase publishing.

## Honest Limits

- Under `-ffast-math` + `libmvec` AVX2 at `128 MiB` R+W, SPEAR C99 narrows to `1.13x–1.63x` (memory-bandwidth bound); large C99 speedups (`6.62x–14.32x`) apply under strict IEEE builds.
- CUDA, Triton, and WGSL emitters are static/lint-verified only (`gpu_runtime=unverified`).
- All open-source code stays MIT-licensed; commercial fees cover packaged bundles, bespoke engineering sprints, and dataset calibrations.
