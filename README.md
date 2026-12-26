<div align="center">

<a href="https://marketplace.visualstudio.com/items?itemName=henry-huang.http-forge">
<img src="https://raw.githubusercontent.com/hsl1230/http-forge/main/resources/http-forge-icon.png" alt="HTTP Forge" width="120"/>
</a>

# @http-forge/codegen

</div>

[![npm version](https://img.shields.io/npm/v/%40http-forge%2Fcodegen)](https://www.npmjs.com/package/@http-forge/codegen)
[![npm downloads](https://img.shields.io/npm/dm/%40http-forge%2Fcodegen)](https://www.npmjs.com/package/@http-forge/codegen)
[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/henry-huang.http-forge?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=henry-huang.http-forge)
[![license](https://img.shields.io/npm/l/%40http-forge%2Fcodegen)](LICENSE)
[![node](https://img.shields.io/node/v/%40http-forge%2Fcodegen)](https://www.npmjs.com/package/@http-forge/codegen)

**Turn HTTP Forge collections into typed, Playwright-ready TypeScript API clients.**

One command takes the requests you already test and emits typed client functions: schema-first request/response types, path-parameter constraints as unions, and barrel exports. The same collection powers your API tests and your Playwright suite.

**HTTP Forge family:** [VS Code extension](https://marketplace.visualstudio.com/items?itemName=henry-huang.http-forge) · [CLI](https://www.npmjs.com/package/@http-forge/cli) · [Codegen](https://hsl1230.github.io/http-forge/docs/codegen.html) · [Playwright](https://hsl1230.github.io/http-forge/docs/playwright.html) · [Docs](https://hsl1230.github.io/http-forge/docs/)

## Why @http-forge/codegen

- **Collection → typed client in one command.** No hand-written DTOs or fetch wrappers.
- **Schema-first types.** `body.schema.json` and `response.schema.json` drive precise interfaces; sample bodies are the fallback.
- **Playwright-ready.** Generated functions accept a Playwright `APIRequestContext` and an environment (including the `@http-forge/playwright/test` fixture).
- **Same source of truth.** Import Postman/OpenAPI into HTTP Forge, run the requests, then generate clients from that workspace.
- **Generate everything, one collection, or one request** with barrel updates that keep imports stable.

## 1-Minute Quickstart

Install the family CLI once, generate from a workspace, and call a typed client from Playwright:

```bash
# 1) One global entry point (recommended)
npm install --global @http-forge/cli

# 2) Generate every collection
http-forge generate client --input ./collections --out ./api-clients
```

`--out` and `--output` are both accepted. To generate a single collection or request:

```bash
http-forge generate client --input ./collections --out ./api-clients --collection user-api
http-forge generate client --input ./collections --out ./api-clients --request user-api/get-user
```

Then use a generated client in a Playwright test. Install the runtime, Playwright, and the optional core peer for workspace environments:

```bash
npm install @http-forge/playwright @playwright/test @http-forge/core
```

```ts
// tests/orders.spec.ts
import { test, expect } from '@http-forge/playwright/test';
import { listOrders, createOrder } from '../api-clients/orders-api/01-orders';

test.use({ forgeWorkspace: process.cwd(), forgeEnvironment: 'demo' });

test('orders API flow', async ({ forge, forgeRequest }) => {
    const listed = await listOrders({ request: forgeRequest, env: forge });
    expect(listed.ok()).toBeTruthy();

    const created = await createOrder({
        request: forgeRequest,
        env: forge,
        body: { item: 'Headphones', quantity: '3' },
    });
    expect(created.status()).toBe(201);
});
```

The `forge` fixture implements the same environment contract as `ForgeEnv`, and `forgeRequest` is configured from `http-forge.config.json`. No manual URL or header wiring is needed. Run it with `npx playwright test`.

## CLI Reference

```bash
# All collections
http-forge generate client --input ./collections --out ./api-clients

# One collection
http-forge generate client --input ./collections --out ./api-clients --collection user-api

# One request
http-forge generate client --input ./collections --out ./api-clients --request user-api/get-user

# Overwrite existing generated files
http-forge generate client --input ./collections --out ./api-clients --overwrite

# Types only (no runtime functions)
http-forge generate client --input ./collections --out ./api-clients --types-only

# Skip barrel updates for a single collection/request
http-forge generate client --input ./collections --out ./api-clients --request user-api/get-user --no-barrel
```

| Flag | Purpose |
|---|---|
| `-i, --input <path>` | HTTP Forge collections folder (required) |
| `-o, --out <path>` | Output folder for generated clients (required; `--output` is also accepted) |
| `-c, --collection <name>` | Generate a single collection only |
| `-r, --request <path>` | Generate a single request only (for example `user-api/get-user`) |
| `--overwrite` | Overwrite existing generated files |
| `--types-only` | Emit TypeScript types only, no runtime functions |
| `--no-barrel` | Skip `index.ts` barrel file updates |
| `--json` | Print a machine-readable summary |

### Standalone package

The legacy standalone CLI still works when you only need codegen:

```bash
npm install --global @http-forge/codegen
http-forge-codegen --input ./collections --output ./api-clients
```

`http-forge-codegen` is a legacy alias. The recommended command in the HTTP Forge family is `http-forge generate client --input <collections> --out <clients>`.

## Postman To Typed Client Workflow

```bash
# Import a Postman collection and environment
http-forge import collection --postman ./MyApi.postman_collection.json --name "My API"
http-forge import env --postman ./MyEnv.postman_environment.json --env staging --overwrite

# Run the imported collection
http-forge run collection "My API" --env staging --exit-code

# Generate typed clients from the resulting workspace collections
http-forge generate client --input ./collections --out ./api-clients
```

The generated functions resolve `{{variables}}` and `{{secret:...}}` through the environment, so the same collection that passed in CI drives your Playwright tests.

## How It Fits In HTTP Forge

| Component | Role |
|---|---|
| [HTTP Forge VS Code extension](https://marketplace.visualstudio.com/items?itemName=henry-huang.http-forge) | Build, discover, and validate requests and suites |
| [`@http-forge/core`](https://www.npmjs.com/package/@http-forge/core) | Shared execution engine and Postman-compatible runtime |
| **`@http-forge/codegen`** | Generates typed TypeScript API client functions |
| [`@http-forge/playwright`](https://hsl1230.github.io/http-forge/docs/playwright.html) | Runtime, shared types, and workspace fixtures for generated clients |
| [HTTP Forge CLI](https://hsl1230.github.io/http-forge/docs/cli-standalone.html) | Headless runs, reporting, and the canonical `generate client` command |

## Programmatic API

```ts
import { generateClients, generateCollection, generateSingleRequest } from '@http-forge/codegen';

await generateClients({ input: './collections', output: './api-clients', overwrite: true });
await generateCollection({ input: './collections', output: './api-clients', collection: 'user-api' });
await generateSingleRequest({ input: './collections', output: './api-clients', request: 'user-api/get-user' });
```

## Detailed Docs

- Full codegen guide: [docs/codegen-guide.md](https://github.com/hsl1230/http-forge.codegen/blob/main/docs/codegen-guide.md)
- Docs-site overview: [Generate typed TypeScript clients](https://hsl1230.github.io/http-forge/docs/codegen.html)
- Playwright fixtures and environments: [Playwright with HTTP Forge](https://hsl1230.github.io/http-forge/docs/playwright.html)
- CLI reference and migration notes: [HTTP Forge CLI reference](https://github.com/hsl1230/http-forge.cli/blob/main/docs/cli-reference.md#migration-from-http-forge-codegen)
- Trouble-free demo workspace: [http-forge/demo](https://github.com/hsl1230/http-forge/tree/main/demo)

## License

MIT
