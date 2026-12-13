# ⚡ Armaxcore

## 🌐 Overview

**Armaxcore (ARMX)** is an open-source Layer-1 blockchain project designed to combine decentralized Proof-of-Work consensus with post-quantum cryptographic security.

Built in Go, Armaxcore introduces NIST FIPS 204 standardized ML-DSA-65 digital signatures, a dedicated Proof-of-Work algorithm, and adaptive difficulty adjustment mechanisms.

The project focuses on three fundamental principles:

- 🔐 **Post-Quantum Security** — cryptographic infrastructure designed to withstand known quantum-computing threats against traditional public-key signatures.
- ⛏️ **Decentralized Mining** — permissionless Proof-of-Work consensus.
- ⚙️ **Deterministic Consensus** — predictable validation rules and consistent network behavior.

## ✨ Core Features

| Feature | Technology |
|---|---|
| Blockchain Architecture | Layer-1 |
| Consensus | Proof-of-Work |
| Mining Algorithm | ArmaxHash v2 |
| Digital Signatures | ML-DSA-65 |
| Cryptographic Standard | NIST FIPS 204 |
| Address Encoding | Bech32 / BIP-173 |
| Difficulty Adjustment | LWMA-1 / Armax-ASERT-AW |
| Peer-to-Peer Security | TLS 1.3 |
| Storage Engine | bbolt |
| Development Language | Go |

## 🔐 Post-Quantum Cryptography

Armaxcore integrates **ML-DSA-65**, the Module-Lattice-Based Digital Signature Algorithm standardized by NIST in FIPS 204.

Unlike traditional elliptic-curve signature schemes, ML-DSA-65 is based on mathematical lattice problems.

### Cryptographic Parameters

| Parameter | Size |
|---|---:|
| Public Key | 1,952 bytes |
| Private Key | 4,032 bytes |
| Digital Signature | 3,309 bytes |
| Security Classification | NIST Category 3 |

### Key Derivation

1. BIP-39 generates a 24-word recovery mnemonic.
2. HKDF-SHA256 derives the account seed.
3. ML-DSA-65 generates the cryptographic keypair.

Private wallet data is protected using:

- Argon2id
- AES-256-GCM
- User-defined encryption passphrase

### Quantum Threat Model

- **Digital signatures:** ML-DSA-65 is designed to resist known quantum attacks against classical signature algorithms.
- **Proof-of-Work:** BLAKE2b-based hashing remains computationally demanding even when considering Grover's quadratic quantum search advantage.

## ⛏️ Proof-of-Work Consensus

Armaxcore utilizes its dedicated mining algorithm:

**ArmaxHash v2**

The algorithm uses domain-separated chained BLAKE2b hashing.

```text
D1 = BLAKE2b-512(
    "ARMX-POW-V2\0" ||
    0x02 ||
    byte(len(NetworkID)) ||
    NetworkID ||
    Header
)

BlockHash = BLAKE2b-256(D1)
```

### Difficulty Adjustment

**LWMA-1**

- 60-block adjustment window.
- Linearly weighted difficulty calculations.
- Designed to respond to changes in network hashrate.

**Armax-ASERT-AW**

- Exponentially adjusted difficulty targets.
- One-hour half-life parameter.
- Immutable reference block.
- Integer-based fixed-point calculations.
- Four-hour timestamp surge cap.

## 🪙 Tokenomics

The native digital asset of Armaxcore is **ARMX**.

| Parameter | Value |
|---|---:|
| Maximum Supply | 126,000,000 ARMX |
| Initial Block Reward | 60 ARMX |
| Target Block Time | 120 seconds |
| Halving Interval | 1,050,000 blocks |
| Decimal Precision | 8 |

### Emission Schedule

| Period | Block Reward |
|---|---:|
| Initial | 60 ARMX |
| First Halving | 30 ARMX |
| Second Halving | 15 ARMX |
| Third Halving | 7.5 ARMX |
| Subsequent Halvings | Continues decreasing |

The protocol defines a maximum supply of 126 million ARMX.

