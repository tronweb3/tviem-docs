---
description: Address-only accounts, key-backed accounts and custom signers.
title: Accounts
---

# Accounts

An **Account** identifies a TRON address and may provide signing methods.

- A **key-backed account** holds a private key in your process and signs in-process.
  Built with [`privateKeyToAccount`](/docs/accounts/privateKeyToAccount),
  [`mnemonicToAccount`](/docs/accounts/mnemonicToAccount) or
  [`hdKeyToAccount`](/docs/accounts/hdKeyToAccount).
- A **custom account** delegates signing to functions you supply. The
  key stays in a browser wallet, a hardware device or an HSM. Built with
  [`toAccount`](/docs/accounts/toAccount).
- A **JSON-RPC account** holds only a Base58Check address. It can build
  unsigned transactions and identify a caller for reads.

Key-backed and custom accounts both have `type: 'local'` and can sign.
Signing and write actions reject address-only accounts with
`AccountTypeNotSupportedError`.

## Usage

Attach an Account to a [Wallet Client](/docs/clients/wallet) and it is hoisted
onto every write:

```ts twoslash
<!--@include: ../../../snippets/walletClient.ts-->
```

Or pass one per call:

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts#imports-->
import { createWalletClient, privateKeyToAccount } from '@tronweb3/tviem'
// ---cut---
const account = privateKeyToAccount(
  '0x0000000000000000000000000000000000000000000000000000000000000001',
)

const walletClient = createWalletClient({
  chain: mainnet,
  transport: http(),
})

await walletClient.sendTrx({
  account, // [!code focus]
  to: 'TRecipientAccountDemoxxxxxxxxxxxxx',
  amount: 1_000_000n,
})
```

## Building for an address

A string passed as `account` must be a Base58Check address. This lets you
prepare a transaction for a wallet that holds the signing key.

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts#imports-->
import { createWalletClient } from '@tronweb3/tviem'
// ---cut---
const builder = createWalletClient({
  account: 'TMVQGm1qAQYVdetCeGRRkTWYYrLXuHK2HC', // [!code focus]
  chain: mainnet,
  transport: http(),
})

const unsigned = await builder.buildSendTrx({
  to: 'TDvSsdrNM5eeXNL3czpa6AxLDHZA9nwe9K',
  amount: 1_000_000n,
})
```

:::warning
`0x…0001` is a counting placeholder, not a usable key.

A key written inline is a key in your Git history. Read it from an environment
variable or a secrets manager, and pass it to
[`privateKeyToAccount`](/docs/accounts/privateKeyToAccount). Use
[`toAccount`](/docs/accounts/toAccount) to keep the key in a wallet or HSM.

A Local Account keeps the key in memory for the lifetime of the process, so it
is reachable from a heap dump, a debugger, or a crash report that ships to a
third party.
:::

## What an Account exposes

| Member            | Purpose                                                     |
| ----------------- | ----------------------------------------------------------- |
| `address`         | The Base58Check (`T…`) address                               |
| `signTransaction` | Signs a transaction, appending to its `signature` list       |
| `signMessage`     | Signs a message (TIP-191)                                    |
| `signTypedData`   | Signs TIP-712 typed structured data                          |
| `multiSign`       | Co-signs under a specific permission id                      |

Only accounts with `type: 'local'` expose signing methods, and a custom account
can omit `multiSign`. Always await these methods because they can return a
promise. Use [`multiSign`](/docs/actions/wallet/multiSign) to collect signatures
from multiple permissioned accounts.

## Key generation

- [`generatePrivateKey`](/docs/accounts/generatePrivateKey) — a random key
- [`generateMnemonic`](/docs/accounts/generateMnemonic) — a random BIP-39 phrase

## Derivation path

TRON's BIP-44 coin type is **195**, so the default path is:

```
m/44'/195'/0'/0/0
```

[`mnemonicToAccount`](/docs/accounts/mnemonicToAccount) and
[`hdKeyToAccount`](/docs/accounts/hdKeyToAccount) let you vary the account,
change and address indices, or supply the whole path.
