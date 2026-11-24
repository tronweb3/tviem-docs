---
description: Call a state-changing contract function.
title: writeContract
---

# writeContract

Calls a `nonpayable` or `payable` function on a TVM contract. Builds, signs and
broadcasts.

## Usage

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
<!--@include: ../../../../snippets/trc20Abi.ts-->
// ---cut---
const { txID } = await walletClient.writeContract({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  abi: trc20Abi,
  functionName: 'transfer',
  args: ['TRecipientAccountDemoxxxxxxxxxxxxx', 1_000_000n],
  feeLimit: 100_000_000n,
})
```

`functionName` is narrowed to the state-changing functions in your ABI, and
`args` is typed from that function's inputs — a wrong name, a wrong arity or a
wrong type is a compile error.

## Returns

`BuildAndBroadcastReturnType`

A returned `txID` means the broadcast was accepted. A contract call can still
revert during execution, which shows up in the receipt:

```ts twoslash
<!--@include: ../../../../snippets/clients.ts-->
<!--@include: ../../../../snippets/trc20Abi.ts-->
// ---cut---
const { txID } = await walletClient.writeContract({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  abi: trc20Abi,
  functionName: 'transfer',
  args: ['TRecipientAccountDemoxxxxxxxxxxxxx', 1_000_000n],
  feeLimit: 100_000_000n,
})

const receipt = await publicClient.waitForTransactionReceipt({ hash: txID })
if (receipt.status === 'reverted') {
  // Energy was still burned.
}
```

## Parameters

### address

- **Type:** `` `T${string}` ``

The contract's Base58Check address.

### abi

- **Type:** `Abi`

The contract ABI, declared `as const`.

### functionName

- **Type:** `string`

### args

- **Type:** inferred from the ABI

Required when the function takes arguments, omitted when it does not.

### feeLimit (optional)

- **Type:** `bigint`

The maximum SUN you are willing to burn buying energy for this call. tviem
uses `150_000_000n` (150 TRX) when you omit it. An explicit limit must be
positive. A transaction can be packed and still revert if its limit is too low.

Size it from [`estimateEnergy`](/docs/actions/public/estimateEnergy):

```ts twoslash
<!--@include: ../../../../snippets/clients.ts-->
<!--@include: ../../../../snippets/trc20Abi.ts-->
// ---cut---
const call = {
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  abi: trc20Abi,
  functionName: 'transfer',
  args: ['TRecipientAccountDemoxxxxxxxxxxxxx', 1_000_000n],
} as const

const energy = await publicClient.estimateEnergy({ account, ...call })
const { getEnergyFee: energyFee } = await publicClient.getChainParameters()
if (energyFee === undefined || energyFee <= 0n) {
  throw new Error('The node did not report a positive energy price')
}

const feeLimit = (energy * energyFee * 120n) / 100n

await walletClient.writeContract({
  ...call,
  feeLimit: feeLimit > 0n ? feeLimit : undefined, // [!code focus]
})
```

### callValue (optional)

- **Type:** `bigint`

TRX to attach to the call, in SUN. With a typed ABI, `callValue`,
`callTokenValue` and `tokenId` accept values only for the `payable` overload
selected by `args`. The same restriction applies to `buildWriteContract`.

### callTokenValue (optional)

- **Type:** `bigint`

TRC-10 asset amount to attach.

### tokenId (optional)

- **Type:** `bigint`

The TRC-10 asset id that `callTokenValue` refers to.

### account (optional)

- **Type:** `TronAccount | Address`

The write action requires a signing account. A Base58Check address can be
used as the owner in `buildWriteContract`.

### memo (optional)

- **Type:** `MemoInput`

Pass `0x`-prefixed hex or raw bytes.

### expirationMs (optional)

- **Type:** `bigint | number`

### blockHeader (optional)

- **Type:** `TransactionHeader`

## Building without sending

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
<!--@include: ../../../../snippets/trc20Abi.ts-->
// ---cut---
const unsigned = await walletClient.buildWriteContract({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  abi: trc20Abi,
  functionName: 'transfer',
  args: ['TRecipientAccountDemoxxxxxxxxxxxxx', 1_000_000n],
  feeLimit: 100_000_000n,
})
```

## Related

- [`readContract`](/docs/actions/public/readContract) — `view` and `pure` calls
- [`getContract`](/docs/contract/getContract) — bind address and ABI once
- [`deployContract`](/docs/actions/wallet/deployContract)
