# Licensing & Tiered Open-Core Architecture

<!-- AEP_TIER_BANNER -->
> **AeP Labs Public Organization Documentation**: Overview of the 3-tier Open-Core licensing architecture (`Apache-2.0` client verifiers, `BUSL-1.1` protocol core, and Commercial Enterprise enclaves) and patent-pending portfolio (6 U.S. Provisional Applications; USPTO Customer No. 225171).

> **Breadcrumbs**: [Home](Home) > **Licensing & Open-Core Model**

The **Agent Economic Protocol (AeP)**, developed by **AeP Labs** (`5191 78th St Cir E, Bradenton, FL 34203` | SAM.gov UEI: `Q4AXQU1JK7A7` | CAGE: `1A8N0`), operates on a **3-Tier Open-Core Licensing Model**:

---

## 1. Repository & License Tier Overview

All code repositories in the `AeP-Agent-Economic-Protocol` organization are currently maintained as **Private** prior to USPTO Nonprovisional Omnibus filing confirmation:

| Tier | Repository | License | Post-Filing Access Posture & Scope |
| :--- | :--- | :--- | :--- |
| **Tier 1: Commons & Client SDKs** | `aep-commons-apache` | **`Apache-2.0`** | **Public Open Source** *(post-filing)*: Thin Python & TypeScript client SDKs, RFC 8785 JCS canonicalizers, and stateless multi-cloud TEE quote & PoPC receipt verifiers (`attestation-verifier`). |
| **Tier 2: Protocol Core** | `aep-protocol-core-busl` | **`BUSL-1.1`** *(converts to `AGPL-3.0` on `2029-05-04`)* | **Gated Source-Available**: `#![no_std]` fixed-point math/journal/core crates, hardware TEE drivers (`aep-tee-drivers`), streaming telemetry daemon (`aep-telemetry-server`), MCP mediation server, and formal/ academic verification harnesses. Available for accredited academic research and non-production technical evaluation. |
| **Tier 3: Enterprise & Defense** | `aep-enterprise-enclave` | **`COMMERCIAL_LICENSE.md`** | **Permanently Private Commercial**: Production Confidential VM enclave custodian runtime (`aep-enclave`), embedded hardware interlock firmware (`aep-firmware-rp2350`), Confidential Containers (CoCo) deployment packs, PoPC audit/insurability packs, and enterprise SLAs. |

---

## 2. Enterprise Commercial Licensing

Regulated enterprises license production hardware enclave builds, PoPC audit/insurability packs, and SLAs at **\$5,000–\$8,000 per authority signing key / protected enclave per year** (target **\$50,000/yr 10-key pilots** scaling to **\$250,000+/yr enterprise deployments**). Structured customer discovery interviews (30–100 CROs, CISOs, quant trading risk heads, and cyber-insurers) are scheduled for Phase I under the NSF Beat-the-Odds Boot Camp / I-Corps curriculum. AeP Labs licenses software and enclave builds under contractual SLAs and never provides startup financial loss indemnification.

---

## 3. Patent-Pending Notice & `Apache-2.0 § 3` Scope Reservation

- **Patent Portfolio Status**: Patent-pending (**6 U.S. Provisional Applications; USPTO Customer No. 225171**), with the consolidated **U.S. Nonprovisional Omnibus Application** (`35 U.S.C. § 111(a)`) in preparation under standard nonprovisional examination. Sole Inventor: **Stephen D. Smith** | Applicant / DBA: **AeP Labs**.
- **Strict Scope of `Apache-2.0 § 3` Patent Grant (Tier 1 Works Only)**: Under Section 3 of the Apache License, Version 2.0, any patent license applies **solely** to patent claims necessarily infringed by Tier 1 Contributions standing alone in `aep-commons-apache`. Nothing in Tier 1 grants any express or implied license, exhaustion, or covenant not to sue under any patent claims covering Tier 2 (`BUSL-1.1`) or Tier 3 (`LicenseRef-AeP-Commercial`) in-enclave Complete Mediation, deterministic fixed-point sequential behavioral detection, volatile enclave key custody, hardware interlock actuation, or Proof of Physical Consequence (PoPC) generation.

For commercial licensing, academic research access, or federal/defense inquiries, contact `stephen@aep-labs.com` (**AeP Labs**, `5191 78th St Cir E, Bradenton, FL 34203`).
