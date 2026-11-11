# ⚖️ Licensing & Tiered Open-Core Architecture

<!-- AEP_TIER_BANNER -->
> **AeP Labs Public Organization Documentation**: Overview of the 3-tier Open-Core licensing architecture (`Apache-2.0` client verifiers, `BUSL-1.1` protocol core, and Commercial Enterprise enclaves) and patent-pending portfolio (USPTO Customer `#225171`).


> **Breadcrumbs**: [Home](Home) > Open-Core Licensing & Grants > **Licensing & Open-Core Model**

The **Agent Economic Protocol (AeP)**, developed by **AeP Labs** (`5191 78th St Cir E, Bradenton, FL 34203` | SAM.gov UEI: `Q4AXQU1JK7A7` | CAGE: `1A8N0`), operates on a **Tiered Open-Core Licensing Model** designed to support developer integration, academic grant qualification, and peer-review reproducibility—while protecting core mathematical, cryptographic, and hardware-containment innovations under `BUSL-1.1` and commercial enclave licensing.

---

## 🏛️ The 3-Tier Licensing & GitHub Repository Structure

All three tier repositories are provisioned inside the `AeP-Agent-Economic-Protocol` GitHub organization and kept strictly `Private` (`private: true`) until the U.S. Nonprovisional Omnibus Patent Application is on file at the USPTO (with Background IP locked under GPG-signed tag `v6.1.0-background-ip-2026-10-30`):

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ TIER 1: COMMONS & DEVELOPER ECOSYSTEM (Apache License 2.0)                             │
│ Repo: AeP-Agent-Economic-Protocol/aep-commons-apache (Private until Omnibus filing)    │
│ Permissive client interfaces, stateless quote verifiers, and evaluation harnesses.     │
│ NOTE: Apache-2.0 § 3 patent grant is bounded strictly to each Tier 1 Work as shipped.  │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ • sdk/python (PyPI: aep-sdk) & sdk/typescript (npm: @aep/sdk client wrappers)          │
│ • core/protocol/attestation-verifier   (Stateless TEE quote verifiers, Apache-2.0)     │
│ • Tests_and_Simulations/secsat_laboratory (GMU SECSAT academic evaluation harnesses)   │
│ • tools/ai_review                      (Adversarial static analysis & audit harness)   │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ TIER 2: PROTOCOL CORE & RISK ENGINE (Business Source License / BUSL-1.1)               │
│ Repo: AeP-Agent-Economic-Protocol/aep-protocol-core-busl (Private until Omnibus)       │
│ Source-Available. Free for academic research and non-production local evaluation.      │
│ Prohibits unauthorized commercial production use. Converts to AGPL-3.0 on 2029-05-04.  │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ • core/core (rust_core, std) & core/core/aep-core (#![no_std] Complete Mediation)      │
│ • core/core/aep-math                   (#![no_std] I64F64 math, crate aep-math-core)   │
│ • core/protocol/aep-journal            (#![no_std] tamper-evident PoPC Merkle journal) │
│ • core/core/aep-simulator              (Caller-scoped deterministic simulation harness)│
│ • core/protocol/aep-tee-drivers        (Hardware TEE drivers & PoPC actuator signing)  │
│ • core/protocol/aep-telemetry-server   (Streaming anomaly detection & severance daemon)│
│ • core/protocol/garch-risk-engine      (Fixed-point GARCH(1,1) volatility predictor)   │
│ • core/protocol/commitments            (Deterministic SHA-256/SHA3-256 commitments)    │
│ • core/protocol/knn-mesh               (P2P threat consensus & candidate sorting)      │
│ • core/protocol/oracle-engine          (Consensus price aggregation & median midpoint) │
│ • core/protocol/gpu-bridge             (CUDA / SPDM 1.2 accelerated metrology bridge)  │
│ • core/protocol/aep-swarm-adaptor      (Swarm BFT task auction & role coherence)       │
│ • core/protocol/tee-proofs             (Cryptographic TEE & PoPC commitment tooling)   │
│ • core/protocol/aep-wasm               (BUSL-1.1 non-production WebAssembly runtime)   │
│ • core/protocol/aep-mcp-server         (Complete Mediation MCP governance server)      │
│ • core/protocol/aep-pyo3-bridge        (Isolated PyO3 FFI serialization bridge)        │
│ • core/compliance                      (Regulatory conformity & calibration records)   │
│ • core/simulations/engine              (Parallel Sparse Merkle Tree batch engine)      │
│ • core/aep-fpou-verify                 (10^7-step OU & GARCH(1,1) error-bound verifier)│
├────────────────────────────────────────────────────────────────────────────────────────┤
│ TIER 3: ENTERPRISE ENCLAVE & HARDWARE INTERLOCK (LicenseRef-AeP-Commercial)            │
│ Repo: AeP-Agent-Economic-Protocol/aep-enterprise-enclave (Strictly Private)            │
│ Proprietary Commercial License (permanent commercial terms; never open-source).        │
│ Regulated enterprise & defense licensing ($5,000–$8,000 / enclave or key / year).      │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ • core/core/aep-enclave                (#![no_std] SEV-SNP/TDX/Nitro/GPU TEE enclave)  │
│ • core/core/aep-firmware-rp2350        (#![no_std] RP2350 in-line interlock firmware)  │
│ • Cloud Fleet Orchestrator             (Managed enterprise governance & PoPC console)  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 💼 Enterprise Commercial Pricing (`BUSL-1.1` Production Exemption & Tier 3)

Regulated financial institutions, cloud infrastructure operators, and defense integrators license production hardware enclave builds (`--features real-tee` on Intel Xeon TDX, AMD EPYC SEV-SNP, AWS Nitro Enclaves, and NVIDIA Hopper H100 / Blackwell B200 CC), **Proof of Physical Consequence (PoPC)** audit/insurability packs (including **attested evidence of key zeroization** for volatile authority keys never exported or sealed, with isolated per-stream state), and SLAs at **\$5,000–\$8,000 per authority signing key / protected enclave per year**. *(Note: Pilot and enterprise fleet figures below represent commercial targets; structured customer discovery interviews with 30–100 CROs, CISOs, quant trading risk heads, and cyber-insurers are scheduled for Phase I under the NSF Beat-the-Odds Boot Camp / I-Corps curriculum. AeP Labs licenses software and enclave builds under contractual SLAs and never provides financial loss indemnification.)*

| Commercial Tier | Annual Commitment | Scope & Included Capabilities |
| :--- | :---: | :--- |
| **Developer & Academic Research** | **\$0 / year** | Access to `Apache-2.0` client SDKs/verifiers and source-available `BUSL-1.1` core for non-production research & local evaluation |
| **Target Enterprise Pilot (10 Keys)** | **\$50,000 / year** *(Target)* | Target production pilot license for up to **10 protected hardware enclaves / isolated authority signing keys**, PoPC compliance reporting, and integration SLA |
| **Target Regulated Enterprise Fleet** | **\$250,000+ / year** *(Target)* | Target production license for **30–50+ protected enclaves**, multi-TEE quorum orchestration, conformity packs, and enterprise SLAs (Initial Beachhead SAM $\approx$ \$125M/yr across ~500 U.S./EU algorithmic trading, digital-asset custody, and Tier-1/2 banking firms; sized against ~3,300 FINRA-registered broker-dealers per *FINRA Industry Snapshot, 2025*, ~4,500 FDIC/OCC-supervised institutions per *FDIC Quarterly Banking Profile, 2025*, and enterprise AI governance spend projections per *Gartner Forecast: AI Trust, Risk and Security Management, 2024*) |
| **Embedded Hardware Interlock OEM** | **Custom OEM** | Per-unit commercial licensing for the `#![no_std]` `RP2350` in-line physical circuit-breaker interlock ($\approx$ \$21 COTS prototype BOM: `RP2350 + INA260 + PROFET+ + TPL5010 + ISO7721`) |

---

## 🎓 NSF Grant Alignment & Open-Source Grant Eligibility

The open-core architecture is structured to support the dissemination requirements of federal research programs:

| Grant Program | Open-Core Alignment |
| :--- | :--- |
| **NSF STTR Phase I** (TIP / CISE) | Tier 1 `Apache-2.0` client SDKs support open developer dissemination; structured customer discovery interviews (30–100 CROs, CISOs, quant trading risk heads, and cyber-insurers) are scheduled for Phase I (NSF Beat-the-Odds Boot Camp / I-Corps) |
| **NSF STTR Phase II** (Commercialization Bridge) | Tier 2 `BUSL-1.1` academic evaluation access supports co-PI university research reproducibility |
| **NSF POSE** (Pathways to Open-Source Ecosystems) | Tier 1 provides OSI-approved `Apache-2.0` client and verifier libraries for ecosystem integration |
| **DARPA / IARPA AI Safety Programs** | Tier 1 + GMU SRA evaluation access enables government-sponsored academic reproducibility audits |

---

## 🏫 GMU SRA Research Access Protocol

Under the Sponsored Research Agreement (SRA) framework with George Mason University (PI: **Dr. Xiaokuan Zhang**, SECSAT Lab), academic researchers evaluate the protocol stack across clear tier boundaries:

1. **Tier 1 Access**: Clone the `aep-commons-apache` repository (upon post-Omnibus public release) and install `aep-sdk` via PyPI / npm.
2. **Tier 2 Academic Evaluation Access**: Submit a brief research scope statement to `stephen@aep-labs.com` from an accredited institutional email for non-production research access under `BUSL-1.1`.
3. **Tier 2 Conference Artifact Evaluation** (ACM / USENIX / IEEE Artifact Review): Provided via reproducible evaluation containers for program-committee artifact review.
4. **Tier 3 Regulated & Defense Evaluation** (DoD / Federal): Contact **AeP Labs** (`CAGE: 1A8N0`, `UEI: Q4AXQU1JK7A7`) directly for NDA and commercial evaluation licensing.

---

## 🎯 Strategic Alignment: Conference Artifact Evaluation

The open-core split is organized to support academic **Artifact Evaluation** workflows at:

1. **ACM CCS** — *ACM SIGSAC Conference on Computer and Communications Security*: Tier 1 + non-production Tier 2 evaluation artifacts support functional and reproducibility review.
2. **USENIX Security** — Workspace Cargo, `pytest`, and `npm test` targets support automated local verification.
3. **IEEE S&P (Oakland)** — The `Tests_and_Simulations/secsat_laboratory/` harness provides a standardized benchmark environment for red-team replication.

---

## 🛡️ Patent-Pending Coverage & Statutory Reservation Notice

Technologies in the Agent Economic Protocol (AeP)—including in-line hardware Complete Mediation, deterministic `I64F64` sequential risk telemetry, Proof of Physical Consequence (PoPC), dynamic collateral bonding, and cryptographic authority containment—are **patent-pending**:

**U.S. Nonprovisional Utility Application (`35 U.S.C. § 111(a)`)**:
> *"Hardware-Isolated Execution Governance, Deterministic Fixed-Point Risk Telemetry, Cryptographic Authority Containment, and Automated Actuarial Underwriting for Autonomous Agents"*
>
> Sole Inventor: **Stephen D. Smith** | Applicant / DBA: **AeP Labs** | USPTO Customer No.: **225171** | Status: **In Preparation (Standard Nonprovisional Examination; Patent-Pending via 6 Filed U.S. Provisional Applications below)**

**Filed Domestic Priority Applications (`35 U.S.C. § 119(e)`)**:

| # | U.S. Provisional Application No. | Filing Date |
| :---: | :--- | :---: |
| 1 | U.S. Provisional Application No. **63/939,634** | December 12, 2025 |
| 2 | U.S. Provisional Application No. **63/940,806** | December 15, 2025 |
| 3 | U.S. Provisional Application No. **63/948,978** | December 26, 2025 |
| 4 | U.S. Provisional Application No. **63/948,999** | December 26, 2025 |
| 5 | U.S. Provisional Application No. **63/962,519** | January 17, 2026 |
| 6 | U.S. Provisional Application No. **63/999,618** | March 8, 2026 |

### ⚠️ Reservation of Patent & Trade-Secret Rights (Apache-2.0 § 3 Open-Core Boundary)

1. **Patent-Pending Status & Statutory Rights Reservation**: All inventions referenced herein are currently **patent-pending**. AeP Labs expressly reserves all provisional rights under **35 U.S.C. § 154(d)** upon publication of the nonprovisional application and virtual patent-marking rights under **35 U.S.C. § 287(a)** upon patent issuance.
2. **Strict Scope of Apache-2.0 § 3 Patent Grant (Tier 1 Works Only)**: Under Section 3 of the Apache License, Version 2.0, any patent license granted by a contributor applies **solely** to patent claims licensable by that contributor that are **necessarily infringed by that contributor's Tier 1 Contribution(s) alone or by combination of such Contribution(s) with the specific Tier 1 Work (`aep-commons-apache`) to which such Contribution(s) were submitted**.
3. **Express Exclusion of Tier 2 (`BUSL-1.1`) & Tier 3 (`LicenseRef-AeP-Commercial`) Subject Matter**: Nothing in `aep-commons-apache`, `aep-sdk`, `@aep/sdk`, or this documentation grants, conveys, or implies any license, exhaustion, or covenant not to sue under any patent application or issued claim covering Tier 2 (`aep-protocol-core-busl`) or Tier 3 (`aep-enterprise-enclave`) inventions—including in-line enclave Complete Mediation (`aep-core`, `aep-enclave`), deterministic `I64F64` sequential anomaly filters (`aep-math-core`, `garch-risk-engine`), WebAssembly or FFI risk/bonding engines (`aep-wasm`, `aep-pyo3-bridge`), Proof of Physical Consequence minting (`aep-journal`, `tee-proofs`), embedded `RP2350` interlock firmware (`aep-firmware-rp2350`), or multi-TEE quorum orchestration. Client-side `ThermodynamicEngine` and `@aep/sdk/wasm` modules are provided strictly for non-production local simulation under `BUSL-1.1`.
4. **Commercial Production Licensing**: Any cloud provider, hyperscaler, financial institution, or enterprise deploying autonomous agent execution environments utilizing Tier 2 or Tier 3 runtime capabilities in production must obtain an express commercial license from **AeP Labs**.

For commercial production licensing, enterprise SLAs, and federal/defense inquiries, contact `stephen@aep-labs.com` (`AeP Labs`, `5191 78th St Cir E, Bradenton, FL 34203`).
