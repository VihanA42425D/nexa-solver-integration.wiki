# SDKs

Nexa publishes a frozen, language-neutral behavioral contract and shared byte-level conformance vectors. Each implementation maps its native naming conventions to the same ten public operations and shared error model.

> The [SDK contract](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/sdk-spec/nexa-v6-sdk-contract.json) and [test vectors](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/sdk-spec/test-vectors.json) are canonical. Package registry pages are canonical for currently published package versions.

## Implementations

| Runtime | Package or source | Repository implementation |
| --- | --- | --- |
| Node / TypeScript | [npm registry record](https://registry.npmjs.org/nexa-v6-sdk/latest) | [sdks/typescript](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/sdks/typescript) |
| Python | [PyPI: nexa-v6-sdk](https://pypi.org/project/nexa-v6-sdk/) | [sdks/python](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/sdks/python) |
| Rust | [crates.io registry record](https://crates.io/api/v1/crates/nexa-v6-sdk) | [sdks/rust](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/sdks/rust) |
| Go | Source module | [sdks/go](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/sdks/go) |
| Java / Kotlin | [Maven Central artifact](https://central.sonatype.com/artifact/io.github.vihana42425d/nexa-v6-sdk) | [sdks/jvm](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/sdks/jvm) |
| .NET | [NuGet: VihanA.Nexa.V6.Sdk](https://www.nuget.org/packages/VihanA.Nexa.V6.Sdk) | [sdks/dotnet](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/sdks/dotnet) |

## Frozen behavioral surface

The cross-language contract defines these operations:

- `discover`
- `getRoutes`
- `getRoute`
- `verifyFeed`
- `requestPermitMessage`
- `requestPermit`
- `resolveExecution`
- `previewExecution`
- `buildExecutionTx`
- `getFillStatus`

Go and .NET expose their normal exported naming conventions, with the mapping pinned in the SDK contract.

## What conformance covers

The shared vectors pin canonical JSON, hashes, recovered signer behavior, Permit messages, request signatures, resolution results, and ABI calldata. The [SDK specification README](https://github.com/VihanA42425D/nexa-solver-integration/blob/main/sdk-spec/README.md) documents the distinct Feed and Permit-request signature boundaries.

SDK conformance does not make local convenience data authoritative. Integrations must still verify the Signed Feed, obtain an Execution Permit, and preserve signing inside their wallet, bot, KMS, or HSM boundary.

## Related resources

- [OpenAPI 3.1](https://solver.vsnexa.com/openapi.json)
- [SDK specification directory](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/sdk-spec)
- [All SDK implementations](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/sdks)
- [Integration examples](https://github.com/VihanA42425D/nexa-solver-integration/tree/main/examples)
- [Solver Integration](Solver-Integration)
