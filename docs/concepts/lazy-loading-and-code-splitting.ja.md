---
title: "遅延読み込みとコード分割：開発者向けガイド"
description: "重要度の低いリソースの読み込みを遅延させ、JavaScriptバンドルを小さなチャンクに分割して、初期ページ読み込み時間を短縮し、Webパフォーマンスを向上させるテクニック。"
created: 2026-08-10
tags:
  - performance
  - javascript
  - react
  - bundlers
status: draft
---

# 遅延読み込みとコード分割

## 概要

**遅延読み込み（Lazy Loading）** は、リソースの取得と初期化を、実際に必要になるまで延期する戦略です。ブラウザやアプリケーションは、すべてのスクリプト、画像、コンポーネントを先にダウンロードするのではなく、要求に応じてリソースを取得します。

**コード分割（Code Splitting）** は、JavaScriptアプリケーションで遅延読み込みを実用的にする仕組みです。バンドラー（webpack、Vite、Rollup）は、単一のモノリシックなバンドルを、以下のことが可能な小さなチャンクに分割します。

- ルートにアクセスしたときやコンポーネントがマウントされたときにオンデマンドで読み込む
- 並行して取得する
- 独立してキャッシュし、変更されていないコードを再ダウンロードしないようにする

これら2つのテクニックは通常一緒に使われます。コード分割がチャンクを作成し、遅延読み込みがいつ取得するかを決定します。

## 重要性

ブラウザに配信されるJavaScriptの1キロバイトごとに、ページが操作可能になるまでにダウンロード、解析、コンパイル、実行が必要です。大規模なアプリケーションでは、この直列的なコストが読み込み体験を支配します。

| 指標 | 遅延読み込みの影響 |
|---|---|
| **Time to Interactive（TTI）** | 初期に解析・実行されるJSが減るため短縮される |
| **Largest Contentful Paint（LCP）** | 巨大なスクリプトによってクリティカルパスのHTML/CSSがブロックされなければ改善する |
| **初期バンドルサイズ** | メガバイトから数百キロバイトに減る |
| **帯域幅** | 低速ネットワークのユーザーは使用分だけダウンロードする |
| **キャッシュ効率** | ベンダーコードとアプリコードは変更頻度が異なるため、それぞれを独立してキャッシュできる |

典型的なシングルページアプリケーション（SPA）は、すべてのルート、グラフライブラリ、エディタコンポーネントを1つのバンドルで配信します。ほとんどのユーザーはほとんどのルートにアクセスしません。コード分割が排除するのは、まさにこの無駄です。

## バンドラーはどのようにコードを分割するのか

最新のバンドラーはモジュールグラフを解析し、モジュールをチャンクにグループ化します。最も一般的な分割ポイントは次の3つです。

1. **ルート境界** — ルートごとに1つのチャンク
2. **コンポーネント境界** — 重いコンポーネント（エディタ、グラフ、3Dビューア）は専用のチャンクに
3. **ベンダー境界** — サードパーティライブラリをアプリケーションコードから分離

```text
Before: one giant bundle                    After: code splitting

┌──────────────────────────────┐            ┌─────────┬──────────┬──────────┐
│ app code                     │            │ app     │  /home   │  /admin  │
│ all routes                   │   ──────▶  │ shell   │  chunk   │  chunk   │
│ chart library                │            ├─────────┴──────────┴──────────┤
│ rich text editor             │            │ vendor: react, react-dom      │
│ vendor (react, lodash, ...)  │            └───────────────────────────────┘
└──────────────────────────────┘
```

```text
Request timeline without lazy loading:

Browser ── fetch app.js (320 KB) ── parse ── compile ── execute ── interactive
         │<──────────────────────── 3.2 s ────────────────────────▶│

With lazy loading:

Browser ── fetch app.js (80 KB) ── parse ── execute ── interactive
         │<──── 0.9 s ────▶│       ...later, on navigation:
                                  fetch /admin chunk (40 KB) on demand
```

## 核となるテクニック: 動的 `import()`

ES2020の動的 `import()` 関数は、モジュールの `Promise` を返します。バンドラーはすべての動的インポートを自動的にコード分割の境界として扱います。

