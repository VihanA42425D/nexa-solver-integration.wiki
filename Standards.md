# Standards

Nexa's public interoperability surface currently documents ERC-7683 and OIF. Their compatibility levels are intentionally different.

| Standard | Published compatibility | Executable through this surface? |
| --- | --- | --- |
| ERC-7683 | `EXECUTABLE_RESOLVER` | Yes, through resolver-centric off-chain `eth_call` resolution. |
| OIF | `DISCOVERY_DESCRIPTION_ONLY` | No. The published module describes the mandate surface; execution resolution is unsupported. |

## ERC-7683

The public ERC-7683 resolver accepts the canonical Nexa execution payload for off-chain resolution. The committed manifest specifies that resolution:

- is a view-only `eth_call` and creates no transaction by itself;
- produces one execution call targeting the canonical Router function; and
- does not introduce another source-chain execution transaction.

Use the [standards manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/nexa-standards.json), [deterministic vectors](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/test-vectors.json), [resolver vetting evidence](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/erc7683-resolver-vetting.json), and [ERC-7683 example](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/examples/resolve-erc7683.mjs) for exact behavior.

## OIF

The OIF module is published for discovery and mandate description only. Its compatibility level is `DISCOVERY_DESCRIPTION_ONLY`, `executable` is false, and execution resolution is specified as unsupported. Integrators must not present OIF as a Nexa execution path.

Use the [standard IDs](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/standard-ids.json), [standards manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/nexa-standards.json), [deterministic failure/description vectors](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/test-vectors.json), and [OIF description example](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/examples/describe-oif-mandate.mjs).

## Canonical standards resources

- [Published standards endpoint](https://solver.vsnexa.com/.well-known/nexa-standards.json)
- [Canonical standards manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/nexa-standards.json)
- [Standard IDs and compatibility levels](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/standard-ids.json)
- [Deterministic test vectors](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/test-vectors.json)
- [Solver-facing ABI](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/abi/solver-facing.json)
- [ERC-7683 resolver vetting](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/erc7683-resolver-vetting.json)

Exact standard IDs, addresses, selectors, hashes, and payload encodings should always be read from these canonical machine-readable resources.
