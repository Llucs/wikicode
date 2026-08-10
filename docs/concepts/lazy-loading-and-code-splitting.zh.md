---
title: "懒加载与代码分割：开发者指南"
description: "推迟加载非关键资源并将 JavaScript 包拆分为更小的代码块，以减少初始页面加载时间并提升 Web 性能的技术。"
created: 2026-08-10
tags:
  - performance
  - javascript
  - react
  - bundlers
status: draft
---

# 懒加载与代码分割

## 这是什么

**懒加载**是一种策略，将资源的获取和初始化推迟到真正需要时。浏览器或应用不会一次性下载所有脚本、图片和组件，而是按需请求这些资源。

**代码分割**是让懒加载在 JavaScript 应用中成为现实的机制。打包器（webpack、Vite、Rollup）会获取一个单一的大型包，并将其拆分为更小的代码块，这些代码块可以：

- 在访问路由或组件挂载时按需加载
- 并行获取
- 独立缓存，使未更改的代码永远不会被重新下载

这两种技术通常一起出现：代码分割创建代码块，而懒加载决定何时获取它们。

## 为什么重要

发送到浏览器的每一千字节 JavaScript 都必须在下载后经过解析、编译和执行，页面才能变为可交互状态。对于大型应用而言，这一串行成本主导了加载体验。

| 指标 | 懒加载的影响 |
|---|---|
| **交互时间（TTI）** | 缩小，因为初始解析/执行的 JS 更少 |
| **最大内容绘制（LCP）** | 当关键路径上的 HTML/CSS 不被庞大的脚本阻塞时，得到改善 |
| **初始包体积** | 从数 MB 降至数百 KB |
| **带宽** | 慢速网络上的用户只下载他们使用的内容 |
| **缓存效率** | 供应商与应用代码的更新频率不同，因此可以分别缓存 |

一个典型的单页应用（SPA）会将所有路由、图表库和编辑器组件打包到一个包中。而大多数用户根本不会访问大多数路由。代码分割消除的正是这种浪费。

## 打包器如何分割代码

现代打包器会分析你的模块依赖图，并将模块分组为代码块。最常见的三种分割点是：

1. **路由边界** — 每个路由一个代码块
2. **组件边界** — 重量级组件（编辑器、图表、3D 查看器）拥有自己的代码块
3. **供应商边界** — 第三方库与应用代码分离

```text
之前：一个巨型包                        之后：代码分割

┌──────────────────────────────┐            ┌─────────┬──────────┬──────────┐
│ 应用代码                     │            │ 应用    │  /home   │  /admin  │
│ 所有路由                     │   ──────▶  │ 外壳    │  代码块  │  代码块  │
│ 图表库                       │            ├─────────┴──────────┴──────────┤
│ 富文本编辑器                 │            │ 供应商：react、react-dom      │
│ 供应商（react、lodash...）   │            └───────────────────────────────┘
└──────────────────────────────┘
```

```text
不使用懒加载的请求时间线：

浏览器 ── 获取 app.js（320 KB）── 解析 ── 编译 ── 执行 ── 可交互
         │<──────────────────────── 3.2 秒 ────────────────────────▶│

使用懒加载：

浏览器 ── 获取 app.js（80 KB）── 解析 ── 执行 ── 可交互
         │<──── 0.9 秒 ────▶│        ...稍后，在导航时：
                                  按需获取 /admin 代码块（40 KB）
```

## 核心技巧：动态 `import()`

ES2020 的动态 `import()` 函数会返回一个模块的 `Promise`。打包器会将每个动态导入自动视为代码分割边界。

```js
// 静态导入：始终包含在初始包中
import { renderReport } from './report.js';

// 动态导入：仅在调用时获取
async function openReport(reportId) {
  const { renderReport } = await import('./report.js');
  renderReport(reportId);
}
```

同样的模式适用于任何资源：

```js
async function loadLocale(lang) {
  const messages = await import(`./locales/${lang}.json`);
  i18n.addMessages(lang, messages);
}
```

### 打包器的路径限制

打包器必须静态分析模块依赖图，因此动态导入不能使用任意的运行时变量。

```js
// ✅ 可静态分析 — 在 webpack 和 Vite 中都能工作
const page = await import(`./pages/${pageName}.js`);

// ❌ 任意变量 — 打包器无法构建依赖图
const path = getPathFromServer();
const page = await import(path);
```

Vite 提供了一个 glob API 用于动态路由映射：

```js
// 在模块作用域内，可感知 vite.config：
const pages = import.meta.glob('./pages/*.js');

function loadPage(name) {
  const loader = pages[`./pages/${name}.js`];
  return loader();
}
```

