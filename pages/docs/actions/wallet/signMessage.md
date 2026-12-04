---
description: Sign a message.
title: signMessage
---

# signMessage

Signs a message with the account's key. Nothing touches the chain — this is for
proving control of an address off-chain.

## Usage

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
const signature = await walletClient.signMessage({
  message: 'hello world',
})
```

## Raw bytes

Pass `{ raw }` to sign bytes rather than a UTF-8 string:

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
const signature = await walletClient.signMessage({
  message: { raw: '0xdeadbeef' }, // [!code focus]
})
```

## Returns

`Hex`. A `0x`-prefixed 65-byte signature. Use `parseSignature` to read its
`r`, `s`, `v` and `yParity` components.

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
import { parseSignature, serializeSignature, verifyMessage } from '@tronweb3/tviem'

const message = 'hello world'
const signature = await walletClient.signMessage({ message })
const { r, s, v, yParity } = parseSignature(signature)
const hex = serializeSignature({ r, s, yParity })
const verified = verifyMessage({ address: account.address, message, signature: hex })
```

`parseSignature` also accepts bare 65-byte hex, such as a transaction signature
entry. It accepts recovery bytes `0`, `1`, `27` and `28`, and normalizes
`v` to `27` or `28`. When serializing components, pass that `v` or supply
`yParity` as `0` or `1`. Invalid input throws `InvalidSignatureError`.
Verification and recovery accept the same component object, as well as
wire-form hex or a 65-byte array.

## Parameters

### message

- **Type:** `SignableMessage`

The message to sign. A string is UTF-8 text. For a raw message use `{ raw }`
with whole-byte `0x`-prefixed hex or a `Uint8Array`.

When verifying a valid message, `verifyMessage` returns `false` for a malformed
or mismatched signature. A malformed `message.raw` throws during hashing. Raw
strings with a missing `0x` prefix or invalid hex characters throw
`InvalidParameterError` with `param: 'message.raw'`. An odd number of hex digits
throws `InvalidHexValueError`.

### account (optional)

- **Type:** `TronAccount | Address`

The signer. It must resolve to an account with `type: 'local'` and defaults
to the Client's hoisted account.

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
// ---cut---
const other = privateKeyToAccount(
  '0x0000000000000000000000000000000000000000000000000000000000000002',
)

const signature = await walletClient.signMessage({
  account: other, // [!code focus]
  message: 'hello world',
})
```

:::warning
`0x…0002` is a placeholder. Never hard-code a real key — read it from an
environment variable or a secrets manager, or keep it out of your process with
[`toAccount`](/docs/accounts/toAccount).

Be equally careful with what you sign. A signature proves the key approved those
exact bytes, and it stays valid forever. Never sign a message you did not
construct yourself, and prefer
[`signTypedData`](/docs/actions/wallet/signTypedData) when a human has to
understand what they are approving.
:::

## Related

- [`signTypedData`](/docs/actions/wallet/signTypedData) — structured data, which
  a wallet can display meaningfully
- [`signTransaction`](/docs/actions/wallet/signTransaction) — signing a
  transaction instead
