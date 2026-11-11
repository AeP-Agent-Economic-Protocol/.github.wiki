# 📖 Glossary & Jargon Buster

<!-- AEP_TIER_BANNER -->
> **AeP Labs Public Organization Documentation**: Overview of the 3-tier Open-Core licensing architecture (`Apache-2.0` client verifiers, `BUSL-1.1` protocol core, and Commercial Enterprise enclaves) and patent-pending portfolio (USPTO Customer `#225171`).


> **Breadcrumbs**: [Home](Home) > **Glossary of Terms**

The AeP Sentinel protocol uses precise mathematical and cryptographic terminology. If you are a developer or risk officer evaluating the platform, here is the plain-English translation of our core concepts:

---

### In-Line Complete Mediation (`ALLOW`, `DENY`, `MODIFY`, `STEP_UP`, `DEFER`)
**The Academic Definition:** A hardware-enforced in-line reference monitor architecture in which the autonomous agent's authority signing key is generated solely inside volatile Trusted Execution Environment (TEE) or `#![no_std]` microcontroller (`RP2350`) RAM—**never exported and never sealed** to persistent storage—and **relying parties pin the attested public key**, requiring every candidate action payload (canonicalized via RFC 8785 JCS) to traverse the $<50\,\mu\text{s}$ (score target) fixed-point invariant monitor (`ALLOW`, `DENY`, `MODIFY`, `STEP_UP`, `DEFER`) before any signature can be produced.
**The Plain English Translation:** The AI never holds its own wallet or API keys. Its signing key lives only inside volatile enclave RAM, and external counterparties only accept signatures from that attested enclave key. Every time the AI proposes an action, the enclave checks the math (targeting under 50 microseconds) and decides whether to **Allow** it, **Deny** (halt) it, **Modify** (cap) it, require **Step-Up** multisig approval, or **Defer** it for a cool-down window.

### Kinetic Stream & Hardware Severance
**The Academic Definition:** In-line severance of inference streams (`0.62 ms` p99 across 24 adversarial streams with `0` false halts in 12 benign, measured on the **software stream-severance path, not inside a hardware TEE**) and physical high-side power or enclave key cutoff (`<1.0 ms` **hardware cutoff target** via the $\approx$ \$21 `RP2350 + INA260 + PROFET+ + TPL5010 + ISO7721` COTS interlock) upon threshold violations of behavioral entropy or value conservation.
**The Plain English Translation:** An in-line circuit breaker. If an AI stream drifts into an attack or hallucination, AeP severs the live software stream (`0.62 ms` p99 on the software path)—and on embedded hardware targets cutting physical board power in under `1 ms` while wiping volatile enclave signing keys—so an unauthorized signed action cannot be emitted.

### Proof of Physical Consequence (PoPC)
**The Academic Definition:** A hardware-attested cryptographic record binding a pre-halt ($t_0$) and post-halt ($t_1$) physical or enclave state delta ($\Delta = \lvert t_1 - t_0 \rvert \ge \Delta_{\min}$, such as current drop $\Delta I$ via `INA260` or **attested evidence of key zeroization** inside the enclave) to an explicit non-zero challenge nonce (`[POLLY-004]`) and Sparse Merkle Tree (SMT) commitment root.
**The Plain English Translation:** A hardware-attested flight recorder showing that containment *actually executed*. Instead of merely logging "we asked the AI to stop," it records the measured drop in electrical current (or **attested evidence of key zeroization** in enclave RAM) before and after the halt, binds it to a fresh anti-replay challenge nonce, and signs it with the hardware attestation key for auditors, insurers, and counterparties.

### Branch-Free 128-Bit Fixed-Point Arithmetic (`fixed::types::I64F64`)
**The Academic Definition:** Deterministic 64-bit integer / 64-bit fractional fixed-point calculus (`#![no_std]`) eliminating IEEE-754 floating-point drift across heterogeneous CPU/MCU architectures, achieving an empirical maximum error of $2.9 \times 10^{-17}$ over $10^7$ steps ($\sim 320\times$ tighter than `f64` vs. a double-double reference).
**The Plain English Translation:** Standard floating-point decimals can round slightly differently across chip architectures, breaking deterministic consensus. AeP uses 128-bit fixed-point integer math so `x86_64`, `ARM64`, and embedded `RP2350` microcontrollers compute the exact same result down to the last bit.

### Multi-Agent Tail-Dependence Guards
**The Academic Definition:** Multivariate statistical dependence monitoring across autonomous agent populations to detect correlated tail excursions and coordinated Sybil withdrawal cascades before liquidity invariants fail.
**The Plain English Translation:** A swarm-contagion radar. Even if 1,000 micro-agents each keep their individual transactions small, if they suddenly move in lockstep in a dangerous direction, the dependence monitor flags the correlated swarm behavior and halts execution.

### BOCPD & CUSUM Sequential Regime Detection
**The Academic Definition:** Bayesian Online Change Point Detection (BOCPD) and sequential cumulative-sum (CUSUM) filtering in `I64F64` fixed-point arithmetic to identify structural shifts in behavioral entropy and variance distributions.
**The Plain English Translation:** An early-warning detector for slow AI drift ("boiling frog" attacks) and sudden jailbreaks—spotting when an AI stops behaving within its certified baseline profile.

### Thermodynamic Bonding & Bounded Collateral Slashing
**The Academic Definition:** Enforcing algebraic value conservation ($\Delta E \ge 0$) on autonomous transactions backed by an exponentially sloped collateral requirement $B(\Sigma, \Theta) = \Sigma_{\text{base}} + 2 \cdot e^{\lambda \cdot \Theta} \cdot \sqrt{\Sigma}$, with stateful per-agent thermal hysteresis for identified agents and pure stateless evaluation for anonymous calls.
**The Plain English Translation:** An agent operator posts a programmable security deposit before high-value execution. As an identified agent's behavioral risk rises, its required collateral scales up—and if committed safety invariants are violated, claims up to the staked operator bond can be forfeited on-chain after PoPC and governance multisig verification (never unbounded startup indemnification).

### Trusted Execution Environment (TEE) & Confidential VM (CVM)
**The Academic Definition:** A hardware-isolated processor enclave (`AMD EPYC SEV-SNP`, `Intel Xeon TDX`, `NVIDIA Hopper H100 / Blackwell B200 CC` with `SPDM 1.2`, or `AWS Nitro Enclaves`) providing hardware attestation and memory isolation—with `AMD SEV-SNP` (e.g., AWS EC2 SEV-SNP, Azure `DCasv5`/`ECasv5`) and `Intel TDX` Confidential VMs encrypting guest memory against a hostile hypervisor, while `AWS Nitro Enclaves` isolate against the parent EC2 host OS and trust the AWS Nitro hypervisor.
**The Plain English Translation:** A hardware vault built into enterprise server CPUs and GPUs. Even if an attacker compromises the host operating system (or the hypervisor on SEV-SNP and TDX Confidential VMs), the hostile host **can deny, delay, or reorder calls to the vault, but cannot inspect volatile enclave RAM, extract the signing key, or obtain out-of-policy signatures**.
