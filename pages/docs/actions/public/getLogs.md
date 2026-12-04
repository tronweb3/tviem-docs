---
description: Fetch and decode contract event logs.
title: getLogs
---

# getLogs

Fetches event logs through the FullNode's `eth_getLogs` JSON-RPC method.
Pass event fragments to decode the matching logs.

## Usage

Pass an event fragment and the logs come back decoded, with `args` typed from
the event's inputs:

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
<!--@include: ../../../../snippets/trc20Abi.ts-->
// ---cut---
const logs = await publicClient.getLogs({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  event: trc20Abi[4],
  strict: true,
})

for (const log of logs) {
  log.args.value
}
```

Without an event, you get raw logs for the address:

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
// ---cut---
const logs = await publicClient.getLogs({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
})
```

## Returns

`GetLogsReturnType`. With literal `event` or `events` fragments, each log has
an inferred `eventName` and matching `args`. When you pass several events,
narrow on `eventName` to access that event's arguments.

An empty `result` array means the query found no matching logs. A missing
`result`, `null`, or another non-array value throws `TronRpcError`.

## Parameters

### address (optional)

- **Type:** `AddressInput | readonly AddressInput[]`

Restrict to logs emitted by these contracts. Pass at least one address when
using a list. An empty list throws `InvalidParameterError`. Omit `address`
to query any contract. Public nodes cap the list at 1000 entries.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
// ---cut---
const logs = await publicClient.getLogs({
  address: [
    'TTokenContractDemoxxxxxxxxxxxxxxxx',
    'TSenderAccountDemoxxxxxxxxxxxxxxxx',
  ],
})
```

### event (optional)

- **Type:** `AbiEvent`

A single event fragment to filter on and decode against.

### events (optional)

- **Type:** `readonly AbiEvent[]`

An alternative to `event` for matching multiple event selectors. When
fragments share a selector, tviem tries each in ABI order and uses the
first exact decode.

### args (optional)

- **Type:** inferred from the single `event` fragment

Indexed argument filter — positional over the event's indexed inputs, or keyed
by name. An array entry is an OR-list of alternatives; `null` or `undefined`
leaves that topic as a wildcard.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts-->
<!--@include: ../../../../snippets/trc20Abi.ts-->
// ---cut---
// Transfers *to* one address, from anyone.
const logs = await publicClient.getLogs({
  address: 'TTokenContractDemoxxxxxxxxxxxxxxxx',
  event: trc20Abi[4],
  args: { to: 'TRecipientAccountDemoxxxxxxxxxxxxx' }, // [!code focus]
})
```

Use the names of indexed inputs as filter keys. A key that names an unindexed
input or an unknown field throws `InvalidParameterError` with
`reason: 'unknown-field'`. For a TRC-20 `Transfer` event, `from` and `to` are
filter keys and `value` is available on decoded logs.

### strict (optional)

- **Type:** `boolean`
- **Default:** `false`

Set `strict: true` to keep only logs that decode exactly against the event ABI.
With a literal event, the decoded arguments are then typed as present. With
`strict: false`, logs with a matching signature can return partially decoded
arguments.

When filtering by `event` or `events`, the first topic of a non-anonymous log
must match an event's signature. `getLogs` skips logs with a missing or
mismatched signature in both modes.

### topics (optional)

- **Type:** `readonly LogTopic[]`

Raw topic filter, as an alternative to `event` or `events`. An array selects
any of its values at that topic position. Use `null` as a wildcard.

### fromBlock / toBlock (optional)

Inclusive block bounds. Accept heights or the tags `'latest'`, `'earliest'`
and `'finalized'`. Without bounds the node defaults to `'latest'`.

### blockHash (optional)

Use a block hash to query a single block. This option is mutually exclusive
with `fromBlock` and `toBlock`.

## Related

- [`getTransactionInfo`](/docs/actions/public/getTransactionInfo) — logs from
  one transaction
- [`getContract`](/docs/contract/getContract) — `getEvents`, scoped to a bound
  contract
