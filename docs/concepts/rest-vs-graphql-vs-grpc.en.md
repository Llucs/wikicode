---
title: "REST vs GraphQL vs gRPC: A Framework for Choosing the Right API Architecture"
description: "Decision-oriented guide comparing REST, GraphQL, and gRPC across transport, data contracts, performance, versioning, and real-world production use cases."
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

REST, GraphQL, and gRPC are not interchangeable tools. They solve different
classes of problems and tend to live in different parts of a modern system.
REST is ideal for simple, cacheable, public web APIs; GraphQL is ideal for
client-driven applications that need flexible, composed data; and gRPC is
ideal for internal, polyglot microservices that need low latency and
streaming.

This guide gives you the working details of each paradigm, real code,
versioning strategies, performance characteristics, and a decision framework.

## 1. Why the Choice Matters

API choices are contract choices. Once code is deployed on both sides of an
API boundary, the contract is shared and often hard to change. A bad match
between paradigm and workload becomes visible in:

- Payload and round-trip overhead.
- Development velocity when client and server teams are separate.
- Debugging and tracing complexity.
- Versioning pain on breaking changes.
- Cost of infrastructure and client compatibility.

The choice between REST, GraphQL, and gRPC has a lasting effect on those are
same dimensions.

## 2. REST

### What it is

