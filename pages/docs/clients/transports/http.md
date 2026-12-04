---
description: The HTTP Transport for TRON's HTTP API.
title: HTTP Transport
---

# HTTP Transport

The `http` Transport executes requests against TRON's HTTP API.

## Import

```ts twoslash
import { http } from '@tronweb3/tviem'
```

## Usage

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts#imports-->
// ---cut---
const publicClient = createPublicClient({
  chain: mainnet,
  transport: http('https://api.trongrid.io'), // [!code focus]
})
```

Called with no URL, the transport uses the endpoints from the
[Chain](/docs/chains/intro) you passed:

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts#imports-->
// ---cut---
const publicClient = createPublicClient({
  chain: mainnet,
  transport: http(), // [!code focus]
})
```

## Parameters

### url (optional)

- **Type:** `string`
- **Default:** the Chain's FullNode URL

The FullNode base URL. An explicit URL also serves as the default for the
SolidityNode and event service. Without an explicit URL, tviem uses the
entries on the chain.

The transport appends paths starting with `/` directly to the selected node's
base URL, including its path prefix. For example, `/jsonrpc` with
`https://gateway.example/node` resolves to `https://gateway.example/node/jsonrpc`.
A path such as `getnowblock` gets the node's REST prefix, `/wallet/` for a
FullNode or `/walletsolidity/` for a SolidityNode.

### apiKey (optional)

- **Type:** `string`

An API key, sent as TronGrid's `TRON-PRO-API-KEY` header. Public endpoints work
without one, at a much lower rate limit.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts#imports-->
// ---cut---
const publicClient = createPublicClient({
  chain: mainnet,
  transport: http('https://api.trongrid.io', {
    apiKey: process.env.TRONGRID_API_KEY, // [!code focus]
  }),
})
```

### solidityUrl (optional)

- **Type:** `string`
- **Default:** the explicit `url`, then the chain's SolidityNode URL, then the FullNode URL

Base URL for solidified reads — every call made with `confirmed: true`. Set it
when your FullNode and SolidityNode live on different hosts.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts#imports-->
// ---cut---
const publicClient = createPublicClient({
  chain: mainnet,
  transport: http('http://127.0.0.1:8090', {
    solidityUrl: 'http://127.0.0.1:8091', // [!code focus]
  }),
})
```

### eventUrl (optional)

- **Type:** `string`
- **Default:** the explicit `url`, then the chain's event URL, then the FullNode URL

Base URL for event-service requests. [`getLogs`](/docs/actions/public/getLogs)
uses the FullNode's `/jsonrpc` endpoint.

### Basic authentication

For a node URL with Basic credentials, such as
`https://user:password@node.example.com`, the transport sets that node's
`Authorization` header and sends the request to the URL with the credentials
removed. An explicit `Authorization` header in `fetchOptions.headers` has
precedence. Read real credentials from server-side configuration.

### timeout (optional)

- **Type:** `number`
- **Default:** `10_000`

Timeout in milliseconds for a request.

### retryCount (optional)

- **Type:** `number`
- **Default:** `0`

The number of additional attempts allowed for transient failures. A definitive
TRON node rejection, such as an invalid transaction, is thrown immediately.

### retryDelay (optional)

- **Type:** `number`
- **Default:** `150`

Base delay in milliseconds between retries. Retries back off exponentially from
this value.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts#imports-->
// ---cut---
const publicClient = createPublicClient({
  chain: mainnet,
  transport: http('https://api.trongrid.io', {
    retryCount: 5, // [!code focus:2]
    retryDelay: 200,
  }),
})
```

### fetchFn (optional)

- **Type:** `typeof fetch`
- **Default:** the platform `fetch`

A custom `fetch` implementation. Use it to route requests through a proxy, add
instrumentation, or supply a polyfill on an older runtime.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts#imports-->
// ---cut---
const publicClient = createPublicClient({
  chain: mainnet,
  transport: http('https://api.trongrid.io', {
    fetchFn: async (input, init) => { // [!code focus:4]
      console.log('→', input)
      return fetch(input, init)
    },
  }),
})
```

### fetchOptions (optional)

- **Type:** `Omit<RequestInit, 'body' | 'method' | 'signal'>`

Extra options merged into every request — headers, credentials, cache mode.
`body`, `method` and `signal` are owned by the transport and cannot be set here.
`redirect` defaults to `'error'`. Set `redirect: 'follow'` only when the
configured node is meant to redirect the request.

```ts twoslash
<!--@include: ../../../../snippets/publicClient.ts#imports-->
// ---cut---
const publicClient = createPublicClient({
  chain: mainnet,
  transport: http('https://api.trongrid.io', {
    fetchOptions: { // [!code focus:3]
      headers: { 'X-Trace-Id': 'abc123' },
    },
  }),
})
```

### raw (optional)

- **Type:** `boolean`
- **Default:** `false`

Return the decoded response body without tviem's node-error normalization.
Use this on a Client that calls `client.request` directly. The built-in actions
expect normalized responses.

```ts twoslash
import { createClient, http } from '@tronweb3/tviem'
import { mainnet } from '@tronweb3/tviem/chains'

const client = createClient({
  chain: mainnet,
  transport: http(undefined, { raw: true }),
})

const response = await client.request({ path: 'getnowblock' })
```

### key (optional)

- **Type:** `string`
- **Default:** `"http"`

### name (optional)

- **Type:** `string`
- **Default:** `"HTTP REST"`
