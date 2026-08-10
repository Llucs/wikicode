---
title: Fastify 架构 — 低开销 Node.js Web 框架
description: 深入解析 Fastify 的内部架构、插件系统、请求生命周期、Schema 验证和项目结构。
created: 2026-08-10
tags:
  - nodejs
  - web-framework
  - fastify
  - architecture
  - backend
status: stable
---

# Fastify：一个快速、低开销的 Node.js Web 框架

Fastify 是一个开源的 Node.js Web 框架，围绕两个目标设计：最大化性能和卓越的开发者体验。它由 Matteo Collina 和 Tomas Della Vedova 于 2016 年创建，于 2018 年 3 月达到稳定版 v1，现为 OpenJS Foundation 项目。Netflix、PayPal 和 Reddit 等公司在生产环境中使用 Fastify 构建 REST API、微服务、Serverless 函数、WebSocket 后端和边缘服务。

本页介绍核心 `fastify/fastify` 仓库的架构、内部模块、请求生命周期、插件系统，以及如何搭建面向生产的 Fastify 应用。

---

## 技术栈

Fastify 使用 JavaScript 编写（CommonJS，支持 ESM），构建在 Node.js 原生的 `http`、`https` 和 `http2` 服务器之上。核心仓库刻意保持运行时依赖精简且高度聚焦。

