---
description: Co-sign a transaction under a multi-signature permission.
title: multiSign
---

# multiSign

Co-signs a transaction under a specific permission id, for TRON's
multi-signature accounts.

## Background

A TRON account can carry weighted permissions: several keys, each with a weight,
and a threshold that the accumulated weight must reach before a transaction is
valid. `multiSign` adds one signer's contribution.

## Usage

Build under the permission, then collect signatures:

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
// 1. Build under permission 2.
const unsigned = await walletClient.buildSendTrx({
  to: 'TRecipientAccountDemoxxxxxxxxxxxxx',
  amount: 1_000_000n,
  permissionId: 2,
})

// 2. Each signer adds their signature.
const once = await walletClient.multiSign({
  transaction: unsigned,
})

const second = privateKeyToAccount(
  '0x0000000000000000000000000000000000000000000000000000000000000002',
)
const twice = await walletClient.multiSign({
  transaction: once,
  account: second,
})

// 3. Broadcast once the threshold is met.
const { txid } = await walletClient.broadcastTransaction({
  transaction: twice,
})
```

Signatures accumulate, so the transaction can travel between signers — each one
passes it through `multiSign` and hands it on.

:::warning
The keys above are counting placeholders (`0x…0001`, `0x…0002`).

The sample also shows two signers in one process, which is what a multi-signature
account exists to avoid. In a real setup each key lives with its own holder and
only the partly-signed transaction travels between them.
:::

## Checking whether you have enough

Before broadcasting, ask the node whether the accumulated weight clears the
threshold:

```ts twoslash
<!--@include: ../../../../snippets/clients.ts-->
import type { SignableTransaction } from '@tronweb3/tviem'
declare const signedTransaction: SignableTransaction
// ---cut---
const weight = await publicClient.getSignWeight({
  transaction: signedTransaction,
})

const approved = await publicClient.getApprovedList({
  transaction: signedTransaction,
})

const hasEnoughWeight =
  weight.permission !== undefined &&
  weight.currentWeight >= weight.permission.threshold
```

`getSignWeight` can return `NOT_ENOUGH_PERMISSION` while signatures are
still being collected. `getApprovedList` returns the addresses that have
already signed. Both actions require a built transaction with `txID` and
`raw_data_hex` and throw `MissingFieldError` if either is absent. When the
node echoes a different transaction, they throw `TransactionMismatchError`.
The `transaction` they return is the local, canonicalized copy.

## Returns

`SignableTransaction`

The transaction with one more signature attached.

## Parameters

### transaction

- **Type:** `SignableTransaction`

The transaction to co-sign — fresh, or already carrying other signatures.

### account (optional)

- **Type:** `TronAccount | Address`

A signing account with a `multiSign` method. Defaults to the Client's hoisted
account. A custom account must supply the method to co-sign.

### privateKey (optional)

- **Type:** `Hex | string`

A signer's secp256k1 private key, `0x`-prefixed or bare hex. An explicit key
takes precedence over the Client's account. Pass at most one of the
per-call `account` and `privateKey` options.

### permissionId (optional)

- **Type:** `number`

Defaults to the permission ID already in the transaction, or `0` for the
owner permission when no ID was set. An explicit ID must match an already
bound permission. On the SDK signing path, a nonzero ID can bind an unsigned
transaction that has no permission yet. This changes its bytes and `txID`.
Use the transaction returned by `multiSign` for subsequent signatures.
An invalid or mismatched permission ID, or an attempt to bind after signing,
throws `PermissionError`.

## Setting up permissions

Use `permissionName` to name owner, witness and active permissions. Supply the
complete permission set because this action replaces it.

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
import type { AccountPermissionUpdateParameters } from '@tronweb3/tviem'
declare const actives: AccountPermissionUpdateParameters['actives']
// ---cut---
const unsigned = await walletClient.buildAccountPermissionUpdate({
  owner: {
    permissionName: 'owner',
    threshold: 1n,
    keys: [{ address: account.address, weight: 1n }],
  },
  actives,
})
```

See the [full catalog](/docs/actions/wallet/catalog).

## Related

- [`signTransaction`](/docs/actions/wallet/signTransaction) — single-signature
- [`broadcastTransaction`](/docs/actions/wallet/broadcastTransaction)
- [Building a Wallet](/docs/guides/wallet)
