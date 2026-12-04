---
description: Sign a transaction without broadcasting it.
title: signTransaction
---

# signTransaction

Signs a transaction, appending to its signature list. Nothing is broadcast.

## Usage

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
const unsigned = await walletClient.buildSendTrx({
  to: 'TRecipientAccountDemoxxxxxxxxxxxxx',
  amount: 1_000_000n,
})

const signed = await walletClient.signTransaction({ transaction: unsigned })
```

Then broadcast it whenever you are ready:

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

## Signer and transaction owner

The transaction owner signs with `signTransaction`. Use
[`multiSign`](/docs/actions/wallet/multiSign) to add a signature from a
different key authorized by an account permission.

The action awaits signing accounts and checks the returned transaction with
`txCheck`. The result must carry a signature and preserve each contract's
owner address. These checks also apply to custom wallets that rebuild a
transaction while signing.

For the standalone private-key utility, import `signTransaction` from
`@tronweb3/tviem/accounts` and pass `{ transaction, privateKey }`. The
utility derives the expected owner from the private key.

## Returns

`SignableTransaction`

The transaction with one more signature attached.

## Parameters

### transaction

- **Type:** `SignableTransaction`

The unsigned transaction to sign. Use
[`multiSign`](/docs/actions/wallet/multiSign) to add a permissioned signature
to a partly signed transaction.

### account (optional)

- **Type:** `TronAccount | Address`

The signer. It must resolve to an account with `type: 'local'` and defaults
to the Client's hoisted account.

## Related

- [Build vs. Send](/docs/guides/build-vs-send)
- [`multiSign`](/docs/actions/wallet/multiSign)
- [`broadcastTransaction`](/docs/actions/wallet/broadcastTransaction)