```js
// Static import: always included in the initial bundle
import { renderReport } from './report.js';

// Dynamic import: fetched only when called
async function openReport(reportId) {
  const { renderReport } = await import('./report.js');
  renderReport(reportId);
}
```

同じパターンはあらゆるリソースに有効です:

```js
async function loadLocale(lang) {
  const messages = await import(`./locales/${lang}.json`);
  i18n.addMessages(lang, messages);
}
```

### バンドラーのパス制約

バンドラーはモジュールグラフを静的に解析する必要があるため、動的インポートは任意の実行時変数を使用できません。

```js
// ✅ Statically analyzable — works in webpack and Vite
const page = await import(`./pages/${pageName}.js`);

// ❌ Arbitrary variable — bundler cannot build the dependency graph
const path = getPathFromServer();
const page = await import(path);
```

Viteは動的ルートマップ用のグロブAPIを提供します:

```js
// vite.config-aware, at module scope:
const pages = import.meta.glob('./pages/*.js');

function loadPage(name) {
  const loader = pages[`./pages/${name}.js`];
  return loader();
}
```

## Reactでのコンポーネントの遅延読み込み

React 16.6+ は、`React.lazy` と `Suspense` によるコンポーネントの遅延読み込みを正式にサポートしています。`React.lazy` は動的インポートを返す関数を受け取り、`Suspense` はチャンクの読み込み中にフォールバックをレンダリングします。

```jsx
// HeavyChart.js  — exported as the default export
export default function HeavyChart({ data }) {
  // renders an expensive charting library
}

// App.jsx
import { lazy, Suspense, useState } from 'react';

const HeavyChart = lazy(() => import('./HeavyChart'));

export default function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <main>
      <h1>Quarterly Report</h1>
      <button onClick={() => setShowChart(true)}>Show chart</button>
      {showChart && (
        <Suspense fallback={<div>Loading chart…</div>}>
          <HeavyChart />
        </Suspense>
      )}
    </main>
  );
}
```

### 名前付きエクスポートには薄いラッパーが必要

`React.lazy` は、解決されたモジュールに `default` エクスポートがあることを期待します。名前付きエクスポートの場合は、最初にモジュールをマッピングします:

```jsx
// HeavyChart.js
export const HeavyChart = () => { /* ... */ };

// App.jsx
const HeavyChart = lazy(() =>
  import('./HeavyChart').then((m) => ({ default: m.HeavyChart }))
);
```

### エラーハンドリング

チャンクの読み込みは失敗する可能性があります。ネットワークが切断されたり、新しいデプロイで古いチャンクのURLが無効になったりします。遅延境界をエラーバウンダリでラップしてください:

```jsx
import { Component } from 'react';

class ChunkErrorBoundary extends Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <button onClick={() => window.location.reload()}>Reload</button>;
    }
    return this.props.children;
  }
}
```

## ルートベースの分割

最も効果的な分割ポイントはルーターです。ユーザーが訪れていないルートのコードをダウンロードさせてはいけません。

```jsx
import { lazy, Suspense } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';

const Home = lazy(() => import('./routes/Home'));
const Reports = lazy(() => import('./routes/Reports'));
const Admin = lazy(() => import('./routes/Admin'));

export default function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<div>Loading page…</div>}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/reports" element={<Reports />} />
          <Route path="/admin" element={<Admin />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

これで `/reports` と `/admin` は、ユーザーがそのルートに移動したときだけ取得されます。初期読み込みでは、シェルとホームルートだけが配信されます。

## フレームワークレベルの分割

### Next.js — `next/dynamic`

Next.jsはファイルレベルで自動的にコード分割します。クライアント専用コンポーネントには `next/dynamic` を使用します:

```jsx
// components/Dashboard.jsx
import dynamic from 'next/dynamic';

const MapView = dynamic(() => import('./MapView'), {
  loading: () => <p>Loading map…</p>,
  ssr: false, // renders client-side only
});

