---
title: Arquitetura do Fastify — Framework Web de Baixo Overhead para Node.js
description: Aprofundamento na arquitetura interna do Fastify, sistema de plugins, ciclo de vida de requisições, validação de schema e estrutura de projeto.
created: 2026-08-10
tags:
  - nodejs
  - web-framework
  - fastify
  - architecture
  - backend
status: stable
---

# Fastify: Um Framework Web Rápido e de Baixo Overhead para Node.js

Fastify é um framework web de código aberto para Node.js projetado em torno de dois objetivos: performance máxima e excelente experiência do desenvolvedor. Foi criado em 2016 por Matteo Collina e Tomas Della Vedova, alcançou a versão estável 1.0 em março de 2018 e hoje é um projeto da OpenJS Foundation. Fastify é usado em produção por empresas como Netflix, PayPal e Reddit para APIs REST, microsserviços, funções serverless, backends WebSocket e serviços de edge.

Esta página documenta a arquitetura do repositório central `fastify/fastify`, seus módulos internos, o ciclo de vida da requisição, o sistema de plugins e como configurar uma aplicação Fastify orientada a produção.

---

## Stack Tecnológica

Fastify é escrito em JavaScript (CommonJS com suporte a ESM) e é construído sobre os servidores nativos `http`, `https` e `http2` do Node.js. O repositório central mantém deliberadamente as dependências de runtime pequenas, porém altamente focadas.

