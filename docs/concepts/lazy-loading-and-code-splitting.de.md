---
title: "Lazy Loading und Code Splitting: Ein Leitfaden für Entwickler"
description: "Techniken zum Aufschieben nicht kritischer Ressourcen und zum Aufteilen von JavaScript-Bundles in kleinere Chunks, um die anfängliche Seitenladezeit zu verkürzen und die Web-Performance zu verbessern."
created: 2026-08-10
tags:
  - performance
  - javascript
  - react
  - bundlers
status: draft
---

# Lazy Loading und Code Splitting

## Was es ist

**Lazy Loading** ist eine Strategie, die das Abrufen und Initialisieren einer Ressource so lange aufschiebt, bis sie tatsächlich benötigt wird. Anstatt jedes Skript, jedes Bild und jede Komponente im Voraus herunterzuladen, fordert der Browser oder die Anwendung diese Ressourcen bei Bedarf an.

**Code Splitting** ist der Mechanismus, der Lazy Loading für JavaScript-Anwendungen praktikabel macht. Ein Bundler (webpack, Vite, Rollup) nimmt ein einziges monolithisches Bundle und teilt es in kleinere Chunks auf, die:

- bei Bedarf geladen werden, wenn eine Route besucht oder eine Komponente gemountet wird
- parallel abgerufen werden
- unabhängig gecacht werden, sodass unveränderter Code nie erneut heruntergeladen wird

Diese beiden Techniken treten normalerweise zusammen auf: Code Splitting erzeugt die Chunks, und Lazy Loading entscheidet, wann sie abgerufen werden.

## Warum es wichtig ist

Jedes Kilobyte JavaScript, das an den Browser ausgeliefert wird, muss heruntergeladen, geparst, kompiliert und ausgeführt werden, bevor die Seite interaktiv wird. Bei großen Anwendungen dominiert diese serielle Kosten die Ladeerfahrung.

| Metrik | Auswirkung von Lazy Loading |
|---|---|
| **Time to Interactive (TTI)** | Schrumpft, weil anfänglich weniger JavaScript geparst/ausgeführt wird |
| **Largest Contentful Paint (LCP)** | Verbessert sich, wenn HTML/CSS im kritischen Pfad nicht durch große Skripte blockiert wird |
| **Anfängliche Bundlegröße** | Sinkt von Megabyte auf Hunderte Kilobyte |
| **Bandbreite** | Nutzer mit langsamen Netzwerken laden nur das, was sie verwenden |
| **Cache-Effizienz** | Vendor- und App-Code ändern sich unterschiedlich schnell, daher kann jeder unabhängig gecacht werden |

Eine typische Single-Page-Anwendung (SPA) liefert jede Route, die Diagrammbibliothek und die Editor-Komponente in einem Bundle aus. Die meisten Nutzer besuchen die meisten Routen nie. Diese Verschwendung wird durch Code Splitting beseitigt.

## Wie Bundler Code aufteilen

Moderne Bundler analysieren Ihren Modulgraphen und gruppieren Module in Chunks. Die drei häufigsten Aufteilungspunkte sind:

1. **Routengrenzen** – ein Chunk pro Route
2. **Komponentengrenzen** – schwere Komponenten (Editoren, Diagramme, 3D-Viewer) erhalten einen eigenen Chunk
3. **Vendor-Grenzen** – Drittanbieter-Bibliotheken werden vom Anwendungscode getrennt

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

## Kern-Technik: Dynamisches `import()`

Die dynamische `import()`-Funktion aus ES2020 gibt ein `Promise` für ein Modul zurück. Bundler behandeln jeden dynamischen Import automatisch als Code-Splitting-Grenze.

```js
// Static import: always included in the initial bundle
import { renderReport } from './report.js';

// Dynamic import: fetched only when called
async function openReport(reportId) {
  const { renderReport } = await import('./report.js');
  renderReport(reportId);
}
```

Dasselbe Muster funktioniert für jede Ressource:

```js
async function loadLocale(lang) {
  const messages = await import(`./locales/${lang}.json`);
  i18n.addMessages(lang, messages);
}
```

### Einschränkungen bei Bundler-Pfaden

Bundler müssen den Modulgraphen statisch analysieren, daher können dynamische Importe keine beliebigen Laufzeitvariablen verwenden.

```js
// ✅ Statically analyzable — works in webpack and Vite
const page = await import(`./pages/${pageName}.js`);

// ❌ Arbitrary variable — bundler cannot build the dependency graph
const path = getPathFromServer();
const page = await import(path);
```

Vite bietet eine Glob-API für dynamische Routen-Maps:

```js
// vite.config-aware, at module scope:
const pages = import.meta.glob('./pages/*.js');

function loadPage(name) {
  const loader = pages[`./pages/${name}.js`];
  return loader();
}
```

## Lazy Loading von Komponenten in React

