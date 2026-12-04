---
description: How tviem reports failures, and how to handle them.
title: Error Handling
---

# Error Handling

## Two kinds of failure

The distinction that matters on TRON is between a transaction that never got in
and a transaction that got in and failed.

| Failure                            | How it surfaces                                    | Did it cost anything? |
| ---------------------------------- | -------------------------------------------------- | --------------------- |
| Broadcast rejected                 | The action **throws**                               | No                    |
| Packed, then reverted              | The action **resolves**; the receipt says `reverted` | Yes — energy is burned |

A `txID` from [`sendTrx`](/docs/actions/wallet/sendTrx) means the node accepted
the broadcast. It says nothing about execution.

```ts twoslash
<!--@include: ../../../snippets/clients.ts-->
<!--@include: ../../../snippets/trc20Abi.ts-->
// ---cut---
// Throws if the node rejects the broadcast.
const { txID } = await walletClient.writeContract({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  abi: trc20Abi,
  functionName: 'transfer',
  args: ['TRecipientAccountDemoxxxxxxxxxxxxx', 1_000_000n],
  feeLimit: 100_000_000n,
})

// Does not throw if the call reverted — check for it.
const receipt = await publicClient.waitForTransactionReceipt({ hash: txID })
if (receipt.status === 'reverted') {
  // Energy was burned. The transfer did not happen.
}
```

Treating a resolved promise as success is the most common bug in TRON client
code. Check `status` and use `revertReason` or `result` to report a failed
execution. If you pass `throwOnRevert: true`, catch `TransactionRevertedError`
and read its `receipt`, `reason` and `result`.

## Errors are typed

Every action exports an `ErrorType` union naming what it can throw:

```ts twoslash
import type {
  GetBalanceErrorType,
  SendTrxErrorType,
  WriteContractErrorType,
} from '@tronweb3/tviem'
```

These are **types**, not classes — you cannot `instanceof` them. They exist to
let you write exhaustive handling in a wrapper, and to document the failure
surface at the call site.

## Catching

`catch` gives you `unknown` under `strict`, so narrow before using it:

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts-->
<!--@include: ../../../snippets/trc20Abi.ts-->
// ---cut---
import { BaseError } from '@tronweb3/tviem'

try {
  await publicClient.readContract({
    address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
    account: 'TSenderAccountDemoxxxxxxxxxxxxxxxx',
    abi: trc20Abi,
    functionName: 'balanceOf',
    args: ['TSenderAccountDemoxxxxxxxxxxxxxxxx'],
  })
} catch (error) {
  if (error instanceof BaseError) {
    error.message
  } else {
    throw error
  }
}
```

`BaseError` is the root of tviem's error hierarchy, so it catches everything
tviem itself raises while letting genuine programming errors through.

Validation failures use named errors such as `InvalidParameterError`,
`InvalidPrivateKeyError` and `TransactionIntegrityError`. Use `instanceof`
when you need a particular error's fields. For general handling,
`BaseError.details` is optional.

| Error | Structured fields |
| --- | --- |
| `InvalidParameterError` | `param`, including nested paths, and `reason` for type, format, range, unknown-field or conflict errors. |
| `MissingFieldError` | `field`, such as `raw_data_hex` when a transaction has not been built. |
| `TypedDataError` | Optional `path`, such as `Order.items[0].amount`. |
| `PermissionError` | Optional `permissionId`, when a permission ID cannot be used. |
| `TransactionIntegrityError` | Optional `field` for an inconsistency in the transaction itself. |

Invalid string accounts throw `InvalidAddressError` with the input omitted
from the message. When creating this error yourself, use `hideValue: true`
to omit the value and `metaMessages` to supply your own guidance.

## Contract reverts

`readContract`, `triggerConstantContract` and `estimateEnergy` can throw
`ContractFunctionRevertedError`. Include the contract's custom error items
in the ABI to decode them.

| Field | Meaning |
| --- | --- |
| `data` | Decoded `abiItem`, `args` and `errorName` for a known error. |
| `raw` | Raw revert payload as hex when the node returned it. |
| `reason` | Built-in `Error(string)` text, a panic description, or the node message when no payload is available. |
| `signature` | Four-byte selector when the error could not be matched to the ABI. |

A node response or signed transaction that does not match expectations can
throw `BlockMismatchError` or `TransactionMismatchError`. A declined wallet
signature can be reported as `UserRejectedRequestError` with code `4001`.

## The cause chain

tviem preserves the underlying failure as `cause` rather than flattening it into
a message. When a node rejects a broadcast, the node's own rejection is still
there:

```ts twoslash
<!--@include: ../../../snippets/walletClient.ts-->
// ---cut---
import { BaseError } from '@tronweb3/tviem'

try {
  await walletClient.sendTrx({
    to: 'TRecipientAccountDemoxxxxxxxxxxxxx',
    amount: 1_000_000n,
  })
} catch (error) {
  if (error instanceof BaseError) {
    // What tviem was doing.
    console.error(error.message)
    // What the node actually said.
    console.error(error.cause)
  }
}
```

Walk `cause` when a message is not specific enough — the useful detail is
usually one or two levels down.

## Common failures

### AccountNotFoundError

No account on the Client and none passed to the action.

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts#imports-->
import { createWalletClient } from '@tronweb3/tviem'
// ---cut---
// No hoisted account.
const walletClient = createWalletClient({ chain: mainnet, transport: http() })

// Throws — nothing to sign with.
await walletClient.sendTrx({
  to: 'TRecipientAccountDemoxxxxxxxxxxxxx',
  amount: 1_000_000n,
})
```

### Out of energy

The call consumed more energy than `feeLimit` would pay for. It is packed and
reverts, so it shows up in the receipt rather than as a throw. Size the limit
from [`estimateEnergy`](/docs/actions/public/estimateEnergy) — see
[Resources & Staking](/docs/guides/resources).

### Expired transaction

A built transaction outlived its expiration before it was broadcast. Rebuild it;
raising `expirationMs` prevents a recurrence. See
[Build vs. Send](/docs/guides/build-vs-send#expiration).

### BlockNotFoundError

Asked for a block the node does not have — usually a recent height read with
`confirmed: true`, which the SolidityNode has not solidified yet.

### InvalidDecimalNumberError

[`parseTrx`](/docs/utilities/units) received something that is not a decimal
number. Validate user input before it reaches the parser.

## Retries

The [HTTP transport](/docs/clients/transports/http) defaults to zero retries.
With a positive `retryCount`, it retries transient failures with exponential
backoff. A definitive node rejection is thrown immediately.

After a broadcast timeout, check the original transaction ID before building
a replacement. A `null` result can also mean the transaction has yet to
propagate to the node you queried.

```ts twoslash
<!--@include: ../../../snippets/publicClient.ts-->
// ---cut---
declare const txID: string

const existing = await publicClient.getTransaction({ hash: txID })
if (existing === null) {
  // Keep tracking the original transaction ID before building a replacement.
}
```