### Mainnet Distribution Architecture

The documented Mainnet launch allocation design includes a temporary protocol treasury mechanism.

The proposed initial distribution framework includes:

- Mining rewards.
- Protocol treasury.
- Community contributors.
- Bridge reserve.
- Core development.
- Operational reserve.

Allocation ceilings are not equivalent to confirmed circulating supply or completed distributions.

## 🌍 Mainnet Architecture

Armaxcore is designed around an independent Mainnet configuration.

| Component | Mainnet Configuration |
|---|---|
| Network | Armaxcore Mainnet |
| Native Asset | ARMX |
| Address Prefix | ax1 |
| Consensus | Proof-of-Work |
| Mining | ArmaxHash v2 |
| Signatures | ML-DSA-65 |
| Target Block Time | 120 seconds |
| Difficulty Adjustment | Armax-ASERT-AW |
| Coinbase Maturity | 100 confirmations |

Mainnet-specific parameters must be verified against the final network configuration and genesis release before production deployment.

## 🔗 Network Security

### TLS 1.3

Peer-to-peer communication uses encrypted TLS 1.3 transport.

### Trust-On-First-Use (TOFU)

Peer certificates are pinned after initial contact.

Fingerprint verification through an independent channel is recommended to reduce first-connection interception risks.

### Network Protection

- Subnet-based peer connection limits.
- Peer connection management.
- Deterministic consensus validation.
- Transaction verification.
- Chain reorganization protection.

### Blockchain Storage

The node uses transactional bbolt storage with ACID properties and reverse undo logs for blockchain state recovery.

The documented local reorganization depth policy is 720 blocks. This is not a guarantee of transaction finality.

## 📊 Performance & Scalability

Armaxcore uses compact binary transaction encoding through TxBinaryV1.

| Metric | Legacy JSON | TxBinaryV1 |
|---|---:|---:|
| Transaction Size | 10,761 bytes | 5,320 bytes |
| User Transactions per 2 MB Block | 185 | 375 |
| Estimated TPS | ~1.54 | ~3.13 |

These are engineering measurements and estimates from the documented development network, not independently verified Mainnet performance guarantees.

Future scalability research includes Layer-2 solutions, payment channels, and additional transaction processing optimizations.

## 🛠️ Development

Armaxcore is developed using Go.

**Repository:** https://github.com/armaxcore

Development principles:

- Open-source development.
- Reproducible builds.
- Deterministic consensus.
- Cryptographic verification.
- Cross-platform compatibility.
- Continuous security improvements.

For build instructions, node configuration, wallet usage, mining and RPC documentation, refer to the corresponding repository documentation.

## 🔬 Research & Security

Areas of ongoing research include:

- Post-quantum cryptographic verification.
- Mining hardware decentralization.
- GPU, FPGA and ASIC resistance analysis.
- Peer-to-peer network security.
- Consensus stability.
- Blockchain reorganization handling.
- Cross-platform cryptographic consistency.

Independent security reviews and empirical mining benchmarks are important prerequisites for production Mainnet readiness.

## 🗺️ Development Roadmap

| Area | Objective |
|---|---|
| Core Protocol | Continued consensus hardening |
| Cryptography | ML-DSA-65 security validation |
| Mainnet | Genesis and production readiness |
| Mining | Hardware decentralization research |
| Wallet | Secure multi-platform wallet infrastructure |
| Networking | Enhanced encrypted P2P transport |
| Scalability | Layer-2 research |
| Ecosystem | Developer tools and integrations |

## 📚 Technical References

- [NIST FIPS 204 — ML-DSA](https://doi.org/10.6028/NIST.FIPS.204)
- [BIP-173 — Bech32 Address Format](https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki)
- [BIP-39 — Mnemonic Code](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)
- [RFC 7693 — BLAKE2](https://www.rfc-editor.org/rfc/rfc7693)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

## 🔗 Official Links

| Resource | Link |
|---|---|
| GitHub Organization | https://github.com/armaxcore |
