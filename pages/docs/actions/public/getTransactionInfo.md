---
description: Fetch a transaction's receipt.
title: getTransactionInfo
---

# getTransactionInfo

Fetches a transaction's receipt — what it actually did: status, fees burned,
energy and bandwidth consumed, return data and emitted logs.

## Usage

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
// ---cut---
const receipt = await publicClient.getTransactionInfo({
  hash: '5f2b1d4e8c3a9f0b6d7e2c1a4b5f8e9d0c3a6b7f2e1d4c5a8b9f0e3d6c7a2b1f',
})
```

## Returns

`TransactionInfo | null`

`null` when the transaction has not executed yet — it is still pending, or (with
`confirmed: true`) has not solidified.

| Field              | Type                        | Meaning                                    |
| ------------------ | --------------------------- | ------------------------------------------ |
| `id`               | `string`                    | Transaction id                              |
| `blockNumber`      | `bigint`                    | Including block's height                    |
| `blockTimeStamp`   | `bigint`                    | Including block's timestamp (ms)            |
| `status`           | `'success' \| 'reverted'`   | Coarse execution status                     |
| `fee`              | `bigint`                    | Total fee burned (SUN)                      |
| `energyUsage`      | `bigint`                    | Energy consumed by the caller               |
| `energyUsageTotal` | `bigint`                    | Total energy (caller + contract origin)     |
| `energyFee`        | `bigint`                    | Energy paid for in TRX (SUN)                |
| `originEnergyUsage` | `bigint`                   | Energy paid by the contract origin          |
| `energyPenaltyTotal` | `bigint`                 | Dynamic energy penalty included in usage    |
| `netUsage`         | `bigint`                    | Bandwidth consumed                          |
| `netFee`           | `bigint`                    | Bandwidth paid for in TRX (SUN)             |
| `packingFee`       | `bigint`                    | Fee for including the transaction (SUN)    |
| `result`           | `TransactionResult`, optional | Precise contract execution result       |
| `resMessage`       | `string`, optional           | The node's failure message as hex          |
| `revertReason`     | `string`, optional           | Decoded revert reason when available       |
| `contractResult`   | `readonly string[]`         | Raw ABI-encoded return values (bare hex)    |
| `contractAddress`  | `Address`, optional          | Contract called or created                  |
| `logs`             | `readonly TransactionLog[]` | Emitted event logs                          |
| `internalTransactions` | `readonly InternalTransaction[]` | Transfers made during execution |

## Checking whether it worked

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
// ---cut---
const receipt = await publicClient.getTransactionInfo({
  hash: '5f2b1d4e8c3a9f0b6d7e2c1a4b5f8e9d0c3a6b7f2e1d4c5a8b9f0e3d6c7a2b1f',
})

if (receipt === null) {
  // Not executed yet.
} else if (receipt.status === 'reverted') {
  console.error(receipt.revertReason ?? receipt.result)
} else {
  receipt.energyUsageTotal
  //      ^?
}
```

A reverted transaction is still a transaction: it occupies a block and burns
what it consumed. `status: 'reverted'` is not an error, and `getTransactionInfo`
does not throw for it.
For a failed execution, `revertReason` comes from the decoded `Error(string)`
in `contractResult[0]` when available, otherwise from the decoded
`resMessage`. A successful receipt omits this field.

## Internal transfers

`internalTransactions` is empty when the node returns none. Each entry gives
the internal hash, the caller and recipient as Base58Check when present, and
the `callValueInfo` amounts as `bigint`. A value without `tokenId` is TRX in
SUN. A value with `tokenId` is in that TRC-10 asset's smallest unit.
Use `rejected` to distinguish a reverted internal transfer. The optional
`note` is the node's decoded call kind, such as `call` or `create`.

## Decoding receipt logs

Use `parseEventLogs` with the contract ABI. Filter by an event name when
you only need one event. By default it returns exact decodes.

Keep the signature topic at `topics[0]` for non-anonymous events.
`parseEventLogs` skips logs with a missing or mismatched signature topic, even
with `strict: false`. When decoding a single log, `decodeEventLog` throws in
those cases.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
<!--@include: ../../../../snippets/trc20Abi.ts-->
// ---cut---
import { parseEventLogs } from '@tronweb3/tviem'

const receipt = await publicClient.getTransactionInfo({
  hash: '5f2b1d4e8c3a9f0b6d7e2c1a4b5f8e9d0c3a6b7f2e1d4c5a8b9f0e3d6c7a2b1f',
})

const transfers = parseEventLogs({
  abi: trc20Abi,
  logs: receipt?.logs ?? [],
  eventName: 'Transfer',
})
```

## Parameters

### hash

- **Type:** `string`

The 64-digit hex transaction id, with an optional `0x` prefix. tviem sends it
to the node as lowercase hex without the prefix.

### confirmed (optional)

- **Type:** `boolean`
- **Default:** `false`

Read the receipt from the SolidityNode, which only carries solidified
transactions.

## Related

- [`waitForTransactionReceipt`](/docs/actions/public/waitForTransactionReceipt) —
  poll until this returns non-`null`
- [`getTransaction`](/docs/actions/public/getTransaction) — what was submitted