REST–as defined by Roy Fielding's dissertation—is architecture style that
represents information as **resources** and uses standard HTTP methods
(`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) to operate on them.

- **Resource**: `/users/42`, `/users/42/orders`
- **Stateless**: every request carries all relevant state
- **Uniform interface**: HTTP verbs, URLs, status codes
- **Cacheable**: leverages HTTP cache headers
- **Representation**: `application/json`, `application/xml`

A typical request:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","email":"ada@example.com"}'
```

```bash
curl -X GET https://api.example.com/users/42
```

And a small Express REST endpoint:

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

### Why it appeals

- Behind its semantics are well understood by every client library
- HTTP caching, status codes, and `Content-Type` negotiation are built-in
- Backwards-compatible open ecosystems and shadow and API gateways
- Extremely easy to get started

### Where it hurts

- A page may need **multiple round trips** before the client has all data
- **Over-fetching** and **under-fetching** are common
- No formal schema beyond optional OpenAPI definitions
- Versioning is often bolted on to URLs or headers
- The resource model starts with requires complex mutation and often gets

## 3. GraphQL

### What it is

GraphQL comes from Facebook in 2012 and publicized in 2015. Instead of
resources, the plus for **fields** on a graph. A single endpoint receives a
query and returns exactly what was asked for—no more, no less.

- **Single endpoint** (typically `/graphql`)
- **Strong schema**: types, fields, arguments, relationships
- **Declarative**: the client expresses exactly which fields are needed
- **Subscriptions** allow real-time pushes
- **Introspection** gives automatic documentation

A query:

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

Where a client sends variables:

```json
{ "id": "42" }
```

A minimal Node/Express GraphQL server with `graphql` and `express-graphql`:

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

### What it solves

- **No over-fetching** because the client controls the response shape
- **No under-fetching**—a single round trip returns nested resources
- Enables an incredible fetch geometry after that fits dynamic UIs
- Strong, self-describing schema helps as proto and code generation

### What it adds

- **Server complexity**: resolvers still need to deal with `N+1` queries
- **Cacheable only with more work**: individual `GET` caching is less natural
- **Security surface**: malicious, deep nested and expensive queries
- **More runtime logic**: paging, complexity limits, and cost analysis
- **No stable automatic HTTP status semantics**

## 4. gRPC

### What it is

gRPC is Google’s RPC framework (2016). Instead of resources or query
languages, it and defines **remote procedures** in `.proto` files and sends
**Protocol Buffers** over HTTP/2.

- **Contract first**: `.proto` files declare services and messages
- **Binary payload** with Protocol Buffers
- **HTTP/2**: multiplexing, flow control, headers compression
- **Four execution modes**: unary, server-streaming, client-streaming,
  bidirectional streaming
- **Code generation** for 12+ languages

Service definition:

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

Compile it with your language plugin, then call it as a local function. A Go
client:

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

A server with a streaming response is only a few more lines in the same stub
generation.

Why it's popular

- Excellent for inter-service and mobile clients
- **Fast**: protobuf is small and HTTP/2 multiplexes
- **Streaming** is first-class
- Strict, versionable typed contract generates consistent code in many
  languages

When it's painful

- **Browse support is weak**; gRPC-Web still is application
- **Debugging is harder** because payloads are binary
- **No direct resource/caching semantics**; you lose HTTP caching
- **HTTP/2 required** to reuse transport-level features
- It has a steeper learning curve and tooling

## 5. Side by side

| Dimension | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| **Mental model** | Resources | Graph of fields | Remote procedures |
| **Contract** | Optional (OpenAPI) | Required, typed schema | Required `.proto` schema |
| **Payload** | JSON/XML, human-readable | JSON-ish, server-shaped | binary Protocol Buffers |
| **Transport** | HTTP/1.1, often HTTP/2 | HTTP/1.1, HTTP/2 | HTTP/2 (mandatory) |
| **Protocol methods** | GET, POST, PUT, PATCH, DELETE | Queries, mutations, subscriptions | Unary, client/server/duplex stream |
| **Endpoint model** | Many URLs, one per resource | Single endpoint | Many fully-qualified method names |
| **Caching** | HTTP-level, CDN-friendly | More complex (client internals, persisted queries) | Not standard; must build at layer |
| **Streaming** | Needs SSE/WS | Subscriptions | First-class |
| **Playground** | Web browser | browser (GraphiQL) | gRPC tools only |
| **Versioning** | Optional/none, add resources | Evolve schema via deprecation | Change proto with compatibility checks |
| **Best for** | Public web and REST APIs | Client-driven UI buildings, BFFs | Inter-service workloads with streaming |

## 6. Performance in practice

Truly useful performance comparisons are only local. They depend on the
workload, hardware, message size, which programming languages, and under
client — and with server — side timeouts.

Still, there are widely observed principles:

- **gRPC is usually faster for high traffic**: protobuf encoding is smaller
  than JSON, HTTP/2 avoids head-of-line coordinated connections, and codegen
  avoids parsing overhead.
- **GraphQL saves network payloads** by returning only a request’s fields.
  Good case: it can dramatically reduce mobile payload bytes. Bad case:
  it adds a special parser, cost analysis, and persistent data-loader
  complexity.
- **REST can be the best at the local network edge** for a JSON cache/CDN
  pattern, but pays the cost of several round-trips and larger payloads for
  frontend.
- **The break-even point** changes with each request size, paging strategy,
  presence of HTTP/2, and connection reuse.

If you need a numeric estimate for a particular system, benchmark your own
service. A simple experiment is useful enough: expose the same endpoint in
REST JSON and gRPC on the same cluster:

1. Send thousands of repeated requests with the same payload.
2. Measure 50th/99th percentile latency and total throughput.
3. Use both a fat JSON document (10–100 KB) and a smaller one.

That will produce more relevant data than a generic blog post table.

## 7. Versioning Strategies

### REST

REST does not specify a versioning mechanism. Common patterns:

- URL versioning: `/v1/users/42`, `/v2/users/42`
- Accept header versioning: `Accept: application/json;version=2`
- Resource growth: do not break, only add new fields

Best practice for public REST APIs is to keep everything backward-
compatible, make new fields additive, and version only for breaking changes.

### GraphQL

GraphQL deliberately avoids version numbers on the endpoint. The schema
itself is the contract. The official approach is **evolvable schema**:

- Addively add fields and new types
- Replace `field` versions with `@deprecated` on the schema:
  ```graphql
  type User {
    name: String
    legacyName: String @deprecated(reason: "Use name")
  }
  ```
- Old clients keep working until deprecated fields are removed in a
  major release.

This approach works when you control the clients. Public GraphQL APIs that
ship external vendors can still be very restrictive: any response change
must pass review by the entire ecosystem.

### gRPC

gRPC versioning is built into the proto package namespace:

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

Rules for safe protocol buffer:

- Never remove a field.
- Never reuse a field number.
- Never change a field type.
- Add new service versions as new package names: `shelf.v1`, `shelf.v2`.

A clean gRPC strategy is to import the old protos into a new package and
layer `UnknownFields`? an endpoint to route:

```proto
service ShelfService {
  rpc GetBook (shelf.v1.GetBookRequest) returns (shelf.v1.Book);
  rpc GetBookV2 (shelf.v2.GetBookRequest) returns (shelf.v2.Book);
}
```

gRPC also supports `protolock` or `buf breaking` to do a change test in CI.

## 8. Trade-Offs and Decision Criteria

Choice depends on your **client**, **wire**, **team**, **cache features**,
and **streaming** needs.

### Choose REST when ...

- The API is public-facing or someone else’s client will accumulate it.
- You want broad cache-material and CDN coverage.
- Simplicity and uniform tooling matter more than last-microsecond latency.
- Your resources are domain-y and CRUD-like.
- You are build an API ecosystem instead of one UI/portal.

### Choose GraphQL when ...

- The clients are interactive UIs (web/mobile) with variable data needs.
- Your React/Apollo clients already depend on `useQuery` with granular
  data. data.
- You can have aggregation of many backend services into one single
  contract.
- You need real-time subscriptions and UI-driven field selection.
- You have a small enough team to handle caching loading/security.

### Choose gRPC when ...

- Services communicate almost entirely between backend/infrastructure.
- You need high throughput, lower payload size, or streaming.
- You have polyglot backend clients and already use Protocol Buffers.
- You want a first-class contract generation with automatic code stubs.
- Browser support is not a blocker (use cloud API gateway or gRPC-Web
  wrapper).

### Hybrid-Falls

The worlds are not changes. A modern architecture often uses:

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

In this pattern:

- The external client sees a stable GraphQL API.
- The GraphQL server loads a data with gRPC from the microservice layer.
- Internal service teams iterate faster on `.proto` without forcing a
  GraphQL redesign.

Another common view is REST in front of classic legacy drivers, gRPC between
server applications, and GraphQL only at the "client-facing BFF" layering.

## 9. Best Practices

**For any API you ship:**

- Write down the *client type* first: is it a browser, a mobile app, a
  backend service, or a third party?
- Be explicit about pagination. For REST use a cursor or page token; for
  GraphQL use Relay-style connection; for gRPC include a `next_page_token`
  in your proto.
- Enforce rate and complexity limits. For GraphQL, cap query depth and
  computed cost; for REST, use standard HTTP rate headers.
- Provide tracing and distributed context propagation:
  HTTP headers (`traceparent`, `baggage`) or gRPC metadata.
- Use deterministic error codes, not only pieces of text. Example:
  ```json
  {
    "error": {
      "code": "USER_NOT_FOUND",
      "message": "User 42 does not exist."
    }
  }
  ```
- Document the contract before adding fields. For REST,
  OpenAPI; for GraphQL, schema in the repo; for gRPC, doc comments in `.proto`
- Add CI checks that make it clear whether a change is breaking.
  For gRPC use `buf breaking`; for OpenAI use “openapi-diff”; for GraphQL
  a custom schema diff or a centralized introspection snapshot.

**For REST**

- Use proper HTTP status codes: `200`, `201`, `204`, `304`, `400`,
  `401`, `404`, `409`, `429`, `500`.
- Use caching deliberately. Set `Cache-Control`, `ETag`, and `Last-Modified`
  on GET responses.
- Add version marker when breaking (URL or Accept header).
- Do not shoehorn arbitrary RPC actions like `/user/activate` into a flat
  `/users/:id – patch `status`.

**For GraphQL**

- Use persisted queries (APQ) to avoid repeated large queries over the wire.
- Implement loading analysis: reject `@client` user input? Nope, implement
  maximum query depth/complexity.
- Use a DataLoader to prevent the `N+1` problem.
- Do not pretend GraphQL is a replacement for server-authoritative scans; still write
  business logic on the server.

**For gRPC**

- Fix wire transfer to a package version in new services and review proto
  compatibility in CI.
- Use the simplest: server streaming for large lists, not unary giant
  messages.
- Respect deadlines and context cancellation in every RPC handler.
- For clients, use `connect-go` or the gRPC gateway if you also want a REST
  endpoint that reading credentials for the browser.

## 10. Summary

- **REST** gives broad compatibility, HTTP caching, and a mature ecosystem.
- **GraphQL** gives a client-defined shape, strong typed introspection, and
  efficient UI data fetching.
- **gRPC** gives uncompromised internal performance, binary compactness,
  and full streaming with a strict contract.

All three remain first-class choices for different parts of a production
system. Your best decision is not a popularity contest—it should be based
on who your clients are, what wire budget you have, what kind of
contractual flexibility you need, and what the operational cost of each
protocol on your platform will be.

Use the hybrid pattern liberally: a GraphQL BFF for interactive UIs, REST
for public developer interfaces, and gRPC for the fabric internal
microservices to get the best of all three worlds.