---
title: "REST vs GraphQL vs gRPC: un marco para elegir la arquitectura de API adecuada"
description: "Guía orientada a la toma de decisiones que compara REST, GraphQL y gRPC en transporte, contratos de datos, rendimiento, versionado y casos de uso reales de producción."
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

REST, GraphQL y gRPC no son herramientas intercambiables. Resuelven clases de problemas distintas y tienden a vivir en diferentes partes de un sistema moderno. REST es ideal para APIs web públicas, simples y con caché; GraphQL es ideal para aplicaciones impulsadas por el cliente que necesitan datos flexibles y compuestos; y gRPC es ideal para microservicios internos políglotas que necesitan baja latencia y streaming.

Esta guía entrega los detalles prácticos de cada paradigma, código real, estrategias de versionado, características de rendimiento y un marco de decisión.

## 1. Por qué importa la elección

Las decisiones sobre APIs son decisiones de contrato. Una vez que el código se despliega en ambos lados de un límite de API, el contrato se comparte y a menudo es difícil de cambiar. Una mala combinación entre el paradigma y la carga de trabajo se nota en:

- Sobrecarga de cargas de datos y de viaje de ida y vuelta.
- Velocidad de desarrollo cuando los equipos de cliente y servidor están separados.
- Complejidad en la depuración y el trazado.
- Dolor en el versionado al introducir cambios que rompen compatibilidad.
- Costo de infraestructura y de compatibilidad de cliente.

La elección entre REST, GraphQL y gRPC tiene un efecto duradero en esas mismas dimensiones.

## 2. REST

### Qué es

REST, una designación, tal como se define en la disertación de Roy Fielding, es un estilo de arquitectura que representa la información como **recursos** y utiliza los métodos HTTP estándar (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) para operar sobre ellos.

- **Recurso**: `/users/42`, `/users/42/orders`
- **Sin estado (stateless)**: cada petición lleva todo el estado relevante
- **Interfaz uniforme**: verbos HTTP, URLs, códigos de estado
- **Cacheable**: aprovecha las cabeceras de caché HTTP
- **Representación**: `application/json`, `application/xml`

