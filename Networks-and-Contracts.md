# Networks & Contracts

This page covers only the public, solver-facing Mainnet V6 deployment surface. Use the linked machine-readable files for current addresses, hashes, network identifiers, release identifiers, and deployment evidence.

## Supported networks

| Network | Chain ID | Canonical metadata |
| --- | ---: | --- |
| Base | 8453 | [Network IDs](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/networks/network-ids.json) |
| BNB Smart Chain | 56 | [Network IDs](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/networks/network-ids.json) |
| HyperEVM | 999 | [Network IDs](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/networks/network-ids.json) |

## Public solver-facing components

| Component | Public integration role | Canonical source |
| --- | --- | --- |
| Discovery Facade | On-chain entry point for the published discovery URI and public bindings. | [On-chain fingerprint](https://solver.vsnexa.com/.well-known/nexa-onchain-discovery.json) |
| Mainnet Registry V6 | Establishes the published on-chain network, asset, route, and standards state exposed to integrations. | [Public bundle](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/nexa-mainnet-v6.json) |
| Mainnet Router V6 | Canonical public execution target for a valid Nexa execution path. | [Solver-facing ABI](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/abi/solver-facing.json) |
| ERC-7683 resolver | Resolves the published Permit payload to the canonical Router call through off-chain `eth_call`. | [Standards manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/nexa-standards.json) |
| OIF discovery module | Describes the published OIF mandate surface; it is not executable. | [Standard IDs](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/standard-ids.json) |

## Public relationship

The Discovery Facade provides an on-chain path to the canonical discovery URI and its published identities. The Registry and Router establish protocol identity and on-chain state. Live route terms are separately authorized by the Signed Feed, while execution requires a valid Execution Permit.

This relationship does not make the Wiki, HTTP discovery metadata, or passive indexers an execution authority.

## Deterministic deployment evidence

The public repository documents the same deterministic component addresses and runtime bytecode across Base, BNB Smart Chain, and HyperEVM. Rather than copying those values here, verify them in:

- the [root README contract table](https://github.com/VihanA42425D/nexa-solver-integration#verified-mainnet-contracts);
- the [on-chain discovery fingerprint](https://solver.vsnexa.com/.well-known/nexa-onchain-discovery.json);
- the [on-chain identity record](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/onchain-identity.json); and
- the [Facade deployment evidence](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/facade-deployment.json).

## Verification resources

| Evidence | Canonical resource |
| --- | --- |
| Current addresses and runtime hashes | [Root README](https://github.com/VihanA42425D/nexa-solver-integration#verified-mainnet-contracts) |
| Explorer and Sourcify references | [Root README verification links](https://github.com/VihanA42425D/nexa-solver-integration#verified-mainnet-contracts) |
| Constructor, transaction, block, and bytecode evidence | [Facade deployment record](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/facade-deployment.json) |
| Standard JSON compiler input | [NexaSolverDiscoveryV6.standard-input.json](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/NexaSolverDiscoveryV6.standard-input.json) |
| Solver-facing methods and events | [ABI](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/abi/solver-facing.json) and [events](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/events/events.json) |
| Artifact integrity | [Checksums](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/checksums.sha256) |
