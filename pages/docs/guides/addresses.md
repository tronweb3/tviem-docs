---
description: TRON's three address forms and when each applies.
title: Addresses
---

# Addresses

TRON has three address forms. They are the same account — the same 21-byte
payload, rendered three ways — but they are not interchangeable strings, and
mixing them up is the most common source of confusion when moving from Ethereum.

## The three forms

| Form            | Looks like                                   | Type              | Where it appears                       |
| --------------- | -------------------------------------------- | ----------------- | -------------------------------------- |
| **Base58Check** | `TSenderAccountDemoxxxxxxxxxxxxxxxx`         | `` `T${string}` `` | Explorers, wallets, decoded ABI addresses |
| **TRON hex**    | `41abcdefabcdefabcdefabcdefabcdefabcdefabcd` | `` `41${string}` `` | TRON's HTTP API request bodies         |
| **EVM hex**     | `0xabcdefabcdefabcdefabcdefabcdefabcdefabcd` | `` `0x${string}` `` | Inside the TVM, ABI encoding, TIP-712  |

The relationship is mechanical:

```
payload    = 0x41 ++ <20-byte EVM address>
TRON hex   = hex(payload)                 // 42 chars, no 0x
Base58Check = base58(payload ++ checksum) // 34 chars, T-prefixed
EVM hex    = 0x ++ hex(payload[1..])      // drop the 0x41
```

So the EVM form is the TRON form with its `0x41` prefix byte removed. The `T`
prefix on Base58Check is a consequence of every payload starting with `0x41`,
not an added marker.

## Which one tviem wants

Parameters typed as `Address` take a Base58Check string. Examples include
`getBalance.address` and the top-level contract `address` in `readContract`.
TypeScript reports an error for this `getBalance` call.

```ts twoslash
// @errors: 2322
<!--@include: ../../../snippets/publicClient.ts-->
// ---cut---
await publicClient.getBalance({
  address: '0xabcdefabcdefabcdefabcdefabcdefabcdefabcd',
})
```

Solidity `address` inputs inside `args` use `AddressInput`. Pass Base58Check,
TRON hex, or EVM hex and `readContract` encodes the 20-byte address for the TVM.

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts-->
<!--@include: ../../../snippets/trc20Abi.ts-->
// ---cut---
const balance = await publicClient.readContract({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  account: 'TSenderAccountDemoxxxxxxxxxxxxxxxx',
  abi: trc20Abi,
  functionName: 'balanceOf',
  args: ['0xabcdefabcdefabcdefabcdefabcdefabcdefabcd'], // [!code focus]
})
```

## TIP-712 typed data

Pass Base58Check directly for a TIP-712 `address` field. The SDK's local
signer converts it to the 20-byte EVM form when encoding the message.

```ts twoslash
<!--@include: ../../../snippets/walletClient.ts-->
// ---cut---
await walletClient.signTypedData({
  domain: { name: 'Example', chainId: walletClient.chain.id },
  types: { Order: [{ name: 'maker', type: 'address' }] },
  primaryType: 'Order',
  message: { maker: walletClient.account.address }, // [!code focus]
})
```

## Comparing address forms

`readContract` decodes ABI `address` outputs to Base58Check `Address`. Use
`isAddressEqual` to compare that result with a hex address from another source.

```ts twoslash
import { type Address, isAddressEqual } from '@tronweb3/tviem'
// ---cut---
declare const owner: Address

const isOwner = isAddressEqual(owner, '0xabcdefabcdefabcdefabcdefabcdefabcdefabcd')
```

:::warning
Never compare addresses with `===` unless you are certain both sides are in the
same form. `'TJRab…' === '0x52a4…'` is `false` for the same account.
:::

## Validating input

Use `isAddress` to validate a string and narrow it to `Address` for parameters
such as `getBalance.address`.

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts-->
// ---cut---
import { isAddress } from '@tronweb3/tviem'

declare const input: string

if (!isAddress(input)) throw new Error('not a TRON address')

// `input` is `T${string}` from here on.
const balance = await publicClient.getBalance({ address: input })
```

By default this verifies the Base58Check **checksum**, not just the shape — so a
mistyped character is caught rather than sent to the chain. That check is the
main reason Base58Check exists; do not skip it on user input.

## Converting

```ts twoslash
import { addressToHex, toBase58, toEvm } from '@tronweb3/tviem'

const base58 = toBase58('0xabcdefabcdefabcdefabcdefabcdefabcdefabcd')
const tronHex = addressToHex('TSenderAccountDemoxxxxxxxxxxxxxxxx')
const evm = toEvm('TSenderAccountDemoxxxxxxxxxxxxxxxx')
```

All three accept any input form, so they double as normalizers. See
[Address Utilities](/docs/utilities/address).

## Deriving

```ts twoslash
import { privateKeyToAddress, publicKeyToAddress } from '@tronweb3/tviem'

const fromPrivate = privateKeyToAddress(
  '0x0000000000000000000000000000000000000000000000000000000000000001',
)

declare const publicKey: `0x${string}`
const fromPublic = publicKeyToAddress(publicKey)
```

Both return Base58Check.

:::warning
`0x…0001` is a placeholder key. Deriving an address is a one-way step, but it
still requires the key as input — never hard-code a real one, and prefer
`account.address` when you already hold an
[Account](/docs/accounts/intro).

`publicKeyToAddress` needs no secret at all. Use it when you are deriving
addresses for accounts you do not sign for.
:::