React 16.6+ formalisiert das Lazy Loading von Komponenten mit `React.lazy` und `Suspense`. `React.lazy` nimmt eine Funktion entgegen, die einen dynamischen Import zurückgibt, und `Suspense` rendert einen Fallback, während der Chunk geladen wird.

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

### Benannte Exporte benötigen einen dünnen Wrapper

`React.lazy` erwartet, dass das aufgelöste Modul einen `default`-Export hat. Bei benannten Exporten muss das Modul zuerst zugeordnet werden:

```jsx
// HeavyChart.js
export const HeavyChart = () => { /* ... */ };

// App.jsx
const HeavyChart = lazy(() =>
  import('./HeavyChart').then((m) => ({ default: m.HeavyChart }))
);
```

### Fehlerbehandlung

Ein Chunk kann fehlschlagen – das Netzwerk bricht ab, oder eine neue Bereitstellung macht die alte Chunk-URL ungültig. Wickeln Sie Lazy-Grenzen in eine Fehlergrenze ein:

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

## Routenbasiertes Splitting

Der wirkungsvollste Aufteilungspunkt ist der Router: Nutzer sollten niemals Code für Routen herunterladen, die sie nicht besucht haben.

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

Jetzt werden `/reports` und `/admin` nur abgerufen, wenn der Nutzer zu ihnen navigiert. Der anfängliche Ladevorgang liefert die Shell plus die Startroute.

## Splitting auf Framework-Ebene

### Next.js — `next/dynamic`

Next.js teilt Code automatisch auf Dateiebene. Für reine Client-Komponenten verwenden Sie `next/dynamic`:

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

### Webpack-Magic-Kommentare

Mit webpack (oder Next.js) steuern Magic-Kommentare die Benennung von Chunks und das Ladeverhalten:

```js
const Editor = lazy(() =>
  import(/* webpackChunkName: "editor" */ './Editor')
);

// Priority hints
import(/* webpackPreload: true */ './CriticalModal');   // fetch in parallel with parent chunk
import(/* webpackPrefetch: true */ './Pagination');     // fetch during idle time
```

## Bundler-Konfiguration

### Vite

Vite teilt dynamische Importe standardmäßig in Chunks auf – keine Konfiguration erforderlich. Für eine explizite Vendor-Gruppierung:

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

Konfigurieren Sie `splitChunks`, um Vendor- und gemeinsame Module zu teilen, und verwenden Sie Inhalts-Hashes für langfristiges Caching:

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

## Lazy Loading von Medien

JavaScript ist nur ein Teil der Geschichte. Große Bilder, Videos und Iframes blockieren ebenfalls das Rendern und verbrauchen Bandbreite.

### Natives `loading="lazy"`

Moderne Browser unterstützen Lazy Loading für Bilder und Iframes ohne JavaScript:

```html
<img src="chart.png" loading="lazy" width="800" height="500" alt="Revenue chart">
<iframe src="https://player.example.com/video" loading="lazy" title="Demo video"></iframe>
```

Geben Sie immer `width` und `height` an, um Platz zu reservieren und Layout-Shift zu vermeiden.

### IntersectionObserver-Fallback

Für eine feinere Steuerung laden Sie Medien, wenn sie sich dem Viewport nähern:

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

### Video-Poster und Preload

```html
<video preload="none" poster="poster.jpg" controls>
  <source src="clip.mp4" type="video/mp4">
</video>
```

`preload="none"` verhindert, dass der Browser Videodaten abruft, bevor der Nutzer Play drückt.

## Preload und Prefetch

Lazy Loading reduziert die *anfängliche* Arbeit, aber Sie können den Browser dabei unterstützen, was als Nächstes abgerufen werden soll.

```html
<!-- Preload: critical for the current navigation, fetch immediately -->
<link rel="modulepreload" href="/assets/editor.4f2a9c.js">

<!-- Prefetch: likely for the next navigation, fetch during idle time -->
<link rel="prefetch" href="/assets/reports.b7e31d.js">
```

Preload opfert einige Einsparungen beim initialen Laden, um einen Wasserfall zu vermeiden, wenn die nächste Interaktion stattfindet. Verwenden Sie es sparsam – nur für Chunks, die der Nutzer mit hoher Wahrscheinlichkeit bald benötigt.

## Abwägungen und Fallstricke

