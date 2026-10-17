# Final Layer

Final Layer is a post-quantum EVM Layer 1. It is built on the BNB Smart Chain client (bsc-geth,
a go-ethereum fork), and every signature that authorizes value or consensus is **ML-DSA-87**
(NIST FIPS 204). No ECDSA, BLS or Ed25519 signature is accepted for transactions, block seals or
system transactions, and accounts keep their address when they rotate to a new post-quantum key.

Final Layer earlier ran on java-tron and NEAR based codebases. Those networks are retired; the
repositories below are the current chain.

## Network

| | |
| --- | --- |
| Chain ID | `20261012` |
| Consensus | Parlia (PoSA) with ML-DSA-87 block seals |
| Block time | 3 s |
| Transactions | type `0x07`, ML-DSA-87 only |
| Native coin | FL |

## Repositories

| Repository | What it is |
| --- | --- |
| [fl-node](https://github.com/FinalLayerBlockchain/fl-node) | Node client, forked from [bnb-chain/bsc](https://github.com/bnb-chain/bsc) |
| [fl-genesis-contracts](https://github.com/FinalLayerBlockchain/fl-genesis-contracts) | System contracts: staking, validator set, governance, slashing |
| [fl-network](https://github.com/FinalLayerBlockchain/fl-network) | Mainnet genesis, Docker image, node units, devnet scripts |
| [fl-wallet](https://github.com/FinalLayerBlockchain/fl-wallet) | ML-DSA-87 browser extension and web wallet |
| [fl-explorer](https://github.com/FinalLayerBlockchain/fl-explorer) | Block explorer |
| [finalswap-contracts](https://github.com/FinalLayerBlockchain/finalswap-contracts) | FinalSwap, the Uniswap V2 deployment |

## For auditors

Start with [fl-node/docs/FINAL-LAYER-CHANGES.md](https://github.com/FinalLayerBlockchain/fl-node/blob/master/docs/FINAL-LAYER-CHANGES.md)
and [fl-genesis-contracts/docs/FINAL-LAYER-CHANGES.md](https://github.com/FinalLayerBlockchain/fl-genesis-contracts/blob/master/docs/FINAL-LAYER-CHANGES.md).
Both forks begin with an unmodified upstream snapshot as their first commit, so the full Final
Layer delta is one `git diff`. Each repository has a `SECURITY.md` with its scope; report
vulnerabilities privately through **Security → Report a vulnerability** on the affected repository.

Website: [finallayerblockchain.com](https://finallayerblockchain.com)
