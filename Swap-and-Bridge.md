# Swap & Bridge

[Nexa DEX](https://dex.vsnexa.com/) provides a direct wallet interface for
supported same-network swaps and cross-network transfers.

- [Open Nexa DEX](https://dex.vsnexa.com/)
- [Read the complete user guide](https://docs.vsnexa.com/dex/)
- [Review verification and security guidance](https://docs.vsnexa.com/verification-security/)

## Before signing

Confirm the source and destination networks, token addresses, exact input and
output amounts, recipient, quote expiry, and wallet network. Nexa does not ask
for a private key or seed phrase.

ERC20 transfers may require an allowance transaction before execution. Native
assets do not require ERC20 approval. Wallet network gas still applies.

## Quotes and availability

The interface displays currently available public routes. A listed network or
token does not guarantee that every pair or amount is available.

A valid quote fixes its displayed input and output, but it does not reserve a
route. If the quote expires or current availability changes, request and review
a new quote before signing.

## Track a transfer

Keep the source transaction hash and follow the transfer until the destination
payout is confirmed. Source-chain inclusion alone does not prove completion.
Avoid resubmitting a pending transfer.

Developers who want the same public quote and build flow can use the
[Aggregator API](Aggregator-API).

