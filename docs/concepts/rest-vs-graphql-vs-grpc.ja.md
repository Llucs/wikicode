---
title: "REST vs GraphQL vs gRPC：APIアーキテクチャを選択するためのフレームワーク"
description: "トランスポート、データ契約、パフォーマンス、バージョニング、実際の本番ユースケースに基づいてREST、GraphQL、gRPCを比較する、決定志向のガイド。"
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

REST、GraphQL、gRPCは互換性のある代替物ではありません。これらは異なる種類の問題を解決するものであり、現代のシステムではそれぞれ異なる領域に配置されることが多いです。RESTはシンプルでキャッシュ可能な公開Web APIに最適です。GraphQLは柔軟で組み合わせられたデータを必要とするクライアント駆動アプリケーションに最適です。そしてgRPCは低レイテンシーとストリーミングを必要とする内部のポリグロットなマイクロサービスに最適です。

このガイドでは、各パラダイムの実践的な詳細、実際のコード、バージョニング戦略、パフォーマンス特性、そして意思決定のフレームワークを紹介します。

## 1. この選択が重要な理由

APIの選択は契約の選択です。API境界の両側にコードを分散すると、その契約は共有され、変更が難しいことが多いです。パラダイムとワークロードの不一致は、次のような点に現れます。

- ペイロードとラウンドトリップのオーバーヘッド
- クライアントとサーバーのチームが分離している場合の開発スピード
- デバッグとトレーシングの複雑さ
- 破壊的変更に伴うバージョニングの痛み
- インフラとクライアント適合性のコスト

REST、GraphQL、gRPCの選択は、まったく同じ次元に長期的な影響を与えます。

## 2. REST

### RESTとは

RESTは、ロイ・フィールディングの博士論文で定義されたアーキテクチャスタイルであり、情報を**リソース**として表現し、標準のHTTPメソッド（`GET`、`POST`、`PUT`、`PATCH`、`DELETE`）を使用してリソースを操作します。

- **Resource（リソース）**: `/users/42`、`/users/42/orders`
- **Stateless（ステートレス）**: すべてのリクエストが必要なすべての状態を保持する
- **Uniform interface（統一クロンターフェース）**: HTTP動詞、URL、ステータスコード
- **Cacheable（キャッシュ可能）**: HTTPキャッシュヘッダを活用
- **Representation（表現）**: `application/json`、`application/xml`

