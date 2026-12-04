---
description: Fetch a transaction by id.
title: getTransaction
---

# getTransaction

Fetches a transaction by its id — what was *submitted*, not what it did. For the
execution outcome, use
[`getTransactionInfo`](/docs/actions/public/getTransactionInfo).

## Usage

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
// ---cut---
const transaction = await publicClient.getTransaction({
  hash: '5f2b1d4e8c3a9f0b6d7e2c1a4b5f8e9d0c3a6b7f2e1d4c5a8b9f0e3d6c7a2b1f',
})
```

## Returns

`SignableTransaction & { ret?: readonly TransactionRet[] } | null`

`null` when the node does not know the transaction — it was never broadcast, has
not propagated yet, or (with `confirmed: true`) has not solidified.

The `ret` array carries the coarse result TRON attaches to a transaction, with
`contractRet` such as `'SUCCESS'` or `'REVERT'`.

tviem decodes `raw_data` from the transaction bytes. Narrow each decoded
contract on its `type` before reading its parameters. If the returned
transaction does not match the requested hash, the action throws
`TransactionMismatchError`.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
// ---cut---
const transaction = await publicClient.getTransaction({
  hash: '5f2b1d4e8c3a9f0b6d7e2c1a4b5f8e9d0c3a6b7f2e1d4c5a8b9f0e3d6c7a2b1f',
})

if (transaction === null) {
  // Unknown to this node.
} else {
  transaction.txID
  transaction.ret?.[0]?.contractRet

  const contract = transaction.raw_data.contract[0]
  if (contract?.type === 'TransferContract') {
    contract.parameter.value.amount
  }
}
```

Decoded `int64` fields are numbers when representable without precision loss
and decimal strings for larger values. Use `RawDataInput` when assembling
transactions with `bigint` inputs for serialization.

## Parameters

### hash

- **Type:** `string`

The 64-digit hex transaction id, with an optional `0x` prefix. tviem sends it
to the node as lowercase hex without the prefix. Use the `txID` returned by
write actions such as [`sendTrx`](/docs/actions/wallet/sendTrx).

### confirmed (optional)

- **Type:** `boolean`
- **Default:** `false`

Read from the SolidityNode. A just-broadcast transaction reads as `null` there
until it solidifies.

## Related

- [`getTransactionInfo`](/docs/actions/public/getTransactionInfo) — the receipt:
  fees, energy, logs, status
- [`waitForTransactionReceipt`](/docs/actions/public/waitForTransactionReceipt) —
  poll until the receipt exists
