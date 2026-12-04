---
description: Create an address-only account or connect a custom signer.
title: toAccount
---

# toAccount

Pass a Base58Check address to identify a caller or transaction owner. Pass a
custom signing source to connect a browser wallet, hardware device, HSM or
remote signing service.

## Import

```ts twoslash
import { toAccount } from '@tronweb3/tviem'
```

## Custom signing source

```ts twoslash
import { createWalletClient, http, toAccount, type TronCustomSource } from '@tronweb3/tviem'
import { nile } from '@tronweb3/tviem/chains'
declare const signer: TronCustomSource
// ---cut---
const account = toAccount({
  address: signer.address,
  publicKey: signer.publicKey,
  signTransaction: (transaction) => signer.signTransaction(transaction),
  signMessage: (parameters) => signer.signMessage(parameters),
  signTypedData: (parameters) => signer.signTypedData(parameters),
})

const walletClient = createWalletClient({ account, chain: nile, transport: http() })

await walletClient.sendTrx({
  to: 'TDvSsdrNM5eeXNL3czpa6AxLDHZA9nwe9K',
  amount: 1_000_000n,
})
```

The three signing methods can return values directly or return promises.
tviem waits for the signer, validates the returned transaction, then broadcasts
it. See [Building a dApp](/docs/guides/dapp#connecting-a-wallet) for handling
wallet rejections.

## Address-only account

```ts twoslash
import { toAccount } from '@tronweb3/tviem'

const account = toAccount('TMVQGm1qAQYVdetCeGRRkTWYYrLXuHK2HC')
```

This account can identify the caller for reads and the owner for `build*`
actions. Use [`privateKeyToAccount`](/docs/accounts/privateKeyToAccount)
to create a signer from a private key.

## Returns

- `TronCustomAccount` with `type: 'local'` for a custom source.
- `JsonRpcAccount` with `type: 'json-rpc'` for a Base58Check address.

## Custom source parameters

| Member | Type | Purpose |
| --- | --- | --- |
| `address` | `Address` | Canonical Base58Check address. |
| `publicKey` | `Hex` | Uncompressed public key, 65 bytes starting with `0x04`. |
| `signTransaction` | `(transaction: SignableTransaction) => MaybePromise<SignableTransaction>` | Returns a signed transaction carrying the original owner addresses. |
| `signMessage` | `(parameters: AccountSignMessageParameters) => MaybePromise<Hex>` | Returns a `0x`-prefixed 65-byte TIP-191 signature. |
| `signTypedData` | `(parameters: AccountSignTypedDataParameters) => MaybePromise<Hex>` | Returns a `0x`-prefixed 65-byte TIP-712 signature. |
| `multiSign` | `AccountMultiSignFn` (optional) | Co-signs a transaction for a permission ID. |

`toAccount` accepts a plain object or a class instance and binds each signing
method to that source so it keeps its `this`. It captures and validates the
three required methods at construction. A missing or non-function method
throws `InvalidParameterError` with a `param` such as
`source.signTransaction`.

Preserve existing signatures when co-signing a partly signed transaction.
Actions that need a signer reject a `JsonRpcAccount` with
`AccountTypeNotSupportedError`.

See [Build vs. Send](/docs/guides/build-vs-send) for signing outside the client.