典型的なリクエスト:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","email":"ada@example.com"}'
```

```bash
curl -X GET https://api.example.com/users/42
```

小さなExpress RESTエンドポイント:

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

### 魅力的な理由

- そのセマンティクスは、すべてのクライアントライブラリで十分に理解されている
- HTTPキャッシュ、ステータスコード、`Content-Type` ネゴシエーションが組み込み
- 後方互換性のあるオープンエコシステムとAPIゲートウェイ
- 非常に簡単に始められる

### 苦手なところ

- クライアントがすべてのデータを取得するまでに**複数のラウンドトリップ**が必要になることがある
- **過剰フェッチ**と**過少フェッチ**が現れやすい
- 任意のOpenAPI定義以外に正式なスキーマはない
- バージョニングはURLやヘッダーに無理やり追加されることが多い
- リソースモデルは複雑なミューテーションをカバーしようとすると、たびたび崩れかける

## 3. GraphQL

### GraphQLとは

GraphQLは2012年にFacebookで生まれ、2015年に公開されました。リソースではなく、グラフ上の**フィールド**に焦点を当てます。単一のエンドポイントがクエリを受け取り、要求された内容を正確に返します。それ以上でもそれ以下でもありません。

- **単一エンドポイント**（通常は`/graphql`）
- **強力なスキーマ**: 型、フィールド、引数、リレーション
- **宣言的**: クライアントが必要とするフィールドを正確に表現する
- **サブスクリプション**により、リアルタイムプッシュが可能
- **イントロスペクション**によって自動ドキュメント化される

クエリ:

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

クライアントが変数を送信する場合:

```json
{ "id": "42" }
```

`graphql` と `express-graphql` を使った最小のNode/Express GraphQLサーバー:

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

### 解決できること

- クライアントがレスポンス形式を制御するため、**過剰フェッチ**が発生しない
- **欠少フェッチ**を防ぐ。単一のラウンドトリップでネストしたリソースを取得できる
- ダイナミックなUIに合う柔軟なデータフェッチを実現できる
- 強力で自己記述的なスキーマを、プロトコルやコード生成の基盤として使える

### 増えるもの

- **サーバー複雑性**: リゾルバは`N+1`問題に対処する必要がある
- **キャッシュが難しくなる**: 個々の`GET`キャッシュが自然ではなくなる
- **セキュリティ対策**: 悪意ある深いネストクエリや高コストなクエリ対策が必要
- **ランタイムロジックの追加**: ページング、複雑度制限、コスト分析など
- **安定したHTTPステータスコードの自動意味論はない**

## 4. gRPC

### gRPCとは

gRPCはGoogleのRPCフレームワーク（2016年）です。リソースやクエリ言語の代わりに、`.proto` ファイルで**リモートプロシージャ**を定義し、**Protocol Buffers**をHTTP/2で送信します。

- **契約ファースト**: `.proto` ファイルがサービスとメッセージを宣言する
- Protocol Buffersによる**バイナリペイロード**
- **HTTP/2**: マルチプレキシング、フロー制御、ヘッダー圧縮
- **4つの実行モード**: unary、server-streaming、client-streaming、双方向ストリーミング
- 12以上の言語に対応する**コード生成**

サービス定義:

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

これを言語プラグインでコンパイルし、ローカルのあたかも関数として呼び出します。Goクライアント:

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

ストリーミング応答を持つサーバーは、同じスタブ生成の数行で実装できます。

### 人気の理由

- サービス間通信とモバイルクライアントに最適
- **高速**: protobufはコンパクトで、HTTP/2が多重化される
- **ストリーミング**がファーストクラスでサポートされる
- 厳格でバージョン管理可能な型付き契約により、多くの言語で一貫したコードが生成できる

### 苦手なところ

- **ブラウザサポートが弱い**。gRPC-Webはまだアプリケーションレベルが発展途上にある
- ペイロードがバイナリのため、**デバッグが困難**
- **リソース/キャッシュのセマンティクスがない**。HTTPキャッシュを失う
- トランスポート機能を再利用するには**HTTP/2が必須**
- 学習曲線と道具立てが複雑になる

## 5. 比較

| 次元 | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| **メンタルモデル** | リソース（資源） | フィールドのグラフ | ビューシーシャルなリモートプロシージャ |
| **契約** | 任意（OpenAPI） | 必須、型付きスキーマ | 必須の`.proto`スキーマ |
| **ペイロード** | JSON/XML、人間可読 | JSON的、クライアントに合わせた形 | バイナリのProtocol Buffers |
| **トランスポート** | HTTP/1.1、しばしばHTTP/2 | HTTP/1.1、HTTP/2 | HTTP/2（必須） |
| **プロトコルメソッド** | GET、POST、PUT、PATCH、DELETE | クエリ、ミューテーション、サブスクリプション | unary、client/server/双方向sched stream |
| **エンドポイントモデル** | リソースごとに多数のURL | 単一エンドポイント | 完全修飾された多数のメソッド名 |
| **キャッシュ** | HTTPレベル、CDNに強い | より複雑（クライアント内部、persisted queries） | 標準なし。上位レイヤーで構築が必要 |
| **ストリーミング** | SSE/WSが必要 | サブスクリプション | ファーストクラス |
| **プレイグラウンド** | Webブラウザ | ブラウザ（GraphiQL） | gRPCツールのみ |
| **バージョニング** | 任意やなし、リソース追加で対応 | 非推奨化を通じてスキーマを進化 | 互換性チェックでprotoを変更 |
| **最適な用途** | パブリックWeb API | クライアント駆動のUI構築、BFF | ストリーミングを伴うサービス間通信 |

## 6. 実際のパフォーマンス

実際に役に立つパフォーマンス比較は、常に環境依存です。ワークロード、ハードウェア、メッセージサイズ、プログラミング言語、クライアント側とサーバー側のタイムアウトに依存します。

それでも、広く観察されている原則があります。

- **gRPCは高トラフィックでは通常速い**: protobufのエンコーディングはJSONよりコンパクトで、HTTP/2はマイトウェアを回避し、コード生成によって解析のオーバーヘッドが減る。
- **GraphQLはネットワークペイローを削除する**: 要求されたフィールドだけを返すため、モバイルでのデータ量を大幅に減らす良いケースがあります。悪いケースでは、パーサー、コスト分析、DataLoaderの複雑さが増します。
- **RESTはJSONキャッシュ/CDNパターンにおいてエッジで良い結果を出し得る**が、フロントエンドのためには複数のラウンドトリップと大きなペイロードのコストを払うことになります。
- **損益分岐点は**、各リクエストサイズ、ページング戦略、HTTP/2の有無、接続再利用によって変化します。

特定システムの数値見積もりが必要なら、自分でサービスをベンチマークしてください。簡単な実験で十分です。同じエンドポイントをREST JSONとgRPCで同じクラスタに公開します。

1. 同じペイロードで何千ものリクエストを送る。
2. 50パーセンタイル/99パーセンタイルのレイテンシと総スループットを測定する。
3. 大きなJSONドキュメント（10〜100KB）と小さなJSONドキュメントの両方を使う。

これにより、一般的なブログ表よりも関連性の高いデータが得られます。

## 7. バリエーション戦略

### REST

RESTはバージョニングの仕組みを規定していません。一般的なパターン:

- URLバージョニング: `/v1/users/42`、`/v2/users/42`
- Acceptヘッダーバージョニング: `Accept: application/json;version=2`
- リソースの拡張: 壊さずにフィールドを追加するだけ

公開REST APIのベストプラクティスは、すべてを後方互換に保ち、新しいフィールドは後方互換に追加し、破壊的な変更に対してのみバージョンを付けることです。

### GraphQL

GraphQLはエンドポイントのバージョン番号を意図的に避けます。スキーマ自体が契約です。公式のアプローチは**進化可能なスキーマ**です:

- フィールドと新しい型を追加的に増やす
- フィールドの廃止は`@deprecated`を使う:
  ```graphql
  type User {
    name: String
    legacyName: String @deprecated(reason: "Use name")
  }
  ```
- 非推奨のフィールドがメジャーリリースで削除されるまで、古いクライアントは動作し続ける。

このアプローチはクライアントを自分で制御している場合に有効です。外部ベンダーに提供する公開GraphQL APIでは非常に制約が強くなることもあります。レスポンスの変更すべてが全エコシステムのレビューを通らなければなりません。

### gRPC

gRPCのバージョニングはprotoパッケージの名前空間に組み込まれています:

```proto
// 旧サービス定義
package shelf.v1;

