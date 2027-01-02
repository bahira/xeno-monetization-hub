# XENO Monetization Hub

Autonomous benchmark showcase and monetization funnel for **XENO**, **XPv4**, and **xeno-lang**.

## Stack & Milestones
- **xeno-lang (v2.7.0)**: **XENO-MIND** with zero-dep `xl-mind` CLI & 12-tool stdio `xl-mind-mcp` (`2025-06-18`, incl. `xl_mind_plan_se3`, `xl_mind_check_xl`, `smithery.yaml`), auditable QUBO optimization (`xeno_qubo_bnb.wasm` `10,058 B`, `0` imports, `SIMD128` → [QUBO solver](https://bahira.github.io/xeno-lang/xeno_qubo_solver.html); `N<=32` certified B&B via `xl_qubo_bnb.h`, `N<=256` decomp/LNS via `xl_qubo_decomp.h`), certified `SE(3)+QUBO` 3D planner (`runtime/xl_se3_planner.h`, `xeno_se3_planner.wasm` 0-import WASM32 SIMD128, `12/12` certified, `K=500` `ortho=6.84e-15` → [SE(3) planner](https://bahira.github.io/xeno-lang/xeno_se3_planner.html)), `proofs/XenoMind.lean` (`Lean 4.16.0`, `111` theorems, `0 sorry / 0 axiom / 0 Mathlib`), `lib/dice_bole.xl` + `lib/anchorkv_dp.xl`, offline pure-JS Ed25519 receipt verifier ([verifier](https://bahira.github.io/xeno-lang/xeno_receipt_verifier.html)), `14.6 KiB` 0-import Fiat-Shamir WASM PoT v2 scoring ([demo](https://bahira.github.io/xeno-lang/xeno_mind_demo.html)), and redesigned zero-CDN Swiss Carbon/Copper Pages — [PyPI `xl-lang`](https://pypi.org/project/xl-lang/) · GitHub Release `v2.7.0`.
- **SPEAR (`bahira/superspear`, `spear-kernels` `1.12.2`, `143` tasks / `79` fast slots / `18` MCP tools)**: 24h Custom Kernel Sprints (€490), Pro 24-Kernel 0-Import WASM32 SIMD128 Pack (€39), Dataset Calibration (€300+), and self-hostable HTTP MCP API (€19/mo, [`Dockerfile.mcp`](https://github.com/bahira/superspear/blob/main/Dockerfile.mcp)) — live bench at [bahira.github.io/superspear/#usecases](https://bahira.github.io/superspear/#usecases) · [Master Infographic](https://bahira.github.io/superspear/#infographic).
- **xeno-audit-cli**: Standalone CLI audit tool, pre-agentic gh CLI telemetry collector, and CI parity runner.
- **Monetization & Control Plane**: Automated queue orchestration via Google Sheets + GitHub Actions and static showcase publishing.

## Commercial Terms & Templates

- [SLA (`SLA.md`)](SLA.md) — response targets, deliverable verification gates, and scope boundaries.
- [Consulting SOW Template (`CONSULTING-SOW-TEMPLATE.md`)](CONSULTING-SOW-TEMPLATE.md) — statement of work template with milestones, acceptance tests, IP terms, and FR/EU invoicing notice.
- [Commercial Overview (`LICENSE-COMMERCIAL.md`)](LICENSE-COMMERCIAL.md) — open-source MIT code remains free; paid fees cover bespoke engineering and hosted services.

## Honest Limits

- Under `-ffast-math` + `libmvec` AVX2 at `128 MiB` R+W, SPEAR C99 narrows to `1.13x–1.63x` (memory-bandwidth bound); large C99 speedups (`6.62x–14.32x`) apply under strict IEEE builds.
- CUDA, Triton, and WGSL emitters are static/lint-verified only (`gpu_runtime=unverified`).
- All open-source code stays MIT-licensed; commercial fees cover packaged bundles, bespoke engineering sprints, and dataset calibrations.
