---
description: Broadcast a signed transaction.
title: broadcastTransaction
---

# broadcastTransaction

Broadcasts an already-signed transaction to the network.

This is the last step of the split flow — build, sign, broadcast. When you do
not need the steps apart, [`sendTrx`](/docs/actions/wallet/sendTrx) and friends
do all three.

## Usage

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
const unsigned = await walletClient.buildSendTrx({
  to: 'TRecipientAccountDemoxxxxxxxxxxxxx',
  amount: 1_000_000n,
})

const signed = await walletClient.signTransaction({ transaction: unsigned })

const { txid } = await walletClient.broadcastTransaction({
  transaction: signed,
})
```

## Returns

`BroadcastTransactionReturnType`

The action resolves only when the node returns `result: true`.

| Field         | Type                            | Meaning                                                       |
| ------------- | ------------------------------- | ------------------------------------------------------------- |
| `txid`        | `string`                        | Input `transaction.txID` as lowercase hex without a `0x` prefix |
| `result`      | `boolean`, optional in the type | The node's positive acknowledgement                           |
| `code`        | `string`, optional              | The node's response code                                      |
| `message`     | `string`, optional              | The node's message, hex-decoded when decodable                |
| `transaction` | `SignableTransaction`           | The transaction snapshot sent to the node                     |

Build-and-broadcast actions such as [`sendTrx`](/docs/actions/wallet/sendTrx)
expose the hash as `txID` on the returned transaction.

## Parameters

### transaction

- **Type:** `SignableTransaction`

A transaction carrying `txID`, `raw_data_hex`, and at least one signature. If
the signature list is missing or empty, tviem throws `TronRpcError` before
sending a request. A missing `txID` or `raw_data_hex` throws `MissingFieldError`.

Before sending the request, tviem decodes `raw_data_hex` into the `raw_data`
JSON that the FullNode uses to rebuild the transaction.

:::warning
A transaction carrying an `int64` past `2^53 − 1` — an `amount`, `call_value`
or staked balance above roughly 9 billion TRX in SUN, or a large TRC-10
amount — is rejected on this path with `CONTRACT_VALIDATE_ERROR`. Broadcast it
with [`broadcastHex`](#broadcasthex) instead. See
[Very large integers](#very-large-integers).
:::

## Broadcasting from elsewhere

Because the transaction is just data, the signing step can happen anywhere — a
hardware wallet, an offline machine, a co-signer service:

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
import type { SignableTransaction } from '@tronweb3/tviem'
declare const device: { sign: (tx: SignableTransaction) => Promise<SignableTransaction> }
// ---cut---
const unsigned = await walletClient.buildSendTrx({
  to: 'TRecipientAccountDemoxxxxxxxxxxxxx',
  amount: 1_000_000n,
})

// Serialize, hand off, get it back signed.
const signed = await device.sign(unsigned)

const { txid } = await walletClient.broadcastTransaction({
  transaction: signed,
})
```

## broadcastHex

The byte-exact counterpart. `broadcastHex` takes the full signed `Transaction`
protobuf as hex, and the node relays those bytes as they are, without
re-parsing any JSON. `toBroadcastHex` produces that hex from a signed
transaction.

### Very large integers

On the JSON broadcast path, tviem preserves `int64` values past `2^53 − 1` as
decimal strings. java-tron expects bare JSON numbers for those fields and
rejects a contract containing the decimal strings with
`CONTRACT_VALIDATE_ERROR` (`No contract!`).

The threshold is 9,007,199,254,740,991 SUN, roughly 9 billion TRX. It applies
to every `int64` in the transaction model — the `amount` of a TRX or TRC-10
transfer, `call_value`, a frozen or delegated balance — and is easiest to cross
with a TRC-10 token at high precision. ABI-encoded arguments are not affected:
a `uint256` token amount passed to `writeContract` travels as hex in `data`.

For such a transaction, broadcast the bytes instead. The build-and-broadcast
actions (`sendTrx`, `sendTrc10`, …) take the JSON path too, so split the flow —
build, sign, then `broadcastHex`:

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
import { toBroadcastHex } from '@tronweb3/tviem'

// 10 billion TRX in SUN — past 2^53, so the JSON path cannot carry it.
const unsigned = await walletClient.buildSendTrx({
  to: 'TRecipientAccountDemoxxxxxxxxxxxxx',
  amount: 10_000_000_000_000_000n,
})
const signed = await walletClient.signTransaction({ transaction: unsigned })

const { txid } = await walletClient.broadcastHex({
  serializedTransaction: toBroadcastHex(signed),
})
```

### Bytes from elsewhere

The hex can also come from another stack entirely — TronWeb, a hardware
wallet, a co-signer service. Wire fields tviem's JSON model does not represent
survive untouched:

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
declare const signedHexFromWallet: string
// ---cut---
const { txid } = await walletClient.broadcastHex({
  serializedTransaction: signedHexFromWallet,
})
```

### Parameters

#### serializedTransaction

- **Type:** `string`

The full signed `Transaction` protobuf as hex — `toBroadcastHex` output, or
bytes serialized elsewhere. Bare or `0x`-prefixed, any case. It must carry
exactly one `raw_data` and at least one signature; anything else is refused
before a request is sent.

Both broadcast actions throw `InvalidParameterError` if their required input
is missing. With the HTTP transport, `TRANSACTION_EXPIRATION_ERROR` and
`TAPOS_ERROR` surface as `TransactionExpiredError`. Other broadcast rejections
with an error code throw `TronBroadcastError`, which exposes the response `code`
and transaction `txid` when present.

### Returns

`BroadcastHexReturnType`

The action resolves only when the node returns `result: true`. An empty response
object or `{ result: false }` without an error code throws `TronRpcError`.

| Field         | Type                            | Meaning                                                     |
| ------------- | ------------------------------- | ----------------------------------------------------------- |
| `txid`        | `string`                        | The transaction id, computed locally from the relayed bytes |
| `result`      | `boolean`, optional in the type | The node's positive acknowledgement                        |
| `code`        | `string`, optional              | The node's response code                                    |
| `message`     | `string`, optional              | The node's message, hex-decoded when decodable              |
| `transaction` | `unknown`, optional             | The node's own decoding of the bytes, when echoed           |

## Related

- [Build vs. Send](/docs/guides/build-vs-send)
- [`signTransaction`](/docs/actions/wallet/signTransaction)
- [`waitForTransactionReceipt`](/docs/actions/public/waitForTransactionReceipt) —
  what happened after the broadcast
