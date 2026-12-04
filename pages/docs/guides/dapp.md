---
description: Building a dApp with tviem, end to end.
title: Building a dApp
---

# Building a dApp

The read-heavy path: show balances and token data, let a user sign with their
own wallet, confirm what happened.

## Shape of the app

Most dApps want two clients with different lifetimes:

- One **Public Client**, created once and shared. It holds no key and is safe to
  put in a module scope.
- One **Wallet Client** per connected user, created when they connect.

```ts twoslash
// @filename: client.ts
// ---cut---
import { createPublicClient, http } from '@tronweb3/tviem'
import { mainnet } from '@tronweb3/tviem/chains'

export const publicClient = createPublicClient({
  chain: mainnet,
  transport: http('https://api.trongrid.io', {
    apiKey: process.env.TRONGRID_API_KEY,
  }),
})
```

Use an API key from the start. Public endpoints rate-limit hard enough to look
like a bug.

## Connecting a wallet

The user's key lives in their wallet, not your process, so build the account
from signing functions with [`toAccount`](/docs/accounts/toAccount):

```ts twoslash
import type { TronCustomSource } from '@tronweb3/tviem'
declare const injected: TronCustomSource
// ---cut---
import {
  createWalletClient,
  http,
  toAccount,
  UserRejectedRequestError,
} from '@tronweb3/tviem'
import { mainnet } from '@tronweb3/tviem/chains'

async function signWithWallet<Result>(sign: () => Result | Promise<Result>) {
  try {
    return await sign()
  } catch (error) {
    if (
      typeof error === 'object' &&
      error !== null &&
      'code' in error &&
      error.code === 4001
    ) {
      throw new UserRejectedRequestError({
        cause: error instanceof Error ? error : undefined,
      })
    }
    throw error
  }
}

const account = toAccount({
  address: injected.address,
  publicKey: injected.publicKey,
  signTransaction: (transaction) =>
    signWithWallet(() => injected.signTransaction(transaction)),
  signMessage: (parameters) => signWithWallet(() => injected.signMessage(parameters)),
  signTypedData: (parameters) =>
    signWithWallet(() => injected.signTypedData(parameters)),
})

const walletClient = createWalletClient({
  account,
  chain: mainnet,
  transport: http(),
})
```

Implement the adapter's three signing methods using your wallet's API. The
client awaits each call. Map the wallet's rejection code to
`UserRejectedRequestError` so your UI can handle a declined request separately.
A rejection stops the action before it broadcasts.

## Reading balances

TRX and a token, together:

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts-->
<!--@include: ../../../snippets/trc20Abi.ts-->
// ---cut---
import { formatTrx, formatUnits } from '@tronweb3/tviem'

const user = 'TSenderAccountDemoxxxxxxxxxxxxxxxx'
const usdt = 'TTokenContractDemoxxxxxxxxxxxxxxxx'

const [trx, tokenBalance, decimals, symbol] = await Promise.all([
  publicClient.getBalance({ address: user }),
  publicClient.readContract({
    address: usdt,
    account: user,
    abi: trc20Abi,
    functionName: 'balanceOf',
    args: [user],
  }),
  publicClient.readContract({
    address: usdt,
    account: user,
    abi: trc20Abi,
    functionName: 'decimals',
  }),
  publicClient.readContract({
    address: usdt,
    account: user,
    abi: trc20Abi,
    functionName: 'symbol',
  }),
])

const display = {
  trx: `${formatTrx(trx)} TRX`,
  token: `${formatUnits(tokenBalance, Number(decimals))} ${symbol}`,
}
```

Batch independent reads with `Promise.all` — each one is a separate HTTP
request, and doing them in sequence is the easiest performance mistake to make.

## Binding a contract

If you touch the same contract repeatedly,
[`getContract`](/docs/contract/getContract) removes the repetition:

```ts twoslash
<!--@include: ../../../snippets/clients.ts-->
<!--@include: ../../../snippets/trc20Abi.ts-->
// ---cut---
import { getContract } from '@tronweb3/tviem'

const user = 'TSenderAccountDemoxxxxxxxxxxxxxxxx'

const usdt = getContract({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  abi: trc20Abi,
  client: publicClient,
})

const symbol = await usdt.read.symbol({ account: user })
const balance = await usdt.read.balanceOf([user], { account: user })
```

## Sending a transaction

Estimate, cap, send, confirm:

```ts twoslash
<!--@include: ../../../snippets/clients.ts-->
<!--@include: ../../../snippets/trc20Abi.ts-->
// ---cut---
const call = {
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  abi: trc20Abi,
  functionName: 'transfer',
  args: ['TRecipientAccountDemoxxxxxxxxxxxxx', 1_000_000n],
} as const

// 1. Size the fee cap.
const energy = await publicClient.estimateEnergy({ account, ...call })
const { getEnergyFee: energyFee } = await publicClient.getChainParameters()
if (energyFee === undefined || energyFee <= 0n) {
  throw new Error('The node did not report a positive energy price')
}

// 2. Send.
const feeLimit = (energy * energyFee * 120n) / 100n

const { txID } = await walletClient.writeContract({
  ...call,
  feeLimit: feeLimit > 0n ? feeLimit : undefined,
})

// 3. Show the user something while it lands.
const receipt = await publicClient.waitForTransactionReceipt({
  hash: txID,
  confirmed: false,
})

if (receipt.status === 'reverted') throw new Error('transfer reverted')
```

`confirmed: false` returns as soon as the transaction is packed — a few seconds
rather than the minute or so full solidification takes. That is the right
trade-off for a UI spinner. For anything you cannot undo, wait for the default
`confirmed: true`.

## Validating user input

Addresses come out of a form as `string`. `isAddress` is the guard that makes
them usable:

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts-->
// ---cut---
import { isAddress } from '@tronweb3/tviem'

declare const input: string

if (!isAddress(input)) throw new Error('Not a valid TRON address')

const balance = await publicClient.getBalance({ address: input })
```

The default checksum verification catches a mistyped character before it becomes
an irreversible transfer to nowhere.

Amounts are the same story — parse the string, never the float:

```ts twoslash
import { parseTrx } from '@tronweb3/tviem'
// ---cut---
declare const amountInput: string

// ✅
const amount = parseTrx(amountInput)
```

## Testing against Nile

Nile is the testnet most TRON tooling targets. Switch chains and nothing else
changes:

```ts twoslash
import { createPublicClient, http } from '@tronweb3/tviem'
import { nile } from '@tronweb3/tviem/chains' // [!code focus]

const publicClient = createPublicClient({
  chain: nile, // [!code focus]
  transport: http(),
})
```

## Checklist

- One shared Public Client, a Wallet Client per user
- An API key on the transport
- `Promise.all` for independent reads
- `feeLimit` sized from an estimate, with headroom
- `receipt.status` checked — a resolved promise is not success
- `isAddress` on every address that came from a human
- `parseTrx` on every amount that came from a human
