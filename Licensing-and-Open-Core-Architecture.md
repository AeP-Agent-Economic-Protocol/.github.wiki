# Licensing & Tiered Open-Core Architecture

<!-- AEP_TIER_BANNER -->
> **AeP Labs Public Organization Documentation**: Overview of the 3-tier Open-Core licensing architecture (`Apache-2.0` client SDKs and verifiers, `BUSL-1.1` protocol core, and Commercial Enterprise enclaves) and patent-pending portfolio (6 U.S. Provisional Patent Applications; USPTO Customer `#225171`).

> **Breadcrumbs**: [Home](Home) > **Licensing & Open-Core Model**

The **Agent Economic Protocol (AeP)**, solely conceived and authored by **AeP Labs** (`5191 78th St Cir E, Bradenton, FL 34203` | SAM.gov UEI: `Q4AXQU1JK7A7` | CAGE: `1A8N0`), operates on a **3-Tier Open-Core Licensing Model**:

---

## 1. Functional License Tier Overview

All source repositories in the `AeP-Agent-Economic-Protocol` organization are maintained as **Private** prior to USPTO Nonprovisional Omnibus filing confirmation:

| Tier | License | Post-Filing Access Posture & Functional Scope |
| :--- | :--- | :--- |
| **Tier 1: Client SDKs & Stateless Verifiers** | **`Apache-2.0`** | **Public Open Source** *(post-filing)*: Thin Python and TypeScript client SDKs, RFC 8785 JSON Canonicalization Scheme (JCS) helpers, Envoy/API header middleware, and stateless multi-cloud TEE quote and Proof of Physical Consequence (PoPC) receipt verifiers. |
| **Tier 2: Protocol Core & Sequential Risk Engine** | **`BUSL-1.1`** | **Gated Source-Available**: Zero-OS-bloat deterministic 128-bit fixed-point sequential math kernel (`Ornstein-Uhlenbeck (OU)`, `GARCH(1,1)`, `Page's CUSUM`), tamper-evident Merkle audit journal, streaming telemetry proxy, hardware attestation parsers, Model Context Protocol (MCP) complete-mediation server, and formal/numerical verification suites (`1,273` static tests, `40` Kani bounded model-checking proofs, `9` user-space `dudect` timing suites, and `10^7`-step fixed-point error-bound verification). Free for accredited academic research and non-production local evaluation. |
| **Tier 3: Production Hardware Enclaves & Edge Interlocks** | **`Commercial Enterprise License`** | **Permanently Private Commercial**: Production bare-metal and Confidential VM enclave custodian runtimes (AWS Nitro Enclaves, hostile-hypervisor `AMD SEV-SNP` including Azure `Standard_DC2as_v5` and AWS EC2 SEV-SNP, `Intel Xeon TDX`, and `NVIDIA Hopper H100 / Blackwell B200` CC with `SPDM 1.2`), embedded `~$21` COTS physical power-cutoff interlock firmware (`RP2350 + INA260 + PROFET+ + TPL5010 + ISO7721`), PoPC insurability/audit packs, and enterprise SLAs. |

---

## 2. TRL 4 Validation Baseline & Sole Inventorship

- **Measured (TRL 4) vs. Phase I Targets**: Local OS loopback TCP software stream severance measured `0.62 ms` (`0.6188 ms`) p99 (`0.48 ms` p50; `1.73 ms` p99 with synchronous disk PoPC receipt persistence) across `24` adversarial and `12` concurrent benign streams (`0` false halts; `simulation=true`, outside a hardware TEE). Phase I milestones target `<50 µs` full in-enclave mediation scoring and `<1 ms` COTS physical power cutoff.
- **Sole Inventorship & Prospective Partners**: `100%` of AeP Labs background IP and source code is solely conceived and authored by founder **Stephen D. Smith** (`AeP Labs`). George Mason University (`SECSAT Lab`) is solely a prospective Phase I independent benchmarking and red-team subawardee (no sponsored research agreement executed; zero background-IP ownership or license).

---

## 3. Enterprise Commercial Licensing

Regulated enterprises license production hardware enclave builds, PoPC audit/insurability packs, and SLAs at **\$5,000–\$8,000 per authority signing key / protected enclave per year** (with isolated per-stream state; target **\$50,000/yr 10-key pilots** scaling to **\$250,000+/yr enterprise deployments**). Structured customer discovery interviews (30–100 CROs, CISOs, quant trading risk heads, and cyber-insurers) are scheduled for Phase I under the NSF Beat-the-Odds Boot Camp / I-Corps curriculum; none are claimed completed. AeP Labs licenses software and enclave builds under contractual SLAs and never provides startup financial loss indemnification.

---

## 4. Patent-Pending Notice & `Apache-2.0 § 3` Scope Reservation

- **Patent Portfolio Status**: Patent-pending (**6 U.S. Provisional Patent Applications; USPTO Customer `#225171`**), with the consolidated **U.S. Nonprovisional Omnibus Application** (`35 U.S.C. § 111(a)`) in preparation under standard nonprovisional examination. Sole Inventor: **Stephen D. Smith** | Applicant / DBA: **AeP Labs**.
- **Strict Scope of `Apache-2.0 § 3` Patent Grant (Tier 1 Works Only)**: Under Section 3 of the Apache License, Version 2.0, any patent license applies **solely** to patent claims necessarily infringed by Tier 1 Contributions standing alone. Nothing in Tier 1 grants any express or implied license, exhaustion, or covenant not to sue under any patent claims covering Tier 2 (`BUSL-1.1`) or Tier 3 (`Commercial Enterprise License`) in-enclave Complete Mediation, deterministic fixed-point sequential behavioral detection (`OU`, `GARCH(1,1)`, `Page's CUSUM`), volatile enclave key custody, hardware interlock actuation, or Proof of Physical Consequence (PoPC) generation.

For commercial licensing, academic evaluation access, or federal/defense inquiries, contact `stephen@aep-labs.com` (**AeP Labs**, `5191 78th St Cir E, Bradenton, FL 34203`).