| Pacote | Papel no Fastify |
|---|---|
| [avvio](https://github.com/fastify/avvio) | Orquestração de boot e encapsulamento de plugins |
| [find-my-way](https://github.com/fastify/find-my-way) | Roteador de árvore radix rápido, com suporte a rotas estáticas e paramétricas |
| [fast-json-stringify](https://github.com/fastify/fast-json-stringify) | Serialização de resposta baseada em JSON Schema |
| [@fastify/ajv-compiler](https://github.com/fastify/ajv-compiler) | Compila validadores de JSON Schema usando Ajv |
| [pino](https://github.com/pinojs/pino) | Logging estruturado e de baixo overhead |
| [light-my-request](https://github.com/fastify/light-my-request) | Injeção de requisições em processo para testes |
| [secure-json-parse](https://github.com/fastify/secure-json-parse) | Parsing de JSON com proteção contra poluição de protótipo |
| [rfdc](https://github.com/davidmarkclements/rfdc) | Clone profundo rápido usado para copiar com segurança a entrada do usuário |
| [process-warning](https://github.com/fastify/process-warning) | Emissores de aviso padronizados |

Fastify não é um port do Express. Ele tem seu próprio ciclo de vida, seu próprio modelo de rotas sem middleware e validação/serialização ciente de schema. É esse design que faz com que ele supere consistentemente frameworks genéricos baseados em middleware em throughput e latência, mantendo compatibilidade com muitos middlewares no estilo Express através de `@fastify/express` ou `@fastify/middie`.

---

## Estrutura do Projeto

O repositório principal no GitHub é um pacote único. Os plugins oficiais (`@fastify/cors`, `@fastify/jwt`, `@fastify/autoload`, `@fastify/postgres` e muitos outros) ficam em seus próprios repositórios sob a organização Fastify.

Uma visão simplificada do repositório central:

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

### O padrão de layout do repositório Fastify

Ao construir uma aplicação real, o layout recomendado pela comunidade é uma pequena variação do padrão do repositório central:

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

`@fastify/autoload` pode ser usado para registrar automaticamente todos os arquivos em `plugins/` e `routes/`, mantendo o código de bootstrap declarativo.

---

## Como Funciona Internamente

### 1. A árvore de instâncias e o encapsulamento

O conceito arquitetural mais importante no Fastify é a **árvore de instâncias**. Chamar `fastify()` cria uma instância raiz. Toda vez que você chama `fastify.register(plugin)` e o plugin é uma função comum, o Fastify cria um **contexto filho**. Esse contexto filho herda os decorators, hooks, rotas e schemas do pai, mas tudo o que for adicionado dentro do plugin fica escopado para aquele filho e seus descendentes.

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

Envolver um plugin com `fastify-plugin` desativa o encapsulamento. Isso é intencionalmente explícito para que plugins compartilhados tenham que declarar que mutam a instância pai.

### 2. Orquestração de boot com avvio

Fastify usa `avvio` para gerenciar o carregamento de plugins. `avvio` fornece ao Fastify as primitivas `register`, `after`, `ready` e `close`, além do suporte ao hook `onClose`.

A sequência de boot é estritamente ordenada para plugins assíncronos: quando você `register` um plugin que retorna uma Promise, o Fastify espera que ela seja resolvida antes de carregar o próximo plugin. Isso garante que decorators e hooks estejam disponíveis antes que as rotas sejam registradas. O `app.ready()` final só é resolvido depois que toda a árvore de plugins foi inicializada.

```js
const app = Fastify()

app.register(require('./plugins/database'))
app.register(require('./routes/users'))

app.listen({ port: 3000 })
```

`app.listen` chama `ready` automaticamente internamente, então na maioria dos códigos de servidor você não precisa chamá-lo manualmente.

### 3. O ciclo de vida da requisição

Quando uma requisição HTTP chega ao servidor Node, o Fastify:

1. Usa `find-my-way` para associar a URL e o método a uma rota.
2. Cria um `FastifyRequest` e um `FastifyReply` vinculados ao contexto da rota.
3. Executa os estágios do ciclo de vida em ordem.

Um fluxo simplificado:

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

Em caso de erro, o Fastify invoca hooks `onError` ou o manipulador de erros personalizado definido com `app.setErrorHandler`. Erros lançados em qualquer estágio são capturados centralmente, convertidos na resposta de erro apropriada e registrados com o id da requisição.

### 4. Validação de schema e serialização

Fastify trata JSON Schema como um cidadão de primeira classe. Uma rota pode declarar schemas para:

- `params`
- `querystring`
- `body`
- `headers`
- `response`

Fastify compila os schemas de requisição com Ajv uma vez, no momento da inicialização, armazenando em cache a função compilada no contexto da rota. Schemas de resposta são compilados por `fast-json-stringify` em uma função de serialização personalizada. O resultado é quase zero de overhead em runtime: o Fastify não está introspecionando objetos no momento da requisição; ele está executando código pré-compilado.

Os padrões usados pelo compilador Ajv do Fastify incluem `coerceTypes`, `useDefaults` e `removeAdditional`. Isso significa, por exemplo, que entradas do tipo string para `{ type: 'number' }` são coagidas, valores padrão são preenchidos e propriedades desconhecidas de objetos podem ser removidas automaticamente.

### 5. Logging com Pino

Toda instância do Fastify possui um logger embutido baseado em Pino. Ele é habilitado com `{ logger: true }` ou com uma configuração personalizada do Pino. O Fastify enriquece cada linha de log com um `reqId`, que é propagado para o cabeçalho da resposta e para os logs filhos. A arquitetura de logging é uma das razões pelas quais o Fastify é considerado de "baixo overhead": o Pino serializa logs em JSON com custo mínimo de CPU, e o Fastify o conecta diretamente ao ciclo de vida da requisição.

### 6. Decoração e injeção de dependências

Decorators estendem uma instância do Fastify com propriedades ou métodos personalizados. Eles são a resposta leve do Fastify para injeção de dependência: o cliente de banco de dados, o objeto de configuração ou o registro de serviços é anexado à instância em vez de ser importado globalmente. Devido ao encapsulamento, decorators adicionados por um plugin só estão disponíveis na subárvore do plugin, a menos que `fastify-plugin` seja usado.

---

## Guia de Configuração

### Requisitos

- Node.js 20 ou mais recente (Fastify v5)
- npm, yarn, pnpm ou bun

### Criar um novo projeto

```bash
mkdir fastify-demo
cd fastify-demo
npm init -y
npm install fastify
```

Instale opcionalmente o `pino-pretty` como dependência de desenvolvimento para logs locais legíveis:

```bash
npm install --save-dev pino-pretty
```

### Servidor mínimo

Crie `server.js`:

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

Execute:

```bash
node server.js
```

Em seguida, visite `http://localhost:3000/hello/Fastify`. A resposta é automaticamente serializada como JSON com content-type `application/json`.

### Bootstrap de projeto recomendado

Para uma aplicação real, separe as responsabilidades de "construir a instância" e "iniciar o servidor":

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

## Insights de Código

### Definindo uma rota validada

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

Se o body falhar na validação, o Fastify retorna um erro `400` cujo payload contém as mensagens de validação do Ajv. O handler da rota nunca é invocado.

### Criando um plugin compartilhado com `fastify-plugin`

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

`fastify-plugin` torna o decorator de banco de dados disponível para o plugin pai e para os plugins irmãos. A opção `dependencies` oferece ao Fastify um mecanismo declarativo de ordenação de plugins.

### Hooks do ciclo de vida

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

Hooks são escopados à instância onde são registrados. Um hook adicionado dentro de um plugin encapsulado não afeta rotas fora daquela subárvore.

### Testando com `app.inject`

Fastify usa `light-my-request` internamente para simular requisições HTTP sem vincular a uma porta. Combinado com o executor de testes embutido do Node:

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

`inject` suporta as mesmas opções de uma requisição HTTP: `method`, `url`, `headers`, `payload`, `query` e `cookies`. Como nenhum socket de rede é aberto, os testes são rápidos e determinísticos.

### Usando TypeScript

Fastify inclui definições de TypeScript e suporta generics em requisições e respostas:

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

## Ecossistema

A arquitetura do Fastify é projetada em torno de plugins oficiais pequenos e compostíveis. Os mais usados são:

| Plugin | Finalidade |
|---|---|
| `@fastify/autoload` | Registro automático de rotas e plugins a partir de um diretório |
| `@fastify/cors` | Cabeçalhos CORS |
| `@fastify/jwt` | Autenticação JWT |
| `@fastify/multipart` | Uploads `multipart/form-data` |
| `@fastify/websocket` | Suporte a WebSocket |
| `@fastify/rate-limit` | Limitação de taxa |
| `@fastify/static` | Servir arquivos estáticos |
| `@fastify/swagger` | Geração de UI do OpenAPI/Swagger |
| `@fastify/postgres` | Auxiliar de conexão PostgreSQL |
| `@fastify/redis` | Auxiliar de conexão Redis |

Como o Fastify tem um modelo de encapsulamento, os plugins são explicitamente projetados para mutar a instância raiz (`fastify-plugin`) ou permanecer isolados. Essa é uma diferença deliberada em relação ao modelo global de middleware usado pelo Express.

---

## Comparação com Alternativas

### Express

Express é o framework Node.js mais utilizado e usa uma cadeia linear de middlewares. Ele é não opinativo e fácil de começar, mas não fornece validação de schema, serialização de resposta ou encapsulamento. Cada chamada de middleware adiciona overhead, e não há logging embutido nem testes de injeção de requisição. O ciclo de vida de requisição do Fastify é intencionalmente estruturado e pré-compilado, proporcionando throughput significativamente maior na maioria dos benchmarks enquanto mantém compatibilidade com middlewares através de `@fastify/middie`.

### Koa

Koa, da equipe do Express, foca em middleware assíncrono e em um núcleo mínimo. Koa é leve e flexível, mas novamente carece de validação/serialização ciente de schema, de um modelo de encapsulamento de plugins e de um logger integrado. O Fastify fornece esses recursos sem exigir uma montagem de bibliotecas de terceiros.

### NestJS

NestJS é um framework de aplicações completo, com injeção de dependência, módulos, decorators e um grande ecossistema de CLI. É uma excelente escolha para bases de código empresariais grandes, com muitas convenções. No entanto, sua camada de abstração é mais pesada. Notavelmente, o NestJS pode usar o Fastify como adaptador HTTP subjacente, combinando a experiência de desenvolvimento do NestJS com a performance do Fastify. Para um projeto puramente focado em API, a abordagem schema-first do Fastify geralmente reduz boilerplate.

---

## Fundamentação da Arquitetura

A arquitetura interna do Fastify pode ser resumida por três decisões de design:

1. **Processamento schema-first.** Validação e serialização são compiladas uma vez e armazenadas em cache, evitando inspeção repetida em runtime.
2. **Encapsulamento em vez de globais.** O estado do plugin é isolado em uma árvore de contexto, prevenindo acoplamento acidental entre plugins.
3. **Um caminho rápido por requisição.** O roteador, os hooks e o handler são organizados em um ciclo de vida linear, evitando camadas aninhadas de middleware e alocação desnecessária de objetos.

Essas decisões mantêm o núcleo pequeno, tornam a performance previsível e dão aos autores de plugins uma maneira segura de estender o framework.

---

## Referências

- Site oficial: <https://fastify.dev>
- Repositório no GitHub: <https://github.com/fastify/fastify>
- Guia de encapsulamento: <https://fastify.dev/docs/latest/Reference/Encapsulation/>
- Documentação do ciclo de vida: <https://fastify.dev/docs/latest/Reference/Lifecycle/>
- Validação e serialização: <https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/>
- Plugins oficiais: <https://github.com/fastify>