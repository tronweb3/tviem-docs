---
description: Sign TIP-712 typed structured data.
title: signTypedData
---

# signTypedData

Signs TIP-712 typed structured data — TRON's counterpart to EIP-712.

Unlike [`signMessage`](/docs/actions/wallet/signMessage), the payload has a
declared structure, so a wallet can show the user what they are actually
approving instead of an opaque blob.

## Usage

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
const signature = await walletClient.signTypedData({
  domain: {
    name: 'Example dApp',
    version: '1',
    chainId: 728126428,
  },
  types: {
    Order: [
      { name: 'maker', type: 'address' },
      { name: 'amount', type: 'uint256' },
    ],
  },
  primaryType: 'Order',
  message: {
    maker: '0xabcdefabcdefabcdefabcdefabcdefabcdefabcd',
    amount: 1_000_000n,
  },
})
```

## Returns

`Hex`. A `0x`-prefixed 65-byte signature. Use `parseSignature` to access the
signature components.

## Parameters

### domain

- **Type:** `TypedDataDomain`

The TIP-712 domain separator. `chainId` should be TRON's chain id — `728126428`
for mainnet, which you can read off the chain object rather than hard-coding:

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
const signature = await walletClient.signTypedData({
  domain: {
    name: 'Example dApp',
    version: '1',
    chainId: walletClient.chain.id, // [!code focus]
  },
  types: {
    Order: [{ name: 'amount', type: 'uint256' }],
  },
  primaryType: 'Order',
  message: { amount: 1_000_000n },
})
```

### types

- **Type:** `TypedData | TypedDataTypes`

The struct definitions. By default, the SDK derives `EIP712Domain` from
`domain`.

Use identifiers for struct names and keep field names unique within each
struct. For an array of items, declare the struct as `Item` and set the field's
`type` to `Item[]`. An invalid struct name such as `Item[]` throws
`InvalidStructTypeError`. A duplicate field throws `TypedDataError`, with a
path such as `Item.id`.

### primaryType

- **Type:** `string`

Use a struct name from `types`, or `'EIP712Domain'` to sign the domain alone.
The SDK's local signer validates `primaryType` at runtime. The example below
type-checks and throws `InvalidPrimaryTypeError` when run because `Trade` is
missing from `types`.

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
await walletClient.signTypedData({
  domain: { name: 'Example dApp' },
  types: {
    Order: [{ name: 'amount', type: 'uint256' }],
  },
  primaryType: 'Trade',
  message: { amount: 1_000_000n },
})
```

### message

- **Type:** `Record<string, unknown>`

Provide the values declared by the selected struct. The SDK's local signer
validates those values at runtime. Omit `message` for a domain-only signature.

For `address` fields, pass Base58Check, TRON hex (`41…`), or EVM hex (`0x…`).
The local signer converts the address to its 20-byte EVM form for TIP-712
encoding.

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
const signature = await walletClient.signTypedData({
  domain: { name: 'Example dApp', chainId: walletClient.chain.id },
  types: {
    Order: [
      { name: 'maker', type: 'address' },
      { name: 'amount', type: 'uint256' },
    ],
  },
  primaryType: 'Order',
  message: {
    maker: walletClient.account.address, // [!code focus]
    amount: 1_000_000n,
  },
})
```

### account (optional)

- **Type:** `TronAccount | Address`

The signer. It must resolve to an account with `type: 'local'` and defaults
to the Client's hoisted account.

## Errors and verification

Use `TypedDataError.path`, when present, to locate an invalid or missing field.
For example, `Order.items[0].amount` identifies the first item's amount. The
same validation is used by `hashTypedData` and the private-key
`signTypedData` utility.

Use `verifyTypedData` with the original typed data, the expected address and
the signature. Like `verifyMessage`, it accepts hex, bytes or components
`{ r, s, v }` or `{ r, s, yParity }`. `verifyTypedData` returns `false` for an
invalid schema, a malformed signature, or a signature mismatch.

## Related

- [`signMessage`](/docs/actions/wallet/signMessage)
- [Addresses](/docs/guides/addresses) — when each address form applies
