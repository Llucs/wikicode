---
title: Fastify Architecture — Low-Overhead Node.js Web Framework
description: Deep dive into Fastify's internal architecture, plugin system, request lifecycle, schema validation, and project structure.
created: 2026-08-10
tags:
  - nodejs
  - web-framework
  - fastify
  - architecture
  - backend
status: stable
---

# Fastify: A Fast, Low-Overhead Web Framework for Node.js

Fastify is an open-source web framework for Node.js designed around two goals: maximum performance and an excellent developer experience. It was created in 2016 by Matteo Collina and Tomas Della Vedova, reached stable v1 in March 2018, and is now an OpenJS Foundation project. Fastify is used in production by companies such as Netflix, PayPal, and Reddit for REST APIs, microservices, serverless functions, WebSocket backends, and edge services.

This page documents the architecture of the core `fastify/fastify` repository, its internal modules, the request lifecycle, the plugin system, and how to set up a production-oriented Fastify application.

---

## Tech Stack

Fastify is written in JavaScript (CommonJS with ESM support) and is built on Node.js native `http`, `https`, and `http2` servers. The core repository deliberately keeps runtime dependencies small but highly focused.

| Package | Role in Fastify |
|---|---|
| [avvio](https://github.com/fastify/avvio) | Boot orchestration and plugin encapsulation |
| [find-my-way](https://github.com/fastify/find-my-way) | Fast radix-tree router, supports static and parametric routes |
| [fast-json-stringify](https://github.com/fastify/fast-json-stringify) | JSON Schema–based response serialization |
| [@fastify/ajv-compiler](https://github.com/fastify/ajv-compiler) | Compiles JSON Schema validators using Ajv |
| [pino](https://github.com/pinojs/pino) | Structured, low-overhead logging |
| [light-my-request](https://github.com/fastify/light-my-request) | In-process request injection for testing |
| [secure-json-parse](https://github.com/fastify/secure-json-parse) | JSON parsing with prototype-pollution protection |
| [rfdc](https://github.com/davidmarkclements/rfdc) | Fast deep clone used for safely copying user input |
| [process-warning](https://github.com/fastify/process-warning) | Standardized warning emitters |

Fastify is not a port of Express. It has its own lifecycle, its own middleware-free route model, and schema-aware validation/serialization. This design is why it consistently outperforms generic middleware-based frameworks in throughput and latency while retaining compatibility with many Express-style middlewares through `@fastify/express` or `@fastify/middie`.

---

## Project Structure

The main GitHub repository is a single package. Official plugins (`@fastify/cors`, `@fastify/jwt`, `@fastify/autoload`, `@fastify/postgres`, and many more) live in their own repositories under the Fastify organization.

A simplified view of the core repository:

```text
fastify/
├── index.js                  # CommonJS entry point
├── fastify.js                # factory that creates Fastify instances
├── lib/
│   ├── instance.js           # instance state: plugins, decorators, hooks
│   ├── server.js             # HTTP server creation and request dispatch
│   ├── route.js              # route registration and shutdown logic
│   ├── context.js            # per-route context (compiled validator/serializer)
│   ├── request.js            # FastifyRequest wrapper
│   ├── reply.js              # FastifyReply wrapper
│   ├── hooks.js              # hook registration and lifecycle execution
│   ├── schemas.js            # schema store and $schema sharing
│   ├── validation.js         # Ajv validator compilation
│   ├── logger.js             # Pino logger integration
│   ├── pluginUtils.js        # plugin metadata and encapsulation helpers
│   ├── pluginOverride.js     # per-child-context overrides
│   ├── errors.js             # error classes
│   ├── symbols.js            # internal symbols for cross-module access
│   └── warnings.js           # deprecation and warning definitions
├── types/
│   └── index.d.ts            # TypeScript definitions
├── test/                     # unit, integration, and type tests
├── examples/                 # runnable examples
└── docs/                     # framework documentation
```

### The Fastify repository layout pattern

When building a real application, the community-recommended layout is a small variation of the core repository pattern:

```text
src/
├── app.js                    # builds the Fastify instance and registers plugins
├── server.js                 # entry point: parses options and calls app.listen()
├── routes/                   # one file per resource
├── plugins/                  # reusable, encapsulated plugins
├── schemas/                  # JSON Schema files
├── services/                 # business logic
└── test/                     # injected-request tests
```

`@fastify/autoload` can be used to automatically register every file in `plugins/` and `routes/`, keeping the bootstrap code declarative.

---

## How It Works Internally

### 1. The instance tree and encapsulation

The most important architectural concept in Fastify is the **instance tree**. Calling `fastify()` creates a root instance. Every time you call `fastify.register(plugin)` and the plugin is a regular function, Fastify creates a **child context**. That child context inherits the parent's decorators, hooks, routes, and schemas, but anything added inside the plugin is scoped to that child and its descendants.

```js
const Fastify = require('fastify')

async function pluginA (app, opts) {
  app.decorate('fromA', true)      // visible only inside pluginA subtree
  app.get('/a', async () => ({ ok: true }))
}

const app = Fastify()

app.register(pluginA)

app.ready((err) => {
  if (err) throw err
  // app.fromA is undefined here — pluginA is encapsulated
})
```

Wrapping a plugin with `fastify-plugin` disables encapsulation. This is intentionally explicit so shared plugins have to state that they mutate the parent instance.

### 2. Boot orchestration with avvio

Fastify uses `avvio` to manage plugin loading. `avvio` gives Fastify the `register`, `after`, `ready`, and `close` primitives, plus `onClose` hook support.

The boot sequence is strictly ordered for async plugins: when you `register` a plugin that returns a Promise, Fastify waits for it to resolve before loading the next plugin. This guarantees that decorators and hooks are available before routes are registered. The final `app.ready()` resolves only after the entire plugin tree has booted.

```js
const app = Fastify()

app.register(require('./plugins/database'))
app.register(require('./routes/users'))

app.listen({ port: 3000 })
```

`app.listen` automatically calls `ready` internally, so in most server code you do not need to call it manually.

### 3. The request lifecycle

When an HTTP request reaches the Node server, Fastify:

1. Uses `find-my-way` to match the URL and method to a route.
2. Creates a `FastifyRequest` and `FastifyReply` bound to that route's context.
3. Runs the lifecycle stages in order.

A simplified flow:

```text
Client request
  -> Node http server
    -> find-my-way route lookup
      -> Fastify route context
        -> onRequest hooks
        -> preParsing hooks
        -> body parsing (based on Content-Type)
        -> preValidation hooks
        -> schema validation (Ajv)
        -> preHandler hooks
        -> handler (your route function)
        -> onSend hooks
        -> response serialization (fast-json-stringify)
        -> send response
```

On error, Fastify invokes `onError` hooks or the custom error handler set with `app.setErrorHandler`. Errors thrown in any stage are caught centrally, converted to the proper error response, and logged with the request id.

### 4. Schema validation and serialization

Fastify treats JSON Schema as a first-class citizen. A route can declare schemas for:

- `params`
- `querystring`
- `body`
- `headers`
- `response`

Fastify compiles the request schemas with Ajv once at boot time, caching the compiled function in the route context. Response schemas are compiled by `fast-json-stringify` into a custom serialization function. The result is almost zero runtime overhead: Fastify is not introspecting objects at request time; it is executing pre-compiled code.

Defaults used by Fastify's Ajv compiler include `coerceTypes`, `useDefaults`, and `removeAdditional`. This means, for example, that `{ type: 'number' }` string inputs are coerced, default values are filled, and unknown object properties can be stripped automatically.

### 5. Logging with Pino

Every Fastify instance has a built-in logger based on Pino. It is enabled with `{ logger: true }` or a custom Pino configuration. Fastify enriches every log line with a `reqId`, which is propagated to the response header and down to child logs. The logger architecture is one of the reasons Fastify is considered "low overhead": Pino serializes logs to JSON with minimal CPU cost, and Fastify wires it directly into the request lifecycle.

### 6. Decoration and dependency injection

Decorators extend a Fastify instance with custom properties or methods. They are Fastify's lightweight answer to dependency injection: the database client, configuration object, or service registry is attached to the instance rather than imported globally. Because of encapsulation, decorators added by a plugin are only available in the plugin's subtree unless `fastify-plugin` is used.

---

## Setup Guide

### Requirements

- Node.js 20 or newer (Fastify v5)
- npm, yarn, pnpm, or bun

### Create a new project

```bash
mkdir fastify-demo
cd fastify-demo
npm init -y
npm install fastify
```

Optionally install `pino-pretty` as a dev dependency for readable local logs:

```bash
npm install --save-dev pino-pretty
```

### Minimal server

Create `server.js`:

```js
const Fastify = require('fastify')

const app = Fastify({
  logger: {
    transport: {
      target: 'pino-pretty'
    }
  }
})

app.get('/hello/:name', async (request, reply) => {
  const { name } = request.params
  return { message: `Hello, ${name}!` }
})

app.listen({ port: 3000 }, (err, address) => {
  if (err) {
    app.log.error(err)
    process.exit(1)
  }
  app.log.info(`Server listening at ${address}`)
})
```

Run it:

```bash
node server.js
```

Then visit `http://localhost:3000/hello/Fastify`. The response is automatically serialized as JSON with content-type `application/json`.

### Recommended project bootstrap

For a real application, split the "build the instance" and "start the server" responsibilities:

```js
// app.js
const Fastify = require('fastify')
const autoload = require('@fastify/autoload')
const path = require('node:path')

async function buildApp (opts = {}) {
  const app = Fastify(opts)

  await app.register(autoload, {
    dir: path.join(__dirname, 'plugins')
  })

  await app.register(autoload, {
    dir: path.join(__dirname, 'routes'),
    options: { prefix: '/api' }
  })

  return app
}

module.exports = buildApp
```

```js
// server.js
const buildApp = require('./app')

async function start () {
  const app = await buildApp({ logger: true })
  try {
    await app.listen({ port: 3000, host: '0.0.0.0' })
  } catch (err) {
    app.log.error(err)
    process.exit(1)
  }
}

start()
```

---

## Key Code Insights

### Defining a validated route

```js
const userSchema = {
  body: {
    type: 'object',
    required: ['name', 'email'],
    properties: {
      name: { type: 'string', minLength: 1 },
      email: { type: 'string', format: 'email' },
      age: { type: 'integer', minimum: 0 }
    }
  },
  response: {
    201: {
      type: 'object',
      properties: {
        id: { type: 'integer' },
        name: { type: 'string' }
      }
    }
  }
}

app.post('/users', { schema: userSchema }, async (request, reply) => {
  const { name, email } = request.body
  const user = await createUser({ name, email })
  return reply.code(201).send({ id: user.id, name: user.name })
})
```

If the body fails validation, Fastify returns a `400` error whose payload contains the Ajv validation messages. The route handler is never invoked.

### Creating a shared plugin with `fastify-plugin`

```js
// plugins/database.js
const fp = require('fastify-plugin')

async function databasePlugin (fastify, opts) {
  const db = require('./client')(opts.connectionString)

  fastify.decorate('db', db)

  fastify.addHook('onClose', async () => {
    await db.close()
  })
}

module.exports = fp(databasePlugin, {
  name: 'database',
  dependencies: ['config']
})
```

`fastify-plugin` makes the database decorator available to the parent and sibling plugins. The `dependencies` option gives Fastify a declarative plugin ordering mechanism.

### Lifecycle hooks

```js
app.addHook('onRequest', async (request, reply) => {
  request.startTime = Date.now()
})

app.addHook('onSend', async (request, reply, payload) => {
  const elapsed = Date.now() - request.startTime
  reply.header('x-response-time', String(elapsed))
  return payload
})
```

Hooks are scoped to the instance where they are registered. A hook added inside an encapsulated plugin does not affect routes outside that subtree.

### Testing with `app.inject`

Fastify uses `light-my-request` internally to simulate HTTP requests without binding to a port. Combined with Node's built-in test runner:

```js
const { test } = require('node:test')
const assert = require('node:assert')
const buildApp = require('./app')

test('GET /hello/Fastify returns a greeting', async () => {
  const app = await buildApp({ logger: false })

  const response = await app.inject({
    method: 'GET',
    url: '/hello/Fastify'
  })

  assert.equal(response.statusCode, 200)
  assert.deepEqual(response.json(), { message: 'Hello, Fastify!' })

  await app.close()
})
```

`inject` supports the same options as an HTTP request: `method`, `url`, `headers`, `payload`, `query`, and `cookies`. Because no network socket is opened, the tests are fast and deterministic.

### Using TypeScript

Fastify ships TypeScript definitions and supports generics on requests and replies:

```ts
import Fastify, { FastifyInstance } from 'fastify'

interface UserParams {
  id: number
}

const app: FastifyInstance = Fastify({ logger: true })

app.get<{ Params: UserParams }>('/users/:id', async (request, reply) => {
  const { id } = request.params // id is inferred as number
  return { id }
})
```

---

## Ecosystem

Fastify's architecture is designed around small, composable official plugins. The most commonly used ones are:

| Plugin | Purpose |
|---|---|
| `@fastify/autoload` | Auto-register routes and plugins from a directory |
| `@fastify/cors` | CORS headers |
| `@fastify/jwt` | JWT authentication |
| `@fastify/multipart` | `multipart/form-data` uploads |
| `@fastify/websocket` | WebSocket support |
| `@fastify/rate-limit` | Rate limiting |
| `@fastify/static` | Static file serving |
| `@fastify/swagger` | OpenAPI/Swagger UI generation |
| `@fastify/postgres` | PostgreSQL connection helper |
| `@fastify/redis` | Redis connection helper |

Because Fastify has an encapsulation model, plugins are explicitly designed to either mutate the root instance (`fastify-plugin`) or stay isolated. This is a deliberate difference from the global middleware model used by Express.

---

## Comparison with Alternatives

### Express

Express is the most widely used Node.js framework and uses a linear middleware chain. It is unopinionated and easy to start with, but it does not provide schema validation, response serialization, or encapsulation. Each middleware call adds overhead, and there is no built-in logging or request injection testing. Fastify's request lifecycle is intentionally structured and pre-compiled, giving it significantly higher throughput in most benchmarks while retaining middleware compatibility through `@fastify/middie`.

### Koa

Koa, from the Express team, focuses on async middleware and a minimal core. Koa is lightweight and flexible, but again lacks schema-aware validation/serialization, a plugin encapsulation model, and an integrated logger. Fastify provides these features without requiring an assembly of third-party libraries.

### NestJS

NestJS is a full-featured application framework with dependency injection, modules, decorators, and a large CLI ecosystem. It is an excellent choice for large enterprise codebases with many conventions. However, its abstraction layer is heavier. Notably, NestJS can use Fastify as its underlying HTTP adapter, combining NestJS's developer experience with Fastify's performance. For a purely API-focused project, Fastify's built-in schema-first approach often reduces boilerplate.

---

## Architecture Rationale

Fastify's internal architecture can be summarized by three design decisions:

1. **Schema-first processing.** Validation and serialization are compiled once and cached, avoiding repeated runtime inspection.
2. **Encapsulation over globals.** Plugin state is isolated to a context tree, preventing accidental cross-plugin coupling.
3. **One fast path per request.** The router, the hooks, and the handler are arranged in a linear lifecycle, avoiding nested middleware layers and unnecessary object allocation.

These decisions keep the core small, make performance predictable, and give plugin authors a safe way to extend the framework.

---

## References

- Official website: <https://fastify.dev>
- GitHub repository: <https://github.com/fastify/fastify>
- Encapsulation guide: <https://fastify.dev/docs/latest/Reference/Encapsulation/>
- Lifecycle documentation: <https://fastify.dev/docs/latest/Reference/Lifecycle/>
- Validation and serialization: <https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/>
- Official plugins: <https://github.com/fastify>