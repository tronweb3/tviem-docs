---
description: Deploy a TVM contract.
title: deployContract
---

# deployContract

Deploys a contract, and returns its address along with the broadcast result.

## Usage

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
declare const bytecode: `0x${string}`
// ---cut---
const abi = [
  {
    type: 'constructor',
    stateMutability: 'nonpayable',
    inputs: [{ name: 'owner', type: 'address' }],
  },
] as const

const { txID, contractAddress } = await walletClient.deployContract({
  abi,
  bytecode,
  args: ['TSenderAccountDemoxxxxxxxxxxxxxxxx'],
  feeLimit: 1_000_000_000n,
})
```

## Returns

`BuildAndBroadcastReturnType & { contractAddress }`

`contractAddress` is computed locally from the deployer's address and the
transaction — it is available immediately, before the deployment has executed.
That means it is the address the contract *will* have if the deployment
succeeds, not proof that it did.
If a wallet rebuilds the transaction before signing, the address is derived
from the checked signed transaction's `txID`. Use the address returned by
`deployContract` when confirming the deployment.

Confirm before using it:

```ts twoslash
<!--@include: ../../../../snippets/clients.ts-->
declare const abi: readonly []
declare const bytecode: `0x${string}`
// ---cut---
const { txID, contractAddress } = await walletClient.deployContract({
  abi,
  bytecode,
  feeLimit: 1_000_000_000n,
})

const receipt = await publicClient.waitForTransactionReceipt({ hash: txID })
if (receipt.status === 'reverted') throw new Error('deployment reverted')

// Now `contractAddress` is real.
```

## Parameters

### abi

- **Type:** `Abi`

The contract ABI, declared `as const`. Its `constructor` fragment types `args`.

### bytecode

- **Type:** `` `0x${string}` ``

The compiled creation bytecode.

### args (optional)

- **Type:** inferred from the ABI's constructor

Constructor arguments. Required when the constructor takes any.

### feeLimit (optional)

- **Type:** `bigint`

Maximum SUN to burn on energy. tviem uses `150_000_000n` (150 TRX) when you
omit it. Supply a positive limit if the deployment needs a different cap.

### callValue (optional)

- **Type:** `bigint`

TRX to send to the constructor, in SUN. With a typed ABI, `callValue`,
`callTokenValue` and `tokenId` accept values only for a `payable` constructor.
The same restriction applies to `buildDeployContract`.

### name (optional)

- **Type:** `string`

A contract name recorded on chain, shown by explorers.

### account (optional)

- **Type:** `TronAccount | Address`

Deployment requires a signing account. A Base58Check address can be used as
the owner in `buildDeployContract`.

### memo (optional)

- **Type:** `MemoInput`

Pass `0x`-prefixed hex or raw bytes.

### expirationMs (optional)

- **Type:** `bigint | number`

### blockHeader (optional)

- **Type:** `TransactionHeader`

## Building without deploying

```ts twoslash
<!--@include: ../../../../snippets/walletClient.ts-->
declare const abi: readonly []
declare const bytecode: `0x${string}`
// ---cut---
const unsigned = await walletClient.buildDeployContract({
  abi,
  bytecode,
  feeLimit: 1_000_000_000n,
})
```

## Related

- [`writeContract`](/docs/actions/wallet/writeContract) — calling the deployed
  contract
- [`getContract`](/docs/contract/getContract) — binding it for reuse
