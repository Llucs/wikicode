---
title: Fastify-Architektur — Node.js-Web-Framework mit geringem Overhead
description: Tiefer Einblick in Fastifys interne Architektur, Plugin-System, Request-Lebenszyklus, Schema-Validierung und Projektstruktur.
created: 2026-08-10
tags:
  - nodejs
  - web-framework
  - fastify
  - architecture
  - backend
status: stable
---

# Fastify: Ein schnelles Web-Framework für Node.js mit geringem Overhead

Fastify ist ein Open-Source-Web-Framework für Node.js, das auf zwei Ziele ausgerichtet ist: maximale Leistung und eine hervorragende Entwicklererfahrung. Es wurde 2016 von Matteo Collina und Tomas Della Vedova entwickelt, erreichte im März 2018 die stabile Version v1 und ist heute ein Projekt der OpenJS Foundation. Fastify wird in der Produktion von Unternehmen wie Netflix, PayPal und Reddit für REST-APIs, Microservices, serverlose Funktionen, WebSocket-Backends und Edge-Dienste eingesetzt.

Diese Seite dokumentiert die Architektur des Kern-Repositorys `fastify/fastify`, seine internen Module, den Request-Lebenszyklus, das Plugin-System und die Einrichtung einer produktionsorientierten Fastify-Anwendung.

---

## Tech-Stack

Fastify ist in JavaScript geschrieben (CommonJS mit ESM-Unterstützung) und basiert auf den nativen Node.js-Servern `http`, `https` und `http2`. Das Kern-Repository hält die Laufzeitabhängigkeiten bewusst klein, aber hochfokussiert.