## 在 React 中懒加载组件

React 16.6+ 通过 `React.lazy` 和 `Suspense` 实现了组件懒加载的规范化。`React.lazy` 接受一个返回动态导入的函数，而 `Suspense` 在代码块加载时渲染一个回退内容。

```jsx
// HeavyChart.js — 以默认导出导出
export default function HeavyChart({ data }) {
  // 渲染一个昂贵的图表库
}

// App.jsx
import { lazy, Suspense, useState } from 'react';

const HeavyChart = lazy(() => import('./HeavyChart'));

export default function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <main>
      <h1>季度报告</h1>
      <button onClick={() => setShowChart(true)}>显示图表</button>
      {showChart && (
        <Suspense fallback={<div>正在加载图表…</div>}>
          <HeavyChart />
        </Suspense>
      )}
    </main>
  );
}
```

### 命名导出需要薄包装

`React.lazy` 期望解析后的模块具有 `default` 导出。对于命名导出，请先映射模块：

```jsx
// HeavyChart.js
export const HeavyChart = () => { /* ... */ };

// App.jsx
const HeavyChart = lazy(() =>
  import('./HeavyChart').then((m) => ({ default: m.HeavyChart }))
);
```

### 错误处理

代码块可能加载失败——网络中断，或新部署使旧代码块 URL 失效。请将懒加载边界包裹在错误边界中：

```jsx
import { Component } from 'react';

class ChunkErrorBoundary extends Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <button onClick={() => window.location.reload()}>重新加载</button>;
    }
    return this.props.children;
  }
}
```

## 基于路由的代码分割

杠杆效应最高的分割点是路由器：用户绝不应该下载他们尚未访问过的路由的代码。

```jsx
import { lazy, Suspense } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';

const Home = lazy(() => import('./routes/Home'));
const Reports = lazy(() => import('./routes/Reports'));
const Admin = lazy(() => import('./routes/Admin'));

export default function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<div>正在加载页面…</div>}>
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

现在，`/reports` 和 `/admin` 仅在用户导航到它们时才会被获取。初始加载只交付应用外壳加首页路由。

## 框架层面的代码分割

### Next.js — `next/dynamic`

Next.js 在文件层面自动进行代码分割。对于仅客户端组件，请使用 `next/dynamic`：

```jsx
// components/Dashboard.jsx
import dynamic from 'next/dynamic';

const MapView = dynamic(() => import('./MapView'), {
  loading: () => <p>正在加载地图…</p>,
  ssr: false, // 仅客户端渲染
});

export default function Dashboard() {
  return <MapView />;
}
```

### Webpack 魔法注释

使用 webpack（或 Next.js）时，魔法注释可以控制代码块的命名和加载行为：

```js
const Editor = lazy(() =>
  import(/* webpackChunkName: "editor" */ './Editor')
);

// 优先级提示
import(/* webpackPreload: true */ './CriticalModal');   // 与父代码块并行获取
import(/* webpackPrefetch: true */ './Pagination');     // 在空闲时间获取
```

## 打包器配置

### Vite

Vite 开箱即用地对动态导入进行代码分割——无需任何配置。若想显式地分组供应商代码：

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

设置 `splitChunks` 以共享供应商和公共模块，并使用内容哈希实现长期缓存：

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
      chunks: 'all', // 分割异步和同步导入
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

## 懒加载媒体资源

JavaScript 只是其中的一部分。大型图片、视频和 iframe 也会阻塞渲染并消耗带宽。

### 原生 `loading="lazy"`

现代浏览器支持无需 JavaScript 即可对图片和 iframe 进行懒加载：

```html
<img src="chart.png" loading="lazy" width="800" height="500" alt="收入图表">
<iframe src="https://player.example.com/video" loading="lazy" title="演示视频"></iframe>
```

始终包含 `width` 和 `height`，以预留空间并防止布局偏移。

### IntersectionObserver 回退方案

为了更精细的控制，可以在媒体接近视口时加载：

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
  { rootMargin: '200px' } // 在进入视口前就开始加载
);

lazyImages.forEach((img) => observer.observe(img));
```

### 视频海报与 preload

```html
<video preload="none" poster="poster.jpg" controls>
  <source src="clip.mp4" type="video/mp4">
</video>
```

`preload="none"` 会阻止浏览器在用户按下播放键之前获取视频数据。

## 预加载与预获取

懒加载减少了*初始*工作量，但你也可以指导浏览器接下来应获取什么内容。

```html
<!-- 预加载：对当前导航至关重要，立即获取 -->
<link rel="modulepreload" href="/assets/editor.4f2a9c.js">

<!-- 预获取：可能是下一次导航会用到，在空闲时间获取 -->
<link rel="prefetch" href="/assets/reports.b7e31d.js">
```

