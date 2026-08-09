---
title: "REST vs GraphQL vs gRPC: Ein Rahmenwerk für die Auswahl der richtigen API-Architektur"
description: "Entscheidungsorientierter Leitfaden, der REST, GraphQL und gRPC hinsichtlich Transport, Datenverträgen, Leistung, Versionierung und realen Produktionsanwendungsfällen vergleicht."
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

REST, GraphQL und gRPC sind keine austauschbaren Werkzeuge. Sie lösen unterschiedliche Problemklassen und sind typischerweise in verschiedenen Bereichen moderner Systeme zu finden. REST ist ideal für einfache, cachebare, öffentliche Web-APIs; GraphQL ist ideal für clientgesteuerte Anwendungen, die flexible, zusammengesetzte Daten benötigen; und gRPC ist ideal für interne, polyglotte Microservices, die geringe Latenz und Streaming erfordern.

Diese Anleitung bietet Ihnen die praktischen Details jedes Paradigmas, echten Code, Versionierungsstrategien, Leistungsmerkmale und einen Entscheidungsrahmen.

## 1. Warum die Wahl wichtig ist

API-Entscheidungen sind Vertragsentscheidungen. Sobald Code auf beiden Seiten einer API-Grenze bereitgestellt ist, wird der Vertrag geteilt und ist oft nur schwer zu ändern. Eine schlechte Übereinstimmung zwischen Paradigma und Arbeitslast wird sichtbar in:

- Payload- und Roundtrip-Overhead.
- Entwicklungsgeschwindigkeit, wenn Client- und Serverteams getrennt sind.
- Komplexität bei Debugging und Tracing.
- Versionsschmerz bei Breaking Changes.
- Kosten für Infrastruktur und Client-Kompatibilität.

Die Wahl zwischen REST, GraphQL und gRPC hat eine nachhaltige Wirkung auf genau diese Dimensionen.

## 2. REST

### Was es ist

REST – wie in Roy Fieldings Dissertation definiert – ist ein Architekturstil, der Informationen als **Ressourcen** repräsentiert und standardmäßige HTTP-Methoden (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) verwendet, um auf sie zuzugreifen.

- **Ressource**: `/users/42`, `/users/42/orders`
- **Zustandslos**: jede Anfrage trägt den gesamten relevanten Zustand
- **Einheitliche Schnittstelle**: HTTP-Verben, URLs, Statuscodes
- **Cachebar**: nutzt HTTP-Cache-Header
- **Repräsentation**: `application/json`, `application/xml`

