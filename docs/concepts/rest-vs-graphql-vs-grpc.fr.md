---
title: "REST vs GraphQL vs gRPC : un cadre pour choisir la bonne architecture d'API"
description: "Guide orienté décision comparant REST, GraphQL et gRPC sur le transport, les contrats de données, les performances, la gestion de versions et les cas d'usage réels en production."
created: 2026-08-09
tags:
  - api-design
  - rest
  - graphql
  - grpc
  - architecture
status: draft
---

# REST vs GraphQL vs gRPC

REST, GraphQL et gRPC ne sont pas des outils interchangeables. Ils résolvent
différentes catégories de problèmes et se situent généralement dans
différentes parties d'un système moderne. REST est idéal pour les API web
publiques, simples et impressionnables en cache ; GraphQL est idéal pour les
applications pilotées par le client qui ont besoin de données flexibles et
composées ; et gRPC est idéal pour les microservices internes polyglottes
qui nécessitent une latence et une diffusion en continu faibles.

Ce guide vous donnent le détail pratique de chaque paradigme, du code réel,
des stratégies de gestion de versions, des caractéristiques de performance et
un cadre de décision.

## 1. Pourquoi ce choix est important

Les choix d'API sont des choix de contrats. Dès que du code est déployé des
deux côtés d'une frontière d'API, le contrat est partagé et souvent difficile à
modifier. Une mauvaise adéquation entre le paradigme et la charge de travail
devient visible dans :

- La surcharge des payloads et des allers-retours.
- La vélocité de développement lorsque les équipes client et serveur sont
  séparées.
- La complexité de débogage et de traçage.
- La douleur de gestion des versions lors des changements automatiques.
- Le coût de l'infrastructure et de la compatibilité des clients.

Le choix entre REST, GraphQL et gRPC a un effet durable sur ces mêmes
dimensions.

## 2. REST

### Ce que c'est

REST—tel que défini par la thèse de Roy Fielding—est un style
d'architecture qui représente l'information sous forme de **ressources** et
utilise les méthodes HTTP standard (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)
pour opérer sur elles.

- **Ressource** : `/users/42`, `/users/42/orders`
- **Sans état** : chaque requête transporte tout l'état pertinent
- **Interface uniforme** : verbes HTTP, URL, codes de statut
- **Quevable en cache** : exploite les en-têtes de cache HTTP
- **Représentation** : `application/json`, `application/xml`

Une requête typique :

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","email":"ada@example.com"}'
```

```bash
curl -X GET https://api.example.com/users/42
```

Et un petit point de terminaison REST Express :

```js
// server.js
const express = require('express');
const app = express();

app.use(express.json());

const users = new Map();

app.post('/users', (req, res) => {
  const { name, email } = req.body;
  const id = String(users.size + 1);
  users.set(id, { id, name, email });
  res.status(201).json({ id, name, email });
});

app.get('/users/:id', (req, res) => {
  const user = users.get(req.params.id);
  if (!user) return res.status(404).json({ error: 'not_found' });
  res.json(user);
});

app.listen(3000);
```

### Pourquoi c'est séduisant

- Sa sémantique sous-jacente est bien comprise par toutes les bibliothèques
  clientes.
- La mise en cache HTTP, les codes de statut et la négociation `Content-Type`
  sont intégrés.
- Écosystèmes ouverts, compatibilité ascendante et passerelles d'API faciles.
- Extrêmement facile à utiliser en production dès le départ.

### Ce qui peut concerner

- Une page peut nécessiter **plusieurs allers-retours** avant que le client ait la
  toutes les données.
- **Over-fetching** et **under-fetching** sont courants.
- Pas de schéma formel au-delà des définitions OpenAPI facultatives.
- La gestion de versions est souvent ajoutée aux URL ou aux en-têtes.
- Le modèle de ressources devient lourd lorsque des mutations complexes sont
  nécessaires et peut devenir compliqué.

## 3. GraphQL

### Ce que c'est

GraphQL est né chez Facebook en 2012 et été présenté en 2015. Au lieu de
ressources, le principe est de sélectionner des **champs** sur un graphe. Une
unique terminaison reçoit une requête et renvoie exactement ce qui a été
demandé, ni plus, ni moins.

- **Point de terminaison unique** (généralement `/graphql`)
- **Schéma fort** : types, champs, arguments, relations
- **Déclaratif** : le client exprime les champs exacts dont il a besoin
- **Les **abonnements** permettent les mises à jour en temps réel
- **L'introspection** fournit une documentation automatique

Une requête :

```graphql
query UserSummary($id: ID!) {
  user(id: $id) {
    name
    email
    orders {
      total
      status
    }
  }
}
```

Là où le client envoie des variables :

```json
{ "id": "42" }
```

Un serveur GraphQL minimal en Node/Express avec `graphql` et
`express-graphql` :

```js
const express = require('express');
const { graphqlHTTP } = require('express-graphql');
const { buildSchema } = require('graphql');