message GetBookRequest {
  string id = 1;
}
```

```proto
// 同じパッケージで進化したスキーマ
message GetBookRequest {
  string id = 1;
  string locale = 2; // 追加
}
```

安全なProtocol Buffersのための規則:

- フィールドを削除してはならない
- フィールド番号を再利用しない
- フィールドの型を変更しない
- 新しいサービスバージョンは新しいパッケージ名で追加する: `shelf.v1`、`shelf.v2`

クリーンなgRPC戦略は、古いprotoを新しいパッケージにインポートし、`UnknownFields`? をレイヤーしてルーティングするエンドポイントを追加することです:

```proto
service ShelfService {
  rpc GetBook (shelf.v1.GetBookRequest) returns (shelf.v1.Book);
  rpc GetBookV2 (shelf.v2.GetBookRequest) returns (shelf.v2.Book);
}
```

gRPCではCIで破壊的変更を検出するために、`protolock`や`buf breaking`も利用できます。

## 8. トレードオフと判断基準

選択は、**クライアント**、**ワイヤーフォーマート**、**チーム**、**キャッシュ要件**、**ストリーミング要件**に依存します。

### 次の場合はRESTを選択

- APIが公開向け、または他社のクライアントが利用する場合
- 広範なキャッシュ層とCDN対応が必要な場合
- 数マイクロ秒のレイテンシーよりもシンプルさと統一ツールが重要な場合
- リソースがドメイン中心でCRUDに近い場合
- 単一のUI/ポリタルではなく、APIエコシステムを構築している場合

### 次の場合はGraphQLを選択

- クライアントが可変データ要求を持つインタラクティブUI（Web/モバイル）の場合
- React/Apolloクライアントがきめ細かなデータのために `useQuery` にすでに依存している場合
- 複数のバックエンドサービスを1つのコントラクトに集合させる必要がある場合
- リアルタイムサブスクリプションとUIの削減を重要視する場合
- キャッシュ、ローディング、セキュリティを取り扱える規模のチームがある場合

### 次の場合はgRPCを選択

- バックエンド間やインフラ間の通信がほぼすべての場合
- 高いスループット、小さなペイロードサイズ、ストリーミングが必要な場合
- ポリグロットなバックエンドクライアントがあり、すでにProtocol Buffersを使っている場合
- 自動コードスタブによるファーストクラスのコントラクト生成が必要な場合
- ブラウザサポートが問題ではない場合（クラウドAPIゲートウェイやgRPC-Webラッパーを使える）

### ハイブリッドパターン

それぞれの世界は相互排他ではありません。現代アーキテクチャではよく次のような構成を使います:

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

このパターンでは:

- 外部クライアントは安定したGraphQL APIを利用する
- GraphQLサーバーはgRPCを介してマイクロサービス層からデータをロードする
- 内部サービスチームはGraphQLの設計変更なく、`.proto`上でより高速に基本することができる

もう1つの一般的なパターンは、既存のレガシーシステムの前にはREST、サーバーアプリケーション間はgRPC、クライアント向けBFF層だけGraphQLという構成です。

## 9. ベストプラクティス

**世に送り出すAPI全体に対して:**

- まず*クライアントの種類*を書く。ブラウザ、モバイルアプリ、バックエンドサービス、サードパーティのどれか?
- ページングを明示する。RESTではカーソグまたはページトークン、GraphQLではRelay方式のconnection、gRPCではprotoに`next_page_token`を含める。
- レート制限と複雑度制限を実施する。GraphQLでは最大クエリ深さと計算コストを制限し、RESTでは標準HTTPレート制限ヘッダーを使用する。
- トレーシングと分散コンテキスト伝播を提供する。HTTPヘッダ（`traceparent`、`baggage`）またはgRPCメタデータを使う。
- 決定的なエラーコードを使う。テキストだけでなく。例:
  ```json
  {
    "error": {
      "code": "USER_NOT_FOUND",
      "message": "User 42 does not exist."
    }
  }
  ```
- フィールドを追加する前に契約を文書化する。RESTのOpenAPI、GraphQLならリポジトリ内のスキーマ、gRPCなら`.proto`内のdocコメント。
- 変更が破壊的であるかどうかをCIで明示できるようにする。gRPCでは`buf breaking`、OpenAPIでは`openapi-diff`、GraphQLではカスタムスキーマdiffまたは集中管理されたintrospectionスナップショット。

### RESTの場合

- 適切なHTTPステータスコードを使う: `200`、`201`、`204`、`304`、`400`、`401`、`404`、`409`、`429`、`500`。
- キャッシュを意図的に使う。`Cache-Control`、`ETag`、`Last-Modified`をGETレスポンスに設定する。
- 破壊的変更時には（URLまたはAcceptヘッダ）を付ける。
- `/user/activate`のようなRPC的な操作を無理に`/users/:id`に押し込めず、`PATCH`で`status`を変更する。

### GraphQL

- ワイヤ上の相変わらず大きいクエリを避けるため、persisted queries (APQ) を使用する。
- コスト分析を実装する。最大クエリ範囲深さ/複雑度を設定し、し過大な入力を受け付けない。
- DataLoader を使用して`N+1`問題を防ぐ。
- GraphQLはサーバー側のビジネスロジックの代わりではない。動作は常にサーバーに書く。

### gRPC

- 新しいサービスではワイヤ契約をパッケージバージョンに固定的し、CIでproto互換性を確認する。
- 大きなリストではUnaryの巨大メッセージではなく、サーバーストリーミングなどシンプルな方式を使う。
- すべてのRPCハンドラでデッドラインとコンテキストキャンセルを尊重する。
- ブラウザ向けの資格情報も受け付けるRESTエンドポイントも必要なら、クライアントに`connect-go`やgRPCゲートウェイを使う。

## 10. まとめ

- **REST**は幅広い互換性、HTTPキャッシュ、成熟したエコシステムを提供します。
- **GraphQL**はクライアントが定義するレスポンス形式、強い型付きイントロスペクション、効率的なUIデータ・フェッチを提供します。
- **gRPC**は内部通信の妥協ないパフォーマンス、バイナリのコンパクト、ストリーミング、厳密なコントラクトを提供します。

この3つはすべて、本番システムの異なる部分で優先的に検討されるべき優れた選択肢です。最善の選択は人気投票ではなく、自分のクライアントが誰か、ワイヤーの予算条件、必要な契約の柔軟性、各プロトコルを自分のプラットフォームで運用するコストに基づくべきです。

ハイブリッドパターンを積極的に使いましょう。インタラクティブUIにはGraphQL BFF、公開デベロッパーAPIにはREST、内部マイクロサービス間のファブリックにはgRPCを組み合わせれば、三者三様の長所を活かせます。