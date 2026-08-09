---
title: "REST vs GraphQL vs gRPC: Uma Estrutura para Escolher a Arquitetura de API Certa"
description: "Guia orientado a decisões comparando REST, GraphQL e gRPC em transporte, contratos de dados, desempenho, versionamento e casos de uso reais de produção."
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

REST, GraphQL e gRPC não são ferramentas intercambiáveis. Eles resolvem
diferentes classes de problemas e tendem a viver em partes diferentes de um
sistema moderno. REST é ideal para APIs web públicas, simples e cacheáveis;
GraphQL é ideal para aplicações orientadas ao cliente que precisam de dados
flexíveis e compostos; e gRPC é ideal para microsserviços internos
poliglotas que precisam de baixa latência e streaming.

Este guia apresenta os detalhes práticos de cada paradigma, código real,
estratégias de versionamento, características de desempenho e uma estrutura
de decisão.

## 1. Por que a Escolha Importa

Escolhas de API são escolhas de contrato. Uma vez que o código é implantado
em ambos os lados de uma fronteira de API, o contrato é compartilhado e
muitas vezes difícil de mudar. Um mau pareamento entre paradigma e carga de
trabalho torna-se visível em:

- Sobrecarga de payload e de chamadas de ida e volta (round-trip).
- Velocidade de desenvolvimento quando as equipes de cliente e servidor são
  separadas.
- Complexidade de depuração e rastreamento.
- Dor no versionamento diante de mudanças que quebram compatibilidade.
- Custo de infraestrutura e compatibilidade do cliente.

A escolha entre REST, GraphQL e gRPC tem um efeito duradouro nessas mesma
dimensões.

## 2. REST

### O que é

