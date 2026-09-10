# Nexa Mainnet V6 Solver Integration

Nexa's public Mainnet V6 integration repository provides machine-readable discovery, verified solver-facing contract identities, a signed Feed protocol, execution Permit APIs, interoperability material, SDKs, and external indexing packages.

It is intended for:

- solvers and solver operators;
- aggregators and wallets;
- external indexers and scanners;
- intent frameworks; and
- SDK and API integrators.

> **Canonicality:** This Wiki is an explanatory navigation layer. The machine-readable artifacts in the [public repository](https://github.com/VihanA42425D/nexa-solver-integration) and the published Nexa endpoints take precedence over Wiki text.

## Start here

| Canonical surface | Use |
| --- | --- |
| [Nexa DEX](https://dex.vsnexa.com/) | Request and execute a supported transfer from a connected wallet. |
| [Aggregator API](https://api.vsnexa.com/) | Add public quote, build, catalog, and status operations to an application. |
| [Aggregator OpenAPI](https://api.vsnexa.com/openapi.json) | Generate or validate an Aggregator API client. |
| [Solver discovery](https://solver.vsnexa.com/.well-known/nexa-solver.json) | Start an automated solver, wallet, or aggregator integration. |
| [On-chain discovery fingerprint](https://solver.vsnexa.com/.well-known/nexa-onchain-discovery.json) | Inspect public selectors, events, identities, and verification references. |
| [Standards discovery](https://solver.vsnexa.com/.well-known/nexa-standards.json) | Discover the published ERC-7683 and OIF compatibility surface. |
| [OpenAPI 3.1 document](https://solver.vsnexa.com/openapi.json) | Generate or validate HTTP clients against the public API. |
| [Public integration manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/manifest.json) | Navigate the committed artifact set. |

For a repository-based start, follow the [root README](https://github.com/VihanA42425D/nexa-solver-integration#start-here) and the [machine-readable onboarding record](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/onboarding/nexa-v6-solver-operator.json).

## Public integration flow

**Discovery &rarr; Signed Feed &rarr; Route &rarr; Permit &rarr; Resolution &rarr; Execution**

1. Resolve the public discovery document and published on-chain identities.
2. Fetch the signed Feed and verify its authenticated payload.
3. Select a route from verified live terms and retrieve its canonical detail.
4. Request the Permit message, sign it in the integrating wallet, and request the execution Permit.
5. Resolve or build the canonical Router call.
6. Submit the source transaction and observe public fill/status signals.

See [Solver Integration](Solver-Integration) for the evidence-linked lifecycle.

## Supported public networks

| Network | Chain ID |
| --- | ---: |
| Base | 8453 |
| BNB Smart Chain | 56 |
| HyperEVM | 999 |

See the canonical [network IDs](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/networks/network-ids.json) and [public integration bundle](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/nexa-mainnet-v6.json) for current identifiers and deployment metadata.

## Authority boundary

Verify each authority layer in order:

1. the on-chain Registry and Router establish protocol identity and on-chain state;
2. the cryptographically verified Signed Feed is authoritative for current live route terms; and
3. a valid Execution Permit is the final execution authority.

The Graph, Substreams, scanners, analytics, and this Wiki are non-authoritative discovery aids. See [Indexing](Indexing) and [Verification & Security](Verification-and-Security).

## Wiki guide

- [Swap & Bridge](Swap-and-Bridge) - direct wallet transfers and tracking
- [Aggregator API](Aggregator-API) - quote, build, catalog, and status integration
- [Solver Integration](Solver-Integration) - public API and execution lifecycle
- [Networks & Contracts](Networks-and-Contracts) - verified public deployment surface
- [SDKs](SDKs) - cross-language contract and implementations
- [Standards](Standards) - ERC-7683 and OIF compatibility boundaries
- [Indexing](Indexing) - Graph and Substreams projections
- [Verification & Security](Verification-and-Security) - public evidence and trust boundaries
- [Resources](Resources) - canonical files, endpoints, and examples