| Fallstrick | Folge | Abhilfe |
|---|---|---|
| **Übermäßiges Aufteilen** | Hunderte winziger Chunks verursachen Request-Overhead und belasten das Netzwerk | Zuerst auf Routenebene aufteilen; Chunks unter ~1–2 KB zusammenführen |
| **Lade-Wasserfälle** | Ein Chunk, der einen anderen Chunk importiert, verursacht sequenzielle Round-Trips | `modulepreload` für kritische Chunks; Chunk-Tiefe gering halten |
| **Aufblitzen der Lade-UI** | Nutzer sehen Spinner statt Inhalt | Skeleton-Screens; schnellen Fallback rendern, während der Chunk lädt |
| **Fehler durch veraltete Chunks** | Nach einem Deploy ergeben alte Chunk-URLs 404 für offene Tabs | Gehashte Dateinamen; Fehlergrenzen mit Neulade-Hinweis |
| **SEO-Risiko** | Vollständig client-gerenderte Lazy-Routen werden möglicherweise nicht gecrawlt | SSR/SSG (Next.js, Remix) für öffentliche Marketing-Routen verwenden |
| **Overhead durch Bundle-Analyse** | Team verliert den Überblick, was wo liegt | Bundle-Größenbudgets in CI einhalten; mit Visualizer prüfen |

### Wasserfall-Beispiel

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

## Bewährte Vorgehensweisen

1. **Zuerst auf Routenebene aufteilen.** Das bringt den größten Gewinn bei geringster Komplexität.
2. **Dann schwere Komponenten-Blätter aufteilen** – Diagrammbibliotheken, Editoren, 3D-Viewer, PDF-Viewer – die erst nach einer Nutzerinteraktion erscheinen.
3. **Vendor-Chunks stabil halten.** Gruppieren Sie Drittanbieter-Bibliotheken separat, damit sich ihr Hash nicht ändert, wenn sich App-Code ändert, und umgekehrt.
4. **Ein Performance-Budget festlegen.** Ein üblicher Ausgangspunkt: ≤ 200 KB gzipptes JavaScript für die erste Route.
5. **Preload für das, was die nächste Interaktion braucht.** Wenn ein Nutzer über einen Button schwebt, der ein Modal öffnet, laden Sie diesen Chunk vorab.
6. **Chunk-Fehler behandeln.** Wickeln Sie Lazy-Grenzen immer in Fehlergrenzen ein.
7. **Inhalts-Hashes verwenden.** `[contenthash]`-Dateinamen ermöglichen es CDNs, Chunks bis zu einer tatsächlichen Inhaltsänderung dauerhaft zu cachen.
8. **Das Aufteilen winziger Module vermeiden.** Aufteilen ist nicht kostenlos; jeder Chunk kostet einen Request. Wenn ein Modul unter wenigen Kilobyte liegt, lassen Sie es im übergeordneten Bundle.
9. **Medien mit `loading="lazy"` und `width`/`height` lazy laden**, um Layout-Shift zu vermeiden.
10. **Auf einem gedrosselten Netzwerk messen.** Testen Sie mit Chrome DevTools „Slow 4G" und CPU-Drosselung; Desktop-Breitband versteckt die meisten Leistungsprobleme.

## Die Auswirkungen messen

Verifizieren Sie, dass das Aufteilen tatsächlich hilft. Verwenden Sie dieselbe Toolchain, mit der Sie ausliefern:

```bash
# webpack — emit a stats file and visualize
npx webpack --profile --json > dist/stats.json
npx webpack-bundle-analyzer dist/stats.json

# Vite — visualize the build output
npx vite-bundle-visualizer
```

Verfolgen Sie diese Metriken vorher und nachher:

- **Anfängliche JavaScript-Größe** (gzippt) – pro Route, nicht nur der Einstieg
- **LCP** – sollte stabil bleiben oder sich verbessern
- **INP / TBT** – geringere Interaktionslatenz, weil weniger Code sofort ausgeführt wird
- **Anzahl der Requests** – auf Regressionen durch übermäßiges Aufteilen achten
- **Zeit für den zweiten Ladevorgang aus dem Cache** – Vendor-Chunks sollten wiederholte Besuche nahezu sofort machen

Lighthouse in CI (Assertions zu Core Web Vitals) ist eine gute Möglichkeit, Regressionen zu verhindern, wenn neue Routen hinzugefügt werden.

## Wann man es nicht verwenden sollte

- **Winzige Anwendungen** unter ~50 KB gzippt: Aufteilen fügt Request-Overhead hinzu, ohne messbaren Gewinn.
- **Serverseitig gerenderte Marketing-Seiten**, bei denen der meiste Inhalt statisches HTML ist: Lazy Loaden Sie nur die interaktive Erweiterung, nicht die Seitenhülle.
- **Offline-First-Apps**, die ohne Netzwerk vollständig verfügbar sein müssen: Erwägen Sie stattdessen, kritische Pfade zu bündeln und über einen Service Worker zu cachen.

## Weiterführende Informationen

- [MDN: Dynamic import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
- [React Docs: Code Splitting](https://react.dev/reference/react/lazy)
- [webpack: Code Splitting](https://webpack.js.org/guides/code-splitting/)
- [Vite: Dynamic Import and Build Output](https://vite.dev/guide/features#dynamic-import)
- [Next.js: next/dynamic](https://nextjs.org/docs/pages/building-your-application/optimization/lazy-loading)
- [web.dev: Lazy loading images and video](https://web.dev/articles/lazy-loading-images)