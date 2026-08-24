# Verification & Security

This page is limited to verification evidence and trust boundaries already published in the public integration repository. It does not describe private security controls, custody, wallets, infrastructure, or monitoring.

## Public verification layers

### On-chain identity

The [on-chain identity record](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/onchain-identity.json), [public discovery fingerprint](https://solver.vsnexa.com/.well-known/nexa-onchain-discovery.json), and [solver-facing ABI](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/abi/solver-facing.json) provide the canonical public identity and interface material.

Current explorer and Sourcify references are maintained in the [root README](https://github.com/VihanA42425D/nexa-solver-integration#verified-mainnet-contracts). The repository documents exact-match Facade verification and publishes the corresponding Standard JSON input.

### Deterministic deployment evidence

Use the [Facade deployment record](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/facade-deployment.json) for published constructor, transaction, block, init-code, and runtime evidence. The [Standard JSON input](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/NexaSolverDiscoveryV6.standard-input.json) supports source/compiler reproduction.

Runtime addresses and hashes can change with a future public deployment, so this Wiki links to the [current contract table](https://github.com/VihanA42425D/nexa-solver-integration#verified-mainnet-contracts) rather than copying them.

### Feed signatures

Every Feed must be verified against the published signer identity before route selection. The authenticated object and signature semantics are documented in the [root README](https://github.com/VihanA42425D/nexa-solver-integration#public-api), implemented in [feed-verification.mjs](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/src/feed-verification.mjs), and pinned by the [SDK vectors](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/sdk-spec/test-vectors.json).

Do not substitute filtered route views, cached analytics, or indexer projections for the signed payload.

### Artifact integrity

The public package includes [SHA-256 checksums](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/checksums.sha256). Additional public evidence includes:

- [explorer ownership statements](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/explorer-ownership-signatures.json);
- [ERC-7683 resolver vetting](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/erc7683-resolver-vetting.json); and
- [indexing deployment evidence](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/indexing-deployment-evidence.json).

The repository documents reproducible verification commands in its [release verification section](https://github.com/VihanA42425D/nexa-solver-integration#release-verification).

## Trust boundaries

| Surface | Documented role |
| --- | --- |
| Registry / Router | Protocol identity and public on-chain state |
| Verified Signed Feed | Authority for current live route terms |
| Execution Permit | Final execution authority |
| Graph / Substreams / analytics | Passive, non-authoritative projections |
| Wiki | Explanatory navigation only |

## Public-package secret boundary

The [public integration manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/manifest.json) declares a public-surface-only package and explicitly excludes private infrastructure and policy details. The public repository exposes no deploy command or production secret. Examples keep signing in the integrating wallet or bot; operators must never commit private keys, credentials, seed phrases, or private RPC URLs.

Report suspected vulnerabilities according to the repository's [security policy](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/SECURITY.md), not through a public disclosure containing sensitive details.
