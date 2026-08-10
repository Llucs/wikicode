---
title: Arquitectura de Fastify — Framework web de Node.js de bajo overhead
description: Análisis en profundidad de la arquitectura interna de Fastify, el sistema de plugins, el ciclo de vida de las peticiones, la validación de esquemas y la estructura del proyecto.
created: 2026-08-10
tags:
  - nodejs
  - web-framework
  - fastify
  - architecture
  - backend
status: stable
---

# Fastify: un framework web rápido y de bajo overhead para Node.js

Fastify es un framework web de código abierto para Node.js diseñado en torno a dos objetivos: máximo rendimiento y una excelente experiencia de desarrollo. Fue creado en 2016 por Matteo Collina y Tomas Della Vedova, alcanzó la versión estable v1 en marzo de 2018 y ahora es un proyecto de la OpenJS Foundation. Fastify se utiliza en producción por empresas como Netflix, PayPal y Reddit para APIs REST, microservicios, funciones serverless, backends de WebSocket y servicios perimetrales.

Esta página documenta la arquitectura del repositorio principal `fastify/fastify`, sus módulos internos, el ciclo de vida de las peticiones, el sistema de plugins y cómo configurar una aplicación Fastify orientada a producción.

---

## Stack tecnológico

Fastify está escrito en JavaScript (CommonJS con soporte ESM) y está construido sobre los servidores nativos `http`, `https` y `http2` de Node.js. El repositorio principal mantiene deliberadamente las dependencias de ejecución pequeñas pero muy enfocadas.

