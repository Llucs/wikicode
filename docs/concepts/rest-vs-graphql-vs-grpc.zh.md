---
title: "REST vs GraphQL vs gRPC：选择正确 API 架构的框架"
description: "面向决策的指南，从传输、数据契约、性能、版本化及真实生产用例等角度比较 REST、GraphQL 和 gRPC。"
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

REST、GraphQL 和 gRPC 并不是可以相互替换的工具。它们解决不同类型的问题，并且往往服务于现代系统的不同部分。REST 适合简单、可缓存、公开的 Web API；GraphQL 适合需要灵活、组合数据的客户端驱动应用；gRPC 适合需要低延迟和流式传输的内部、多语言微服务系统。

本指南将给出每种范式的实用细节、真实代码、版本化策略、性能特征，以及一个决策框架。

## 1. 为什么这个选择很重要

API 的选择本质上是契约的选择。一旦代码被部署到 API 边界的两端，契约就会被双方共享，并且往往难以修改。范式与工作负载不匹配的问题会在以下方面显现：

- 负载和往返请求开销。
- 当客户端和服务端团队分离时，开发速度会受到影响。
- 调试和追踪的复杂性。
- 破坏性变更时的版本化痛点。
- 基础设施和客户端兼容性成本。

围绕 REST、GraphQL 和 gRPC 的选择，在这些维度上会产生同样的持续影响。

## 2. REST

### 它是什么

REST——按照 Roy Fielding 论文中的定义——是一种以 **资源** 来表示信息的架构风格，并使用标准 HTTP 方法（`GET`、`POST`、`PUT`、`PATCH`、`DELETE`）来对这些资源进行操作。

- **资源（Resource）**：`/users/42`、`/users/42/orders`
- **无状态（Stateless）**：每个请求都携带所有相关状态
- **统一接口（Uniform interface）**：HTTP 方法、URL、状态码
- **可缓存（Cacheable）**：利用 HTTP 缓存头
- **表示（Representation）**：`application/json`、`application/xml`