| Package | Rolle in Fastify |
|---|---|
| [avvio](https://github.com/fastify/avvio) | Boot-Orchestrierung und Plugin-Kapselung |
| [find-my-way](https://github.com/fastify/find-my-way) | Schneller Radix-Baum-Router, unterstützt statische und parametrische Routen |
| [fast-json-stringify](https://github.com/fastify/fast-json-stringify) | JSON-Schema-basierte Antwort-Serialisierung |
| [@fastify/ajv-compiler](https://github.com/fastify/ajv-compiler) | Kompiliert JSON-Schema-Validatoren mit Ajv |
| [pino](https://github.com/pinojs/pino) | Strukturierte, ressourcenschonende Protokollierung |
| [light-my-request](https://github.com/fastify/light-my-request) | Prozessinterne Request-Injektion für Tests |
| [secure-json-parse](https://github.com/fastify/secure-json-parse) | JSON-Parsing mit Schutz vor Prototype Pollution |
| [rfdc](https://github.com/davidmarkclements/rfdc) | Schnelle Tiefenkopie zum sicheren Kopieren von Benutzereingaben |
| [process-warning](https://github.com/fastify/process-warning) | Standardisierte Warn-Emitters |

Fastify ist kein Port von Express. Es hat einen eigenen Lebenszyklus, ein eigenes Middleware-freies Routenmodell sowie schema-gestützte Validierung und Serialisierung. Dieses Design ist der Grund, warum es generische Middleware-basierte Frameworks bei Durchsatz und Latenz durchweg übertrifft und dabei die Kompatibilität mit vielen Express-ähnlichen Middlewares über `@fastify/express` oder `@fastify/middie` beibehält.

---

## Projektstruktur

Das Haupt-GitHub-Repository ist ein einzelnes Paket. Offizielle Plugins (`@fastify/cors`, `@fastify/jwt`, `@fastify/autoload`, `@fastify/postgres` und viele weitere) liegen in eigenen Repositories unter der Fastify-Organisation.

Eine vereinfachte Ansicht des Kern-Repositorys:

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

### Das Layoutmuster des Fastify-Repositorys

Beim Aufbau einer echten Anwendung ist das von der Community empfohlene Layout eine kleine Abwandlung des Kern-Repository-Musters:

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

`@fastify/autoload` kann verwendet werden, um jede Datei in `plugins/` und `routes/` automatisch zu registrieren und den Bootstrap-Code deklarativ zu halten.

---

## Interne Funktionsweise

### 1. Der Instanzbaum und die Kapselung

Das wichtigste Architekturkonzept in Fastify ist der **Instanzbaum**. Der Aufruf von `fastify()` erzeugt eine Root-Instanz. Jedes Mal, wenn Sie `fastify.register(plugin)` aufrufen und das Plugin eine reguläre Funktion ist, erstellt Fastify einen **Child-Kontext**. Dieser Child-Kontext erbt die Decorators, Hooks, Routen und Schemas des übergeordneten Elements, aber alles, was innerhalb des Plugins hinzugefügt wird, ist auf diesen Child und seine Nachkommen beschränkt.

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

Das Umwickeln eines Plugins mit `fastify-plugin` deaktiviert die Kapselung. Dies ist bewusst explizit, damit geteilte Plugins angeben müssen, dass sie die übergeordnete Instanz verändern.

### 2. Boot-Orchestrierung mit avvio

Fastify verwendet `avvio`, um das Laden von Plugins zu verwalten. `avvio` stellt Fastify die Grundbausteine `register`, `after`, `ready` und `close` sowie Unterstützung für `onClose`-Hooks bereit.

Die Boot-Reihenfolge ist für asynchrone Plugins strikt: Wenn Sie ein Plugin `register`, das ein Promise zurückgibt, wartet Fastify, bis dieses aufgelöst ist, bevor das nächste Plugin geladen wird. Dadurch ist gewährleistet, dass Decorators und Hooks verfügbar sind, bevor Routen registriert werden. Das finale `app.ready()` wird erst aufgelöst, nachdem der gesamte Plugin-Baum gebootet ist.

```js
const app = Fastify()

app.register(require('./plugins/database'))
app.register(require('./routes/users'))

app.listen({ port: 3000 })
```

`app.listen` ruft intern automatisch `ready` auf, daher muss es in den meisten Servercode nicht manuell aufgerufen werden.

### 3. Der Request-Lebenszyklus

Wenn eine HTTP-Anfrage den Node-Server erreicht, geht Fastify wie folgt vor:

1. Verwendet `find-my-way`, um URL und Methode einer Route zuzuordnen.
2. Erstellt ein `FastifyRequest` und ein `FastifyReply`, die an den Kontext dieser Route gebunden sind.
3. Führt die Lebenszyklus-Phasen der Reihe nach aus.

Ein vereinfachter Ablauf:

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

Im Fehlerfall ruft Fastify `onError`-Hooks oder den benutzerdefinierten Fehlerhandler auf, der mit `app.setErrorHandler` festgelegt wurde. Fehler, die in einer beliebigen Phase geworfen werden, werden zentral abgefangen, in die passende Fehlerantwort umgewandelt und mit der Request-ID protokolliert.

### 4. Schema-Validierung und Serialisierung

Fastify behandelt JSON Schema als Bürger erster Klasse. Eine Route kann Schemas für Folgendes deklarieren:

- `params`
- `querystring`
- `body`
- `headers`
- `response`

Fastify kompiliert die Request-Schemas einmalig beim Boot mit Ajv und speichert die kompilierte Funktion im Routenkontext. Antwortschemas werden von `fast-json-stringify` zu einer benutzerdefinierten Serialisierungsfunktion kompiliert. Das Ergebnis ist ein nahezu null Overhead zur Laufzeit: Fastify untersucht Objekte zur Request-Zeit nicht, sondern führt vorkompilierten Code aus.

Zu den von Fastifys Ajv-Compiler verwendeten Standardeinstellungen gehören `coerceTypes`, `useDefaults` und `removeAdditional`. Das bedeutet zum Beispiel, dass String-Eingaben für `{ type: 'number' }` umgewandelt, Standardwerte eingefügt und unbekannte Objekteigenschaften automatisch entfernt werden können.

### 5. Protokollierung mit Pino

Jede Fastify-Instanz verfügt über einen integrierten Logger auf Basis von Pino. Er wird mit `{ logger: true }` oder einer benutzerdefinierten Pino-Konfiguration aktiviert. Fastify reichert jede Protokollzeile mit einer `reqId` an, die an den Antwort-Header und in untergeordnete Logs weitergegeben wird. Die Logger-Architektur ist einer der Gründe, warum Fastify als „Overhead-arm“ gilt: Pino serialisiert Logs mit minimalem CPU-Aufwand zu JSON, und Fastify bindet es direkt in den Request-Lebenszyklus ein.

### 6. Dekoration und Dependency Injection

Decorators erweitern eine Fastify-Instanz um benutzerdefinierte Eigenschaften oder Methoden. Sie sind Fastifys schlanke Antwort auf Dependency Injection: Der Datenbank-Client, das Konfigurationsobjekt oder das Service-Registry wird an die Instanz angehängt statt global importiert. Aufgrund der Kapselung sind Decorators, die von einem Plugin hinzugefügt werden, nur im Teilbaum des Plugins verfügbar, sofern nicht `fastify-plugin` verwendet wird.

---

## Einrichtungsanleitung

### Voraussetzungen

- Node.js 20 oder neuer (Fastify v5)
- npm, yarn, pnpm oder bun

### Neues Projekt erstellen

```bash
mkdir fastify-demo
cd fastify-demo
npm init -y
npm install fastify
```

Optional kann `pino-pretty` als Entwicklungsabhängigkeit für gut lesbare lokale Logs installiert werden:

```bash
npm install --save-dev pino-pretty
```

### Minimaler Server

Erstellen Sie `server.js`:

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

Ausführen:

```bash
node server.js
```

Besuchen Sie anschließend `http://localhost:3000/hello/Fastify`. Die Antwort wird automatisch als JSON mit dem Content-Type `application/json` serialisiert.

### Empfohlener Projekt-Bootstrap

Für eine echte Anwendung sollten Sie die Verantwortlichkeiten „Instanz erstellen“ und „Server starten“ trennen:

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

## Wichtige Code-Einblicke

### Definieren einer validierten Route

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

Wenn der Body die Validierung nicht besteht, gibt Fastify einen `400`-Fehler zurück, dessen Payload die Ajv-Validierungsmeldungen enthält. Der Routen-Handler wird niemals aufgerufen.

### Erstellen eines gemeinsamen Plugins mit `fastify-plugin`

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

`fastify-plugin` macht den Datenbank-Decorator für übergeordnete und benachbarte Plugins verfügbar. Die Option `dependencies` gibt Fastify einen deklarativen Mechanismus für die Plugin-Reihenfolge.

### Lebenszyklus-Hooks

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

Hooks sind auf die Instanz beschränkt, in der sie registriert werden. Ein Hook, der innerhalb eines gekapselten Plugins hinzugefügt wird, betrifft keine Routen außerhalb dieses Teilbaums.

### Testen mit `app.inject`

Fastify verwendet intern `light-my-request`, um HTTP-Anfragen zu simulieren, ohne an einen Port zu binden. In Kombination mit dem integrierten Test-Runner von Node:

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

`inject` unterstützt dieselben Optionen wie eine HTTP-Anfrage: `method`, `url`, `headers`, `payload`, `query` und `cookies`. Da kein Netzwerk-Socket geöffnet wird, sind die Tests schnell und deterministisch.

### TypeScript verwenden

Fastify wird mit TypeScript-Definitionen ausgeliefert und unterstützt Generics bei Requests und Replies:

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

## Ökosystem

Fastifys Architektur ist auf kleine, kombinierbare offizielle Plugins ausgelegt. Die am häufigsten verwendeten sind:

| Plugin | Zweck |
|---|---|
| `@fastify/autoload` | Routen und Plugins automatisch aus einem Verzeichnis registrieren |
| `@fastify/cors` | CORS-Header |
| `@fastify/jwt` | JWT-Authentifizierung |
| `@fastify/multipart` | `multipart/form-data`-Uploads |
| `@fastify/websocket` | WebSocket-Unterstützung |
| `@fastify/rate-limit` | Rate-Limiting |
| `@fastify/static` | Bereitstellung statischer Dateien |
| `@fastify/swagger` | OpenAPI/Swagger-UI-Generierung |
| `@fastify/postgres` | PostgreSQL-Verbindungshelfer |
| `@fastify/redis` | Redis-Verbindungshelfer |

Da Fastify ein Kapselungsmodell hat, sind Plugins explizit darauf ausgelegt, entweder die Root-Instanz zu verändern (`fastify-plugin`) oder isoliert zu bleiben. Das ist ein bewusster Unterschied zum globalen Middleware-Modell von Express.

---

## Vergleich mit Alternativen

### Express

Express ist das am weitesten verbreitete Node.js-Framework und verwendet eine lineare Middleware-Kette. Es ist unopinionated und leicht für den Einstieg, bietet aber keine Schema-Validierung, Antwort-Serialisierung oder Kapselung. Jeder Middleware-Aufruf erzeugt Overhead, und es gibt kein integriertes Logging oder Request-Injection-Testing. Fastifys Request-Lebenszyklus ist bewusst strukturiert und vorkompiliert, was in den meisten Benchmarks einen deutlich höheren Durchsatz ergibt, bei gleichzeitiger Middleware-Kompatibilität über `@fastify/middie`.

### Koa

Koa, vom Express-Team, konzentriert sich auf asynchrone Middleware und einen minimalen Kern. Koa ist leichtgewichtig und flexibel, bietet aber ebenfalls keine schema-gestützte Validierung/Serialisierung, kein Plugin-Kapselungsmodell und keinen integrierten Logger. Fastify bietet diese Funktionen, ohne dass eine Zusammenstellung von Drittanbieter-Bibliotheken erforderlich ist.

### NestJS

NestJS ist ein voll ausgestattetes Anwendungs-Framework mit Dependency Injection, Modulen, Decorators und einem großen CLI-Ökosystem. Es ist eine ausgezeichnete Wahl für große Unternehmenscodebasen mit vielen Konventionen. Allerdings ist seine Abstraktionsebene schwergewichtiger. Bemerkenswert ist, dass NestJS Fastify als zugrunde liegenden HTTP-Adapter verwenden kann, was die Entwicklererfahrung von NestJS mit der Leistung von Fastify kombiniert. Für ein rein API-fokussiertes Projekt reduziert Fastifys integrierter Schema-First-Ansatz oft Boilerplate-Code.

---

## Architekturgrundsätze

Fastifys interne Architektur lässt sich auf drei Design-Entscheidungen zurückführen:

1. **Schema-First-Verarbeitung.** Validierung und Serialisierung werden einmalig kompiliert und zwischengespeichert, wodurch wiederholte Laufzeitprüfungen vermieden werden.
2. **Kapselung statt Globals.** Plugin-Zustand ist auf einen Kontextbaum isoliert, was versehentliche Kopplungen zwischen Plugins verhindert.
3. **Ein schneller Pfad pro Request.** Router, Hooks und Handler sind in einem linearen Lebenszyklus angeordnet, wodurch verschachtelte Middleware-Ebenen und unnötige Objektallokationen vermieden werden.

Diese Entscheidungen halten den Kern klein, machen die Leistung vorhersehbar und geben Plugin-Autoren einen sicheren Weg, das Framework zu erweitern.

---

## Referenzen

- Offizielle Website: <https://fastify.dev>
- GitHub-Repository: <https://github.com/fastify/fastify>
- Leitfaden zur Kapselung: <https://fastify.dev/docs/latest/Reference/Encapsulation/>
- Lebenszyklus-Dokumentation: <https://fastify.dev/docs/latest/Reference/Lifecycle/>
- Validierung und Serialisierung: <https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/>
- Offizielle Plugins: <https://github.com/fastify>