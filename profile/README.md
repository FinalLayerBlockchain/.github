# Final Layer Blockchain

**Final Layer** is a production fork of [NEAR Protocol](https://near.org) that replaces deprecated elliptic curve cryptography with NIST-standardized post-quantum cryptographic signature schemes.

## Why Post-Quantum?

Elliptic curve schemes (Ed25519, secp256k1) are broken by Shor's algorithm on a sufficiently powerful quantum computer. NIST finalized its first post-quantum standards in 2024. Final Layer implements all three.

## Algorithms

| Algorithm | Standard | Family | Signature Size | Gas |
|---|---|---|---|---|
| **FN-DSA** (Falcon-512) | FIPS 206 | Lattice | 666 bytes | 1.4 TGas |
| **ML-DSA** (Dilithium3) | FIPS 204 | Lattice | 3309 bytes | 3.0 TGas |
| **SLH-DSA** (SPHINCS+-128) | FIPS 205 | Hash-based | ~8000 bytes | 8.0 TGas |

Ed25519 and secp256k1 are **removed entirely** — no fallback to classical crypto.

## Repositories

| Repo | Description |
|---|---|
| [**final-layer**](https://github.com/FinalLayerBlockchain/final-layer) | Staking contract, architecture docs, gas benchmarks, upgrade guides |
| [**nearcore-pq**](https://github.com/FinalLayerBlockchain/nearcore-pq) | Full node source — NEAR Protocol patched with PQC (2,800+ files) |
| [**nearcore**](https://github.com/FinalLayerBlockchain/nearcore) | Unmodified NEAR Protocol reference fork |

## Protocol

- **Chain ID:** `final-layer-mainnet`
- **Protocol version:** 1003
- **Shards:** 9
- **Block time:** ~1 second
- **Native token:** FLC

## Key Changes from NEAR Protocol

- `near-crypto`: New `KeyType` variants — `MLDSA=2`, `FNDSA=3`, `SLHDSA=4`
- `pqc_host_fns.rs`: Three new WASM host functions for on-chain PQC verification
- `fl_staking_pool v5`: PQC-aware staking with 48h lockup + 4-epoch unbonding
- Gas constants calibrated from 1000-iteration benchmarks on min-spec validator hardware
