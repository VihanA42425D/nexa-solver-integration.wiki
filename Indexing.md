# Indexing

The repository includes passive, external indexing packages for public Nexa V6 on-chain events. They do not publish routes, authorize terms, issue Permits, execute transactions, or replace canonical runtime state.

> **Authority boundary:** The on-chain Registry/Router, verified Signed Feed, and Execution Permit retain their documented roles. Graph and Substreams outputs are non-authoritative discovery and analytics projections.

## Coverage

| Network | The Graph | Substreams |
| --- | --- | --- |
| Base | Graph Studio deployment | Published standalone package |
| BNB Smart Chain | Graph Studio deployment | Published standalone package |
| HyperEVM | Not supported by Graph Studio | Published standalone package |

Current deployment IDs, URLs, package hashes, validation ranges, and statuses belong in [external-deployments.json](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/indexing/external-deployments.json).

## Event-based projection

The package consumes public on-chain events defined by the canonical [event catalog](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/events/events.json). It uses:

- generated per-network configuration from a single [canonical indexing object](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/indexing/nexa-v6-indexing.json);
- a shared Graph schema and mapping for Base and BNB Smart Chain;
- a shared Substreams Rust/protobuf decoder for Base, BNB Smart Chain, and HyperEVM; and
- the same committed [canonical fixture artifact](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/indexing/fixtures/nexa-v6-events.json) for mapping validation.

The [indexing manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/indexing/indexing-manifest.json) records the generated package state and paths.

## External infrastructure boundary

Published deployments run on managed external indexing infrastructure. The external indexers consume their own RPC infrastructure; Nexa does not self-host a Graph Node, Firehose, Substreams endpoint, or chain RPC for this package.

The package has no Nexa runtime or execution dependency and does not introduce a Nexa-side polling worker. See the [indexing README](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/indexing/README.md) and [deployment handoff](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/indexing/DEPLOYMENT_HANDOFF.md).

## Canonical resources

- [Indexing package](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/indexing)
- [Deployment evidence](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/indexing/external-deployments.json)
- [The Graph manifests and mapping](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/indexing/graph)
- [Substreams manifests and implementation](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/indexing/substreams)
- [Deployment block evidence](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/indexing-deployment-evidence.json)
