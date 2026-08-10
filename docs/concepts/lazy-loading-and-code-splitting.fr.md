---
title: "Lazy Loading et Code Splitting : guide du développeur"
description: "Techniques pour différer les ressources non critiques et fractionner les bundles JavaScript en plus petits morceaux afin de réduire le temps de chargement initial de la page et d'améliorer les performances Web."
created: 2026-08-10
tags:
  - performance
  - javascript
  - react
  - bundlers
status: draft
---

# Lazy Loading et Code Splitting

## Qu'est-ce que c'est ?

**Le lazy loading** est une stratégie qui diffère la récupération et l'initialisation d'une ressource jusqu'au moment où elle est réellement nécessaire. Au lieu de télécharger tous les scripts, images et composants à l'avance, le navigateur ou l'application ne demande ces ressources qu'à la demande.

**Le code splitting** est le mécanisme qui rend le lazy loading pratique pour les applications JavaScript. Un bundler (webpack, Vite, Rollup) prend un bundle monolithique unique et le divise en plus petits chunks qui peuvent être :

- chargés à la demande lors de la visite d'une route ou du montage d'un composant
- récupérés en parallèle
- mis en cache indépendamment afin que le code inchangé ne soit jamais téléchargé de nouveau

Ces deux techniques apparaissent généralement ensemble : le code splitting crée les chunks, et le lazy loading décide quand les récupérer.

## Pourquoi c'est important

Chaque kilo-octet de JavaScript envoyé au navigateur doit être téléchargé, analysé, compilé et exécuté avant que la page ne devienne interactive. Pour les grandes applications, ce coût séquentiel domine l'expérience de chargement.

| Métrique | Impact du lazy loading |
|---|---|
| **Time to Interactive (TTI)** | Diminue, car moins de JS est analysé/exécuté initialement |
| **Largest Contentful Paint (LCP)** | S'améliore lorsque le HTML/CSS du chemin critique n'est pas bloqué par de gros scripts |
| **Taille initiale du bundle** | Passe de quelques méga-octets à quelques centaines de kilo-octets |
| **Bande passante** | Les utilisateurs sur des réseaux lents ne téléchargent que ce qu'ils utilisent |
| **Efficacité du cache** | Le code tiers (vendor) et le code applicatif évoluent à des rythmes différents, chacun peut donc être mis en cache indépendamment |

Une application monopage (SPA) typique expédie toutes les routes, la bibliothèque de graphiques et les composants d'éditeur dans un seul bundle. La plupart des utilisateurs ne visitent jamais la plupart des routes. C'est ce gaspillage que le code splitting élimine.

## Comment les bundlers fractionnent le code

Les bundlers modernes analysent le graphe de modules et regroupent les modules en chunks. Les trois points de fractionnement les plus courants sont :

1. **Frontières de routes** — un chunk par route
2. **Frontières de composants** — les composants lourds (éditeurs, graphiques, visionneuses 3D) obtiennent leur propre chunk
3. **Frontières vendor** — les bibliothèques tierces sont séparées du code applicatif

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

## Technique clé : `import()` dynamique

La fonction `import()` dynamique d'ES2020 renvoie une `Promise` pour un module. Les bundlers traitent automatiquement chaque import dynamique comme une frontière de code splitting.

```js
// Static import: always included in the initial bundle
import { renderReport } from './report.js';

// Dynamic import: fetched only when called
async function openReport(reportId) {
  const { renderReport } = await import('./report.js');
  renderReport(reportId);
}
```

Le même modèle fonctionne pour n'importe quelle ressource :

```js
async function loadLocale(lang) {
  const messages = await import(`./locales/${lang}.json`);
  i18n.addMessages(lang, messages);
}
```

### Restrictions de chemin pour les bundlers

Les bundlers doivent analyser statiquement le graphe de modules ; les imports dynamiques ne peuvent donc pas utiliser de variables arbitraires à l'exécution.

```js
// ✅ Statically analyzable — works in webpack and Vite
const page = await import(`./pages/${pageName}.js`);

// ❌ Arbitrary variable — bundler cannot build the dependency graph
const path = getPathFromServer();
const page = await import(path);
```

Vite fournit une API glob pour les tables de routes dynamiques :

```js
// vite.config-aware, at module scope:
const pages = import.meta.glob('./pages/*.js');

function loadPage(name) {
  const loader = pages[`./pages/${name}.js`];
  return loader();
}
```

## Lazy loading des composants dans React

