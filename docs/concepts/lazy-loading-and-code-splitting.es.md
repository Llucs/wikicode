---
title: "Lazy Loading y Code Splitting: guía para desarrolladores"
description: "Técnicas para diferir recursos no críticos y dividir los bundles de JavaScript en fragmentos más pequeños para reducir el tiempo de carga inicial de la página y mejorar el rendimiento web."
created: 2026-08-10
tags:
  - performance
  - javascript
  - react
  - bundlers
status: draft
---

# Lazy Loading y Code Splitting

## Qué es

**Lazy loading** (carga diferida) es una estrategia que aplaza la obtención e inicialización de un recurso hasta que realmente se necesita. En lugar de descargar todos los scripts, imágenes y componentes por adelantado, el navegador o la aplicación solicita esos recursos bajo demanda.

**Code splitting** (división de código) es el mecanismo que hace práctico el lazy loading en aplicaciones JavaScript. Un bundler (webpack, Vite, Rollup) toma un bundle monolítico y lo divide en fragmentos (chunks) más pequeños que pueden:

- cargarse bajo demanda cuando se visita una ruta o se monta un componente
- obtenerse en paralelo
- almacenarse en caché de forma independiente para que el código que no ha cambiado no se vuelva a descargar

Estas dos técnicas suelen aparecer juntas: el code splitting crea los fragmentos y el lazy loading decide cuándo obtenerlos.

## Por qué es importante

Cada kilobyte de JavaScript enviado al navegador debe descargarse, analizarse, compilarse y ejecutarse antes de que la página sea interactiva. En aplicaciones grandes, este coste en serie domina la experiencia de carga.

| Métrica | Impacto del lazy loading |
|---|---|
| **Time to Interactive (TTI)** | Se reduce, porque se analiza/ejecuta menos JS inicialmente |
| **Largest Contentful Paint (LCP)** | Mejora cuando el HTML/CSS de la ruta crítica no está bloqueado por scripts enormes |
| **Tamaño inicial del bundle** | Baja de megabytes a cientos de kilobytes |
| **Ancho de banda** | Los usuarios en redes lentas descargan solo lo que usan |
| **Eficiencia de caché** | El código vendor y el de la aplicación cambian a ritmos distintos, por lo que cada uno puede almacenarse en caché de forma independiente |

Una aplicación de una sola página (SPA) típica envía todas las rutas, la librería de gráficos y el editor de componentes en un solo bundle. La mayoría de los usuarios nunca visita la mayoría de las rutas. Ese desperdicio es lo que elimina el code splitting.

## Cómo dividen el código los bundlers

Los bundlers modernos analizan el grafo de módulos y los agrupan en fragmentos (chunks). Los tres puntos de división más comunes son:

1. **Límites de rutas**: un fragmento por ruta
2. **Límites de componentes**: los componentes pesados (editores, gráficos, visores 3D) reciben su propio fragmento
3. **Límites de vendor**: las librerías de terceros se separan del código de la aplicación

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

## Técnica principal: `import()` dinámico

La función `import()` dinámica de ES2020 devuelve una `Promise` para un módulo. Los bundlers tratan cada importación dinámica automáticamente como un límite de code splitting.

```js
// Static import: always included in the initial bundle
import { renderReport } from './report.js';

// Dynamic import: fetched only when called
async function openReport(reportId) {
  const { renderReport } = await import('./report.js');
  renderReport(reportId);
}
```

El mismo patrón funciona para cualquier recurso:

```js
async function loadLocale(lang) {
  const messages = await import(`./locales/${lang}.json`);
  i18n.addMessages(lang, messages);
}
```

### Restricciones de rutas en los bundlers

Los bundlers deben analizar estáticamente el grafo de módulos, por lo que las importaciones dinámicas no pueden usar variables arbitrarias en tiempo de ejecución.

```js
// ✅ Statically analyzable — works in webpack and Vite
const page = await import(`./pages/${pageName}.js`);

// ❌ Arbitrary variable — bundler cannot build the dependency graph
const path = getPathFromServer();
const page = await import(path);
```

Vite proporciona una API glob para mapas de rutas dinámicos:

```js
// vite.config-aware, at module scope:
const pages = import.meta.glob('./pages/*.js');

function loadPage(name) {
  const loader = pages[`./pages/${name}.js`];
  return loader();
}
```