REST—como definido na dissertação de Roy Fielding—é um estilo de arquitetura
que representa informações como **recursos** e usa métodos HTTP padrão
(`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) para operar sobre eles.

- **Recurso**: `/users/42`, `/users/42/orders`
- **Sem estado**: cada requisição carrega todo o estado relevante
- **Interface uniforme**: verbos HTTP, URLs, códigos de status
- **Cacheável**: aproveita os cabeçalhos de cache HTTP
- **Representação**: `application/json`, `application/xml`

Uma requisição típica:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","email":"ada@example.com"}'
```

```bash
curl -X GET https://api.example.com/users/42
```

E um pequeno endpoint REST com Express:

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

### Por que atrai

- Suas semânticas são bem comocidas por todas as bibliotecas de cliente.
- O cache HTTP, os códigos de status e a negociação de `Content-Type`
  já estão definitivos.
- Ecossistemas abertos retrocompatíveis e fica com API gateways.
- Muito fácil começar.

### Onde dói

- Uma página pode precisar de **varias viagens de ida e volta** antes que o
  cliente tenha todos os dados.
- **Over-fetching** e **under-fetching** são comuns.
- Não há schema formal além de definições OpenAPI opcionais.
- O versionamento muitas vezes é embutido à força em URLs ou cabeçalhos.
- O modelo de recursos começa a sofrer quando a aplicação exige mutações
  complexas e fica frequentemente confuso.

## 3. GraphQL

### O que é

O GraphQL surgiu no Facebook em 2012 e foi divulgado em 2015. Em vez de
recursos, ele trabalha com **campos** em um grafo. Um único endpoint recebe
uma query e retorna exatamente o que foi solicitado — nem mais, nem menos.

- **Endpoint único** (normalmente `/graphql`)
- **Schema forte**: tipos, campos, argumentos, relacionamentos
- **Declarativo**: o cliente expressa exatamente quais campos precisa
- **Assinaturas (subscriptions)** permitem envios em tempo real
- **Introspecção** gera documentação automática

Uma query:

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

Com variáveis enviadas pelo cliente:

```json
{ "id": "42" }
```

Um servidor GraphQL mínimo em Node/Express usando `graphql` e
`express-graphql`:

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

### O que resolve

- **Sem over-fetching** porque o cliente controla a forma da resposta.
- **Sem under-fetching** — uma única viagem retorna recursos aninhados.
- Habilita um formato de busca incrível que se adapta a UIs dinâmicas.
- Schema forte e dúvida explicável que funciona também como proto para
  geração de código.

### O que adiciona

- **Complexidade no servidor**: os resolvers ainda precisam lidar com os
  clássicos problemas de `N+1`.
- **Cache mais trabalhoso**: o cache por `GET` individual fica menos
  natural.
- **Superfície de segurança**: consultas maliciosas, extremamente profundas
  e de alto custo.
- **Mais lógica em runtime**: paginação, limites de complexidade e análise
  de custo.
- **Sem semântica automática estável de código de status HTTP**.

## 4. gRPC

### O que é

gRPC é o framework RPC do Google (2016). Em vez de recursos ou linguagens de
consulta, ele define **procedimentos remotos** em arquivos `.proto` e envia
**Protocol Buffers** sobre HTTP/2.

- **Contrato primeiro**: arquivos `.proto` declaram serviços e mensagens
- **Payload binário** com Protocol Buffers
- **HTTP/2**: multiplexação, controle de fluxo, compressão de cabeçalhos
- **Quatro modos de execução**: unário, streaming do servidor, streaming do
  cliente, streaming bidirecional
- **Geração de código** para 12+ linguagens

Definição de serviço:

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

Compile com o plugin da sua linguagem e depois a chamada de uma função local. Um cliente Go:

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

Um servidor com uma resposta em streaming são apenas mais algumas linhas na
mesma geração de stubs.

### Por que é popular

- Excelente para comunicação entre serviços e para clientes móveis.
- **Rápido**: protobuf é compacto e HTTP/2 faz multiplexação.
- **Streaming** é funcional de primeira classe.
- Um contrato estrito, digitável e versionável gera conhecimento consistente
  em várias linguagens.

### Quando é doloroso

- **O suporte a navegadores é fraco**; gRPC-Web ainda é uma camada de
  aplicação.
- **A depuração é mais difícil** porque os payloads são binários.
- **Não há semântica direta de recurso/cache**; você perde o cache HTTP.
- **O HTTP/2 é obrigatório** para reutilizar recursos de nível de transporte.
- Tem uma curva de aprendizado mais íngreme e ferramentas específicas.

## 5. Lado a lado

| Dimensão | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| **Modelo mental** | Recursos | Grafo de campos | Procedimentos remotos |
| **Contrato** | Para (OpenAPI) | Schema datilado obrigatório | Schema `.proto` obrigatório |
| **Payload** | JSON/XML, legível por humanos | JSON-like, formato controlado pelo servidor | Protocol Buffers binário |
| **Transporte** | HTTP/1.1, frequentemente HTTP/2 | HTTP/1.1, HTTP/2 | HTTP/2 (obrigatório) |
| **Métodos de protocolo** | GET, POST, PUT, PATCH, DELETE | Consultas, mutações, assinaturas | Unário, streaming cliente/servidor/duplex |
| **Modelo de endpoint** | Muitas URLs, uma por recurso | Endpoint único | Muitos nomes de métodos totalmente qualificados |
| **Cache** | Nível HTTP, amigável para CDN | Mais complexo (internos do cliente, persisted queries) | Não é padrão; precisa ser implementado na camada |
| **Streaming** | Precisa de SSE/WS | Assinaturas (subscriptions) | Primeira classe |
| **Playground** | Navegador web | Navegador (GraphiQL) | Somente ferramentas gRPC |
| **Versionamento** | Nenhum/opcional, adicionar recursos | Fazer evolução do schema via depreciação | Alterar o proto com verificação de compatibilidade |
| **Melhor para** | APIs web públicas e REST | UIs dirigidas pelo cliente, BFFs | Carregamentos entre serviços com streaming |

## 6. Desempenho na Prática

Comparações de desempenho verdadeiramente úteis são apenas locais ao
sistema. Elas dependem de carga de trabalho, hardware, tamanho de mensagem,
linguagens usadas e da infraestrutura de delay do cliente e do servidor.

Ainda assim, existem princípios amplamente observados:

- **gRPC costuma ser mais rápido para alto tráfego**: a codificação protobuf
  é menor que JSON, HTTP/2 coordena as conexões com melhor aproveitamento e
  a geração de código evita custo de parse.
- **GraphQL economiza payload de rede** ao retornar apenas os campos pedidos.
  No caso favorável, reduz muito o tamanho dos payloads para aplicativos móveis.
  No caso desfavorável, adiciona um parser extra, análise de custo e camadas
  de data-loader persistentes.
- **REST pode ser melhor na borda de rede local** para o padrão JSON com
  cache/CDN, mas paga o custo de várias chamadas e payloads maiores para o
  frontend.
- **O ponto de equilíbrio** mudança conforme o tamanho da requisição, a
  estratégia de paginação, a presença de HTTP/2 e a dinâmica de reutilização
  de conexões.

Se você precisa de uma estimativa numérica para um sistema específico, faça
benchmark do seu próprio serviço. Um teste simples já é útil: exponha o
mesmo endpoint em REST JSON e gRPC no mesmo cluster:

1. Envie milhares de requisições repetidas com o mesmo payload.
2. Meça a latência nos percentuais 50 e 99 e o throughput total.
3. Use tanto um documento JSON grande (10–100 KB) quanto um menor.

Isso produzirá dados mais relevantes do que uma tabela genérica de blog.

## 7. Estratégias de Versionamento

### REST

REST não especifica um mecanismo de versionamento. Padrões comuns:

- Versionamento por URL: `/v1/users/42`, `/v2/users/42`
- Versionamento por cabeçalho Accept: `Accept: application/json;version=2`
- Crescimento do recurso: não quebre nada, apenas adicione novos campos

A melhor prática para APIs REST públicas é manter tudo retrocompatível,
tornar novos campos aditivos e versam apenas mudanças de quebra.

### GraphQL

GraphQL evita deliberadamente número de versão no endpoint. O schema
em si é o contrato. A abordagem oficial é o **schema evolutivo**:

- Adicione novos campos e novos tipos de forma aditiva.
- Substitua versões de campo com `@deprecated` no schema:
  ```graphql
  type User {
    name: String
    legacyName: String @deprecated(reason: "Use name")
  }
  ```
- Clientes antigos funcionam até que os campos deprecados sejam removidos em
  uma atualização principal.

Essa abordagem funciona quando você controla os clientes. APIs GraphQL
públicas, que atendem fornecedores externos, podem ser muito restritivas:
qualquer alteração de resposta precisa passar pela resposta de todo o
ecossistema.

### gRPC

O versionamento do gRPC está embutido no namespace do pacote proto:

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

Regras para um Protocol Buffer seguro:

- Nunca remova um campo.
- Nunca reutilize um número de campo.
- Nunca mude o tipo de um campo.
- Adicione novas versões de serviço como novos nomes de pacote: `shelf.v1`, `shelf.v2`.

Uma estratégia limpa de gRPC é importar os protos antigos em um novo pacote e
adicionar um endpoint de roteamento:

```proto
service ShelfService {
  rpc GetBook (shelf.v1.GetBookRequest) returns (shelf.v1.Book);
  rpc GetBookV2 (shelf.v2.GetBookRequest) returns (shelf.v2.Book);
}
```

gRPC também suporta `protolock` ou `buf breaking` para testar esse tipo de
drift de compatibilidade no CI.

## 8. Trade-offs e Critérios de Decisão

A escolha depende do seu **cliente**, do **meio de transmissão**, do **time**,
dos **recursos de cache** e das **necessidades de streaming**.

### Escolha REST quando ...

- A API é pública ou consumida por clientes de terceiros que vão construir
  em cima dela.
- Você quer ampla cobertura de cache e CDN.
- Simplicidade e uniformidade de ferramentas importam mais que latência de
  última milissegundo.
- Seus recursos são orientados a domínio e semelhantes a CRUD.
- Você está criando um ecossistema de APIs, e não apenas uma UI/portal.

### Escolha GraphQL quando ...

- Os clientes são UIs interativas (web/mobile) com necessidades de dados
  heterogêneas.
- Seus clientes React/Apollo já usam `useQuery` com busca granular de dados.
- Você precisa agregar muitosbackends em um único contrato.
- Você precisa de assinaturas em tempo real e seleção de dados orientada
  pela interface.
- Você tem um time com maturidade suficiente para gerir cache, carregamento
  e segurança.

### Escolha gRPC quando ...

- Os serviços se comunicam quase integralmente entre backends/infraestrutura.
- Você precisa de alta vazão, payloads menores ou streaming.
- Você tem clientes de backends poliglotas e já usa Protocol Buffers.
- Você quer geração de código de primeira linha e contratos estritos.
- O suporte a navegadores não é impeditivo (use um API gateway ou um wrapper
  gRPC-Web).

### Abordagens Híbridas

Os mundos não são incapazes. Uma arquitetura moderna costuma usar:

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

Nesse padrão:

- O cliente externo vê uma API GraphQL estável.
- O servidor GraphQL recebe dados do da camada de microsserviços via gRPC.
- Os times internos de serviço evoluem mais rápido com `.proto` sem forçar
  um redesenho GraphQL.

Outra visão comum é usar REST na frente dos drivers legados, gRPC entre
aplicações de servidor e GraphQL apenas na camada de “BFF cliente front”.

## 9. Boas Práticas

**Para qualquer API que você entregar:**

- Defina primeiro o *tipo de cliente*: ele é um navegador, um aplicativo, um
  serviço backend ou um terceiro?
- Seja explícito sobre paginação. Para REST use cursor ou token de página;
  para GraphQL use conexão no estilo Relay; para gRPC inclua `next_page_token`
  no proto.
- Aplique limites de taxa e de complexidade. Para GraphQL limite a
  profundidade da query e o custo calculado; para REST use cabeçalhos HTTP
  padrão de taxa.
- Forneça rastreamento e propagação de contexto distribuído:
  cabeçalhos HTTP (`traceparent`, `baggage`) ou metadados do gRPC.
- Use códigos de erro determinísticos, não apenas strings. Exemplo:
  ```json
  {
    "error": {
      "code": "USER_NOT_FOUND",
      "message": "User 42 does not exist."
    }
  }
  ```
- Documente o contrato antes de adicionar campos. Para REST,
  use OpenAPI; para GraphQL, o schema no repositório; para gRPC, use comentários
  no `.proto`.

- Inclua verificações de CI que deixem explícito se uma mudança é compatível ou
  quebra. Para gRPC use `buf breaking`; para OpenAPI use `openapi-diff`; para
  GraphQL use um diff de schema customizado ou um snapshot de introspecção central.

**Para REST**

- Use códigos de status HTTP corretos: `200`, `201`, `204`, `304`,
  `400`, `401`, `404` `409`, `429` `500`.
- Use cache deliberadamente. Defina `Cache-Control`, `ETag` e `Last-Modified`
  em respostas GET.
- Adicione uma marcação de versão quando quebrar a compatibilidade (URL ou
  cabeçalho Accept).
- Não force ações RPC arbitrárias como `/user/activate` dentro de um padrão
  de recurso; em vez disso, faça `PATCH` em `/users/:id` atualizando `status`.

**Para GraphQL:**
- Use persisted queries (APQ) para evitar grandes consultas repetidas na
  rede.
- Implemente análise de complexidade: recuse consultas muito profund,
  definindo profundidade e custo máximo.
- Use DataLoader para prevenir o problema `N+1`.
- Obtenha que GraphQL é substituto para a lógica de negócio no servidor;
  ainda escreva regras importantes no backend.

**Para gRPC:**
- Fixe a versão do pacote nos contratos de novos serviços e revise
  compatibilidade dos protos no CI.
- Use o tipo de streaming adequado: servidor-streaming para listas grandes,
  não mensagens unárias gigantes.
- Respeite deadlines (prazos) e cancelamento de contexto em cada RPC handler.
- Para clientes, use `connect-go` ou o grpc-gateway se você também precisar
  de um endpoint REST, para compatibilidade com browsers.

## 10. Resumo

- **REST** dá compatibilidade ampla, cache HTTP e um ecossistema maduro.
- **GraphQL** dá uma forma definida pelo cliente, tipagem de introspecção e
  consulta eficiente de dados para UIs.
- **gRPC** dá desempenho interno sem costura, compactação binária e
  streaming completo com contratos rígidos.

As três continuam sendo escolhas de primeira classe para partes diferentes
de um sistema produtivo. Sua melhor decisão não é uma disputa de
popularidade — deve se basear em quem são seus clientes, qual o seu
orçamento de rede, qual núcleo de flexibilidade contratual você precisa e
qual será o custo operacional do protocolo na sua plataforma.

Use o padrão híbrido com liberdade: um BFF GraphQL para UIs interativas, REST
para interfaces públicas de desenvolvedores e gRPC para a tapeçaria interna
de microsserviços — assim você aproveita o melhor de todos os mundos.
---