Una petición típica:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","email":"ada@example.com"}'
```

```bash
curl -X GET https://api.example.com/users/42
```

Y un pequeño endpoint REST con Express:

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

### Por qué atrae

- Sus semánticas son bien comprendidas por todas las bibliotecas de cliente
- El caché HTTP, los códigos de estado y la negociación de `Content-Type` vienen integrados
- Ecosistemas abiertos retrocompatibles y puertas de enlace de API
- Extremadamente fácil de empezar

### Dónde duele

- Una página puede necesitar **varios viajes de ida y vuelta** antes de que el cliente tenga todos los datos
- Tanto el **sobre-fetch** (*over fetching*) como el **sub-fetch** (*under fetching*) son comunes
- No hay un esquema formal más allá de una definición para crear un esquema OpenAPI
- El versionado suele estar sobrecargado de URLs o cabeceras
- El modelo de recursos a menudo empieza pero se complica al necesitar mutaciones complejas

## 3. GraphQL

### Qué es

GraphQL nació como un en Facebook en 2012 y se publicó en 2015. En lugar de recursos, se enfoca en los **campos** sobre un grafo. Un único endpoint recibe una consulta y devuelve exactamente lo que se ha pedido: ni más, ni menos.

- **Un solo endpoint** (normalmente `/graphql`)
- **Esquema fuerte**: tipos, campos, argumentos, relaciones
- **Declarativo**: el cliente expresa exactamente qué campos necesita
- **Suscripciones** permiten empujes en tiempo real
- **Introspección** ofrece documentación automática

Una consulta:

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

Donde el cliente envía variables:

```json
{ "id": "42" }
```

Un servidor Node/Express GraphQL mínimo con `graphql` y `express-graphql`:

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

### Qué solve

- **No hay sobre-fetco** (*over-fetching*) porque el cliente controla la forma de la respuesta
- **No hay under-fetch**: un solo viaje de ida y vuelta devuelve recursos anidados
- Permite una forma de consulta de datos muy flexible que encaja con interfaces dinámicas
- El esquema fuerte y autodescriptivo sirve de base para la generación de código

### Qué complejidad añade

- **Complejidad del servidor**: los *resolvers* deben gestionar el problema `N+1`
- **El caché solo funciona con más trabajo**: el caché de peticiones `GET` es menos natural
- **Superficie de seguridad**: consultas maliciosas, profundamente anidadas o costosas
- **Más lógica en tiempo de ejecución**: esquemas, limitadores de complejidad, análisis de coste
- **No hay semántica automática estable para el códigos de estado HTTP**

## 4. gRPC

### Qué es

gRPC es el framework de RPC de Google (2016). En lugar de recursos o lenguajes de consulta, llama y define **procedimientos remotos** en ficheros `.proto` y envía **Protocol Buffers** sobre HTTP/2.

- **El contrato es lo primero**: los ficheros `.proto` declaran servicios y mensajes
- **Payload binario** con Protocol Buffers
- **HTTP/2**: multiplexación, control de flujo, compresión de cabeceras
- **Cuatro modos de ejecución**: unario, servidor-streaming, cliente-streaming, y streaming bidireccional
- **Generación de código** para más de 12 lenguajes

Definición del servicio:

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

Compila con tu plugin de lenguaje y llama como si fuera una función local. Un cliente Go:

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

Un servidor con respuestas en streaming solo necesita unas pocas líneas más en la misma generación de stubs.

### Por qué es popular

- Es excelente para comunicaciones entre servicios y con clientes móviles
- **Rápido**: entrada protobuf en binario y HTTP/2 es multiplexado
- **Streaming** es una característica de primera clase
- Contrato tipado y fácil de versionar que genera código consistente en varios idiomas

### Cuando es doloroso

- **El soporte del navegador es débil**; el gRPC-Web todavía está madurando
- **La depuración es más difícil** porque los payloads son binarios
- **No hay semántica directa de recursos/caché**; pierdes el caché HTTP
- **Se necesita HTTP/2** para poder usar las características de transporte
- Tiene una curva de aprendizaje y herramientas más profunda.

## 5. Comparación lado a lado

| Dimensión | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| **Modelo mental** | Recursos | Grafo de campos | Procedimientos remotos |
| **Contrato** | Opcional (OpenAPI) | Requerido, esquema tipado | Requerido (`.proto`) |
| **Payload** | JSON/XML, legible por humanos | JSON, una forma determinada por el servidor | Protocol Buffers binarios |
| **Transporte** | HTTP/1.1, a menudo HTTP/2 | HTTP/1.1, HTTP/2 | HTTP/2 (obligatorio) |
| **Métodos de protocolo** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | Consultas, mutaciones, suscripciones | Unario, cliente/servidor/streaming bidireccional |
| **Modelo de endpoint** | Muchas URLs, una por recurso | Un solo endpoint | Muchos nombre de método totalmente calificados |
| **Almacenamiento en caché** | A nivel de HTTP, amigable con CDN | Más complejo (interno del cliente, consultas persistentes) | No estándar; hay que construirlo por capa |
| **Streaming** | Necesita SSE/WebSocket | Suscripciones | De primera clase |
| **Entorno de pruebas** | Navegador web / navegador | GraphiQL | Solo herramientas gRPC |
| **Versionado** | Opcional/none, se añaden recursos | Evolución del esquema mediante deprecaciones | Cambiar proto con comprobaciones de compatibilidad |
| **Ideal para** | APIs web públicas y REST | Interfaces de usuario, BFFs | Cargas de trabajo entre servicios con streaming |

## 6. Rendimiento en la práctica

Las comparaciones de rendimiento realmente útiles solo son locales. dependen de la carga de trabajo, el hardware, el tamaño de los mensajes, la implementación en el lenguaje o lenguajes que uses, y los tiempos de espera en cliente y servidor.

Aún así, hay principios ampliamente observados:

- **gRPC suele ser más rápido para tráfico alto**: protobuf es una codificación más compacta que JSON, HTTP/2 reduce el bloqueo de cabecera de línea, y la generación de código evita costes de parseo.
- **GraphQL modela mucho los datos de red** devolviendo solo los campos pedidos. En el mejor de los casos reduce dramáticamente los bytes del móvil. En el peor, añade un parser especial más complejo del Query, análisis de costes y capas de data-loader.
- **REST puede ser lo mejor en el borde de la red** con patrones de JSON y caché/CDN, pero paga la factura de red real: más viajes redondos y payloads más grandes para un frontend.
- **El punto de equilibrio** cambia según el tamaño de cada petición, la estrategia de paginación, la presencia de HTTP/2, y la reutilización de conexiones.

Si necesitas una estimación numérica para un sistema concreto, compara tu propio servicio. Un experimento sencillo es suficiente: expón el mismo endpoint con REST (XML/JSON) y gRPC en el mismo cluster:

1. Envía miles de peticiones repetidas con el mismo payload.
2. Mide la latencia p50 y p99 y el rendimiento total (throughput).
3. Usa tanto un documento JSON gordo (10–100 KB) como uno más pequeño.

Eso te dará datos más útiles que una tabla genérica de un blog.

## 7. Estrategias de versionado

### REST

REST no especifica un mecanismo de versionado. Lo más común:

- Versionado en URL: `/v1/users/42`, `/v2/users/42`
- Versionado por cabecera: `Accept: application/json;version=2`
- Crecimiento del recurso: no romper, añadir campos nuevos solamente

La mejor práctica para APIs REST públicas es mantener todo retrocompatible, añadir campos de forma aditiva y versionar solo los cambios incompatibles con.

### GraphQL

GraphQL evita deliberadamente los números de version en el endpoint. El esquema es el contrato. El enfoque oficial es el **esquema evolutivo**:

- Añadir campos y tipos de forma aditiva
- Reemplazar versiones de campo con `@deprecated` en el esquema:
  ```graphql
  type User {
    name: String
    legacyName: String @deprecated(reason: "Use name")
  }
  ```
- Los clientes antiguos siguen funcionando hasta que se eliminen los campos obsoletos en una versión mayor.

Este enfoque funciona cuando controlas a los clientes. Las APIs GraphQL públicas expuestas a socios externos pueden seguir siendo muy rígidas: cualquier cambio de respuesta debes revisarlo con todo el ecosistema.

### gRPC

gRPC encapsula el versionado en el paquete `.proto`:

```proto
// otra definición de servicio
package shelf.v1;

