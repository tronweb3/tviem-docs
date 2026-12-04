---
description: How to install tviem.
title: Installation
---

# Installation

Install the tviem release candidate from npm. Check the [runtime requirements](#runtimes)
before installing.

:::code-group

```bash [npm]
npm i @tronweb3/tviem@1.0.0-rc.0
```

```bash [pnpm]
pnpm i @tronweb3/tviem@1.0.0-rc.0
```

```bash [yarn]
yarn add @tronweb3/tviem@1.0.0-rc.0
```

```bash [bun]
bun i @tronweb3/tviem@1.0.0-rc.0
```

:::

## Entrypoints

tviem ships a root entry point and four purpose-specific subpaths.

| Import path                | Contents                                              |
| -------------------------- | ----------------------------------------------------- |
| `@tronweb3/tviem`          | Clients, transports, actions, accounts, utils, errors  |
| `@tronweb3/tviem/chains`   | `mainnet`, `nile`, `shasta`, `defineChain`             |
| `@tronweb3/tviem/accounts` | Account constructors, key generation and private-key signing utilities |
| `@tronweb3/tviem/actions`  | Tree-shakeable standalone actions                      |
| `@tronweb3/tviem/utils`    | Address, unit, encoding and hashing helpers            |

Both ESM and CommonJS builds are published, with declaration files for each.

Import `signMessage`, `signTypedData` and `signTransaction` from the root or
`/actions` to call them with a client. Import the same names from `/accounts`
to sign directly with a private key.

## TypeScript

TypeScript is an optional peer dependency, declared as **`>=5.4.0`**. Turn on
`strict` mode — without it, ABI inference degrades and contract calls widen to
`unknown`.

```json [tsconfig.json]
{
  "compilerOptions": {
    "strict": true
  }
}
```

## Runtimes

On Node.js, use 24.22.3 or later within 24.x, or 26.13.1 or later within 26.x
(`^24.22.3 || ^26.13.1`). tviem uses the platform `fetch` API and native
`BigInt`, which are also available in modern browsers, Bun and Deno.

To route requests through your own stack, pass a custom `fetch` implementation
via [`fetchFn`](/docs/clients/transports/http).