React 16.6+ formalise le lazy loading des composants avec `React.lazy` et `Suspense`. `React.lazy` prend une fonction qui renvoie un import dynamique, et `Suspense` affiche un contenu de secours pendant le chargement du chunk.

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

### Les exports nommés nécessitent un léger wrapper

`React.lazy` attend que le module résolu ait un export `default`. Pour les exports nommés, transformez d'abord le module :

```jsx
// HeavyChart.js
export const HeavyChart = () => { /* ... */ };

// App.jsx
const HeavyChart = lazy(() =>
  import('./HeavyChart').then((m) => ({ default: m.HeavyChart }))
);
```

### Gestion des erreurs

Un chunk peut échouer à se charger — le réseau tombe, ou un nouveau déploiement invalide l'ancienne URL du chunk. Enveloppez les frontières lazy dans une error boundary :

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

## Fractionnement par route

Le point de fractionnement le plus rentable est le routeur : les utilisateurs ne devraient jamais télécharger le code des routes qu'ils n'ont pas visitées.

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

Désormais, `/reports` et `/admin` ne sont récupérés que lorsque l'utilisateur y navigue. Le chargement initial envoie le shell et la route d'accueil.

## Fractionnement au niveau du framework

### Next.js — `next/dynamic`

Next.js fractionne le code au niveau du fichier automatiquement. Pour les composants côté client uniquement, utilisez `next/dynamic` :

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

### Commentaires magiques webpack

Avec webpack (ou Next.js), les commentaires magiques contrôlent le nommage des chunks et le comportement de chargement :

```js
const Editor = lazy(() =>
  import(/* webpackChunkName: "editor" */ './Editor')
);

// Priority hints
import(/* webpackPreload: true */ './CriticalModal');   // fetch in parallel with parent chunk
import(/* webpackPrefetch: true */ './Pagination');     // fetch during idle time
```

## Configuration du bundler

### Vite

Vite fractionne les imports dynamiques par défaut — aucune configuration requise. Pour un regroupement explicite des vendors :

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

Configurez `splitChunks` pour partager les modules vendor et communs, et utilisez des hash de contenu pour une mise en cache à long terme :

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

## Lazy loading des médias

JavaScript n'est qu'une partie du problème. Les grandes images, vidéos et iframes bloquent également le rendu et consomment de la bande passante.

### `loading="lazy"` natif

Les navigateurs modernes prennent en charge le lazy loading des images et des iframes sans JavaScript :

```html
<img src="chart.png" loading="lazy" width="800" height="500" alt="Revenue chart">
<iframe src="https://player.example.com/video" loading="lazy" title="Demo video"></iframe>
```

Incluez toujours `width` et `height` pour réserver l'espace et éviter les décalages de mise en page.

### Solution de repli avec IntersectionObserver

Pour un contrôle plus fin, chargez les médias lorsqu'ils s'approchent du viewport :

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

### Affiche et préchargement vidéo

```html
<video preload="none" poster="poster.jpg" controls>
  <source src="clip.mp4" type="video/mp4">
</video>
```

`preload="none"` empêche le navigateur de récupérer les données vidéo jusqu'à ce que l'utilisateur appuie sur lecture.

## Preload et Prefetch

Le lazy loading réduit le travail *initial*, mais vous pouvez guider le navigateur sur ce qu'il doit récupérer *ensuite*.

```html
<!-- Preload: critical for the current navigation, fetch immediately -->
<link rel="modulepreload" href="/assets/editor.4f2a9c.js">

<!-- Prefetch: likely for the next navigation, fetch during idle time -->
<link rel="prefetch" href="/assets/reports.b7e31d.js">
```

Le preload sacrifie une partie des économies de chargement initial pour éviter un effet de cascade (waterfall) lors de la prochaine interaction. Utilisez-le avec parcimonie — uniquement pour les chunks dont l'utilisateur aura très probablement besoin rapidement.

## Compromis et pièges

| Piège | Conséquence | Atténuation |
|---|---|---|
| **Sur-fractionnement** | Des centaines de minuscules chunks entraînent une surcharge de requêtes et épuisent le réseau | Fractionnez d'abord au niveau des routes ; fusionnez les chunks de moins de ~1–2 Ko |
| **Cascades de chargement** | Un chunk qui en importe un autre provoque des allers-retours séquentiels | Préchargez les chunks critiques avec `modulepreload` ; gardez une profondeur de chunks faible |
| **Flash de l'interface de chargement** | Les utilisateurs voient des spinners au lieu du contenu | Écrans squelette ; affichez un fallback rapide pendant le chargement du chunk |
| **Erreurs de chunks obsolètes** | Après un déploiement, les anciennes URL de chunks renvoient une 404 pour les onglets ouverts | Noms de fichiers hachés selon le contenu ; error boundaries avec conseil de rechargement |
| **Risque SEO** | Les routes lazy entièrement rendues côté client peuvent ne pas être indexées | Utilisez SSR/SSG (Next.js, Remix) pour les routes marketing publiques |
| **Surcharge d'analyse du bundle** | L'équipe perd de vue ce qui se trouve où | Gardez des budgets de taille de bundle dans le CI ; examinez avec un visualiseur |