一个典型请求：

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","email":"ada@example.com"}'
```

```bash
curl -X GET https://api.example.com/users/42
```

一个简单的 Express REST 服务端点：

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

### 为什么有吸引力

- 其语义被每种客户端库充分理解。
- HTTP 缓存、状态码和 `Content-Type` 协商是内置能力。
- 享有向后兼容的开放生态和 API 网关支持。
- 非常容易上手。

### 局限性

- 一个页面可能需要**多次往返**才能让客户端获得全部数据。
- **过度获取**和**获取不足**很常见。
- 除了可选的 OpenAPI 定义之外，没有正式 schema。
- 版本化往往被附加到 URL 或请求头中。
- 对于复杂的变更操作，资源模型容易变得牵强且难以维护。

## 3. GraphQL

### 它是什么

GraphQL 源自 Facebook，于 2012 年提出，并在 2015 年公开。它不是围绕资源，而是围绕“字段的图”工作。一个单一的端点接收查询，并严格返回所请求的内容——不多也不少。

- **单一端点**（通常是 `/graphql`）
- **强类型 schema**：类型、字段、参数、关系
- **声明式**：客户端精确表达自己需要哪些字段
- **订阅（Subscriptions）** 支持实时推送
- **内省（Introspection）** 提供自动文档能力

一个查询：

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

客户端发送变量：

```json
{ "id": "42" }
```

一个使用 `graphql` 和 `express-graphql` 的最小 Node/Express GraphQL 服务：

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

### 它解决了什么问题

- **没有过度获取**，因为客户端可以控制响应的形状。
- 没有获取不足——一次往返即可返回嵌套资源。
- 能够实现适合动态 UI 的高度灵活的数据获取。
- 强大、自描述的 schema 有助于定义 proto 以及代码生成。

### 它带来了什么复杂度

- **服务端复杂性增加**：resolver 仍需处理 `N+1` 查询问题。
- **缓存需要更多工作**：单个 `GET` 请求的自然缓存方式不再适用。
- **安全攻击面增加**：恶意嵌套和昂贵查询可能造成影响。
- **更多运行时逻辑**：分页、复杂度限制、成本分析。
- **没有稳定、自动化的 HTTP 状态码语义**。

## 4. gRPC

### 它是什么

gRPC 是 Google 的 RPC 框架（2016）。它不是基于资源或查询语言，而是在 `.proto` 文件中定义**远程过程（remote procedures）**，并通过 HTTP/2 传输 **Protocol Buffers**。

- **契约优先**：` .proto` 文件声明服务和响应
- **二进制负载**，使用 Protocol Buffers
- **HTTP/2**：多路复用、流控、头部压缩
- **四种执行模式**：一元（unary）、服务端流式、客户端流式、双向流式
- **代码生成**，支持 12+ 种语言

服务定义：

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

使用你的语言插件编译后，再调用它可以像调用本地函数。一个 Go 客户端：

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

一个带服务端流式响应的服务，只需要在同一份生成代码上多写几行。

### 为什么受欢迎

- 非常适合服务间通信和移动客户端。
- **轻度**：Protobuf 体积小，HTTP/2 支持多路复用。
- **流式传输**是一等公民。
- 严格、可版本化的类型化契约，可以在多种语言中生成一致的代码。

### 不足之处

- **浏览器支持较弱**；gRPC-Web 仍然是补丁式方案。
- **调试更难**，因为请求体是二进制的。
- 没有直接的资源/缓存语义；你会失去 HTTP 原生缓存。
- 需要使用 **HTTP/2 才能利用传输层特性。
- 学习和工具链成本较高。

## 5. 对照基础

| 维度 | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| **心智模型** | 资源 | 字段的图 | 远程过程 |
| **契约** | 可选（OpenAPI） | 必须的强类型 schema | 必须的 `.proto` |
| **负载** | JSON/XML，人类可读 | 类 JSON，由服务端 schema 塑形 | 二进制 Protobuf |
| **传输层** | HTTP/1.1，通常HTTP/2 | HTTP/1.1、HTTP/2 | HTTP/2（必须） |
| **协议方法** | GET、POST、PUT、PATCH、DELETE | 查询、变更、订阅 | 一元、客户端/服务端/双向流式 |
| **端点模型** | 每个资源一个URL | 单一端点 | 多个全限定方法名 |
| **缓存** | HTTP 级别，CDN 友好 | 更复杂（客户端内部、持久化查询） | 非标准；必须在上层构建 |
| **流式传输** | 需要 SSE/WebSocket | 订阅 | 一等公民 |
| **调试工具** | 浏览器、Postman | 浏览器（GraphiQL） | 仅限 gRPC 工具 |
| **版本化** | 可选/不依赖；可增加资源 | 通过 schema 演进，旧的字段 | 修改 proto 并做兼容性检查 |
| **最适合** | 公共 Web API、REST API | 客户端驱动的 UI、BFF | 服务间高吞吐与流式工作负载 |

## 6. 实践中的性能表现

真正有用的性能比较往往只适用于特定场景。它们依赖于工作负载、硬件、消息大小、使用的编程语言，以及客户端和服务端各自的超时时间。

不过，业界仍有一套普遍观察到的规律：

- **gRPC 在高流量下通常更快**：Protobuf 编码比 JSON 更体积，HTTP/2 可以避免队头阻塞，而代码生成也避免了解析开销。
- **GraphQL 通过只返回查询请求中的字段来节省网络负载**。好的一面是：它可以显著减少移动端的传输字节；坏的一面是：它引入了专用解析器、成本控制和持久化的 DataLoader 复杂度。
- REST 在 JSON 缓存/CDN 模式下的网络边缘可能是最优解，但代价，但前端应用要承担多次往返和更大的负载。
- 具体的**临界点**取决于请求大小、分页策略、是否使用 HTTP/2 以及连接复用方式。

如果你需要对特定系统做数值估计，最好直接架构验证你自己的服务。一个足够有效的简单实验是：

1. 在同一集群上用 REST JSON 和 gRPC 暴露相同的端点。
2. 发送大量重复请求，并比较 50th/99th 百分位延迟和总吞吐量。
3. 同时测试一个较大的 JSON 文档（10–100 KB）和一个较小的文档。

这比泛泛的白板对比表更能得到有意义的结论。

## 7. 版本化策略

### REST

REST 没有规定一种唯一的版本化机制。常见做法包括：

- URL 版本化：`/v1/users/42`、`/v2/users/42`
- Accept 头版本化：`Accept: application/json;version=2`
- 兼容式成长：不要破坏旧资源，只增加新字段

公共 REST API 的最佳实践是：兼容旧基础，对所有新字段保持增长式添加，只在破坏性变更时引入版本号。

### GraphQL

GraphQL 故意避免在端点上使用版本号，schema 本身作为契约。它的官方做法是**可变 schema**：

- 以新增方式添加字段和类型
- 使用 `@deprecated` 在 schema 中标注已弃用字段：
  ```graphql
  type User {
    name: String
    legacyName: String @deprecated(reason: "Use name")
  }
  ```
- 在旧客户端继续工作的情况下，可以保留弃用字段直到正式大版本移除。

这种方式适用于能控制客户端的情况。公开 GraphQL API 如果面向外部厂商，可能会受到更多限制：任何响应变更都需要整个上层生态评审后通过。

### gRPC

gRPC 的版本化内建在 proto 包的命名空间中：

```proto
// 旧版本服务定义
package shelf.v1;

