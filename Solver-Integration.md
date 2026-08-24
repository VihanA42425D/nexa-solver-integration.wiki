# Solver Integration

This page summarizes the public solver lifecycle. The [OpenAPI 3.1 document](https://solver.vsnexa.com/openapi.json), [integration guide](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/docs/integration-guide.md), and machine-readable artifacts remain canonical.

> **Trust boundary:** Never use a Wiki page, an indexer projection, or an unsigned convenience view as execution authority. Verify the Signed Feed, then obtain a valid Execution Permit.

## 1. Discovery

Begin with the [canonical solver discovery document](https://solver.vsnexa.com/.well-known/nexa-solver.json). It identifies the published API and solver-facing integration resources. External scanners may use the separate [on-chain discovery fingerprint](https://solver.vsnexa.com/.well-known/nexa-onchain-discovery.json).

The public Discovery Facade exposes the discovery URI on-chain. The repository includes a [read-only Facade example](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/examples/read-discovery-facade.mjs), the [solver-facing ABI](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/abi/solver-facing.json), and [deployment evidence](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/verification/facade-deployment.json).

## 2. Consume and verify the Signed Feed

Fetch the [public solver Feed](https://solver.vsnexa.com/api/v6/solver-feed). The authenticated `signedPayload` is the signature preimage; filtered top-level route collections are convenience views and do not replace it.

Verify the Feed before route selection using the published signer identity and the repository's [Feed verification implementation](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/src/feed-verification.mjs). The exact cross-language signature behavior is pinned by the [SDK contract](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/sdk-spec/nexa-v6-sdk-contract.json) and [test vectors](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/sdk-spec/test-vectors.json).

## 3. Select and inspect a route

Use verified Feed terms for selection. The route-detail endpoint returns the exact canonical active Feed route; its path and typed response are defined in the [OpenAPI document](https://solver.vsnexa.com/openapi.json).

The repository's [route-discovery example](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/examples/discover-open-routes.mjs) demonstrates the supported public flow without adding unsupported claims about how routes are produced.

## 4. Request an Execution Permit

The public flow is:

1. request the deterministic Permit signing message;
2. sign the exact message in the integrating bot or wallet;
3. submit the proof to request the Permit; and
4. retain the returned Permit and signature for resolution and execution.

The Permit-request endpoints and schemas are canonical in [OpenAPI](https://solver.vsnexa.com/openapi.json). See the [Permit example](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/examples/request-execution-permit.mjs) and [onboarding guide](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/onboarding/README.md). Private keys remain with the integrating operator and are not part of the public package.

## 5. Resolve and prepare execution

For direct Nexa execution, preview and build the Router transaction from the valid Permit. For the executable ERC-7683 surface, perform resolver-centric off-chain `eth_call` resolution; the result is one call to the canonical Router execution function. See the [ERC-7683 example](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/examples/resolve-erc7683.mjs) and [standards manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/standards/nexa-standards.json).

OIF is discovery/description-only and must not be treated as an executable path. See [Standards](Standards).

The public integration preserves the documented execution invariant: one Bot source transaction plus one Nexa destination transaction, exactly two on-chain transactions.

## 6. Observe fill and status

Fill status is available through the typed public status endpoint documented by [OpenAPI](https://solver.vsnexa.com/openapi.json). Canonical public event signatures and topics are in [events/events.json](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/events/events.json).

## 7. Subscribe to Feed updates

The public [SSE Feed endpoint](https://solver.vsnexa.com/api/v6/solver-feed/events) emits the documented `feed`, `publication-closed`, and `error` events. Event IDs are Feed `dataVersion` values. Clients should use HTTP Feed recovery and follow the `Last-Event-ID` behavior documented in the [root README](https://github.com/VihanA42425D/nexa-solver-integration#public-api).

SSE is a delivery mechanism, not a different source of execution authority; each Feed still requires cryptographic verification.

## Canonical integration references

- [OpenAPI](https://solver.vsnexa.com/openapi.json)
- [Solver operator onboarding package](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/onboarding/nexa-v6-solver-operator.json)
- [Examples](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/examples)
- [Solver-facing ABI](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/abi/solver-facing.json)
- [Feed verification code](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/src/feed-verification.mjs)
- [Public integration manifest](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/manifest.json)