### Exemple de cascade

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

Trois requêtes séquentielles au lieu d'une. Correctif : préchargez le chunk vendor, ou placez `<script modulepreload>` pour celui-ci.

## Bonnes pratiques

1. **Fractionnez d'abord au niveau des routes.** C'est le meilleur gain pour la plus faible complexité.
2. **Fractionnez ensuite les composants feuilles lourds** — bibliothèques de graphiques, éditeurs, visionneuses 3D, visionneuses PDF — qui n'apparaissent qu'après une interaction utilisateur.
3. **Gardez les chunks vendor stables.** Regroupez les bibliothèques tierces séparément afin que leur hash ne change pas lorsque le code applicatif change, et vice versa.
4. **Fixez un budget de performance.** Un point de départ courant : ≤ 200 Ko gzippés de JavaScript pour la route initiale.
5. **Préchargez ce dont la prochaine interaction aura besoin.** Lorsqu'un utilisateur survole un bouton qui ouvre une modale, préchargez ce chunk.
6. **Gérez les échecs de chunks.** Enveloppez toujours les frontières lazy dans des error boundaries.
7. **Utilisez des hash de contenu.** Les noms de fichiers `[contenthash]` permettent aux CDN de mettre en cache les chunks indéfiniment jusqu'à ce que le contenu change réellement.
8. **Évitez de fractionner les petits modules.** Le fractionnement n'est pas gratuit ; chaque chunk coûte une requête. Si un module pèse moins de quelques kilo-octets, laissez-le dans le bundle parent.
9. **Utilisez le lazy loading pour les médias avec `loading="lazy"` et `width`/`height`** pour éviter les décalages de mise en page.
10. **Mesurez sur un réseau limité.** Testez avec Chrome DevTools "Slow 4G" et la limitation du processeur (CPU throttling) ; le haut débit de bureau masque la plupart des problèmes de performance.

## Mesurer l'impact

Vérifiez que le fractionnement aide réellement. Utilisez la même chaîne d'outils que celle livrée en production :

```bash
# webpack — emit a stats file and visualize
npx webpack --profile --json > dist/stats.json
npx webpack-bundle-analyzer dist/stats.json

# Vite — visualize the build output
npx vite-bundle-visualizer
```

Suivez ces métriques avant et après :

- **Taille initiale du JS** (gzippée) — par route, pas seulement l'entrée
- **LCP** — doit rester stable ou s'améliorer
- **INP / TBT** — latence d'interaction réduite car moins de code est exécuté de manière anticipée
- **Nombre de requêtes** — surveillez les régressions de sur-fractionnement
- **Temps de second chargement en cache** — les chunks vendor devraient rendre les visites répétées quasi instantanées

Lighthouse dans le CI (assertions Core Web Vitals) est un bon moyen de prévenir les régressions lors de l'ajout de routes.

## Quand ne pas l'utiliser

- **Applications minuscules** de moins de ~50 Ko gzippés : le fractionnement ajoute une surcharge de requêtes sans gain mesurable.
- **Pages marketing rendues côté serveur** dont la plupart du contenu est du HTML statique : utilisez le lazy loading uniquement pour l'amélioration interactive, pas pour le shell de la page.
- **Applications hors ligne d'abord (offline-first)** qui doivent être entièrement disponibles sans réseau : envisagez plutôt de regrouper les chemins critiques et de les mettre en cache via un service worker.

## Pour aller plus loin

- [MDN: Dynamic import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
- [React Docs: Code Splitting](https://react.dev/reference/react/lazy)
- [webpack: Code Splitting](https://webpack.js.org/guides/code-splitting/)
- [Vite: Dynamic Import and Build Output](https://vite.dev/guide/features#dynamic-import)
- [Next.js: next/dynamic](https://nextjs.org/docs/pages/building-your-application/optimization/lazy-loading)
- [web.dev: Lazy loading images and video](https://web.dev/articles/lazy-loading-images)