const schema = buildSchema(`
  type User {
    id: ID!
    name: String!
    email: String!
  }
  type Query {
    user(id: ID!): User
  }
`);

const users = {
  42: { id: '42', name: 'Ada', email: 'ada@example.com' }
};

const root = {
  user: ({ id }) => users[id] || null
};

const app = express();
app.use('/graphql', graphqlHTTP({
  schema,
  rootValue: root,
  graphiql: true
}));

app.listen(4000);
```

### Ce que ça résout

- **Pas d'over-fetching** car le client contrôle la forme de la réponse.
- **Pas d'under-fetching** : un seul aller-retour renvoie des ressources
  imbriquées.
- Permet un échange de données incroyablement flexible pour les interfaces
  utilisateur dynamiques.
- Un schéma fort et auto-descriptif facilite le prototypage et la génération
  de code.

### Ce que ça ajoute

- **Complexité serveur** : les résolveurs doivent encore gérer les requêtes `N+1`.
- **Mise en cache plus compliquée** : une mise en cache individuelle des `GET`
  est moins naturelle.
- **Surface de sécurité** : des requêtes malveillantes, profondément imbriquées et
  coûteuses.
- **Plus de logique d'exécution** : pagination, limites de complexité et analyse
  de coût.
- **Pas de sémantique de statut HTTP automatique stable**.

## 4. gRPC

### Ce que c'est

gRPC est le framework RPC de Google (2016). Au lieu de ressources ou de langages
de requête, il définit des **procédures distantes** dans des fichiers `.proto`
et envoie des **Protocol Buffers** sur HTTP/2.

- **Contrat en premier** : les fichiers `.proto` déclarent des services et
  messages
- **Payload binaire** avec Protocol Buffers.
- **HTTP/2** : multiplexage, contrôle de flux, compression des en-têtes
- **Quatre modes d'exécution** : unary, streaming serveur, streaming client,
  streaming bidirectionnel
- **Génération de code** pour plus de 12 langages

Déclaration de service :

```proto
syntax = "proto3";

package user.v1;

service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (stream User);
}

message GetUserRequest {
  string id = 1;
}