message GetBookRequest {
  string id = 1;
}
```

```proto
// evolución del esquema en el mismo paquete
message GetBookRequest {
  string id = 1;
  string locale = 2; // aditivo
}
```

Reglas para protocol buffers seguros:

- Nunca elimines un campo.
- Nunca reutilices un número de campo.
- Nunca cambies el tipo de un campo.
- Añade nuevas versiones de servicio como paquetes distintos: `shelf.v1`, `shelf.v2`.

Una estrategia gRPC limpia es importar los protos viejos en un nuevo paquete y crear una capa de compatibilidad para rutar:

```proto
service ShelfService {
  rpc GetBook (shelf.v1.GetBookRequest) returns (shelf.v1.Book);
  rpc GetBookV2 (shelf.v2.GetBookRequest) returns (shelf.v2.Book);
}
```

gRPC además permite usar `protolock` o `buf breaking` para hacer pruebas de compatibilidad en CI.

## 8. Costes y criterios de decisión

Tu elección depende de tu **cliente**, tu **conexión de red**, tu **equipo**, tus **necesidades de caché** y tus **necesidades de streaming**.

### Elige REST cuando ...

- La API es pública y un cliente de otra organización la consumirá.
- Quieres una gran cobertura de caché y de CDN.
- La simplicidad y un conjunto de herramientas uniforme importan más que la última milla de latencia.
- Tus recursos son orientados a dominio y estilo CRUD.
- Estás construyendo un ecosistema de API en lugar de una sola UI/portal.

### Elige GraphQL cuando ...

- Los clientes son interfaces interactivas (web/móvil) con necesidades de datos variables.
- Tus clientes React/Apollo ya dependen de `useQuery` con datos granulares.
- Necesitas agregar de una sola fuente de datos para múltiples servicios backend.
- Necesitas suscripciones en tiempo real y selección de campos dirigida por la UI.
- Tienes un equipo lo suficientemente pequeño como para manejar la complejidad del caché, la carga y la seguridad.

### Elige gRPC cuando ...

- Los servicios se comunican casi y principalmente entre backend e infraestructura.
- Necesitas alto rendimiento, payloads menores o streaming.
- Ya hay clientes backend políglotas y ya usas Protocol Buffers.
- Quieres un generación de contrato de primera clase con código de stubs automático.
- No es un problema el soporte del navegador (usa un gateway en la nube o un wrapper gRPC-Web).

### El híbrido

A menudo, el mundo no es cambiar; una arquitectura moderna puede usar:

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

En este patrón:

- El cliente externo ve una API GraphQL estable.
- El servidor GraphQL carga los datos hablando con gRPC en el cluster de microservicios.
- Los equipos de servicios internos iteran más rápido con `.proto` sin forzar un rediseño de la API GraphQL.

Otra visión mezclada incluye "REST around the edge" para expositores externos, gRPC dentro del backend, y GraphQL solo como capa de integración para la UI.

## 9. Buenas prácticas

**Para cualquier API que publiques:**

- Define el *tipo de cliente* primero: ¿es una web o navegador, una app móvil, un servicio backend o un tercero?
- Sé explícito con la paginación. Para REST, usa cursor o token de página; para GraphQL, usa una conexión estilo Relay usando "cursor"; para gRPC, incluye un `next_page_token` en tu proto.
- Aplica límites de rate y complejidad. Para GraphQL, limita la profundidad de las consultas y el coste calculado; para REST, usa las cabeceras estándar de rate-limit.
- Proporcionar trazabilidad y propagación de contexto: cabeceras HTTP (`traceparent`, `baggage`) o metadata gRPC.
- Use códigos de error deterministas, no solo texto. Ejemplo:
  ```json
  {
    "error": {
      "code": "USER_NOT_FOUND",
      "message": "User 42 does not exist."
    }
  }
  ```
- Documenta el contrato antes de añadir campos. Para REST, OpenAPI; para GraphQL, el esquema en el repo; para gRPC, comentarios en `.proto`.
- CI con comprobaciones que indiquen si un cambio es o no compatible. Para gRPC usa `buf breaking`; para OpenAPI usa openapi-diff; para GraphQL un schema diff compuesto o una snapshot de introspección centralizada.

**REST**

- Usa códigos de estado HTTP correctos: `200`, `201`, `204`, `304`, `400`, `401`, `404`, `409`, `429`, `500`.
- Usa caché de forma sugerida. Pon `Cache-Control`, `ETag` y `Last-Modified` en las respuestas `GET`.
- Añade un marcador de versión cuando rompas compatibilidad (URL o cabecera `Accept`).
- No conviertas acciones RPC arbitrarias en `/users/:id` “activar” etc.; usa `PATCH` con un campo `status`.

**GraphQL**

- Usa consultas persistentes (APQ) para evitar grandes consultas repetidas.
- Implementa análisis de complejidad: límites de profundidad y coste.
- Usa DataLoader para evitar el problema `N+1`.
- No consideres GraphQL como un reemplazo para la autoridad del servidor: mantén la lógica de negocio y la autorización en el servidor.

**gRPC**

- Fija la versión del paquete en servicios nuevos y ejecuta revisiones de compatibilidad de proto en CI.
- Usa streaming de servidor para listas grandes, no mensajes unarios gigantes.
- Respeta deadlines y cancelación de contexto en cada handler RPC.
- Si el cliente necesita navegación: usa `connect-go` o la API Gateway de gRPC para obtener un endpoint REST también.

## 10. Resumen

- **REST** ofrece compatibilidad amplia, caché HTTP y un ecosistema maduro.
- **GraphQL** ofrece forma definida por el cliente, introspección de tipos potente y fetch eficiente para la capa de UI.
- **gRPC** ofrece rendimiento interno sin concesiones, compacidad binaria y streaming completo con un contrato estricto.

Los tres son opciones de primera clase para diferentes partes de un sistema de punta. La mejor decisión no es un concurso de popularidad: depende de quiénes son tus clientes, qué presupuesto de wire-time puedes, qué flexibilidad contractual necesitas y el coste operativo de cada protocolo en tu plataforma.

Utiliza el patrón híbrido con libertad: un BFF GraphQL para UIs interactivas, REST para interfaces públicas de proveedor y gRPC para el manto de microservicios internos, y obtendrás lo mejor de cada uno de los tres mundos.