| 包 | 在 Fastify 中的角色 |
|---|---|
| [avvio](https://github.com/fastify/avvio) | 引导编排与插件封装 |
| [find-my-way](https://github.com/fastify/find-my-way) | 快速基数树（radix-tree）路由器，支持静态路由和参数化路由 |
| [fast-json-stringify](https://github.com/fastify/fast-json-stringify) | 基于 JSON Schema 的响应序列化 |
| [@fastify/ajv-compiler](https://github.com/fastify/ajv-compiler) | 使用 Ajv 编译 JSON Schema 验证器 |
| [pino](https://github.com/pinojs/pino) | 结构化、低开销的日志记录 |
| [light-my-request](https://github.com/fastify/light-my-request) | 用于测试的进程内请求注入 |
| [secure-json-parse](https://github.com/fastify/secure-json-parse) | 带原型污染保护的 JSON 解析 |
| [rfdc](https://github.com/davidmarkclements/rfdc) | 快速深拷贝，用于安全复制用户输入 |
| [process-warning](https://github.com/fastify/process-warning) | 标准化警告发射器 |

Fastify 不是 Express 的移植版。它拥有自己的生命周期、无中间件的路由模型，以及 Schema 感知的验证/序列化机制。正是这种设计，使其在吞吐量和延迟方面始终优于通用的基于中间件的框架，同时通过 `@fastify/express` 或 `@fastify/middie` 与许多 Express 风格的中间件保持兼容。

---

## 项目结构

GitHub 主仓库是一个独立的包。官方插件（`@fastify/cors`、`@fastify/jwt`、`@fastify/autoload`、`@fastify/postgres` 等）位于 Fastify 组织下各自的仓库中。

核心仓库的简化视图：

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

### Fastify 仓库布局模式

在构建实际应用时，社区推荐的布局是核心仓库模式的一个小变体：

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

可以使用 `@fastify/autoload` 自动注册 `plugins/` 和 `routes/` 目录中的每个文件，使引导代码保持声明式。

---

## 内部工作原理

### 1. 实例树与封装

Fastify 中最重要的架构概念是**实例树**。调用 `fastify()` 会创建一个根实例。每次调用 `fastify.register(plugin)` 且插件是普通函数时，Fastify 都会创建一个**子上下文**。该子上下文继承父级的装饰器、钩子、路由和 Schema，但插件内部添加的任何内容都作用于该子上下文及其后代。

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

使用 `fastify-plugin` 包装插件会禁用封装。这种设计是刻意显式的，以便共享插件必须声明它们会修改父实例。

### 2. 使用 avvio 进行引导编排

Fastify 使用 `avvio` 管理插件加载。`avvio` 为 Fastify 提供 `register`、`after`、`ready` 和 `close` 原语，以及 `onClose` 钩子支持。

对于异步插件，引导顺序是严格有序的：当你 `register` 一个返回 Promise 的插件时，Fastify 会等待其 resolve 后再加载下一个插件。这保证了装饰器和钩子在路由注册之前就已可用。最终的 `app.ready()` 只在整个插件树完成引导后才会 resolve。

```js
const app = Fastify()

app.register(require('./plugins/database'))
app.register(require('./routes/users'))

app.listen({ port: 3000 })
```

`app.listen` 内部会自动调用 `ready`，因此在大多数服务器代码中你无需手动调用它。

### 3. 请求生命周期

当 HTTP 请求到达 Node 服务器时，Fastify：

1. 使用 `find-my-way` 将 URL 和方法匹配到路由。
2. 创建绑定到该路由上下文的 `FastifyRequest` 和 `FastifyReply`。
3. 按顺序执行生命周期各阶段。

简化流程：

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

出错时，Fastify 会调用 `onError` 钩子或通过 `app.setErrorHandler` 设置的自定义错误处理器。任何阶段抛出的错误都会被集中捕获，转换为适当的错误响应，并连同请求 ID 一起记录日志。

### 4. Schema 验证与序列化

Fastify 将 JSON Schema 视为一等公民。路由可以为以下部分声明 Schema：

- `params`
- `querystring`
- `body`
- `headers`
- `response`

Fastify 在引导时使用 Ajv 编译一次请求 Schema，并将编译后的函数缓存在路由上下文中。响应 Schema 由 `fast-json-stringify` 编译为自定义序列化函数。结果几乎是零运行时开销：Fastify 不会在请求时内省对象，而是执行预编译的代码。

Fastify 的 Ajv 编译器使用的默认配置包括 `coerceTypes`、`useDefaults` 和 `removeAdditional`。这意味着，例如，`{ type: 'number' }` 的字符串输入会被强制转换、默认值会被填充、未知对象属性可以被自动剥离。

### 5. 使用 Pino 记录日志

每个 Fastify 实例都有一个基于 Pino 的内置日志器。通过 `{ logger: true }` 或自定义 Pino 配置启用。Fastify 为每一行日志添加 `reqId`，该 ID 会传播到响应头并传递给子日志。日志架构是 Fastify 被视为“低开销”框架的原因之一：Pino 以极低的 CPU 成本将日志序列化为 JSON，而 Fastify 将其直接接入请求生命周期。

### 6. 装饰器与依赖注入

装饰器通过自定义属性或方法扩展 Fastify 实例。它们是 Fastify 对依赖注入的轻量级解决方案：数据库客户端、配置对象或服务注册表被附加到实例上，而不是全局导入。由于封装机制，插件添加的装饰器仅在该插件的子树中可用，除非使用了 `fastify-plugin`。

---

## 搭建指南

### 环境要求

- Node.js 20 或更高版本（Fastify v5）
- npm、yarn、pnpm 或 bun

### 创建新项目

```bash
mkdir fastify-demo
cd fastify-demo
npm init -y
npm install fastify
```

可选：安装 `pino-pretty` 作为开发依赖，以获得可读的本地日志：

```bash
npm install --save-dev pino-pretty
```

### 最小服务器

创建 `server.js`：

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

运行：

```bash
node server.js
```

然后访问 `http://localhost:3000/hello/Fastify`。响应会自动序列化为 JSON，content-type 为 `application/json`。

### 推荐的项目引导方式

对于实际应用，将“构建实例”和“启动服务器”的职责分离：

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

## 关键代码解析

### 定义带验证的路由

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

如果请求体验证失败，Fastify 会返回 `400` 错误，其 payload 中包含 Ajv 验证消息。路由处理器永远不会被调用。

### 使用 `fastify-plugin` 创建共享插件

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

`fastify-plugin` 使数据库装饰器对父插件和兄弟插件可用。`dependencies` 选项为 Fastify 提供了一种声明式的插件排序机制。

### 生命周期钩子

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

钩子的作用域限定于注册它们的实例。在封装的插件内部添加的钩子不会影响该子树之外的路由。

### 使用 `app.inject` 进行测试

Fastify 内部使用 `light-my-request` 模拟 HTTP 请求，无需绑定端口。结合 Node 内置的测试运行器：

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

`inject` 支持与 HTTP 请求相同的选项：`method`、`url`、`headers`、`payload`、`query` 和 `cookies`。由于不会打开网络套接字，测试快速且具有确定性。

### 使用 TypeScript

Fastify 自带 TypeScript 类型定义，并在请求和响应上支持泛型：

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

## 生态系统

Fastify 的架构围绕小巧、可组合的官方插件而设计。最常用的插件有：

| 插件 | 用途 |
|---|---|
| `@fastify/autoload` | 从目录自动注册路由和插件 |
| `@fastify/cors` | CORS 头 |
| `@fastify/jwt` | JWT 身份验证 |
| `@fastify/multipart` | `multipart/form-data` 上传 |
| `@fastify/websocket` | WebSocket 支持 |
| `@fastify/rate-limit` | 速率限制 |
| `@fastify/static` | 静态文件服务 |
| `@fastify/swagger` | OpenAPI/Swagger UI 生成 |
| `@fastify/postgres` | PostgreSQL 连接辅助工具 |
| `@fastify/redis` | Redis 连接辅助工具 |

由于 Fastify 具有封装模型，插件被明确设计为要么修改根实例（`fastify-plugin`），要么保持隔离。这是与 Express 所使用的全局中间件模型的刻意区别。

---

## 与替代方案的比较

### Express

Express 是使用最广泛的 Node.js 框架，采用线性中间件链。它不预设观点、易于上手，但不提供 Schema 验证、响应序列化或封装。每次中间件调用都会增加开销，而且没有内置的日志记录或请求注入测试。Fastify 的请求生命周期经过精心设计并预编译，在大多数基准测试中具有显著更高的吞吐量，同时通过 `@fastify/middie` 保留了中间件兼容性。

### Koa

Koa 来自 Express 团队，专注于异步中间件和极简核心。Koa 轻量灵活，但同样缺少 Schema 感知的验证/序列化、插件封装模型和集成日志器。Fastify 无需组装第三方库即可提供这些功能。

### NestJS

NestJS 是一个功能完整的应用框架，提供依赖注入、模块、装饰器和庞大的 CLI 生态系统。对于具有众多约定的大型企业代码库来说，它是一个出色的选择。然而，其抽象层较重。值得注意的是，NestJS 可以使用 Fastify 作为其底层 HTTP 适配器，将 NestJS 的开发者体验与 Fastify 的性能相结合。对于纯 API 项目，Fastify 内置的 Schema 优先方法通常能减少样板代码。

---

## 架构设计理念

Fastify 的内部架构可以用三个设计决策来概括：

1. **Schema 优先处理。** 验证和序列化只编译一次并缓存，避免重复的运行时检查。
2. **封装优于全局。** 插件状态隔离在上下文树中，防止意外的跨插件耦合。
3. **每个请求一条快路径。** 路由器、钩子和处理器排列在线性生命周期中，避免嵌套的中间件层和不必要的对象分配。

这些决策保持了核心的精简、使性能可预测，并为插件作者提供了一种安全的框架扩展方式。

---

## 参考资料

- 官方网站：<https://fastify.dev>
- GitHub 仓库：<https://github.com/fastify/fastify>
- 封装指南：<https://fastify.dev/docs/latest/Reference/Encapsulation/>
- 生命周期文档：<https://fastify.dev/docs/latest/Reference/Lifecycle/>
- 验证与序列化：<https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/>
- 官方插件：<https://github.com/fastify>