# Service Level Agreement (SLA) — XENO & SPEAR Commercial Engagements

This SLA applies solely to paid commercial agreements referencing this document (it does not modify or restrict the MIT License in [LICENSE](LICENSE)).

## 1. Covered Offers & Response Targets

| Offer | Delivery / Response Target | Verification Gate |
| :--- | :--- | :--- |
| **Express BF16 / C-AVX2 Audit (€99)** | 2 business days from intake data receipt | Written report with reproducible shape/memory estimates |
| **24h Custom Kernel Sprint (€490)** | 24 business hours from spec sign-off | `-std=c99 -Wall -Werror` (`-Wpedantic` for MCU), parity report, before/after bench |
| **Pro 24-Kernel WASM32 SIMD128 Pack (€39)** | Instant / 1 business day fulfillment | 0-import `f32x4` modules + TypeScript definitions + `AudioWorkletProcessor` |
| **Dataset Calibration (€300+)** | 3–5 business days (scoped in SOW) | `0` FN filter or `0`-mismatch learned index / SQNR report on supplied fixtures |
| **Hosted MCP API (€19/mo)** | Best-effort 99.0% monthly availability; 1 business day email support | Self-hostable alternative via [`Dockerfile.mcp`](https://github.com/bahira/superspear/blob/main/Dockerfile.mcp) |
| **Enterprise Consulting** | Defined per signed [SOW](CONSULTING-SOW-TEMPLATE.md) | Acceptance criteria agreed prior to kickoff |

Business hours: Monday–Friday, 09:00–18:00 CET/CEST (Paris, France), excluding French public holidays.

## 2. Exclusions & Honest Limits

- GPU runtime performance (`CUDA`, `Triton`, `WGSL`) is excluded unless target hardware access and acceptance benchmarks are explicitly written into the SOW; static emitters are tagged `gpu_runtime=unverified`.
- Memory-bandwidth-bound workloads under `-ffast-math` + `libmvec` may show reduced C99 speedups (`1.13x–1.63x` at `128 MiB` R+W).
- Hosted MCP API downtime caused by upstream cloud providers, DNS, or abuse rate-limiting is excluded from uptime targets.

## 3. Remedies & Escalation

- Missed delivery targets on fixed-scope sprints qualify for a full remediation pass or pro-rata refund/credit agreed in writing.
- Support contact: `romain@levier-ia.fr` (include order/SOW reference and minimal reproducer).

## 4. Billing & EU/FR Tax Notice

- Payment via Ko-fi (micro-packs/sprints) or written invoice (bank transfer / payment link issued on request; automated Stripe/Polar checkout not yet provisioned).
- French/EU VAT treatment is confirmed on the final invoice prior to payment based on customer status (FR domestic vs EU B2B reverse charge vs outside EU).
