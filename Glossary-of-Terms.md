# 📖 Glossary & Jargon Buster

> **Breadcrumbs**: [Home](Home) > **Glossary of Terms**

The AeP Sentinel protocol uses highly precise mathematical and cryptographic terminology to satisfy DoD, NSA, and academic rigor. However, if you are a developer looking to integrate the SDK, you just need to know what these things *actually do*. 

Here is the plain-English translation of our core concepts:

---

### In-Line Complete Mediation (`ALLOW`, `DENY`, `MODIFY`, `STEP_UP`, `DEFER`)
**The Academic Definition:** A hardware-enforced reference monitor architecture in which the autonomous agent's cryptographic signing key is generated inside a Trusted Execution Environment (TEE) or `#![no_std]` microcontroller (`RP2350`) and never exported, requiring every candidate action payload (canonicalized via RFC 8785 JCS) to traverse the $<50\,\mu\text{s}$ fixed-point invariant monitor before any signature can be produced.
**The Plain English Translation:** The AI never holds its own wallet or API keys. Its keys are locked inside a hardware vault. Every time the AI wants to take an action, the vault checks the math in under 50 microseconds and decides whether to **Allow** it, **Deny** (kill) it, **Modify** (cap) it, require **Step-Up** human/multisig approval, or **Defer** it for a cool-down period.

### Kinetic Stream & Hardware Severance
**The Academic Definition:** Sub-millisecond in-line severance of inference streams (`0.62 ms` p99 on live AWS Bedrock with `0/12` false halts) and physical high-side power or key cutoff (`<1.0 ms` via the $\approx\$21$ `RP2350 + INA260 + PROFET+ + TPL5010 + ISO7721` COTS interlock) upon threshold violations of Shannon/Rényi entropy or Thermodynamic Lyapunov stability.
**The Plain English Translation:** A physical kill-switch. If the AI goes rogue, the hardware chip cuts its connection in half a millisecond—or physically cuts power to the board in under 1 millisecond—so a bad API request can never leave the box.

### Proof of Physical Consequence (PoPC)
**The Academic Definition:** A hardware-attested cryptographic record binding a pre-halt ($t_0$) and post-halt ($t_1$) physical or enclave state delta ($\Delta = |t_1 - t_0| \ge \Delta_{\min}$, such as current drop $\Delta I$ via `INA260` or enclave key-zeroization epoch counter) to a fresh non-zero challenge nonce (`[POLLY-004]`) and Sparse Merkle Tree (SMT) root.
**The Plain English Translation:** An unhackable black box recorder that proves the kill-switch *physically worked*. It doesn't just log "we told the AI to stop"—it measures the physical drop in electrical current (or key erasure) before and after the halt, binds it to a fresh anti-replay code, and signs it with the chip's hardware key for insurers and regulators.

### Branch-Free 128-Bit Fixed-Point Arithmetic (`fixed::types::I64F64`)
**The Academic Definition:** Deterministic 64-bit integer / 64-bit fractional fixed-point calculus (`#![no_std]`) eliminating IEEE-754 floating-point drift across heterogeneous CPU/MCU architectures, achieving an empirical maximum error of $2.9 \times 10^{-17}$ over $10^7$ steps ($\sim 320\times$ tighter than `f64`).
**The Plain English Translation:** Standard computers round decimals slightly differently depending on the chip brand, which can break consensus. AeP uses ultra-precise 128-bit integer math so every chip in the world gets the exact same answer down to the last bit.

### 5D Clayton Copula Swarms
**The Academic Definition:** A multivariate statistical model for assessing extreme lower/upper tail-risk dependence and correlated contagion across heterogeneous autonomous agent populations.
**The Plain English Translation:** A radar that detects coordinated bot attacks or bank runs. If 1,000 agents all suddenly drift in the same dangerous direction at the same time, the Copula detects the correlated "swarm attack" and halts them together.

### BOCPD Bayesian Regime Shifts
**The Academic Definition:** Bayesian Online Change Point Detection used to dynamically identify non-stationary structural breaks in model temperature and token probability distributions.
**The Plain English Translation:** An early-warning detector for AI hallucination. It mathematically spots the exact moment an AI model stops acting normal and starts drifting into chaos or falling for a prompt injection.

### Thermodynamic Circuit Breakers / Liability
**The Academic Definition:** Enforcing algebraic value conservation ($\Delta E \ge 0$) on autonomous transactions, backed by an exponentially sloped bonding curve $B(\Sigma, \Theta) = \Sigma_{\text{base}} + 2 \cdot e^{\lambda \cdot \Theta} \cdot \sqrt{\Sigma}$.
**The Plain English Translation:** An AI must post a security deposit (collateral) before it can act. The riskier the AI behaves, the more collateral it has to post—and if it violates safety rules, its circuit breaker trips and its deposit is automatically slashed.

### Trusted Execution Environment (TEE)
**The Academic Definition:** A hardware-isolated processor enclave (`AMD EPYC SEV-SNP`, `Intel Xeon TDX`, `NVIDIA Hopper H100 / Blackwell B200 CC`, or `AWS Nitro Enclaves`) providing hardware attestation and memory isolation (with `AMD SEV-SNP` and `Intel TDX` Confidential VMs defending against a hostile hypervisor, and `AWS Nitro Enclaves` isolating against the parent EC2 host OS while trusting the AWS Nitro hypervisor).
**The Plain English Translation:** A hardware vault built directly into server-grade CPUs and GPUs. Even if a hacker compromises the operating system or cloud administrator account, they cannot peek inside the vault, steal the agent's signing key, or turn off the circuit breaker.
