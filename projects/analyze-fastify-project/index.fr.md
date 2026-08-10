---
title: Architecture de Fastify — Framework web Node.js à faible surcharge
description: Plongée dans l'architecture interne de Fastify, le système de plugins, le cycle de vie des requêtes, la validation de schémas et la structure du projet.
created: 2026-08-10
tags:
  - nodejs
  - web-framework
  - fastify
  - architecture
  - backend
status: stable
---

# Fastify : un framework web rapide et à faible surcharge pour Node.js

Fastify est un framework web open source pour Node.js conçu autour de deux objectifs : des performances maximales et une excellente expérience développeur. Il a été créé en 2016 par Matteo Collina et Tomas Della Vedova, a atteint la version stable v1 en mars 2018, et est désormais un projet de l'OpenJS Foundation. Fastify est utilisé en production par des entreprises telles que Netflix, PayPal et Reddit pour des API REST, des microservices, des fonctions serverless, des backends WebSocket et des services edge.

Cette page documente l'architecture du dépôt central `fastify/fastify`, ses modules internes, le cycle de vie des requêtes, le système de plugins et la configuration d'une application Fastify orientée production.

---

## Pile technique

Fastify est écrit en JavaScript (CommonJS avec prise en charge d'ESM) et repose sur les serveurs natifs `http`, `https` et `http2` de Node.js. Le dépôt central maintient volontairement des dépendances d'exécution réduites mais très ciblées.

| Paquet | Rôle dans Fastify |
|---|---|
| [avvio](https://github.com/fastify/avvio) | Orchestration du démarrage et encapsulation des plugins |
| [find-my-way](https://github.com/fastify/find-my-way) | Routeur rapide à arbre radix, prend en charge les routes statiques et paramétrées |
| [fast-json-stringify](https://github.com/fastify/fast-json-stringify) | Sérialisation des réponses basée sur JSON Schema |
| [@fastify/ajv-compiler](https://github.com/fastify/ajv-compiler) | Compile les validateurs JSON Schema avec Ajv |
| [pino](https://github.com/pinojs/pino) | Journalisation structurée à faible surcharge |
| [light-my-request](https://github.com/fastify/light-my-request) | Injection de requêtes in-process pour les tests |
| [secure-json-parse](https://github.com/fastify/secure-json-parse) | Analyse JSON avec protection contre la pollution du prototype |
| [rfdc](https://github.com/davidmarkclements/rfdc) | Clone profond rapide utilisé pour copier en toute sécurité les entrées utilisateur |
| [process-warning](https://github.com/fastify/process-warning) | Émetteurs d'avertissements standardisés |

Fastify n'est pas un portage d'Express. Il possède son propre cycle de vie, son propre modèle de routes sans middleware, ainsi qu'une validation/sérialisation tenant compte des schémas. C'est pourquoi il surpasse régulièrement les frameworks génériques basés sur des middlewares en débit et en latence, tout en restant compatible avec de nombreux middlewares de style Express via `@fastify/express` ou `@fastify/middie`.

---

## Structure du projet

Le dépôt GitHub principal est un paquet unique. Les plugins officiels (`@fastify/cors`, `@fastify/jwt`, `@fastify/autoload`, `@fastify/postgres`, et bien d'autres) vivent dans leurs propres dépôts au sein de l'organisation Fastify.

Une vue simplifiée du dépôt central :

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

### Le modèle de structure du dépôt Fastify

Lors de la construction d'une application réelle, la structure recommandée par la communauté est une petite variante du modèle du dépôt central :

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

`@fastify/autoload` peut être utilisé pour enregistrer automatiquement chaque fichier dans `plugins/` et `routes/`, ce qui rend le code d'amorçage déclaratif.

---

## Comment cela fonctionne en interne

### 1. L'arbre d'instances et l'encapsulation

Le concept architectural le plus important de Fastify est l'**arbre d'instances**. L'appel de `fastify()` crée une instance racine. Chaque fois que vous appelez `fastify.register(plugin)` et que le plugin est une fonction classique, Fastify crée un **contexte enfant**. Ce contexte enfant hérite des décorateurs, des hooks, des routes et des schémas du parent, mais tout ce qui est ajouté à l'intérieur du plugin est limité à cet enfant et à ses descendants.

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

Envelopper un plugin avec `fastify-plugin` désactive l'encapsulation. Ce choix est volontairement explicite afin que les plugins partagés déclarent qu'ils modifient l'instance parente.

### 2. Orchestration du démarrage avec avvio

Fastify utilise `avvio` pour gérer le chargement des plugins. `avvio` fournit à Fastify les primitives `register`, `after`, `ready` et `close`, ainsi que la prise en charge du hook `onClose`.

La séquence de démarrage est strictement ordonnée pour les plugins asynchrones : lorsque vous enregistrez (`register`) un plugin qui retourne une Promise, Fastify attend sa résolution avant de charger le plugin suivant. Cela garantit que les décorateurs et les hooks sont disponibles avant l'enregistrement des routes. Le `app.ready()` final ne se résout qu'après le démarrage complet de l'arbre de plugins.

```js
const app = Fastify()

app.register(require('./plugins/database'))
app.register(require('./routes/users'))

app.listen({ port: 3000 })
```

`app.listen` appelle automatiquement `ready` en interne, donc dans la plupart des codes serveur, vous n'avez pas besoin de l'appeler manuellement.

### 3. Le cycle de vie d'une requête

Lorsqu'une requête HTTP atteint le serveur Node, Fastify :

1. Utilise `find-my-way` pour faire correspondre l'URL et la méthode à une route.
2. Crée un `FastifyRequest` et un `FastifyReply` liés au contexte de cette route.
3. Exécute les étapes du cycle de vie dans l'ordre.

Un flux simplifié :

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

En cas d'erreur, Fastify appelle les hooks `onError` ou le gestionnaire d'erreurs personnalisé défini avec `app.setErrorHandler`. Les erreurs levées à n'importe quelle étape sont interceptées centralement, converties en réponse d'erreur appropriée et journalisées avec l'identifiant de requête.

### 4. Validation et sérialisation des schémas

Fastify traite JSON Schema comme un citoyen de première classe. Une route peut déclarer des schémas pour :

- `params`
- `querystring`
- `body`
- `headers`
- `response`

Fastify compile les schémas de requête avec Ajv une seule fois au démarrage, en mettant en cache la fonction compilée dans le contexte de la route. Les schémas de réponse sont compilés par `fast-json-stringify` en une fonction de sérialisation personnalisée. Le résultat est une surcharge d'exécution presque nulle : Fastify n'inspecte pas les objets au moment de la requête ; il exécute du code précompilé.

Les valeurs par défaut utilisées par le compilateur Ajv de Fastify incluent `coerceTypes`, `useDefaults` et `removeAdditional`. Cela signifie, par exemple, que les entrées de type chaîne pour `{ type: 'number' }` sont converties, que les valeurs par défaut sont remplies et que les propriétés d'objet inconnues peuvent être supprimées automatiquement.

### 5. Journalisation avec Pino

Chaque instance Fastify dispose d'un journaliseur intégré basé sur Pino. Il est activé avec `{ logger: true }` ou une configuration Pino personnalisée. Fastify enrichit chaque ligne de journal avec un `reqId`, qui est propagé à l'en-tête de réponse et aux journaux enfants. L'architecture de journalisation est l'une des raisons pour lesquelles Fastify est considéré comme « à faible surcharge » : Pino sérialise les journaux en JSON avec un coût CPU minimal, et Fastify l'intègre directement dans le cycle de vie des requêtes.

### 6. Décorateurs et injection de dépendances

Les décorateurs étendent une instance Fastify avec des propriétés ou des méthodes personnalisées. Ils constituent la réponse légère de Fastify à l'injection de dépendances : le client de base de données, l'objet de configuration ou le registre de services est attaché à l'instance plutôt que d'être importé globalement. En raison de l'encapsulation, les décorateurs ajoutés par un plugin ne sont disponibles que dans le sous-arbre du plugin, sauf si `fastify-plugin` est utilisé.

---

## Guide de configuration

### Prérequis

- Node.js 20 ou plus récent (Fastify v5)
- npm, yarn, pnpm ou bun

### Créer un nouveau projet

```bash
mkdir fastify-demo
cd fastify-demo
npm init -y
npm install fastify
```

Installez éventuellement `pino-pretty` comme dépendance de développement pour des journaux locaux lisibles :

```bash
npm install --save-dev pino-pretty
```

### Serveur minimal

Créez `server.js` :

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

Exécutez-le :

```bash
node server.js
```

Puis visitez `http://localhost:3000/hello/Fastify`. La réponse est automatiquement sérialisée en JSON avec le type de contenu `application/json`.

### Amorçage de projet recommandé

Pour une application réelle, séparez les responsabilités « construire l'instance » et « démarrer le serveur » :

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

## Points clés du code

### Définir une route validée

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

Si le corps ne passe pas la validation, Fastify renvoie une erreur `400` dont la charge utile contient les messages de validation Ajv. Le gestionnaire de route n'est jamais appelé.

### Créer un plugin partagé avec `fastify-plugin`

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

`fastify-plugin` rend le décorateur de base de données disponible pour les plugins parents et frères. L'option `dependencies` fournit à Fastify un mécanisme déclaratif d'ordonnancement des plugins.

### Hooks du cycle de vie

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

Les hooks sont limités à l'instance où ils sont enregistrés. Un hook ajouté dans un plugin encapsulé n'affecte pas les routes en dehors de ce sous-arbre.

### Tester avec `app.inject`

Fastify utilise `light-my-request` en interne pour simuler des requêtes HTTP sans être lié à un port. Combiné avec le testeur intégré de Node :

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

`inject` prend en charge les mêmes options qu'une requête HTTP : `method`, `url`, `headers`, `payload`, `query` et `cookies`. Comme aucun socket réseau n'est ouvert, les tests sont rapides et déterministes.

### Utiliser TypeScript

Fastify fournit des définitions TypeScript et prend en charge les génériques sur les requêtes et les réponses :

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

## Écosystème

L'architecture de Fastify est conçue autour de petits plugins officiels composables. Les plus couramment utilisés sont :

| Plugin | Objectif |
|---|---|
| `@fastify/autoload` | Enregistre automatiquement les routes et plugins d'un répertoire |
| `@fastify/cors` | En-têtes CORS |
| `@fastify/jwt` | Authentification JWT |
| `@fastify/multipart` | Téléversements `multipart/form-data` |
| `@fastify/websocket` | Prise en charge de WebSocket |
| `@fastify/rate-limit` | Limitation de débit |
| `@fastify/static` | Service de fichiers statiques |
| `@fastify/swagger` | Génération d'interface OpenAPI/Swagger |
| `@fastify/postgres` | Aide à la connexion PostgreSQL |
| `@fastify/redis` | Aide à la connexion Redis |

Parce que Fastify dispose d'un modèle d'encapsulation, les plugins sont explicitement conçus soit pour modifier l'instance racine (`fastify-plugin`), soit pour rester isolés. C'est une différence délibérée par rapport au modèle de middleware global utilisé par Express.

---

## Comparaison avec les alternatives

### Express

Express est le framework Node.js le plus utilisé et repose sur une chaîne de middlewares linéaire. Il est non dogmatique et facile à prendre en main, mais il ne fournit ni validation de schémas, ni sérialisation des réponses, ni encapsulation. Chaque appel de middleware ajoute de la surcharge, et il n'y a ni journalisation intégrée, ni test par injection de requêtes. Le cycle de vie des requêtes de Fastify est intentionnellement structuré et précompilé, ce qui lui confère un débit nettement supérieur dans la plupart des benchmarks, tout en conservant la compatibilité avec les middlewares via `@fastify/middie`.

### Koa

Koa, issu de l'équipe Express, se concentre sur les middlewares asynchrones et un noyau minimal. Koa est léger et flexible, mais manque là encore de validation/sérialisation tenant compte des schémas, d'un modèle d'encapsulation des plugins et d'un journaliseur intégré. Fastify fournit ces fonctionnalités sans nécessiter un assemblage de bibliothèques tierces.

### NestJS

NestJS est un framework d'application complet avec injection de dépendances, modules, décorateurs et un vaste écosystème CLI. C'est un excellent choix pour les grandes bases de code d'entreprise avec de nombreuses conventions. Cependant, sa couche d'abstraction est plus lourde. Notamment, NestJS peut utiliser Fastify comme adaptateur HTTP sous-jacent, combinant l'expérience développeur de NestJS avec les performances de Fastify. Pour un projet purement axé sur les API, l'approche « schéma d'abord » intégrée de Fastify réduit souvent le boilerplate.

---

## Justification de l'architecture

L'architecture interne de Fastify peut être résumée par trois décisions de conception :

1. **Traitement « schéma d'abord ».** La validation et la sérialisation sont compilées une fois et mises en cache, évitant des inspections répétées à l'exécution.
2. **Encapsulation plutôt que variables globales.** L'état des plugins est isolé dans un arbre de contextes, empêchant tout couplage accidentel entre plugins.
3. **Un chemin rapide unique par requête.** Le routeur, les hooks et le gestionnaire sont organisés dans un cycle de vie linéaire, évitant les couches de middlewares imbriquées et les allocations d'objets inutiles.

Ces décisions maintiennent le noyau petit, rendent les performances prévisibles et offrent aux auteurs de plugins un moyen sûr d'étendre le framework.

---

## Références

- Site officiel : <https://fastify.dev>
- Dépôt GitHub : <https://github.com/fastify/fastify>
- Guide d'encapsulation : <https://fastify.dev/docs/latest/Reference/Encapsulation/>
- Documentation du cycle de vie : <https://fastify.dev/docs/latest/Reference/Lifecycle/>
- Validation et sérialisation : <https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/>
- Plugins officiels : <https://github.com/fastify>