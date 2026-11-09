# ⚖️ Licensing & Tiered Open-Core Architecture

> **Breadcrumbs**: [Home](Home) > Open-Core Licensing & Grants > **Licensing & Open-Core Model**

The **Agent Economic Protocol (AeP)** operates on a **Tiered Open-Core Licensing Model** designed to maximize developer adoption, academic open-source grant qualification, and peer-review reproducibility — while fiercely defending core mathematical and protocol innovations against proprietary cloud commoditization.

---

## 🏛️ The 3-Tier Licensing & GitHub Repository Structure

All three tier repositories are provisioned inside the `AeP-Agent-Economic-Protocol` GitHub organization and kept strictly `Private` (`private: true`) until the Nonprovisional Omnibus Application is on file at the USPTO (with Background IP locked under GPG-signed tag `v6.1.0-background-ip-2026-10-30`):

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ TIER 1: COMMONS & DEVELOPER ECOSYSTEM (Apache License 2.0)                             │
│ Repo: AeP-Agent-Economic-Protocol/aep-commons-apache (Private until Omnibus filing)    │
│ 100% Free & Open Source for all developers, researchers, and commercial integrators.   │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ • sdk/python (PyPI: aep-sdk) & sdk/typescript (npm: @aep/sdk)                          │
│ • core/protocol/attestation-verifier   (Multi-cloud TEE quote verifiers, Apache-2.0)   │
│ • core/protocol/aep-telemetry-server   (Streaming anomaly detection & severance)       │
│ • core/protocol/aep-tee-drivers        (Hardware TEE driver abstractions, Apache-2.0)  │
│ • Tests_and_Simulations/secsat_laboratory (GMU SECSAT academic evaluation harnesses)   │
│ • tools/ai_review                      (Autonomous red-team scanning & fuzzing engine) │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ TIER 2: PROTOCOL CORE & RISK ENGINE (Business Source License / BUSL-1.1)               │
│ Repo: AeP-Agent-Economic-Protocol/aep-protocol-core-busl (Private until Omnibus)       │
│ Source-Available. Free for research, academia, and non-commercial local testing.       │
│ Prohibits unauthorized commercial cloud hosting. Converts to AGPL-3.0 on 2029-05-04.   │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ • core/core (rust_core) & core/core/aep-core (#![no_std] Complete Mediation engine)    │
│ • core/core/aep-math                   (#![no_std] I64F64 math & coupled filter)       │
│ • core/core/aep-enclave                (#![no_std] enclave container & key zeroization)│
│ • core/protocol/aep-journal            (#![no_std] tamper-evident PoPC Merkle journal) │
│ • core/core/aep-simulator              (Local deterministic simulation harness)        │
│ • core/protocol/garch-risk-engine      (Fixed-point GARCH(1,1) volatility predictor)   │
│ • core/protocol/commitments            (Deterministic SHA-256/SHA3-256 commitments)    │
│ • core/protocol/knn-mesh               (P2P threat consensus & candidate sorting)      │
│ • core/protocol/oracle-engine          (Consensus price aggregation & median midpoint) │
│ • core/protocol/gpu-bridge             (CUDA/GPU accelerated metrology bridge)         │
│ • core/protocol/aep-swarm-adaptor      (Swarm BFT task auction & role coherence)       │
│ • core/protocol/tee-proofs             (Cryptographic TEE & PoPC proof generation)     │
│ • core/protocol/aep-wasm               (Deterministic WebAssembly verifier runtime)    │
│ • core/protocol/aep-mcp-server         (Complete Mediation MCP governance server)      │
│ • core/protocol/aep-pyo3-bridge        (Isolated PyO3 FFI serialization bridge)        │
│ • core/compliance                      (Sovereign compliance & conformity records)     │
│ • core/simulations/engine              (Parallel GPU/CPU Merkle tree state transitions)│
│ • core/aep-fpou-verify                 (10^7-step OU & GARCH(1,1) error-bound verifier)│
├────────────────────────────────────────────────────────────────────────────────────────┤
│ TIER 3: ENTERPRISE PLATFORM & DEFENSE (Proprietary Commercial)                         │
│ Repo: AeP-Agent-Economic-Protocol/aep-enterprise-enclave (Strictly Private)            │
│ Closed-Source. Regulated enterprise & defense licensing ($5,000–$8,000/enclave/yr).    │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ • core/core/aep-enclave (Production)   (Production CVM hardware enclave images)        │
│ • core/core/aep-firmware-rp2350        (#![no_std] RP2350 hardware interlock firmware) │
│ • Cloud Fleet Orchestrator             (Turnkey enterprise governance & PoPC console)  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 💼 Enterprise Commercial Pricing (`BUSL-1.1` Production Exemption)

Regulated financial institutions, cloud infrastructure operators, and defense integrators license production hardware enclave builds (`--features real-tee`), **Proof of Physical Consequence (PoPC)** audit/insurability packs, and SLAs at **$5,000–$8,000 per authority signing key / protected enclave per year**:

| Commercial Tier | Annual Commitment | Scope & Included Capabilities |
| :--- | :---: | :--- |
| **Developer & Academic Research** | **$0 / year** | Full access to Apache-2.0 SDKs/verifiers and source-available `BUSL-1.1` core for non-production research & local evaluation |
| **Target Enterprise Pilot (10 Keys)** | **$50,000 / year** | Target production pilot license for up to **10 protected hardware enclaves / isolated authority signing keys**, PoPC compliance reporting, and integration SLA |
| **Target Regulated Enterprise Fleet** | **$250,000+ / year** | Target production license for **30–50+ protected enclaves**, multi-TEE quorum orchestration, custom conformity packs, and enterprise SLAs (Initial Beachhead SAM $\approx\$125\text{M/yr}$ across 500 regulated firms) |
| **Embedded Hardware Interlock OEM** | **Custom OEM** | Per-unit licensing for the `#![no_std]` `RP2350` physical circuit-breaker interlock ($\approx\$21$ COTS BOM: `RP2350 + INA260 + PROFET+ + TPL5010 + ISO7721`) |

---

## 🎓 NSF Grant Alignment & Open-Source Grant Eligibility

The open-core architecture is specifically engineered to satisfy the dissemination requirements of four federal grant programs:

| Grant Program | Open-Core Eligibility |
| :--- | :--- |
| **NSF STTR Phase I** (TIP / CISE) | Tier 1 Apache 2.0 SDKs satisfy mandatory "broader impact" open dissemination requirements; structured customer discovery interviews (30–100 CROs, CISOs, quant trading risk heads, and cyber-insurers) are scheduled for Phase I (NSF Beat-the-Odds Boot Camp / I-Corps) |
| **NSF STTR Phase II** (Commercialization Bridge) | Tier 2 BUSL academic access satisfies co-PI research independence standards |
| **NSF POSE** (Pathways to Open-Source Ecosystems) | Tier 1 satisfies OSI-approved license requirements for ecosystem sustainability grants |
| **DARPA / IARPA AI Safety Programs** | Tier 1 + GMU SRA access enables government-sponsored academic reproducibility audits |

---

## 🏫 GMU SRA Research Access Protocol

Under the executed **Sponsored Research Agreement (SRA)** with George Mason University (PI: **Dr. Xiaokuan Zhang**, SECSAT Lab), academic researchers receive privileged access to evaluate the full protocol stack:

1. **Tier 1 Access** (Immediate, no request needed): Clone the public repository and install `aep-sdk` via PyPI / npm
2. **Tier 2 Evaluation Access** (Research request): Submit a brief research scope statement to `stephen@aep-labs.com` with your GMU institutional email. Access credentials are granted within 24 hours.
3. **Tier 2 Formal Evaluation Credentials** (ACM/USENIX/IEEE Artifact Review): Submit through the official artifact review portal. AeP Labs will provide a Docker image with pre-configured Tier 2 dependencies.
4. **Tier 3 Defense Collaboration** (IARPA / DoD): Contact AeP Labs directly for formal NDA and technology transfer discussions.

---

## 🎯 Strategic Alignment: Conference Artifact Evaluation

The public open-core architecture is structured to earn **Artifact Evaluated & Reusable** badges from:

1. **ACM CCS** — *ACM SIGOPS Conference on Computer and Communications Security*: Tier 1 + Tier 2 code satisfies the "Artifact Available" (Bronze) and "Artifact Functional" (Silver) criteria. Tier 2 Docker image satisfies "Results Reproduced" (Gold).
2. **USENIX Security** — All Tier 1 crates and SDKs include Cargo, `pytest`, and `npm test` targets for one-command reproducibility.
3. **IEEE S&P (Oakland)** — The `Tests_and_Simulations/secsat_laboratory/` harness provides the standardized evaluation environment required for the 50-probe red-team tournament replication.

---

## 🛡️ Patent Coverage & Statutory Notice

The Agent Economic Protocol (AeP), its thermodynamic bonding mechanisms, hardware-enforced circuit breakers, Proof of Physical Consequence (PoPC), and sovereign TEE identity architectures are protected under U.S. and international patent law:

**Nonprovisional Utility Application**: U.S. Nonprovisional Omnibus Patent Application (`35 U.S.C. § 111(a)`, in preparation):
> *"Spatio-Temporal Proof of Physical Consequence (PoPC) for Sovereign Hardware-Enforced Behavioral Entropy Halting in Autonomous Computational Workloads"*
>
> Sole Inventor: **Stephen D. Smith** | Customer No.: **225171** | Status: **Patent Pending**

**Domestic Priority Claims (35 U.S.C. § 119(e))**:

| # | Provisional Application No. | Filing Date |
| :---: | :--- | :---: |
| 1 | U.S. Provisional Application No. **63/939,634** | December 12, 2025 |
| 2 | U.S. Provisional Application No. **63/940,806** | December 15, 2025 |
| 3 | U.S. Provisional Application No. **63/948,978** | December 26, 2025 |
| 4 | U.S. Provisional Application No. **63/948,999** | December 26, 2025 |
| 5 | U.S. Provisional Application No. **63/962,519** | January 17, 2026 |
| 6 | U.S. Provisional Application No. **63/999,618** | March 8, 2026 |

### ⚠️ Reservation of Patent Rights (Open-Core Carve-Out)

Notice is hereby given under **35 U.S.C. § 287(a)**:

1. **Scope of Permissive License**: The Apache 2.0 license governing Tier 1 client SDKs grants rights solely to use, link, and integrate client-side interface headers and API wrappers.
2. **Exclusion of Core Patent Claims**: Tier 1 open-source licenses do **NOT** grant, convey, or imply any license, covenant not to sue, or assignment of patent rights to the underlying AeP Protocol Core, Thermodynamic Bonding Curve algorithms, hardware circuit-breaker firmware interrupts ($S_{\text{halt}}$), RFC 6962 Merkle audit commitment trees, or multi-TEE consensus engines claimed in the aforementioned patent applications.
3. **Commercial & Cloud Gating**: Any cloud provider, hyperscaler, or enterprise deploying autonomous agent execution environments utilizing entropy-based collateral scaling, hardware-enforced thermodynamic halting, or PoPC attestation must obtain an express Tier 2 (BUSL-1.1) or Tier 3 Commercial Patent License from AeP Labs.

For commercial production licensing, enterprise SLAs, and defense integration, contact `stephen@aep-labs.com` or consult the [AeP Commercial License Specification](https://github.com/AeP-Agent-Economic-Protocol/AeP-Sentinel/blob/main/COMMERCIAL_LICENSE.md).
