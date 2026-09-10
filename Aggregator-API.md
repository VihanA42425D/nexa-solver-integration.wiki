# Aggregator API

The Nexa Aggregator API adds quote, transaction-build, catalog, and status
operations to wallets, routers, and applications.

| Resource | URL |
| --- | --- |
| Base URL | [api.vsnexa.com](https://api.vsnexa.com/) |
| Integration guide | [docs.vsnexa.com/aggregator-api](https://docs.vsnexa.com/aggregator-api/) |
| Discovery manifest | [/.well-known/nexa-aggregator.json](https://api.vsnexa.com/.well-known/nexa-aggregator.json) |
| OpenAPI 3.1 | [/openapi.json](https://api.vsnexa.com/openapi.json) |
| Direct wallet interface | [dex.vsnexa.com](https://dex.vsnexa.com/) |

## Operations

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/v1/chains` | Networks, open pairs, and route input limits |
| GET | `/v1/tokens` | Token metadata |
| POST | `/v1/quote` | Request an exact quote |
| POST | `/v1/build` | Obtain the signing request, then the executable transaction |
| GET | `/v1/status` | Check quote usability or transfer status |
| GET | `/v1/health` | Check public API availability |

No API key is required. Execution requires the payer's canonical wallet
signature. Amounts are base-10 integer strings in raw token units; use the
published token decimals for display.

## Integration sequence

1. Read chains and tokens, then select a currently open pair.
2. Request and display an exact quote.
3. Submit the quote identifiers to `/v1/build`.
4. Ask the payer to sign the returned canonical message.
5. Repeat the build request with that signature.
6. Verify the returned network, target, calldata, value, approval, recipient,
   amounts, and expiry before wallet confirmation.
7. Track the resulting fill with `/v1/status`.

Reuse one idempotency key when retrying the same build. Obtain a new quote and
signature whenever payer, recipient, amount, route, or quoted terms change.

The published [OpenAPI document](https://api.vsnexa.com/openapi.json) is the
field-level contract. For the solver-facing signed Feed and Permit interface,
see [Solver Integration](Solver-Integration).