| Paquete | Rol en Fastify |
|---|---|
| [avvio](https://github.com/fastify/avvio) | Orquestación de arranque y encapsulación de plugins |
| [find-my-way](https://github.com/fastify/find-my-way) | Enrutador de árbol radix rápido, soporta rutas estáticas y paramétricas |
| [fast-json-stringify](https://github.com/fastify/fast-json-stringify) | Serialización de respuestas basada en JSON Schema |
| [@fastify/ajv-compiler](https://github.com/fastify/ajv-compiler) | Compila validadores de JSON Schema usando Ajv |
| [pino](https://github.com/pinojs/pino) | Registro estructurado y de bajo overhead |
| [light-my-request](https://github.com/fastify/light-my-request) | Inyección de peticiones en proceso para pruebas |
| [secure-json-parse](https://github.com/fastify/secure-json-parse) | Parseo de JSON con protección contra contaminación de prototipos |
| [rfdc](https://github.com/davidmarkclements/rfdc) | Clonado profundo rápido utilizado para copiar de forma segura la entrada del usuario |
| [process-warning](https://github.com/fastify/process-warning) | Emisores de advertencias estandarizados |

Fastify no es un port de Express. Tiene su propio ciclo de vida, su propio modelo de rutas sin middleware, y validación/serialización basada en esquemas. Este diseño es la razón por la que supera consistentemente a los frameworks genéricos basados en middleware en rendimiento y latencia, manteniendo compatibilidad con muchos middlewares estilo Express mediante `@fastify/express` o `@fastify/middie`.

---

## Estructura del proyecto

El repositorio principal de GitHub es un paquete único. Los plugins oficiales (`@fastify/cors`, `@fastify/jwt`, `@fastify/autoload`, `@fastify/postgres` y muchos más) viven en sus propios repositorios dentro de la organización Fastify.

Una vista simplificada del repositorio principal:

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

### El patrón de estructura del repositorio Fastify

Al construir una aplicación real, la estructura recomendada por la comunidad es una pequeña variación del patrón del repositorio principal:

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

Se puede usar `@fastify/autoload` para registrar automáticamente cada archivo en `plugins/` y `routes/`, manteniendo el código de arranque declarativo.

---

## Cómo funciona internamente

### 1. El árbol de instancias y la encapsulación

El concepto arquitectónico más importante en Fastify es el **árbol de instancias**. Llamar a `fastify()` crea una instancia raíz. Cada vez que llamas a `fastify.register(plugin)` y el plugin es una función normal, Fastify crea un **contexto hijo**. Ese contexto hijo hereda los decoradores, hooks, rutas y esquemas del padre, pero cualquier cosa añadida dentro del plugin queda limitada a ese hijo y a sus descendientes.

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

Envolver un plugin con `fastify-plugin` desactiva la encapsulación. Esto es intencionalmente explícito para que los plugins compartidos tengan que declarar que modifican la instancia padre.

### 2. Orquestación del arranque con avvio

Fastify usa `avvio` para gestionar la carga de plugins. `avvio` proporciona a Fastify las primitivas `register`, `after`, `ready` y `close`, además de soporte para el hook `onClose`.

La secuencia de arranque está estrictamente ordenada para plugins asíncronos: cuando registras (`register`) un plugin que devuelve una Promise, Fastify espera a que se resuelva antes de cargar el siguiente plugin. Esto garantiza que los decoradores y hooks estén disponibles antes de que se registren las rutas. El `app.ready()` final se resuelve solo después de que todo el árbol de plugins haya arrancado.

```js
const app = Fastify()

app.register(require('./plugins/database'))
app.register(require('./routes/users'))

app.listen({ port: 3000 })
```

`app.listen` llama automáticamente a `ready` internamente, por lo que en la mayoría del código de servidor no necesitas llamarlo manualmente.

### 3. El ciclo de vida de las peticiones

Cuando una petición HTTP llega al servidor Node, Fastify:

1. Usa `find-my-way` para hacer coincidir la URL y el método con una ruta.
2. Crea un `FastifyRequest` y un `FastifyReply` vinculados al contexto de esa ruta.
3. Ejecuta las etapas del ciclo de vida en orden.

Un flujo simplificado:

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

En caso de error, Fastify invoca los hooks `onError` o el handler de errores personalizado configurado con `app.setErrorHandler`. Los errores lanzados en cualquier etapa se capturan de forma centralizada, se convierten en la respuesta de error adecuada y se registran con el id de la petición.

### 4. Validación de esquemas y serialización

Fastify trata JSON Schema como un ciudadano de primera clase. Una ruta puede declarar esquemas para:

- `params`
- `querystring`
- `body`
- `headers`
- `response`

Fastify compila los esquemas de petición con Ajv una sola vez al arrancar, almacenando en caché la función compilada en el contexto de la ruta. Los esquemas de respuesta son compilados por `fast-json-stringify` en una función de serialización personalizada. El resultado es casi cero overhead en tiempo de ejecución: Fastify no está inspeccionando objetos en el momento de la petición; está ejecutando código precompilado.

Los valores predeterminados usados por el compilador Ajv de Fastify incluyen `coerceTypes`, `useDefaults` y `removeAdditional`. Esto significa, por ejemplo, que las entradas de string para `{ type: 'number' }` se convierten de forma automática, que los valores predeterminados se completan y que las propiedades desconocidas de los objetos pueden eliminarse automáticamente.

### 5. Registro de logs con Pino

Cada instancia de Fastify tiene un logger integrado basado en Pino. Se habilita con `{ logger: true }` o una configuración personalizada de Pino. Fastify enriquece cada línea de log con un `reqId`, que se propaga a la cabecera de la respuesta y a los logs hijos. La arquitectura del logger es una de las razones por las que Fastify se considera de «bajo overhead»: Pino serializa los logs a JSON con un coste mínimo de CPU, y Fastify lo conecta directamente al ciclo de vida de las peticiones.

### 6. Decoradores e inyección de dependencias

Los decoradores extienden una instancia de Fastify con propiedades o métodos personalizados. Son la respuesta ligera de Fastify a la inyección de dependencias: el cliente de base de datos, el objeto de configuración o el registro de servicios se adjuntan a la instancia en lugar de importarse globalmente. Debido a la encapsulación, los decoradores añadidos por un plugin solo están disponibles en el subárbol del plugin a menos que se use `fastify-plugin`.

---

## Guía de configuración

### Requisitos

- Node.js 20 o superior (Fastify v5)
- npm, yarn, pnpm o bun

### Crear un nuevo proyecto

```bash
mkdir fastify-demo
cd fastify-demo
npm init -y
npm install fastify
```

Opcionalmente, instala `pino-pretty` como dependencia de desarrollo para logs locales legibles:

```bash
npm install --save-dev pino-pretty
```

### Servidor mínimo

Crea `server.js`:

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

Ejecútalo:

```bash
node server.js
```

Luego visita `http://localhost:3000/hello/Fastify`. La respuesta se serializa automáticamente como JSON con content-type `application/json`.

### Arranque recomendado del proyecto

Para una aplicación real, separa las responsabilidades de «construir la instancia» y «arrancar el servidor»:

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

## Aspectos clave del código

### Definir una ruta validada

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

### Crear un plugin compartido con `fastify-plugin`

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

`fastify-plugin` hace que el decorador de base de datos esté disponible para el plugin padre y los plugins hermanos. La opción `dependencies` proporciona a Fastify un mecanismo declarativo de ordenación de plugins.

### Hooks del ciclo de vida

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

Los hooks están acotados a la instancia donde se registran. Un hook añadido dentro de un plugin encapsulado no afecta a las rutas fuera de ese subárbol.

### Pruebas con `app.inject`

Fastify usa `light-my-request` internamente para simular peticiones HTTP sin vincularse a un puerto. Combinado con el ejecutor de pruebas integrado de Node:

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

`inject` soporta las mismas opciones que una petición HTTP: `method`, `url`, `headers`, `payload`, `query` y `cookies`. Como no se abre ningún socket de red, las pruebas son rápidas y deterministas.

### Usar TypeScript

Fastify incluye definiciones de TypeScript y soporta genéricos en peticiones y respuestas:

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

## Ecosistema

La arquitectura de Fastify está diseñada alrededor de plugins oficiales pequeños y componibles. Los más utilizados son:

| Plugin | Propósito |
|---|---|
| `@fastify/autoload` | Auto-registrar rutas y plugins desde un directorio |
| `@fastify/cors` | Cabeceras CORS |
| `@fastify/jwt` | Autenticación JWT |
| `@fastify/multipart` | Subidas `multipart/form-data` |
| `@fastify/websocket` | Soporte WebSocket |
| `@fastify/rate-limit` | Limitación de peticiones |
| `@fastify/static` | Servicio de archivos estáticos |
| `@fastify/swagger` | Generación de OpenAPI/Swagger UI |
| `@fastify/postgres` | Asistente de conexión a PostgreSQL |
| `@fastify/redis` | Asistente de conexión a Redis |

Debido a que Fastify tiene un modelo de encapsulación, los plugins están diseñados explícitamente para mutar la instancia raíz (`fastify-plugin`) o permanecer aislados. Esta es una diferencia deliberada respecto al modelo global de middleware usado por Express.

---

## Comparación con alternativas

### Express

Express es el framework Node.js más utilizado y usa una cadena lineal de middleware. No es dogmático y es fácil de empezar, pero no proporciona validación de esquemas, serialización de respuestas ni encapsulación. Cada llamada al middleware añade overhead, y no hay registro de logs integrado ni pruebas de inyección de peticiones. El ciclo de vida de las peticiones de Fastify está estructurado deliberadamente y precompilado, lo que le otorga un rendimiento significativamente mayor en la mayoría de los benchmarks, manteniendo la compatibilidad con middleware a través de `@fastify/middie`.

### Koa

Koa, del equipo de Express, se centra en middleware asíncrono y un núcleo mínimo. Koa es ligero y flexible, pero también carece de validación/serialización basada en esquemas, un modelo de encapsulación de plugins y un logger integrado. Fastify ofrece estas características sin requerir un ensamblaje de bibliotecas de terceros.

### NestJS

NestJS es un framework de aplicaciones con todas las funciones, que incluye inyección de dependencias, módulos, decoradores y un amplio ecosistema CLI. Es una excelente opción para bases de código empresariales grandes con muchas convenciones. Sin embargo, su capa de abstracción es más pesada. En particular, NestJS puede usar Fastify como adaptador HTTP subyacente, combinando la experiencia de desarrollo de NestJS con el rendimiento de Fastify. Para un proyecto puramente orientado a API, el enfoque schema-first integrado en Fastify a menudo reduce el código repetitivo.

---

## Fundamentos de la arquitectura

La arquitectura interna de Fastify se puede resumir en tres decisiones de diseño:

1. **Procesamiento basado en esquemas (schema-first).** La validación y la serialización se compilan una vez y se almacenan en caché, evitando inspecciones repetidas en tiempo de ejecución.
2. **Encapsulación en lugar de globales.** El estado del plugin está aislado en un árbol de contextos, evitando acoplamientos accidentales entre plugins.
3. **Una única vía rápida por petición.** El enrutador, los hooks y el handler están organizados en un ciclo de vida lineal, evitando capas de middleware anidadas y asignaciones innecesarias de objetos.

Estas decisiones mantienen el núcleo pequeño, hacen que el rendimiento sea predecible y brindan a los autores de plugins una forma segura de extender el framework.

---

## Referencias

- Sitio web oficial: <https://fastify.dev>
- Repositorio de GitHub: <https://github.com/fastify/fastify>
- Guía de encapsulación: <https://fastify.dev/docs/latest/Reference/Encapsulation/>
- Documentación del ciclo de vida: <https://fastify.dev/docs/latest/Reference/Lifecycle/>
- Validación y serialización: <https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/>
- Plugins oficiales: <https://github.com/fastify>