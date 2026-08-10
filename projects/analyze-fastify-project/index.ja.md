---
title: Fastifyアーキテクチャ — 低オーバーヘッドなNode.js Webフレームワーク
description: Fastifyの内部アーキテクチャ、プラグインシステム、リクエストライフサイクル、スキーマ検証、プロジェクト構造を詳しく解説します。
created: 2026-08-10
tags:
  - nodejs
  - web-framework
  - fastify
  - architecture
  - backend
status: stable
---

# Fastify: Node.js向けの高速・低オーバーヘッドWebフレームワーク

Fastifyは、Node.js向けのオープンソースWebフレームワークであり、最大のパフォーマンスと優れた開発者体験という2つの目標を中心に設計されています。2016年にMatteo Collina氏とTomas Della Vedova氏によって作成され、2018年3月に安定版v1に達し、現在はOpenJS Foundationプロジェクトです。Fastifyは、Netflix、PayPal、Redditなどの企業で本番環境に採用されており、REST API、マイクロサービス、サーバーレス関数、WebSocketバックエンド、エッジサービスに利用されています。

このページでは、コアの`fastify/fastify`リポジトリのアーキテクチャ、内部モジュール、リクエストライフサイクル、プラグインシステム、本番運用を想定したFastifyアプリケーションのセットアップ方法について解説します。

---

## 技術スタック

FastifyはJavaScript（ESM対応のCommonJS）で書かれており、Node.js標準の`http`、`https`、`http2`サーバー上に構築されています。コアリポジトリは、実行時依存関係を意図的に小さく保ちつつ、焦点を絞った構成にしています。