message User {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

Compilez-le avec votre plugin de langage, puis appelez-le comme une fonction
live. Un client Go :

```go
package main

import (
    "context"
    "log"
    "google.golang.org/grpc"
    userv1 "example.com/gen/user/v1"
)

func main() {
    conn, err := grpc.Dial("localhost:50051", grpc.WithInsecure())
    if err != nil { log.Fatal(err) }
    defer conn.Close()

    client := userv1.NewUserServiceClient(conn)
    resp, err := client.GetUser(context.Background(),
        &userv1.GetUserRequest{Id: "42"})
    if err != nil { log.Fatal(err) }

    log.Printf("user: %s", resp.GetName())
}
```

Un serveur avec une réponse en streaming n'est que quelques lignes de plus dans
la même génération de stubs.

Pourquoi c'est populaire

- Excellent pour les communications inter-services et les clients mobiles
- **Rapide** : protobuf est compact et HTTP/2 multiplex les flux
- Le **streaming** est de première classe
- Un contrat typé sévère et versionnable, capable de générer un temps régulier
  de publications

Quand c'est pénible

- **La prise en charge navigateur est faible** ; gRPC-Web reste une application.
- Le **débogage est plus difficile** car les payloads sont binaires.
- **Pas de sémantique directe de ressource/cache** ; vous perdez la mise en cache
  HTTP.
- **HTTP/2 est obligatoire** pour utiliser les fonctionnalités de transport.
- La courbe d'apprentissage et l'outillage sont plus lourds.

## 5. Côte à côte

| Dimension | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| **Modèle mental** | Ressources | Graphe de champs | Procédures distantes |
| **Contrat** | Optionnel (OpenAPI) | Requis, schéma typé | Requis, schéma `.proto` |
| **Payload** | JSON/XML, lisible | Similaire à JSON, façonné par le serveur | Protocol Buffers binaire |
| **Transport** | HTTP/1.1, souvent HTTP/2 | HTTP/1.1, HTTP/2 | HTTP/2 (obligatoire) |
| **Méthodes du protocole** | GET, POST, PUT, PATCH, DELETE | Requêtes, mutations, abonnements | Unary, streaming client/serveur/duplex |
| **Modèle de point de terminaison** | De nombreuses URL, une par ressource | Point de terminaison unique | De nombreux noms qualifiés de méthodes |
| **Mise en cache** | Niveau HTTP, compatible CDN | Plus complexe (coûts internes, requêtes persistées) | Pas standard ; il faut construire une couche |
| **Streaming** | Nécessite SSE/WS | Abonnements | Première classe |
| **Environnement d'essai** | Navigateur web | Navigateur (GraphiQL) | Outils gRPC uniquement |
| **Gestion de versions** | Optionnel/néant, nouvelles ressources | Schéma évolutif via dépréciation | Modifier proto avec contrôles de compatibilité |
| **Idéal pour** | API web publiques et REST | Applications UI orientées client, BFFs | Traitements inter-services avec streaming |

## 6. Les performances en pratique

Les comparaisons de performance réellement utiles ne sont que locales. Elles
dépendent des paramètres suivants la charge de travail, du matériel, de la taille
des messages, des langages de programmation et des délais côté client et côté
serveur.

Néanmoins, il existe des constantes observées :

- **gRPC est généralement plus rapide en cas de fort trafic** : l'encodage
  protobuf est plus compact que JSON, HTTP/2 évite les blocages en tête de ligne
  et la génération de code évite la surcharge d'interprétation.
- **GraphQL économise les données réseau** en ne retournant que les champs demandés.
  Bon cas : il peut réduire fortement les octets pour les mobiles.
  Mauvais cas : il ajoute un analyseur spécial, une analyse des coûts et la
  complexité d'un data-loader persistant.
- **REST peut être le meilleur choix au bord du réseau local** pour une
  utilisation JSON/cache/CDN, mais souffre de plusieurs allers-retours et de
  payloads plus importants pour le frontend.
- **Le point d'équilibre** change en fonction de chaque taille de requête, la
  stratégie de pagination, la présence d'HTTP/2 et la réutilisation des connexions.

Si vous avez besoin d'une estimation numérique pour un système particulier,
benchmarkez votre propre service. Une expérience simple est souvent assez utile :
exposez le même point de terminaison en REST JSON et en gRPC sur le même cluster :

1. Envoyez des milliers de requêtes identiques avec le même payload.
2. Mesurez la latence aux 50e et 99e centiles et le débit total.
3. Utilisez à la fois un document JSON robuste (10–100 Ko) et un plus petit.

Cela produira des données plus pertinentes qu'un tableau générique de blog.

## 7. Stratégies de gestion de versions

### REST

REST ne spécifie pas de mécanisme de gestion de versions. Les modèles courants
sont :

- Versionnement par URL : `/v1/users/42`, `/v2/users/42`
- Versionnement par en-tête d'en-tête : `Accept: application/json;version=2`
- Croissance de ressources : ne pas casser, seulement ajouter de nouveaux champs

La meilleure pratique pour une API REST publique est de maintenir une
rétrocompatibilité, ajouter des champs de façon incrémentale et ne versionner que pour
les ruptures de charge.

### GraphQL

GraphQL évite délibérément les numéros de version sur la terminaison. Le schéma
lui-même est le contrat. L'approche officielle est **un schéma évolutif** :

- Ajouter des champs et de nouveaux types de manière incrémentale
- Remplacer les versions de champ par `@deprecated` sur le schéma :

  ```graphql
  type User {
    name: String
    legacyName: String @deprecated(reason: "Use name")
  }
  ```

- Les anciens clients continuent de fonctionner jusqu'à ce que les champs obsolètes ne
  soient retirés dans une version majeure.

Cette approche bien quand vous contrôlez les clients. Les API GraphQL publiques
utilisées par des fournisseurs externes restent très restrictives : toute modification
de la réponse doit respecter l'examen de l'ensemble de l'écosystème.

### gRPC

La gestion de versions gRPC est intégrée dans l'espace de noms du package proto :

```proto
// old service definition
package shelf.v1;

message GetBookRequest {
  string id = 1;
}
```

```proto
// evolved schema on the same package
message GetBookRequest {
  string id = 1;
  string locale = 2; // additive
}
```

Règles pour manipuler les protos en toute sécurité :

- Ne jamais
- Ne jamais
- Ne jamais modifier un champ de type.
- Ajouter de nouvelles versions de service comme nouveaux packages : `shelf.v1`,
  `shelf.v2`.

Une stratégie gRPC propre consiste à importer les anciens protos dans un nouveau
package et à construire une couche qui route les requêtes :

```proto
service ShelfService {
  rpc GetBook (shelf.v1.GetBookRequest) returns (shelf.>
  rpc GetBookV2 (shelf.v2.GetBookRequest) returns (shelf.v2.Book);
}
```

gRPC gère aussi `protolock` ou `buf breaking` pour tester les changements dans
le CI.

## 8. Compromis et critères de décision

Le choix dépend de vos **clients**, de votre **réseau**, de votre **équipe**,
de vos **possibilités de cache** et des besoins de **streaming**.

### Choisissez REST quand …

- L'API est publique, utilisée par des clients tiers ou indirects.
- Vous voulez un large support de cache et de couverture CDN.
- La simplicité et un outillage homogène importent plus que la dernière
  microseconde de latence.
- Vos ressources sont orientées domaine et proches du CRUD.
- Vous construisez un écosystème d'API, pas simplement une application utilisateur.

### Choisissez GraphQL quand …

- Les clients sont des interfaces interactives (web/mobile) avec des besoins
  d'évolutions variables.
- Vos clients React/Apollo dépendent déjà de `useQuery` avec des granularités
  données.
- Vous avez besoin d'agréger de nombreux services dorsaux en un seul contrat.
- Vous avez besoin de sous-abonnements temps réel et de sélection de champs
  pilotée par l'interface.
- Vous avez une équipe suffisamment réduite pour gérer les lenteurs de cache, le
  chargement et la sécurité.

### Choisissez gRPC quand …

- Les services communiquent presque uniquement entre backends et infrastructure.
- Vous avez besoin de haut débit, de payloads plus petits ou d'une diffusion en continu.
- Vous avez des clients backends polyglottes et vous utilisez déjà Protocol Buffers.
- Vous souhaitez une génération de contrat de première classe avec des code stubs
  automatiques.
- Le support navigateur ne bloquera pas (utilisez une passerelle API cloud ou un
  wrapper gRPC-Web).

### Les modèles hybrides

Les domaines ne sont pas mutuellement contractés. Une architecture moderne
utilise souvent :

```text
[ Mobile / SPA ]
      |
      |  GraphQL
      v
[ Library of GraphQL (BFF) ]
      |
      | gRPC (binary, streaming)
      v
[ microservices: orders, users, catalog ]
```

Dans le modèle :

- Le client externe voit une API GraphQL piétonne.
- Le serveur GraphQL charge les données via gRPC depuis la couche microservices.
- Les équipes de services internes itères plus vite sur `.proto` sans avoir à repenser
  GraphQL.

Une autre configuration courante est d'avoir REST devant des backends classiques,
gRPC entre les applications serveurs, et GraphQL seulement à la couche BFF orientée
client.

## 9. Bonnes pratiques

**Pour toute API que vous livrez :**

- Écrivez d'abord le type de client : est-ce un navigateur, une application mobile,
  un service backend ou un tiers ?
- Soyez explicites sur la pagination. Pour REST, utilisez un curseur ou un jeton de
  page ; pour GraphQL, une connexion de style Relay ; pour gRPC, incluez un
  `next_page_token` dans votre proto.
- Utilisez des limites de débit et de complexité. Pour GraphQL, limitez la profondeur
  de requête et le coût calculé ; pour REST, utilisez les en-têtes standard de taux de
  requête HTTP.
- Fournissez un suivi et une propagation du contexte distribué : en-têtes HTTP via headers
  (`traceparent`, `baggage`) ou métadonnées gRPC.
- Utilisez des codes d'erreur déterministes, pas seulement des textes. Par exemple :
  ```json
  {
    "error": {
      "code": "USER_NOT_FOUND",
      "message": "User 42 does not exist."
    }
  }
  ```
- Documentez le contrat avant d'ajouter des champs. Pour REST, OpenAPI ; pour GraphQL,
  le schéma dans le dépôt ; pour gRPC, les commentaires de documentation dans `.proto`.
- Ajoutez des vérifications CI pour savoir si un changement est cassant. Pour gRPC,
  utilisez `buf breaking` ; pour OpenAPI, utilisez `openapi-diff` ; pour GraphQL,
  testez un diff personnalisé de schéma ou un snapshot d'introspection centralisé.

**Pour REST**

- Utilisez les codes de statut HTTP appropriés : `200`, `201`, `204`, `304`, `400`,
  `401`, `404`, `409`, `429`, `500`.
- Utilisez délibérément la mise en cache. Définissez `Cache-Control`, `ETag`
-  et `Last-Modified` pour les réponses GET.
- Ajoutez un marqueur de version en cas de rupture (URL ou en-tête Accept).
- Ne transformez pas des actions RPC arbitraires comme `/user/activate` en un
  `/users/:id` avec un `PATCH` sur le champ `status`.

**Pour GraphQL**

- Utilisez les requêtes persistées (APQ) pour éviter d'envoyer de grandes
  requêtes répétées sur le réseau.
- Mettez en place une validation des coûts : profondeur maximale des requêtes,
  complexité maximale, etc.
- Utilisez un DataLoader pour éviter le problème `N+`.
- Ne prétendez pas que GraphQL remplace les règles de validation côté serveur ;
  continuez à écrire la logique métier sur le serveur.

**Pour gRPC**

- Fixez d'abord le version du package proto dans les nouveaux services et
  vérifiez la compatibilité des protobufs dans le CI.
- Utilisez le plus simple possible : le streaming serveur pour les grandes listes,
  plutôt que des messages unaires géants.
- Respectez les deadlines et l'annulation des contextes dans chaque handler RPC.
- Pour les clients, utilisez `connect-go` ou la passerelle gRPC si vous voulez
  également un endpoint REST compatible navigateur qui gère les identifiants.

## 10. Résumé

- **REST** offre une large compatibilité, une mise en cache HTTP et un écosystème
  très mature.
- **GraphQL** offre une forme définie par le client, une introspection fortement typée
  et un chargement de données efficace pour les interfaces utilisateur.
- **gRPC** offre des performances internes sans compromis, une compacité binaire et
  un streaming complet avec un contrat strict.

Les trois restent des choix de premier plan pour différentes parties d'un système
de production. Votre meilleure décision n'est pas une question de popularité—elle
doit reposer sur vos clients, votre budget réseau, la flexibilité contractuelle dont
vous avez besoin et le coût opérationnel de chaque protocole sur votre plateforme.

Utilisez généreusement le modèle hybride : un BFF GraphQL pour les interfaces
interactifs, REST pour les API publiques de développeurs, et gRPC pour la trame
interne des microservices—pour obtenir le meilleur des trois mondes.