message GetBookRequest {
  string id = 1;
}
```

```proto
// 同一 package 中演进 schema
message GetBookRequest {
  string id = 1;
  string locale = 2; // 新增字段
}
```

安全修改 Protocol Buffers 的基本规则：

- 永远不要删除字段。
- 永远不要复用字段编号。
- 永远不要变更字段类型。
- 使用新包名版本化服务：如 `shelf.v1`、`shelf.v2`。

一个干净的 gRPC 策略是：业务在两个不同的 RPC 中兼容暴露，通过新 route 更行路由版本，例如：

```proto
service ShelfService {
  rpc GetBook (shelf.v1.GetBookRequest) returns (shelf.v1.Book);
  rpc GetBookV2 (shelf.v2.GetBookRequest) returns (shelf.v2.Book);
}
```

gRPC 也支持用 `protolock` 或 `buf breaking` 在 CI 中实施变更兼容性检查。

## 8. 取舍与决策标准

选择取决于你的**客户端类型**、**传输线路**、**团队结构**、**缓存需求**和**流式需求**。

### 当你遇到这些情况时，选择 REST 相处

- API 是对外开放的，或者会被第三方客户端长期依赖。
- 你需要广泛应用缓存和 CDN 覆盖能力。
- 简洁性和统一工具比极低延迟更重要。
- 你的资源和业务模型接近 CRUD。
- 你在做一个 API 生态系统，而不是只为某个 UI 服务。

### 当你遇到这些情况时，选择 GraphQL 相处

- 客户端是交互式 UI（Web/移动端），且数据需求因子而变化。
- 你的 React/Apollo 客户端已经依赖 `useQuery` 做细粒度数据请求。
- 你需要将多个后端服务聚合成一个统一的契约。
- 你需要实时订阅数据，并希望 UI 驱动字段选择。
- 团队规模足够小，可以应对缓存、加载和数据安全带来的复杂性复杂性。

### 当你遇到这些情况时，选择 gRPC 相处

- 服务之间几乎都是后端架构间通信。
- 你需要高吞吐、低体积负载或流式传输。
- 你拥有多语言的后端客户端，并且已经使用 Protocol Buffers。
- 你希望有契约优先且自动生成客户端存根的能力。
- 浏览器支持不是硬性障碍（可以通过云 API网关 或 gRPC-Web 解决）。

### 混合模式

这些技术世界并不互相割裂。现代架构中经常是这种形态：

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

在这种模式中：

- 外部客户端看到的是 Web 稳定的 GraphQL API。
- GraphQL 层 Service层，通过 gRPC 从微服务中加载数据。
- 内部服务团队可以更快地演进 `.proto`，而不需要因此重新设计 GraphQL。

另一种常见模式是：REST 在传统接入层前端承载，gRPC 在服务端之间流转，GraphQL 只作为“面向客户端的 BFF”这一层出现。

## 9. 最佳实践

**对于任何一类 API，你都应该：**

- 先明确*客户端类型*：是浏览器、移动 App、后端服务还是第三方？
- 确定分页策略。REST 使用 cursor 或 page token；GraphQL 使用 Relay 风格连接；gRPC 在 proto 中包含 `next_page_token`。
- 强速率和复杂度限制。GraphQL 禁止固定查询深度和复杂度；REST 使用标准 HTTP 速率头；g
- 提供追踪和上下文传递能力。例如 HTTP 头（`traceparent`、`baggage`）或 gRPC metadata。
- 使用代码可理解的业务错误码，而不只是说明下标。例如就可以保留：
  ```json
  {
    "error": {
      "code": "USER_NOT_FOUND",
      "message": "User does not exist."
    }
  }
  ```
- 在新增字段前，做好契约文档：REST 使用 OpenAPI；GraphQL 在仓库中维护 schema；gRPC 在 `.proto` 中写注释。
- 加入 CI 检查，确保变更不会破坏兼容性。gRPC 使用 `buf breaking`；OpenAPI 使用 `openapi-diff`；GraphQL 使用 schema diff 或内容中心的 introspection 快照。

**针对 REST**：

- 使用正确的 HTTP 状态码：`200`、`201`、`204`、`304`、`400`、`401`、`404`、`409`、`429`、`500`。
- 主动设计缓存，在 GET 响应上设置 `Cache-Control`、`ETag` 和 `Last-Modified`。
- 破坏性变更时在 URL 或 Accept 头中加入版本标识。
- 不要把类似 `/user/activate` 这种 RPC 动作复杂地塞进 REST 资源中；建议用 `PATCH /users/:id` 和 `status` 字段表达。

**针对 GraphQL**：

- 使用持久化查询（APQ），避免反复在网络上发送大型查询。
- 解析成本，拒绝超深的嵌套或高复杂性查询。
- 用 DataLoader 消除 `N+1` 问题。
- 不要以为 GraphQL 会取代服务端业务逻辑；授权、状态变更等逻辑仍然应当写在服务端。

**针对 gRPC**：

- 在 `.proto` 中明确 package 版本，并在 CI 中检查兼容性。
- 使用服务端流式传输大型列表，而不是把超大结果塞到一个 unary 响应中。
- 在每个 RPC handler 中，都关注处理 timeout 和 context cancel。
- 如果你的客户端还需要 REST 端点（例如用于浏览器），可以使用 `connect-go` 或 gRPC gateway。

## 10. 总结

- **REST** 提供了广大的兼容性、HTTP 缓存和成熟的生态。
- **GraphQL** 提供了满足客户端自定义的数据结构、强类型自省和高精度的 UI 数据获取。
- **gRPC** 提供了内部服务所需的极优性能、二进制量级紧凑性和完善的流式模型，同时保持严格契约。

这三个技术仍然是生产系统中不同层位的主导级选择。最终的决策不是关注“谁更流行”，而是看你的客户端是谁、你允许多少数据的传输预算、你需要什么样的契约弹性，以及每种协议在平台上的运维成本。

当条件允许时，积极采用混合模式：交互式 UI 用 GraphQL BFF，公共开发者接口用 REST，内部微服务连通用 gRPC——这样可以兼收三种技术的力量优势。