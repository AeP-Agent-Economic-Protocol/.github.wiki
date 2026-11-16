# Glossary & Terminology Overview

<!-- AEP_TIER_BANNER -->
> **AeP Labs Public Organization Documentation**: Overview of the 3-tier Open-Core licensing architecture (`Apache-2.0` client SDKs and verifiers, `BUSL-1.1` protocol core, and Commercial Enterprise enclaves) and patent-pending portfolio (6 U.S. Provisional Patent Applications; USPTO Customer `#225171`).

> **Breadcrumbs**: [Home](Home) > **Glossary of Terms**

Plain-English definitions of core architectural terms referenced across **AeP Labs** public materials (`https://aep-labs.com`):

---

### In-Line Complete Mediation (`ALLOW`, `DENY`, `MODIFY`, `STEP_UP`, `DEFER`)
An in-line hardware reference monitor architecture in which the autonomous agent's authority signing key is generated inside volatile Trusted Execution Environment (TEE) or microcontroller RAM—never exported and never sealed to persistent storage—and relying parties pin the attested public key, requiring every candidate action payload (canonicalized via RFC 8785 JCS) to traverse a deterministic fixed-point policy and sequential risk monitor (`ALLOW`, `DENY`, `MODIFY`, `STEP_UP`, `DEFER`) before any signature can be produced (`<50 µs` Phase I in-enclave score target).

### Proof of Physical Consequence (PoPC)
A hardware-attested cryptographic enforcement record binding pre-halt and post-halt enclave or physical state transitions (including attested evidence of key zeroization inside volatile enclave memory or physical current drop `ΔI` on the `~$21` COTS edge interlock) to a fresh anti-replay challenge nonce and tamper-evident RFC 6962 Merkle audit commitment for relying parties, auditors, and cyber-insurers.

### Deterministic Fixed-Point Arithmetic
Integer-backed 128-bit `I64F64` fixed-point execution (embedded and core library crates with zero OS bloat and zero floating-point drift) eliminating IEEE-754 rounding divergence across heterogeneous `x86_64`, `ARM64`, and microcontroller architectures (`2.93 × 10^-17` max OU error and `2.04 × 10^-19` max exogenous GARCH(1,1) error over `10^7` steps vs. a 106-bit Dekker/Knuth Double-Double reference).

### Stateful Sequential Drift & Volatility Detection
Stateful sequential statistical filters running in deterministic `I64F64` fixed-point execution—specifically **Ornstein-Uhlenbeck (OU)** mean-reversion tracking, stationary **GARCH(1,1)** conditional volatility filtering, and **Page's CUSUM** cumulative drift monitoring—contrasting with static transaction limits and static allowlists to detect gradual "boiling-frog" behavioral drift, volatility clustering, and correlated multi-agent anomalies prior to signing.

### Trusted Execution Environment (TEE) & Confidential VM (CVM)
Hardware-isolated execution environments (`AMD EPYC SEV-SNP`, `Intel Xeon TDX`, `NVIDIA Hopper H100 / Blackwell B200 Confidential Computing` with `SPDM 1.2` over PCIe, and `AWS Nitro Enclaves`). `AMD SEV-SNP` (e.g., Azure `Standard_DC2as_v5` and AWS EC2 SEV-SNP) and `Intel TDX` Confidential VMs encrypt guest memory against a hostile hypervisor, while `AWS Nitro Enclaves` isolate against the parent EC2 host OS and trust the AWS Nitro hypervisor. A hostile host can deny, delay, or reorder calls to the enclave, but cannot inspect volatile enclave RAM, extract the signing key, or obtain out-of-policy signatures.
