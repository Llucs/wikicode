---
title: "Lazy Loading and Code Splitting: A Developer's Guide"
description: "Techniques for deferring non-critical resources and splitting JavaScript bundles into smaller chunks to reduce initial page load time and improve web performance."
created: 2026-08-10
tags:
  - performance
  - javascript
  - react
  - bundlers
status: draft
---

# Lazy Loading and Code Splitting

## What It Is

**Lazy loading** is a strategy that defers fetching and initializing a resource until it is actually needed. Instead of downloading every script, image, and component up front, the browser or application requests those resources on demand.

**Code splitting** is the mechanism that makes lazy loading practical for JavaScript applications. A bundler (webpack, Vite, Rollup) takes a single monolithic bundle and splits it into smaller chunks that can be:

- loaded on demand when a route is visited or a component mounts
- fetched in parallel
- cached independently so unchanged code is never re-downloaded

These two techniques usually appear together: code splitting creates the chunks, and lazy loading decides when to fetch them.

## Why It Matters

Every kilobyte of JavaScript shipped to the browser must be downloaded, parsed, compiled, and executed before the page becomes interactive. For large applications this serial cost dominates the loading experience.

| Metric | Impact of lazy loading |
|---|---|
| **Time to Interactive (TTI)** | Shrinks, because less JS is parsed/executed initially |
| **Largest Contentful Paint (LCP)** | Improves when critical-path HTML/CSS is not blocked by huge scripts |
| **Initial bundle size** | Drops from megabytes to hundreds of kilobytes |
| **Bandwidth** | Users on slow networks download only what they use |
| **Cache efficiency** | Vendor and app code change at different rates, so each can be cached independently |

A typical single-page application (SPA) ships every route, charting library, and editor component in one bundle. Most users never visit most routes. That waste is what code splitting eliminates.

## How Bundlers Split Code

Modern bundlers analyze your module graph and group modules into chunks. The three most common split points are:

1. **Route boundaries** — one chunk per route
2. **Component boundaries** — heavy components (editors, charts, 3D viewers) get their own chunk
3. **Vendor boundaries** — third-party libraries split away from application code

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

## Core Technique: Dynamic `import()`

The ES2020 dynamic `import()` function returns a `Promise` for a module. Bundlers treat every dynamic import as a code-splitting boundary automatically.

```js
// Static import: always included in the initial bundle
import { renderReport } from './report.js';

// Dynamic import: fetched only when called
async function openReport(reportId) {
  const { renderReport } = await import('./report.js');
  renderReport(reportId);
}
```

The same pattern works for any resource:

```js
async function loadLocale(lang) {
  const messages = await import(`./locales/${lang}.json`);
  i18n.addMessages(lang, messages);
}
```

### Bundler path restrictions

Bundlers must statically analyze the module graph, so dynamic imports cannot use arbitrary runtime variables.

```js
// ✅ Statically analyzable — works in webpack and Vite
const page = await import(`./pages/${pageName}.js`);

// ❌ Arbitrary variable — bundler cannot build the dependency graph
const path = getPathFromServer();
const page = await import(path);
```

Vite provides a glob API for dynamic route maps:

```js
// vite.config-aware, at module scope:
const pages = import.meta.glob('./pages/*.js');

function loadPage(name) {
  const loader = pages[`./pages/${name}.js`];
  return loader();
}
```

## Lazy Loading Components in React

React 16.6+ formalizes component lazy loading with `React.lazy` and `Suspense`. `React.lazy` takes a function that returns a dynamic import, and `Suspense` renders a fallback while the chunk is loading.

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

### Named exports need a thin wrapper

`React.lazy` expects the resolved module to have a `default` export. For named exports, map the module first:

```jsx
// HeavyChart.js
export const HeavyChart = () => { /* ... */ };

// App.jsx
const HeavyChart = lazy(() =>
  import('./HeavyChart').then((m) => ({ default: m.HeavyChart }))
);
```

### Error handling

A chunk can fail to load — the network drops, or a new deployment invalidates the old chunk URL. Wrap lazy boundaries in an error boundary:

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

## Route-Based Splitting

The highest-leverage split point is the router: users should never download code for routes they have not visited.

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

Now `/reports` and `/admin` are fetched only when the user navigates to them. The initial load ships the shell plus the home route.

## Framework-Level Splitting

### Next.js — `next/dynamic`

Next.js code-splits at the file level automatically. For client-only components, use `next/dynamic`:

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

### Webpack magic comments

With webpack (or Next.js), magic comments control chunk naming and loading behavior:

```js
const Editor = lazy(() =>
  import(/* webpackChunkName: "editor" */ './Editor')
);

// Priority hints
import(/* webpackPreload: true */ './CriticalModal');   // fetch in parallel with parent chunk
import(/* webpackPrefetch: true */ './Pagination');     // fetch during idle time
```

## Bundler Configuration

### Vite

Vite code-splits dynamic imports out of the box — no configuration required. For explicit vendor grouping:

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

Set `splitChunks` to share vendor and common modules, and use content hashes for long-term caching:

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