## Lazy loading de componentes en React

React 16.6+ formaliza el lazy loading de componentes con `React.lazy` y `Suspense`. `React.lazy` recibe una función que devuelve una importación dinámica, y `Suspense` renderiza un fallback mientras se carga el fragmento.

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

### Las exportaciones con nombre necesitan un envoltorio ligero

`React.lazy` espera que el módulo resuelto tenga una exportación `default`. Para exportaciones con nombre, mapea el módulo primero:

```jsx
// HeavyChart.js
export const HeavyChart = () => { /* ... */ };

// App.jsx
const HeavyChart = lazy(() =>
  import('./HeavyChart').then((m) => ({ default: m.HeavyChart }))
);
```

### Manejo de errores

Un fragmento puede fallar al cargar: la red se cae, o un nuevo despliegue invalida la URL del fragmento antiguo. Envuelve los límites lazy en un error boundary:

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

## División basada en rutas

El punto de división con mayor apalancamiento es el router: los usuarios nunca deberían descargar código de rutas que no han visitado.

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

Ahora `/reports` y `/admin` se obtienen solo cuando el usuario navega a ellas. La carga inicial incluye el shell y la ruta de inicio.

## División a nivel de framework

### Next.js — `next/dynamic`

Next.js divide el código automáticamente a nivel de archivo. Para componentes solo de cliente, usa `next/dynamic`:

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

### Comentarios mágicos de webpack

Con webpack (o Next.js), los comentarios mágicos controlan el nombre de los fragmentos y el comportamiento de carga:

```js
const Editor = lazy(() =>
  import(/* webpackChunkName: "editor" */ './Editor')
);

// Priority hints
import(/* webpackPreload: true */ './CriticalModal');   // fetch in parallel with parent chunk
import(/* webpackPrefetch: true */ './Pagination');     // fetch during idle time
```

## Configuración del bundler

### Vite

Vite divide las importaciones dinámicas de forma nativa, sin necesidad de configuración. Para agrupar el vendor explícitamente:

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

Configura `splitChunks` para compartir módulos vendor y comunes, y usa hashes de contenido para la caché a largo plazo:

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

## Lazy loading de medios

JavaScript es solo parte de la historia. Las imágenes, vídeos e iframes grandes también bloquean el renderizado y consumen ancho de banda.

### `loading="lazy"` nativo

Los navegadores modernos soportan el lazy loading de imágenes e iframes sin JavaScript:

```html
<img src="chart.png" loading="lazy" width="800" height="500" alt="Revenue chart">
<iframe src="https://player.example.com/video" loading="lazy" title="Demo video"></iframe>
```

Incluye siempre `width` y `height` para reservar espacio y evitar el desplazamiento de diseño (layout shift).

### Fallback con IntersectionObserver

Para un control más fino, carga los medios cuando se acerquen al viewport:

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

### Vídeo: póster y precarga

```html
<video preload="none" poster="poster.jpg" controls>
  <source src="clip.mp4" type="video/mp4">
</video>
```

`preload="none"` evita que el navegador obtenga datos del vídeo hasta que el usuario pulse reproducir.

## Preload y prefetch

El lazy loading reduce el trabajo *inicial*, pero puedes guiar al navegador sobre qué obtener *después*.

```html
<!-- Preload: critical for the current navigation, fetch immediately -->
<link rel="modulepreload" href="/assets/editor.4f2a9c.js">

<!-- Prefetch: likely for the next navigation, fetch during idle time -->
<link rel="prefetch" href="/assets/reports.b7e31d.js">
```

El preload sacrifica parte del ahorro en la carga inicial para evitar un efecto cascada en la siguiente interacción. Úsalo con moderación: solo para fragmentos que probablemente el usuario necesite pronto.

## Compensaciones y errores comunes

