# AeP Labs — Public Organization & 3-Tier Open-Core Licensing Wiki

<!-- AEP_TIER_BANNER -->
> **AeP Labs Public Organization Documentation**: Overview of the 3-tier Open-Core licensing architecture (`Apache-2.0` client SDKs and verifiers, `BUSL-1.1` protocol core, and Commercial Enterprise enclaves) and patent-pending portfolio (6 U.S. Provisional Patent Applications; USPTO Customer `#225171`).

> **License Tier**: `Apache-2.0 / BUSL-1.1 / Commercial Enterprise License` | **Patent-Pending (AeP Labs)**: 6 U.S. Provisional Patent Applications (USPTO Customer `#225171`); consolidated U.S. Nonprovisional Omnibus Application in preparation under standard nonprovisional examination.

Welcome to the public organization documentation for **AeP Labs** (`https://aep-labs.com`). **AeP Sentinel** locks an autonomous AI agent's signing key inside an isolated hardware chip (cloud Trusted Execution Environment or `~$21` edge microcontroller) and evaluates cumulative behavior in deterministic 128-bit fixed-point arithmetic (`Ornstein-Uhlenbeck (OU)`, `GARCH(1,1)`, `Page's CUSUM`) before signing any action.

---

## Measured Baseline (TRL 4) vs. Phase I Targets

- **Sole Inventorship & Prospective Partners**: `100%` of AeP Labs background IP and codebase is solely conceived and authored by founder **Stephen D. Smith** (**AeP Labs**). George Mason University (`SECSAT Lab`) is solely a prospective Phase I independent benchmarking and red-team subawardee (no sponsored research agreement executed; zero background-IP ownership or license). AeP Labs is a prospective NIST AISIC black-box evaluation candidate (no CRADA executed; zero IP license granted).
- **Measured (TRL 4)**:
  - `1,273` static automated test definitions (`614` Rust incl. `9` `dudect`, `234` Python SDK, `15` API verifier, `208` TypeScript, `202` simulation/chaos), `40` Kani bounded model-checking proofs (`26` fixed-point math, `6` enclave custody/zeroization, `8` hardware quote/nonce bounds), and `9` user-space `dudect` timing suites (`20,000` samples/class, CI gate `|t| < 10`, no detected timing leakage).
  - `10^7`-step fixed-point determinism vs. 106-bit Dekker/Knuth Double-Double reference (`seed=42`): `2.93 × 10^-17` max OU error (`~324×` tighter than IEEE-754 `f64`), `2.04 × 10^-19` max exogenous `GARCH(1,1)` error (`5,308.8×` tighter), and `4.76 × 10^-15` max endogenous `GARCH(1,1)` error (`239.1×` tighter).
  - `0.62 ms` (`0.6188 ms`) p99 software stream severance (`0.48 ms` p50; `1.73 ms` p99 with synchronous disk PoPC receipt persistence) across `24` adversarial and `12` concurrent benign streams (`0` false halts) measured on the **local OS loopback TCP path (`simulation=true`, outside a hardware TEE)**.
- **Phase I Targets**: `<50 µs` full in-enclave mediation score target; `<1 ms` COTS edge microcontroller physical cutoff target; live bare-metal cloud TEE benchmarks on AWS Nitro Enclaves, AWS/Azure `Standard_DC2as_v5` (`AMD SEV-SNP`), Intel Xeon TDX, and NVIDIA Hopper H100 / Blackwell B200 CC (`SPDM 1.2`).

---

## Included Documentation Catalog

| Page | Technical Scope |
| :--- | :--- |
| [Licensing and Open Core Architecture](Licensing-and-Open-Core-Architecture) | 3-tier Open-Core licensing (`Apache-2.0` / `BUSL-1.1` / `Commercial Enterprise License`) and `Apache-2.0 § 3` patent carve-out. |
| [Glossary of Terms](Glossary-of-Terms) | Plain-English terminology overview across stateful sequential filters (`OU`, `GARCH(1,1)`, `Page's CUSUM`), hardware TEEs, Complete Mediation, `PoPC`, and Open-Core governance. |

---

## Licensing & Patent Boundary Summary

- **Corporate Identity**: **AeP Labs** (`5191 78th St Cir E, Bradenton, FL 34203` | SAM.gov UEI `Q4AXQU1JK7A7` | CAGE `1A8N0` | Primary NAICS `541715`).
- **Open-Core Patent Carve-Out (`Apache-2.0 § 3`)**: Open-source Tier 1 (`Apache-2.0`) client SDKs and stateless verifiers grant **no** implied or express patent license to AeP Labs' Tier 2 (`BUSL-1.1`) fixed-point risk kernel or Tier 3 Commercial Enterprise hardware enclave runtimes. See [Licensing & Open-Core Model](Licensing-and-Open-Core-Architecture).
