---
description: Read the chain's dynamic parameters.
title: getChainParameters
---

# getChainParameters

Reads the chain's dynamic parameters — the values super representatives vote on,
such as energy price, bandwidth price and per-transaction fees.

## Usage

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
// ---cut---
const parameters = await publicClient.getChainParameters()
//    ^?
```

## Returns

`Record<string, bigint>`

A map of parameter key to value. Keys are TRON's own names, such as
`getEnergyFee` and `getTransactionFee`. Parameters the node returns without a
value (zero-valued) map to `0n`.
Looking up a key the node did not return yields `undefined`. Check the price
before using it to set a fee limit.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
// ---cut---
const parameters = await publicClient.getChainParameters()

// SUN per unit of energy.
const energyFee = parameters.getEnergyFee

// SUN per byte of bandwidth.
const transactionFee = parameters.getTransactionFee
```

## Parameters

None.

## Related

- [`estimateEnergy`](/docs/actions/public/estimateEnergy) — energy for a
  specific call, which you price with `parameters.getEnergyFee`