| Error común | Consecuencia | Mitigación |
|---|---|---|
| **División excesiva** | Cientos de fragmentos diminutos generan sobrecoste de peticiones y saturan la red | Divide primero a nivel de rutas; fusiona los fragmentos de menos de ~1–2 KB |
| **Cascadas de carga** | Un fragmento que importa otro fragmento provoca idas y vueltas secuenciales | Usa `modulepreload` en los fragmentos críticos; mantén poca profundidad en los fragmentos |
| **Parpadeo de la UI de carga** | Los usuarios ven spinners en lugar de contenido | Pantallas esqueleto; renderiza un fallback rápido mientras se carga el fragmento |
| **Errores de fragmentos obsoletos** | Después de un despliegue, las URLs antiguas de fragmentos dan 404 en pestañas abiertas | Nombres de archivo con hash de contenido; error boundaries con indicación de recarga |
| **Riesgo de SEO** | Las rutas lazy totalmente renderizadas en cliente pueden no ser rastreadas | Usa SSR/SSG (Next.js, Remix) para las rutas públicas de marketing |
| **Sobrecarga de análisis del bundle** | El equipo pierde la noción de qué hay en cada lugar | Mantén presupuestos de tamaño del bundle en CI; revisa con un visualizador |

### Ejemplo de cascada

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

## Buenas prácticas

1. **Divide primero en los límites de rutas.** Es la mayor ganancia con la menor complejidad.
2. **Después divide las hojas de componentes pesados** (librerías de gráficos, editores, visores 3D, visores PDF) que solo aparecen tras la interacción del usuario.
3. **Mantén estables los fragmentos vendor.** Agrupa las librerías de terceros por separado para que su hash no cambie cuando cambia el código de la aplicación, y viceversa.
4. **Establece un presupuesto de rendimiento.** Un punto de partida habitual: ≤ 200 KB comprimidos (gzipped) de JavaScript para la ruta inicial.
5. **Precarga lo que necesite la siguiente interacción.** Cuando el usuario pasa el ratón sobre un botón que abre un modal, precarga ese fragmento.
6. **Gestiona los fallos de fragmentos.** Envuelve siempre los límites lazy en error boundaries.
7. **Usa hashes de contenido.** Los nombres `[contenthash]` permiten que las CDN almacenen los fragmentos en caché indefinidamente hasta que el contenido cambie realmente.
8. **Evita dividir módulos diminutos.** Dividir no es gratuito; cada fragmento cuesta una petición. Si un módulo pesa menos de unos pocos kilobytes, déjalo en el bundle padre.
9. **Carga medios con lazy loading usando `loading="lazy"` y `width`/`height`** para evitar el desplazamiento de diseño.
10. **Mide en una red limitada.** Prueba con "Slow 4G" de Chrome DevTools y limitación de CPU; la banda ancha de escritorio oculta la mayoría de los problemas de rendimiento.

## Medición del impacto

Verifica que la división realmente ayuda. Usa la misma cadena de herramientas con la que despliegas:

```bash
# webpack — emit a stats file and visualize
npx webpack --profile --json > dist/stats.json
npx webpack-bundle-analyzer dist/stats.json

# Vite — visualize the build output
npx vite-bundle-visualizer
```

Haz seguimiento de estas métricas antes y después:

- **Tamaño inicial de JS** (gzipped): por ruta, no solo la entrada
- **LCP**: debería mantenerse estable o mejorar
- **INP / TBT**: menor latencia de interacción porque se ejecuta menos código de forma anticipada
- **Número de peticiones**: vigila las regresiones por división excesiva
- **Tiempo de segunda carga en caché**: los fragmentos vendor deberían hacer que las visitas repetidas sean casi instantáneas

Usar Lighthouse en CI (afirmaciones de Core Web Vitals) es una buena forma de evitar regresiones cuando se añaden rutas.

## Cuándo no usarlo

- **Aplicaciones diminutas** de menos de ~50 KB gzipped: la división añade sobrecoste de peticiones sin una ganancia medible.
- **Páginas de marketing renderizadas en servidor** donde la mayor parte del contenido es HTML estático: aplica lazy loading solo a la mejora interactiva, no al esqueleto de la página.
- **Aplicaciones offline-first** que deben estar completamente disponibles sin red: considera empaquetar las rutas críticas y almacenarlas en caché mediante un service worker.

## Lecturas adicionales

- [MDN: Dynamic import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
- [Documentación de React: Code Splitting](https://react.dev/reference/react/lazy)
- [webpack: Code Splitting](https://webpack.js.org/guides/code-splitting/)
- [Vite: Dynamic Import y salida de compilación](https://vite.dev/guide/features#dynamic-import)
- [Next.js: next/dynamic](https://nextjs.org/docs/pages/building-your-application/optimization/lazy-loading)
- [web.dev: Lazy loading de imágenes y vídeo](https://web.dev/articles/lazy-loading-images)