预加载会牺牲一些初始加载的节省，以避免下一次交互时出现瀑布式请求。请谨慎使用——只用于用户极有可能很快需要的代码块。

## 权衡与陷阱

| 陷阱 | 后果 | 缓解措施 |
|---|---|---|
| **过度分割** | 数百个小代码块导致请求开销并冲击网络 | 首先在路由层级分割；合并小于约 1–2 KB 的代码块 |
| **加载瀑布** | 一个导入另一个代码块的代码块会导致串行往返 | `modulepreload` 关键代码块；保持代码块层级浅 |
| **加载界面闪烁** | 用户看到加载指示器而不是内容 | 骨架屏；在代码块加载时渲染快速回退内容 |
| **陈旧代码块错误** | 部署后，旧代码块 URL 在打开标签页中返回 404 | 使用内容哈希文件名；带重新加载提示的错误边界 |
| **SEO 风险** | 完全客户端渲染的懒加载路由可能无法被抓取 | 对公开营销路由使用 SSR/SSG（Next.js、Remix） |
| **包分析开销** | 团队难以掌握代码分布 | 在 CI 中保持包体积预算；用可视化工具审查 |

### 瀑布流示例

```text
基于路由的代码分割及其共享依赖：

main.js ────────────┐
                    ▼
           /reports 代码块 ────────┐
                                  ▼
                        供应商（react）代码块

三个串行请求，而非一个。
修复方式：预加载供应商代码块，或为其放置 <script modulepreload>。
```

## 最佳实践

1. **首先在路由边界进行分割。** 它能以最小的复杂度带来最大的收益。
2. **然后分割重量级组件叶子节点**——图表库、编辑器、3D 查看器、PDF 查看器——这些只在用户交互后才出现。
3. **保持供应商代码块稳定。** 将第三方库单独分组，这样应用代码变化时它们的哈希不会改变，反之亦然。
4. **设定性能预算。** 一个常见的起点：初始路由的 gzip 后 JavaScript ≤ 200 KB。
5. **预加载下一次交互需要的内容。** 当用户悬停一个打开模态框的按钮时，预加载该代码块。
6. **处理代码块失败。** 始终将懒加载边界包裹在错误边界中。
7. **使用内容哈希。** `[contenthash]` 文件名允许 CDN 永久缓存代码块，直到内容实际变化。
8. **避免分割过小的模块。** 分割并非没有成本；每个代码块都对应一次请求。如果模块只有几 KB，就把它留在父包中。
9. **使用 `loading="lazy"` 以及 `width`/`height` 懒加载媒体**，以阻止布局偏移。
10. **在限速网络上进行测量。** 使用 Chrome DevTools 的“Slow 4G”和 CPU 节流进行测试；桌面宽带会掩盖大多数性能问题。

## 衡量影响

验证代码分割确实有效。使用与你交付时相同的工具链：

```bash
# webpack — 生成 stats 文件并可视化
npx webpack --profile --json > dist/stats.json
npx webpack-bundle-analyzer dist/stats.json

# Vite — 可视化构建输出
npx vite-bundle-visualizer
```

跟踪以下指标的前后变化：

- **初始 JS 体积**（gzip 后） — 按路由统计，而不只是入口
- **LCP** — 应保持稳定或改善
- **INP / TBT** — 交互延迟更低，因为更少的代码会被立即执行
- **请求数量** — 留意过度分割导致的回归
- **缓存后的二次加载时间** — 供应商代码块应让再次访问几乎瞬间完成

在 CI 中运行 Lighthouse（Core Web Vitals 断言）是在添加路由时防止回归的好方法。

## 何时不应使用

- **微型应用**，gzip 后小于约 50 KB：分割会增加请求开销，却没有可衡量的收益。
- **服务端渲染的营销页面**，其中大部分内容是静态 HTML：只懒加载交互增强部分，而不是页面外壳。
- **离线优先应用**，必须在没有网络时完全可用：考虑将关键路径打包，并通过 Service Worker 缓存它们。

## 延伸阅读

- [MDN：动态 import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
- [React 文档：代码分割](https://react.dev/reference/react/lazy)
- [webpack：代码分割](https://webpack.js.org/guides/code-splitting/)
- [Vite：动态导入和构建输出](https://vite.dev/guide/features#dynamic-import)
- [Next.js：next/dynamic](https://nextjs.org/docs/pages/building-your-application/optimization/lazy-loading)
- [web.dev：图片和视频的懒加载](https://web.dev/articles/lazy-loading-images)