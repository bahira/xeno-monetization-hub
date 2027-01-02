# Statement of Work (SOW) Template — XENO / XPv4 / SPEAR Consulting

> Copy and complete bracketed fields prior to signature. Open-source repositories stay MIT-licensed under [LICENSE](LICENSE); this template governs paid custom engineering only.

- **SOW Reference:** `[SOW-YYYY-NNN]`
- **Date:** `[YYYY-MM-DD]`
- **Provider:** Romain Abdel-Aal (`bahira` / `Levier-IA`) — `romain@levier-ia.fr`
- **Client:** `[Legal entity name, registered address, VAT ID if EU]`
- **Governing SLA:** [SLA.md](SLA.md)

## 1. Objective & Scope

Describe the exact target function, model, container, or runtime:

- **Target workload / repo / commit:** `[e.g., matvec kernel, safetensors model, ABI version]`
- **Hardware & toolchain target:** `[e.g., x86_64 AVX2, ARM64 NEON, WASM32 SIMD128, MCU Cortex-M]`
- **Out of scope:** `[e.g., GPU runtime certification unless hardware access is explicitly provided]`

## 2. Deliverables & Acceptance Gates

| # | Deliverable | Exact Falsifiable Acceptance Command / Threshold | Due Date |
| :--- | :--- | :--- | :--- |
| 1 | `[Source / header / WASM / report]` | `[e.g., gcc -std=c99 -Wall -Wextra -Werror, max_err <= ...]` | `[YYYY-MM-DD]` |
| 2 | `[Parity & benchmark artifact]` | `[e.g., before/after stdout + hardware spec + SHA-256]` | `[YYYY-MM-DD]` |

## 3. Honest Technical Assumptions

- Client supplies representative non-confidential test vectors (or executes acceptance commands inside Client infrastructure under NDA).
- Negative results are reported verbatim: if a workload is bandwidth-bound or fails an exactness gate, no unverified speedup claim is made.

## 4. Fees, Invoicing & Tax (FR / EU)

- **Engagement type:** `[ ] 24h Sprint (€490)` · `[ ] Dataset Calibration (€300+)` · `[ ] Fixed-Fee Project (€[AMOUNT])` · `[ ] Retainer`
- **Payment terms:** `[e.g., 50% kickoff / 50% upon acceptance, net 15 days]` via bank transfer / payment link issued on invoice.
- **VAT / Tax note:** Applicable French/EU VAT rules (or B2B reverse charge / export exemption) are stated on the issued invoice.

## 5. Intellectual Property & Confidentiality

- Pre-existing MIT open-source components remain MIT-licensed.
- Custom deliverables created exclusively for Client are licensed or assigned to Client upon full payment, as checked here: `[ ] Perpetual non-exclusive license` / `[ ] Assignment excluding Provider background IP`.
- Confidentiality obligations apply to Client weights, datasets, and benchmarks for `[24]` months.

## 6. Signatures

- **Provider:** `[Name / Title / Date / Signature]`
- **Client:** `[Name / Title / Date / Signature]`