| パッケージ | Fastifyでの役割 |
|---|---|
| [avvio](https://github.com/fastify/avvio) | 起動オーケストレーションとプラグインのカプセル化 |
| [find-my-way](https://github.com/fastify/find-my-way) | 高速なラディックスツリールーター。静的ルートとパラメトリックルートをサポート |
| [fast-json-stringify](https://github.com/fastify/fast-json-stringify) | JSON Schemaベースのレスポンスシリアライズ |
| [@fastify/ajv-compiler](https://github.com/fastify/ajv-compiler) | Ajvを使用したJSON Schemaバリデータのコンパイル |
| [pino](https://github.com/pinojs/pino) | 構造化・低オーバーヘッドなロギング |
| [light-my-request](https://github.com/fastify/light-my-request) | テスト用のプロセス内リクエストインジェクション |
| [secure-json-parse](https://github.com/fastify/secure-json-parse) | プロトタイプ汚染対策付きのJSONパース |
| [rfdc](https://github.com/davidmarkclements/rfdc) | ユーザー入力の安全なコピーに使用される高速ディープクローン |
| [process-warning](https://github.com/fastify/process-warning) | 標準化された警告エミッター |

FastifyはExpressのポートではありません。独自のライフサイクル、ミドルウェアなしのルートモデル、スキーマ対応の検証/シリアライズを備えています。この設計により、`@fastify/express`や`@fastify/middie`を通じて多くのExpressスタイルのミドルウェアとの互換性を維持しながら、スループットとレイテンシーの両面で一般的なミドルウェアベースのフレームワークを常に上回ります。

---

## プロジェクト構造

主要なGitHubリポジトリは単一のパッケージです。公式プラグイン（`@fastify/cors`、`@fastify/jwt`、`@fastify/autoload`、`@fastify/postgres`など多数）は、Fastify組織配下のそれぞれのリポジトリにあります。

簡略化したビューは次のとおりです。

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

### Fastifyリポジトリのレイアウトパターン

実アプリケーションを構築する場合、コミュニティ推奨のレイアウトはコアリポジトリパターンを少し変形したものです：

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

`@fastify/autoload`を使うと、`plugins/`と`routes/`のすべてのファイルを自動的に登録でき、ブートストラップコードを宣言的に保てます。

---

## 内部の仕組み

### 1. インスタンスツリーとカプセル化

Fastifyにおける最も重要なアーキテクチャ概念は**インスタンスツリー**です。`fastify()`を呼び出すとルートインスタンスが作成されます。`fastify.register(plugin)`を呼び出し、そのプラグインが通常の関数である場合、Fastifyは**子コンテキスト**を作成します。その子コンテキストは親のデコレータ、フック、ルート、スキーマを継承しますが、プラグイン内で追加されたものはその子とその子孫にのみスコープされます。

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

`fastify-plugin`でプラグインをラップすると、カプセル化が無効になります。共有プラグインが親インスタンスを変更することを明示的に宣言する必要があるため、これは意図的な仕様です。

### 2. avvioによる起動オーケストレーション

Fastifyはプラグインの読み込みを管理するために`avvio`を使用します。`avvio`はFastifyに`register`、`after`、`ready`、`close`の各プリミティブと、`onClose`フックのサポートを提供します。

起動シーケンスは非同期プラグインに対して厳密に順序付けられています。Promiseを返すプラグインを`register`すると、Fastifyは次のプラグインを読み込む前にそのPromiseが解決されるのを待ちます。これにより、ルートが登録される前にデコレータとフックが利用可能であることが保証されます。最終的な`app.ready()`は、プラグインツリー全体が起動した後にのみ解決されます。

```js
const app = Fastify()

app.register(require('./plugins/database'))
app.register(require('./routes/users'))

app.listen({ port: 3000 })
```

`app.listen`は内部的に自動的に`ready`を呼び出すため、ほとんどのサーバーコードでは手動で呼び出す必要はありません。

### 3. リクエストライフサイクル

HTTPリクエストがNodeサーバーに到達すると、Fastifyは次の処理を行います：

1. `find-my-way`を使用して、URLとメソッドをルートにマッチングします。
2. そのルートのコンテキストにバインドされた`FastifyRequest`と`FastifyReply`を作成します。
3. ライフサイクルステージを順番に実行します。

簡略化したフロー：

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

エラー時には、Fastifyは`onError`フックまたは`app.setErrorHandler`で設定されたカスタムエラーハンドラーを呼び出します。どのステージで発生したエラーも中央で捕捉され、適切なエラーレスポンスに変換され、リクエストIDとともにログに記録されます。

### 4. スキーマ検証とシリアライズ

FastifyはJSON Schemaを第一級市民として扱います。ルートは以下に対してスキーマを宣言できます：

- `params`
- `querystring`
- `body`
- `headers`
- `response`

Fastifyは起動時にAjvでリクエストスキーマを一度だけコンパイルし、コンパイル済み関数をルートコンテキストにキャッシュします。レスポンススキーマは`fast-json-stringify`によってカスタムシリアライズ関数にコンパイルされます。その結果、実行時オーバーヘッドはほぼゼロです。Fastifyはリクエスト時にオブジェクトを内省するのではなく、事前コンパイル済みのコードを実行しているのです。

FastifyのAjvコンパイラーが使用するデフォルトには、`coerceTypes`、`useDefaults`、`removeAdditional`が含まれます。これは、たとえば`{ type: 'number' }`に対して文字列入力が型変換され、デフォルト値が入力され、不明なオブジェクトプロパティを自動的に削除できることを意味します。

### 5. Pinoによるロギング

すべてのFastifyインスタンスには、Pinoベースの組み込みロガーがあります。`{ logger: true }`またはカスタムのPino設定で有効になります。Fastifyはすべてのログ行に`reqId`を付加し、これはレスポンスヘッダーと子ログに伝播します。このロガーアーキテクチャは、Fastifyが「低オーバーヘッド」と見なされる理由の1つです。Pinoは最小限のCPUコストでログをJSONにシリアライズし、Fastifyはそれをリクエストライフサイクルに直接組み込んでいます。

### 6. デコレーションと依存性注入

デコレータは、Fastifyインスタンスをカスタムプロパティやメソッドで拡張します。これは依存性注入に対するFastifyの軽量なソリューションです。データベースクライアント、設定オブジェクト、サービスレジストリはグローバルにインポートされるのではなく、インスタンスにアタッチされます。カプセル化により、プラグインによって追加されたデコレータは、`fastify-plugin`を使用しない限り、そのプラグインのサブツリー内でのみ利用可能です。

---

## セットアップガイド

### 要件

- Node.js 20以降（Fastify v5）
- npm、yarn、pnpm、またはbun

### 新規プロジェクトの作成

```bash
mkdir fastify-demo
cd fastify-demo
npm init -y
npm install fastify
```

必要に応じて、読みやすいローカルログ用に`pino-pretty`を開発依存関係としてインストールします：

```bash
npm install --save-dev pino-pretty
```

### 最小サーバー

`server.js`を作成します：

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

実行：

```bash
node server.js
```

次に`http://localhost:3000/hello/Fastify`にアクセスします。レスポンスは`application/json`というcontent-typeで自動的にJSONとしてシリアライズされます。

### 推奨されるプロジェクトのブートストラップ

実際のアプリケーションでは、「インスタンスの構築」と「サーバーの起動」の責任を分離します：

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

## 主要なコードの解説

### 検証付きルートの定義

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

ボディが検証に失敗した場合、FastifyはAjvの検証メッセージをペイロードに含む`400`エラーを返します。ルートハンドラーは呼び出されません。

### `fastify-plugin`を使った共有プラグインの作成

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

`fastify-plugin`は、データベースデコレータを親プラグインや兄弟プラグインでも利用できるようにします。`dependencies`オプションは、Fastifyに宣言的なプラグインの順序付けメカニズムを提供します。

### ライフサイクルフック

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

フックは、登録されたインスタンスにスコープされます。カプセル化されたプラグイン内で追加されたフックは、そのサブツリーの外にあるルートには影響しません。

### `app.inject`を使ったテスト

Fastifyは内部で`light-my-request`を使用して、ポートにバインドせずにHTTPリクエストをシミュレートします。Node組み込みのテストランナーと組み合わせると、次のようになります：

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

`inject`はHTTPリクエストと同じオプション（`method`、`url`、`headers`、`payload`、`query`、`cookies`）をサポートします。ネットワークソケットを開かないため、テストは高速で決定的です。

### TypeScriptの使用

FastifyはTypeScriptの型定義を同梱しており、リクエストとレスポンスでジェネリクスをサポートしています：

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

## エコシステム

Fastifyのアーキテクチャは、小さく組み合わせ可能な公式プラグインを中心に設計されています。最もよく使われるものは次のとおりです：

| プラグイン | 目的 |
|---|---|
| `@fastify/autoload` | ディレクトリからルートとプラグインを自動登録 |
| `@fastify/cors` | CORSヘッダー |
| `@fastify/jwt` | JWT認証 |
| `@fastify/multipart` | `multipart/form-data`アップロード |
| `@fastify/websocket` | WebSocketサポート |
| `@fastify/rate-limit` | レート制限 |
| `@fastify/static` | 静的ファイルの配信 |
| `@fastify/swagger` | OpenAPI/Swagger UIの生成 |
| `@fastify/postgres` | PostgreSQL接続ヘルパー |
| `@fastify/redis` | Redis接続ヘルパー |

Fastifyにはカプセル化モデルがあるため、プラグインはルートインスタンスを変更する（`fastify-plugin`）か、分離されたままにするかのいずれかに明示的に設計されています。これは、Expressで使われるグローバルミドルウェアモデルとの意図的な違いです。

---

## 代替フレームワークとの比較

### Express

Expressは最も広く使われているNode.jsフレームワークで、線形のミドルウェアチェーンを採用しています。独断的ではなく、始めやすいという利点がありますが、スキーマ検証、レスポンスシリアライズ、カプセル化は提供されません。各ミドルウェア呼び出しはオーバーヘッドを追加し、組み込みのロギングやリクエストインジェクションテストもありません。Fastifyのリクエストライフサイクルは意図的に構造化され、事前コンパイルされているため、`@fastify/middie`を通じてミドルウェア互換性を維持しつつ、ほとんどのベンチマークで大幅に高いスループットを実現しています。

### Koa

ExpressチームによるKoaは、非同期ミドルウェアと最小限のコアに焦点を当てています。Koaは軽量で柔軟ですが、やはりスキーマ対応の検証/シリアライズ、プラグインのカプセル化モデル、統合ロガーがありません。Fastifyは、サードパーティライブラリを組み合わせることなく、これらの機能を提供します。

### NestJS

NestJSは、依存性注入、モジュール、デコレータ、大規模なCLIエコシステムを備えたフル機能のアプリケーションフレームワークです。多くの規約を持つ大規模なエンタープライズコードベースには優れた選択肢です。ただし、抽象化レイヤーがより重厚です。特筆すべき点として、NestJSは基盤となるHTTPアダプターとしてFastifyを使用でき、NestJSの開発者体験とFastifyのパフォーマンスを組み合わせることができます。純粋にAPI中心のプロジェクトでは、Fastifyの組み込みのスキーマファーストアプローチがボイラープレートを削減することがよくあります。

---

## アーキテクチャの設計思想

Fastifyの内部アーキテクチャは、次の3つの設計上の決定に要約できます。

1. **スキーマファーストの処理。** 検証とシリアライズは一度コンパイルされてキャッシュされ、繰り返しの実行時検査を回避します。
2. **グローバルよりもカプセル化。** プラグインの状態はコンテキストツリーに分離され、プラグイン間の意図しない結合を防ぎます。
3. **リクエストごとの単一の高速パス。** ルーター、フック、ハンドラーが線形のライフサイクルに配置され、ネストされたミドルウェア層と不要なオブジェクト割り当てを回避します。

これらの決定により、コアを小さく保ち、パフォーマンスを予測可能にし、プラグイン作者にフレームワークを安全に拡張する手段を提供します。

---

## 参考資料

- 公式ウェブサイト: <https://fastify.dev>
- GitHubリポジトリ: <https://github.com/fastify/fastify>
- カプセル化ガイド: <https://fastify.dev/docs/latest/Reference/Encapsulation/>
- ライフサイクルドキュメント: <https://fastify.dev/docs/latest/Reference/Lifecycle/>
- 検証とシリアライズ: <https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/>
- 公式プラグイン: <https://github.com/fastify>