## Lazy Loading Media

JavaScript is only part of the story. Large images, videos, and iframes also block rendering and consume bandwidth.

### Native `loading="lazy"`

Modern browsers support lazy loading for images and iframes with no JavaScript:

```html
<img src="chart.png" loading="lazy" width="800" height="500" alt="Revenue chart">
<iframe src="https://player.example.com/video" loading="lazy" title="Demo video"></iframe>
```

Always include `width` and `height` to reserve space and prevent layout shift.

### IntersectionObserver fallback

For finer control, load media when it approaches the viewport:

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

### Video poster and preload

```html
<video preload="none" poster="poster.jpg" controls>
  <source src="clip.mp4" type="video/mp4">
</video>
```

`preload="none"` prevents the browser from fetching video data until the user presses play.

## Preload and Prefetch

Lazy loading reduces *initial* work, but you can guide the browser on what to fetch *next*.

```html
<!-- Preload: critical for the current navigation, fetch immediately -->
<link rel="modulepreload" href="/assets/editor.4f2a9c.js">

<!-- Prefetch: likely for the next navigation, fetch during idle time -->
<link rel="prefetch" href="/assets/reports.b7e31d.js">
```

Preload sacrifices some initial-load savings to avoid a waterfall when the next interaction happens. Use it sparingly — only for chunks the user is highly likely to need soon.

## Trade-offs and Pitfalls

| Pitfall | Consequence | Mitigation |
|---|---|---|
| **Over-splitting** | Hundreds of tiny chunks cause request overhead and thrash the network | Split at route level first; merge chunks smaller than ~1–2 KB |
| **Loading waterfalls** | A chunk that imports another chunk causes sequential round-trips | `modulepreload` critical chunks; keep chunk depth shallow |
| **Loading UI flash** | Users see spinners instead of content | Skeleton screens; render a fast fallback while the chunk loads |
| **Stale chunk errors** | After a deploy, old chunk URLs 404 for open tabs | Content-hashed filenames; error boundaries with reload guidance |
| **SEO risk** | Fully client-rendered lazy routes may not be crawled | Use SSR/SSG (Next.js, Remix) for public marketing routes |
| **Bundle analysis overhead** | Team loses track of what is where | Keep bundle-size budgets in CI; review with a visualizer |

### Waterfall example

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

## Best Practices

1. **Split at route boundaries first.** It gives the largest win for the least complexity.
2. **Then split heavy component leaves** — chart libraries, editors, 3D viewers, PDF viewers — that only appear after user interaction.
3. **Keep vendor chunks stable.** Group third-party libraries separately so their hash does not change when app code changes, and vice versa.
4. **Set a performance budget.** A common starting point: ≤ 200 KB gzipped of JavaScript for the initial route.
5. **Preload what the next interaction needs.** When a user hovers a button that opens a modal, preload that chunk.
6. **Handle chunk failures.** Always wrap lazy boundaries in error boundaries.
7. **Use content hashes.** `[contenthash]` filenames let CDNs cache chunks forever until the content actually changes.
8. **Avoid splitting tiny modules.** Splitting is not free; each chunk costs a request. If a module is below a few kilobytes, leave it in the parent bundle.
9. **Lazy-load media with `loading="lazy"` and `width`/`height`** to prevent layout shift.
10. **Measure on a throttled network.** Test with Chrome DevTools "Slow 4G" and CPU throttling; desktop broadband hides most performance problems.

## Measuring the Impact

Verify that splitting actually helps. Use the same toolchain you ship with:

```bash
# webpack — emit a stats file and visualize
npx webpack --profile --json > dist/stats.json
npx webpack-bundle-analyzer dist/stats.json

# Vite — visualize the build output
npx vite-bundle-visualizer
```

Track these metrics before and after:

- **Initial JS size** (gzipped) — per route, not just the entry
- **LCP** — should stay flat or improve
- **INP / TBT** — lower interaction latency because less code executes eagerly
- **Request count** — watch for over-splitting regressions
- **Cached second-load time** — vendor chunks should make repeat visits nearly instant

Lighthouse in CI (Core Web Vitals assertions) is a good way to prevent regressions when routes are added.

## When Not to Use It

- **Tiny applications** under ~50 KB gzipped: splitting adds request overhead with no measurable gain.
- **Server-rendered marketing pages** where most content is static HTML: lazy-load only the interactive enhancement, not the page shell.
- **Offline-first apps** that must be fully available without a network: consider bundling critical paths and caching them via a service worker instead.

## Further Reading

- [MDN: Dynamic import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
- [React Docs: Code Splitting](https://react.dev/reference/react/lazy)
- [webpack: Code Splitting](https://webpack.js.org/guides/code-splitting/)
- [Vite: Dynamic Import and Build Output](https://vite.dev/guide/features#dynamic-import)
- [Next.js: next/dynamic](https://nextjs.org/docs/pages/building-your-application/optimization/lazy-loading)
- [web.dev: Lazy loading images and video](https://web.dev/articles/lazy-loading-images)