export default function Dashboard() {
  return <MapView />;
}
```

### webpackのマジックコメント

webpack（またはNext.js）では、マジックコメントでチャンクの命名と読み込み動作を制御します:

```js
const Editor = lazy(() =>
  import(/* webpackChunkName: "editor" */ './Editor')
);

// Priority hints
import(/* webpackPreload: true */ './CriticalModal');   // fetch in parallel with parent chunk
import(/* webpackPrefetch: true */ './Pagination');     // fetch during idle time
```

## バンドラーの設定

### Vite

Viteは標準で動的インポートをコード分割します。設定は不要です。明示的にベンダーをグループ化するには:

```js
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
        },
      },
    },
  },
});
```

### webpack 5

`splitChunks` を設定してベンダーや共通モジュールを共有し、長期キャッシュにはコンテンツハッシュを使用します:

```js
// webpack.config.js
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
  },
  optimization: {
    splitChunks: {
      chunks: 'all', // split async and sync imports
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendor',
          chunks: 'all',
        },
      },
    },
  },
};
```

## メディアの遅延読み込み

JavaScriptだけがすべてではありません。大きな画像、動画、iframeもレンダリングをブロックし、帯域幅を消費します。

### ネイティブの `loading="lazy"`

最新のブラウザは、JavaScriptなしで画像とiframeの遅延読み込みをサポートしています:

```html
<img src="chart.png" loading="lazy" width="800" height="500" alt="Revenue chart">
<iframe src="https://player.example.com/video" loading="lazy" title="Demo video"></iframe>
```

レイアウトシフトを防ぎスペースを確保するため、必ず `width` と `height` を含めてください。

### IntersectionObserverによるフォールバック

より細かい制御が必要な場合は、メディアがビューポートに近づいたときに読み込みます:

```js
const lazyImages = document.querySelectorAll('img[data-src]');

const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        const img = entry.target;
        img.src = img.dataset.src;
        img.removeAttribute('data-src');
        observer.unobserve(img);
      }
    });
  },
  { rootMargin: '200px' } // start loading slightly before it enters the viewport
);

lazyImages.forEach((img) => observer.observe(img));
```

### 動画のポスターとpreload

```html
<video preload="none" poster="poster.jpg" controls>
  <source src="clip.mp4" type="video/mp4">
</video>
```

`preload="none"` は、ユーザーが再生ボタンを押すまでブラウザが動画データを取得しないようにします。

## プリロードとプリフェッチ

遅延読み込みは *初期* の作業を減らしますが、 *次に* 取得するものをブラウザに指示することもできます。

```html
<!-- Preload: critical for the current navigation, fetch immediately -->
<link rel="modulepreload" href="/assets/editor.4f2a9c.js">

<!-- Prefetch: likely for the next navigation, fetch during idle time -->
<link rel="prefetch" href="/assets/reports.b7e31d.js">
```

プリロードは、次の操作が発生したときのウォーターフォールを避けるために、初期読み込みの削減効果をいくらか犠牲にします。使用は控えめに、ユーザーがすぐに必要とする可能性が高いチャンクだけに限定してください。

## トレードオフと落とし穴

| 落とし穴 | 影響 | 対策 |
|---|---|---|
| **分割しすぎ** | 数百の小さなチャンクがリクエストオーバーヘッドを生み、ネットワークを圧迫する | まずルートレベルで分割する; 約1〜2KB未満のチャンクは統合する |
| **読み込みのウォーターフォール** | 別のチャンクに依存するチャンクは、逐次的なラウンドトリップを引き起こす | 重要なチャンクを `modulepreload` する; チャンクの深さを浅く保つ |
| **読み込み中UIのちらつき** | ユーザーはコンテンツの代わりにスピナーを見る | スケルトンスクリーン; チャンク読み込み中に高速なフォールバックを表示する |
| **古いチャンクエラー** | デプロイ後、開いているタブで古いチャンクURLが404になる | コンテンツハッシュ付きファイル名; 再読み込みを促すエラーバウンダリ |
| **SEOリスク** | 完全にクライアント側でレンダリングされる遅延ルートはクロールされない可能性がある | 公開マーケティングルートにはSSR/SSG（Next.js、Remix）を使用する |
| **バンドル分析の負担** | チームが何がどこにあるのか把握できなくなる | CIでバンドルサイズ予算を維持する; ビジュアライザで確認する |

### ウォーターフォールの例

```text
Route-based split with shared dependencies:

main.js ────────────┐
                    ▼
           /reports chunk ────────┐
                                  ▼
                        vendor (react) chunk

Three sequential requests instead of one.
Fixing: preload the vendor chunk, or place <script modulepreload> for it.
```

## ベストプラクティス

1. **まずルート境界で分割する。** 最小の複雑さで最大の効果が得られます。
2. **次に重いコンポーネントの葉を分割する** — ユーザー操作後にのみ表示されるグラフライブラリ、エディタ、3Dビューア、PDFビューアなど。
3. **ベンダーチャンクは安定させる。** サードパーティライブラリを別グループにし、アプリコードが変更されてもハッシュが変わらないようにします。逆も同様です。
4. **パフォーマンス予算を設定する。** 一般的な出発点は、初期ルートのJavaScriptをgzip圧縮で200KB以下にすることです。
5. **次の操作に必要なものをプリロードする。** ユーザーがモーダルを開くボタンにホバーしたら、そのチャンクをプリロードします。
6. **チャンクの失敗に対処する。** 遅延境界は常にエラーバウンダリでラップします。
7. **コンテンツハッシュを使用する。** `[contenthash]` ファイル名により、CDNはコンテンツが実際に変更されるまでチャンクをキャッシュし続けます。
8. **小さなモジュールの分割は避ける。** 分割は無料ではありません。各チャンクはリクエストを消費します。モジュールが数キロバイト未満の場合は、親バンドルに残します。
9. **`loading="lazy"` と `width`/`height` を指定してメディアを遅延読み込みし、** レイアウトシフトを防ぎます。
10. **スロットリングされたネットワークで測定する。** Chrome DevToolsの「Slow 4G」とCPUスロットリングでテストしてください。デスクトップのブロードバンドでは、ほとんどのパフォーマンス問題が隠れてしまいます。

## 効果の測定

分割が実際に効果があることを検証してください。本番で使うものと同じツールチェーンを使用します:

```bash
# webpack — emit a stats file and visualize
npx webpack --profile --json > dist/stats.json
npx webpack-bundle-analyzer dist/stats.json

# Vite — visualize the build output
npx vite-bundle-visualizer
```

以下の指標を変更前後で追跡してください:

- **初期JSサイズ**（gzip圧縮後） — エントリだけでなく、ルートごとに確認
- **LCP** — 横ばいか改善しているべき
- **INP / TBT** — 事前に実行されるコードが減るため、操作遅延が低下する
- **リクエスト数** — 分割しすぎによる劣化に注意
- **2回目読み込みのキャッシュ時間** — ベンダーチャンクにより再訪がほぼ瞬時になるはず

CIでのLighthouse（Core Web Vitalsのアサーション）は、ルートが追加されたときの劣化を防ぐ良い方法です。

## 使うべきでない場合

- **gzip圧縮で約50KB未満の小さなアプリケーション**：分割はリクエストオーバーヘッドを増やすだけで、測定可能なメリットはありません。
- **コンテンツの大部分が静的HTMLであるサーバーレンダリングのマーケティングページ**：ページシェルではなく、インタラクティブな拡張部分だけを遅延読み込みします。
- **ネットワークなしで完全に利用できる必要があるオフラインファーストのアプリ**：クリティカルパスをバンドルし、サービスワーカーでキャッシュすることを検討してください。

## 関連資料

- [MDN: 動的 import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
- [React Docs: コード分割](https://react.dev/reference/react/lazy)
- [webpack: コード分割](https://webpack.js.org/guides/code-splitting/)
- [Vite: 動的インポートとビルド出力](https://vite.dev/guide/features#dynamic-import)
- [Next.js: next/dynamic](https://nextjs.org/docs/pages/building-your-application/optimization/lazy-loading)
- [web.dev: 画像と動画の遅延読み込み](https://web.dev/articles/lazy-loading-images)