Eine typische Anfrage:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","email":"ada@example.com"}'
```

```bash
curl -X GET https://api.example.com/users/42
```

Und ein kleiner Express-REST-Endpunkt:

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

### Warum es überzeugt

- Seine Semantik ist von jeder Client-Bibliothek gut verstanden.
- HTTP-Caching, Statuscodes und `Content-Type`-Verhandlung sind integriert.
- Rückwärtskompatible offene Ökosysteme und API-Gateways.
- Extrem einfach einzusteigen.

### Wo es wehtut

- Eine Seite benötigt möglicherweise **mehrere Roundtrips**, bevor der Client alle Daten hat.
- **Over-Fetching** und **Under-Fetching** sind häufig.
- Kein formales Schema über optionale OpenAPI-Definitionen hinaus.
- Versionierung wird oft an URLs oder Header angehängt.
- Das Ressourcenmodell erfordert komplexe Mutationen und wird oft unhandlich.

## 3. GraphQL

### Was es ist

GraphQL stammt von Facebook aus dem Jahr 2012 und wurde 2015 veröffentlicht. Statt Ressourcen sind **Felder** in einem Graph die zentrale Idee. Ein einzelner Endpunkt empfängt eine Abfrage und gibt genau das zurück, was gefragt wurde – nicht mehr und nicht weniger.

- **Einzelner Endpunkt** (typischerweise `/graphql`)
- **Starkes Schema**: Typen, Felder, Argumente, Beziehungen
- **Deklarativ**: Der Client drückt genau aus, welche Felder benötigt werden
- **Subscriptions** ermöglichen Echtzeit-Pushs
- **Introspection** liefert automatische Dokumentation

Eine Abfrage:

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

Wobei ein Client Variablen sendet:

```json
{ "id": "42" }
```

Ein minimaler Node/Express-GraphQL-Server mit `graphql` und `express-graphql`:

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

### Was es löst

- **Kein Over-Fetching**, da der Client die Form der Antwort kontrolliert.
- **Kein Under-Fetching** – ein einzelner Roundtrip liefert verschachtelte Ressourcen.
- Ermöglicht eine unglaubliche Fetch-Geometrie, die zu dynamischen UIs passt.
- Ein starkes, selbstbeschreibendes Schema dient als Grundlage für Protos und Codegenerierung.

### Was es hinzufügt

- **Serverkomplexität**: Resolver müssen sich weiterhin um `N+1`-Abfragen kümmern.
- **Nur mit mehr Aufwand cachebar**: einzelnes `GET`-Caching ist weniger natürlich.
- **Angriffsfläche**: bösartige, tief verschachtelte und teure Abfragen.
- **Mehr Laufzeitlogik**: Paginierung, Komplexitätsgrenzen und Kostenanalyse.
- **Keine stabilen automatischen HTTP-Status-Semantiken**.

## 4. gRPC

### Was es ist

gRPC ist Googles RPC-Framework (2016). Statt Ressourcen oder Abfragesprachen definiert es **Remote Procedures** in `.proto`-Dateien und sendet **Protocol Buffers** über HTTP/2.

- **Contract first**: `.proto`-Dateien deklarieren Services und Nachrichten
- **Binärer Payload** mit Protocol Buffers
- **HTTP/2**: Multiplexing, Flusskontrolle, Header-Komprimierung
- **Vier Ausführungsmodi**: Unary, Server-Streaming, Client-Streaming, bidirektionales Streaming
- **Codegenerierung** für 12+ Sprachen

Servicedefinition:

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

Kompilieren Sie es mit Ihrem Sprach-Plugin und rufen Sie es dann wie eine lokale Funktion auf. Ein Go-Client:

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

Ein Server mit einer Streaming-Antwort ist in derselben Stub-Generierung nur ein paar Zeilen mehr.

### Warum es beliebt ist

- Ausgezeichnet für Inter-Service- und Mobile-Clients.
- **Schnell**: Protobuf ist klein und HTTP/2 multiplexiert.
- **Streaming** ist erstklassig.
- Ein strenger, versionierbarer, typisierter Vertrag generiert konsistenten Code in vielen Sprachen.

### Wann es schmerzhaft ist

- **Die Browser-Unterstützung ist schwach**; gRPC-Web bleibt eine Anwendungsschicht-Lösung.
- **Debugging ist schwieriger**, weil die Payloads binär sind.
- **Keine direkten Ressourcen-/Caching-Semantiken**; Sie verlieren HTTP-Caching.
- **HTTP/2 erforderlich**, um transportbezogene Funktionen zu nutzen.
- Es hat eine steilere Lernkurve und eine komplexere Toolchain.

## 5. Seite an Seite

| Dimension | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| **Denkmodell** | Ressourcen | Graph von Feldern | Remote Procedures |
| **Vertrag** | Optional (OpenAPI) | Erforderlich, typisiertes Schema | Erforderliches `.proto`-Schema |
| **Payload** | JSON/XML, menschenlesbar | JSON-ähnlich, vom Server geformt | binäre Protocol Buffers |
| **Transport** | HTTP/1.1, oft HTTP/2 | HTTP/1.1, HTTP/2 | HTTP/2 (obligatorisch) |
| **Protokollmethoden** | GET, POST, PUT, PATCH, DELETE | Queries, Mutationen, Subscriptions | Unary, Client/Server/Duplex-Stream |
| **Endpunktmodell** | Viele URLs, eine pro Ressource | Einzelner Endpunkt | Viele voll qualifizierte Methodennamen |
| **Caching** | HTTP-Ebene, CDN-freundlich | Komplexer (Client-Interna, persistierte Abfragen) | Nicht standardisiert; muss auf einer Ebene aufgebaut werden |
| **Streaming** | Benötigt SSE/WS | Subscriptions | Erstklassig |
| **Playground** | Webbrowser | Browser (GraphiQL) | Nur gRPC-Werkzeuge |
| **Versionierung** | Optional/keine, Ressourcen hinzufügen | Schema durch Deprecation weiterentwickeln | Proto mit Kompatibilitätsprüfungen ändern |
| **Am besten geeignet für** | Öffentliche Web- und REST-APIs | Clientgetriebene UI-Entwicklungen, BFFs | Inter-Service-Workloads mit Streaming |

## 6. Leistung in der Praxis

Wirklich nützliche Leistungsvergleiche sind nur lokal aussagekräftig. Sie hängen von der Arbeitslast, der Hardware, der Nachrichtengröße, den verwendeten Programmiersprachen sowie den Client- und serverseitigen Timeouts ab.

Dennoch gibt es weithin beobachtete Prinzipien:

- **gRPC ist bei hohem Datenverkehr in der Regel schneller**: Protobuf-Encoding ist kleiner als JSON, HTTP/2 vermeidet Head-of-Line-Blocking, und Codegenerierung vermeidet Parsing-Overhead.
- **GraphQL spart Netzwerk-Payloads**, indem nur die Felder einer Anfrage zurückgegeben werden. Guter Fall: Es kann mobile Payload-Bytes drastisch reduzieren. Schlechter Fall: Es fügt einen speziellen Parser, Kostenanalyse und ständige Data-Loader-Komplexität hinzu.
- **REST kann am lokalen Netzwerkrand am besten sein** für ein JSON-Cache/CDN-Muster, zahlt aber für Frontends den Preis mehrerer Roundtrips und größerer Payloads.
- **Der Break-even-Punkt** ändert sich mit jeder Anfragegröße, der Paginierungsstrategie, dem Vorhandensein von HTTP/2 und der Wiederverwendung von Verbindungen.

Wenn Sie eine numerische Schätzung für ein bestimmtes System benötigen, messen Sie Ihren eigenen Service. Ein einfaches Experiment ist ausreichend aussagekräftig: Setzen Sie denselben Endpunkt als REST JSON und gRPC im selben Cluster um:

1. Senden Sie tausende wiederholter Anfragen mit derselben Payload.
2. Messen Sie die Latenz des 50./99. Perzentils und den Gesamtdurchsatz.
3. Verwenden Sie sowohl ein großes JSON-Dokument (10–100 KB) als auch ein kleineres.

Das liefert relevantere Daten als eine generische Blog-Post-Tabelle.

## 7. Versionierungsstrategien

### REST

REST spezifiziert keinen Versionierungsmechanismus. Übliche Muster:

- URL-Versionierung: `/v1/users/42`, `/v2/users/42`
- Accept-Header-Versionierung: `Accept: application/json;version=2`
- Ressourcenwachstum: nicht brechen, nur neue Felder hinzufügen

Bei öffentlichen REST-APIs ist es Best Practice, alles abwärtskompatibel zu halten, neue Felder additiv hinzuzufügen und nur bei Breaking Changes zu versionieren.

### GraphQL

GraphQL verzichtet bewusst auf Versionsnummern am Endpunkt. Das Schema selbst ist der Vertrag. Der offizielle Ansatz ist das **evolvierbare Schema**:

- Additiv Felder und neue Typen hinzufügen
- Ersetzen Sie `Feld`-Versionen durch `@deprecated` im Schema:
  ```graphql
  type User {
    name: String
    legacyName: String @deprecated(reason: "Use name")
  }
  ```
- Alte Clients funktionieren weiter, bis veraltete Felder in einem Major Release entfernt werden.

Dieser Ansatz funktioniert, wenn Sie die Clients kontrollieren. Öffentliche GraphQL-APIs, die an externe Anbieter ausgeliefert werden, können dennoch sehr restriktiv sein: Jede Antwortänderung muss die Überprüfung durch das gesamte Ökosystem bestehen.

### gRPC

gRPC-Versionierung ist in den Proto-Paket-Namespace eingebaut:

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

Regeln für sichere Protocol Buffers:

- Entfernen Sie niemals ein Feld.
- Verwenden Sie niemals eine Feldnummer erneut.
- Ändern Sie niemals einen Feldtyp.
- Fügen Sie neue Serviceversionen als neue Paketnamen hinzu: `shelf.v1`, `shelf.v2`.

Eine saubere gRPC-Strategie besteht darin, die alten Protos in ein neues Paket zu importieren und `UnknownFields`? für einen Endpunkt zum Routing vorzusehen:

```proto
service ShelfService {
  rpc GetBook (shelf.v1.GetBookRequest) returns (shelf.v1.Book);
  rpc GetBookV2 (shelf.v2.GetBookRequest) returns (shelf.v2.Book);
}
```

gRPC unterstützt außerdem `protolock` oder `buf breaking`, um in der CI einen Änderungstest durchzuführen.

## 8. Abwägungen und Entscheidungskriterien

Die Wahl hängt von Ihren Anforderungen an **Client**, **Wire**, **Team**, **Cache** und **Streaming** ab.

### Wählen Sie REST, wenn ...

- Die API öffentlich ist oder fremde Clients sie konsumieren werden.
- Sie eine breite Cache-Fähigkeit und CDN-Abdeckung wünschen.
- Einfachheit und einheitliches Tooling wichtiger sind als Latenz im Mikrosekundenbereich.
- Die Ressourcen domänenbezogen und CRUD-artig sind.
- Sie ein API-Ökosystem aufbauen statt nur eines UI/Portals.

### Wählen Sie GraphQL, wenn ...

- Die Clients interaktive UIs (Web/Mobil) mit variablen Datenanforderungen sind.
- Ihre React/Apollo-Clients bereits auf `useQuery` mit granularen Daten angewiesen sind.
- Sie Aggregation vieler Backend-Dienste in einem einzigen Vertrag benötigen.
- Sie Echtzeit-Subscriptions und UI-gesteuerte Feldauswahl benötigen.
- Sie ein ausreichend kleines Team haben, um Caching, Laden und Sicherheit zu bewältigen.

### Wählen Sie gRPC, wenn ...

- Dienste fast ausschließlich zwischen Backend/Infrastruktur kommunizieren.
- Sie hohen Durchsatz, geringere Payload-Größe oder Streaming benötigen.
- Sie polyglotte Backend-Clients haben und bereits Protocol Buffers verwenden.
- Sie eine erstklassige Vertragsgenerierung mit automatischen Code-Stubs wünschen.
- Browser-Support kein Hindernis ist (nutzen Sie Cloud-API-Gateway oder gRPC-Web-Wrapper).

### Hybrid-Fälle

Die Welten sind nicht getrennt. Eine moderne Architektur nutzt oft:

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

Bei diesem Muster:

- Der externe Client sieht eine stabile GraphQL-API.
- Der GraphQL-Server lädt Daten mit gRPC aus der Microservice-Ebene.
- Interne Serviceteams können schneller an `.proto` iterieren, ohne ein GraphQL-Redesign zu erzwingen.

Ein weiteres verbreitetes Muster ist REST vor klassischen Legacy-Treibern, gRPC zwischen Serveranwendungen und GraphQL nur auf der „clientzugewandten BFF“-Schicht.

## 9. Best Practices

**Für jede API, die Sie ausliefern:**

- Halten Sie zuerst den *Client-Typ* fest: Ist es ein Browser, eine Mobile-App, ein Backend-Dienst oder ein Dritter?
- Seien Sie bei der Paginierung explizit. Für REST verwenden Sie einen Cursor oder ein Seiten-Token; für GraphQL eine Relay-artige Verbindung; für gRPC nehmen Sie einen `next_page_token` in Ihr Proto auf.
- Setzen Sie Rate- und Komplexitätslimits durch. Für GraphQL begrenzen Sie Abfragetiefe und berechnete Kosten; für REST verwenden Sie standardmäßige HTTP-Rate-Header.
- Bieten Sie Tracing und verteilte Kontextpropagation: HTTP-Header (`traceparent`, `baggage`) oder gRPC-Metadaten.
- Verwenden Sie deterministische Fehlercodes, nicht nur Textstücke. Beispiel:
  ```json
  {
    "error": {
      "code": "USER_NOT_FOUND",
      "message": "User 42 does not exist."
    }
  }
  ```
- Dokumentieren Sie den Vertrag, bevor Sie Felder hinzufügen. Für REST: OpenAPI; für GraphQL: Schema im Repo; für gRPC: Dokumentationskommentare in `.proto`
- Fügen Sie CI-Prüfungen hinzu, die klarstellen, ob eine Änderung brechend ist. Für gRPC verwenden Sie `buf breaking`; für OpenAPI „openapi-diff“; für GraphQL einen benutzerdefinierten Schema-Diff oder eine zentrale Introspection-Snapshot.

**Für REST**

- Verwenden Sie passende HTTP-Statuscodes: `200`, `201`, `204`, `304`, `400`, `401`, `404`, `409`, `429`, `500`.
- Nutzen Sie Caching bewusst. Setzen Sie `Cache-Control`, `ETag` und `Last-Modified` bei GET-Antworten.
- Fügen Sie bei Breaking Changes einen Versionsmarker hinzu (URL oder Accept-Header).
- Quetschen Sie keine beliebigen RPC-Aktionen wie `/user/activate` in ein flaches `/users/:id` – patchen Sie stattdessen `status`.

**Für GraphQL**

- Verwenden Sie persistierte Abfragen (APQ), um wiederholte große Abfragen über das Netzwerk zu vermeiden.
- Implementieren Sie eine Anfrage-Kostenanalyse: nicht `@client`-Benutzereingaben ablehnen, sondern maximale Abfragetiefe/-komplexität festlegen.
- Verwenden Sie einen DataLoader, um das `N+1`-Problem zu vermeiden.
- Tun Sie nicht so, als wäre GraphQL ein Ersatz für serverautoritative Abfragen; schreiben Sie Geschäftslogik weiterhin auf dem Server.

**Für gRPC**

- Legen Sie das Wire-Format in neuen Diensten auf eine Paketversion fest und prüfen Sie die Proto-Kompatibilität in der CI.
- Verwenden Sie für große Listen Server-Streaming statt unärer Riesenmeldungen.
- Respektieren Sie Deadlines und Kontextabbruch in jedem RPC-Handler.
- Für Clients verwenden Sie `connect-go` oder das gRPC-Gateway, wenn Sie zusätzlich einen REST-Endpunkt möchten, der die Anmeldedaten des Browsers berücksichtigt.

## 10. Zusammenfassung

- **REST** bietet breite Kompatibilität, HTTP-Caching und ein ausgereiftes Ökosystem.
- **GraphQL** bietet eine clientdefinierte Form, starke typisierte Introspection und effizientes Datenabrufen für UIs.
- **gRPC** bietet kompromisslose interne Leistung, binäre Kompaktheit und vollständiges Streaming mit einem strengen Vertrag.

Alle drei bleiben erstklassige Optionen für verschiedene Teile eines Produktionssystems. Ihre beste Entscheidung ist kein Beliebtheitswettbewerb – sie sollte darauf basieren, wer Ihre Clients sind, welches Wire-Budget Sie haben, welche vertragliche Flexibilität Sie benötigen und welche betrieblichen Kosten jedes Protokoll auf Ihrer Plattform verursacht.

Nutzen Sie das Hybridmuster großzügig: ein GraphQL-BFF für interaktive UIs, REST für öffentliche Entwicklerschnittstellen und gRPC für das interne Microservices-Geflecht, um das Beste aus allen drei Welten zu erhalten.