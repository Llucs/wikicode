---
title: "Lazy Loading e Code Splitting: Um Guia para Desenvolvedores"
description: "Técnicas para adiar recursos não críticos e dividir os bundles de JavaScript em chunks menores para reduzir o tempo de carregamento inicial da página e melhorar o desempenho web."
created: 2026-08-10
tags:
  - performance
  - javascript
  - react
  - bundlers
status: draft
---

# Lazy Loading e Code Splitting

## O que é

**Lazy loading** é uma estratégia que adia a busca e a inicialização de um recurso até que ele seja realmente necessário. Em vez de baixar todos os scripts, imagens e componentes antecipadamente, o navegador ou o aplicativo solicita esses recursos sob demanda.

**Code splitting** é o mecanismo que torna o lazy loading prático para aplicações JavaScript. Um bundler (webpack, Vite, Rollup) pega um bundle monolítico único e o divide em chunks menores que podem ser:

- carregados sob demanda quando uma rota é visitada ou um componente é montado
- buscados em paralelo
- armazenados em cache de forma independente, para que o código inalterado nunca seja baixado novamente

Essas duas técnicas geralmente aparecem juntas: o code splitting cria os chunks, e o lazy loading decide quando buscá-los.

## Por que isso importa

Cada kilobyte de JavaScript enviado ao navegador precisa ser baixado, analisado, compilado e executado antes que a página se torne interativa. Em aplicações grandes, esse custo serial domina a experiência de carregamento.

| Métrica | Impacto do lazy loading |
|---|---|
| **Time to Interactive (TTI)** | Diminui, porque menos JS é analisado/executado inicialmente |
| **Largest Contentful Paint (LCP)** | Melhora quando o HTML/CSS do caminho crítico não é bloqueado por scripts enormes |
| **Tamanho inicial do bundle** | Cai de megabytes para centenas de kilobytes |
| **Largura de banda** | Usuários em redes lentas baixam apenas o que usam |
| **Eficiência de cache** | O código de vendor e o código do aplicativo mudam em ritmos diferentes, então cada um pode ser armazenado em cache de forma independente |

Uma aplicação de página única (SPA) típica entrega todas as rotas, bibliotecas de gráficos e componentes de editor em um único bundle. A maioria dos usuários nunca visita a maioria das rotas. Esse desperdício é o que o code splitting elimina.

## Como os Bundlers Dividem Código

Bundlers modernos analisam seu grafo de módulos e agrupam módulos em chunks. Os três pontos de divisão mais comuns são:

1. **Limites de rota** — um chunk por rota
2. **Limites de componente** — componentes pesados (editores, gráficos, visualizadores 3D) ganham seu próprio chunk
3. **Limites de vendor** — bibliotecas de terceiros separadas do código do aplicativo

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

## Técnica Principal: `import()` Dinâmico

A função `import()` dinâmica do ES2020 retorna uma `Promise` para um módulo. Os bundlers tratam cada import dinâmico como um limite de code splitting automaticamente.

```js
// Static import: always included in the initial bundle
import { renderReport } from './report.js';

// Dynamic import: fetched only when called
async function openReport(reportId) {
  const { renderReport } = await import('./report.js');
  renderReport(reportId);
}
```

O mesmo padrão funciona para qualquer recurso:

```js
async function loadLocale(lang) {
  const messages = await import(`./locales/${lang}.json`);
  i18n.addMessages(lang, messages);
}
```

### Restrições de caminho do bundler

Os bundlers precisam analisar estaticamente o grafo de módulos, portanto imports dinâmicos não podem usar variáveis arbitrárias em tempo de execução.

```js
// ✅ Statically analyzable — works in webpack and Vite
const page = await import(`./pages/${pageName}.js`);

// ❌ Arbitrary variable — bundler cannot build the dependency graph
const path = getPathFromServer();
const page = await import(path);
```

O Vite oferece uma API glob para mapas de rotas dinâmicas:

```js
// vite.config-aware, at module scope:
const pages = import.meta.glob('./pages/*.js');

function loadPage(name) {
  const loader = pages[`./pages/${name}.js`];
  return loader();
}
```

## Lazy Loading de Componentes no React

React 16.6+ formaliza o lazy loading de componentes com `React.lazy` e `Suspense`. `React.lazy` recebe uma função que retorna um import dinâmico, e `Suspense` renderiza um fallback enquanto o chunk está carregando.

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

### Exports nomeados precisam de um wrapper fino

`React.lazy` espera que o módulo resolvido tenha um export `default`. Para exports nomeados, mapeie o módulo primeiro:

```jsx
// HeavyChart.js
export const HeavyChart = () => { /* ... */ };

// App.jsx
const HeavyChart = lazy(() =>
  import('./HeavyChart').then((m) => ({ default: m.HeavyChart }))
);
```

### Tratamento de erros

Um chunk pode falhar ao carregar — a rede cai, ou um novo deploy invalida a URL do chunk antigo. Envolva os limites lazy em um error boundary:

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

## Divisão Baseada em Rotas

O ponto de divisão de maior impacto é o router: os usuários nunca devem baixar código de rotas que não visitaram.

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

Agora, `/reports` e `/admin` são buscados apenas quando o usuário navega até eles. O carregamento inicial entrega o shell mais a rota inicial.

## Divisão em Nível de Framework

### Next.js — `next/dynamic`

O Next.js faz code splitting no nível de arquivo automaticamente. Para componentes client-only, use `next/dynamic`:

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

### Comentários mágicos do webpack

Com o webpack (ou Next.js), comentários mágicos controlam a nomeação dos chunks e o comportamento de carregamento:

```js
const Editor = lazy(() =>
  import(/* webpackChunkName: "editor" */ './Editor')
);

// Priority hints
import(/* webpackPreload: true */ './CriticalModal');   // fetch in parallel with parent chunk
import(/* webpackPrefetch: true */ './Pagination');     // fetch during idle time
```

## Configuração do Bundler

### Vite

O Vite faz code splitting de imports dinâmicos automaticamente — nenhuma configuração é necessária. Para agrupamento explícito de vendor:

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

Defina `splitChunks` para compartilhar módulos de vendor e comuns, e use hashes de conteúdo para cache de longo prazo:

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

## Lazy Loading de Mídia

JavaScript é apenas parte da história. Imagens grandes, vídeos e iframes também bloqueiam a renderização e consomem largura de banda.

### `loading="lazy"` nativo

Navegadores modernos suportam lazy loading para imagens e iframes sem JavaScript:

```html
<img src="chart.png" loading="lazy" width="800" height="500" alt="Revenue chart">
<iframe src="https://player.example.com/video" loading="lazy" title="Demo video"></iframe>
```

Sempre inclua `width` e `height` para reservar espaço e evitar layout shift.

### Fallback com IntersectionObserver

Para um controle mais fino, carregue a mídia quando ela se aproximar do viewport:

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

### Poster e preload de vídeo

```html
<video preload="none" poster="poster.jpg" controls>
  <source src="clip.mp4" type="video/mp4">
</video>
```

`preload="none"` impede que o navegador busque dados do vídeo até que o usuário pressione play.

## Preload e Prefetch

O lazy loading reduz o trabalho *inicial*, mas você pode orientar o navegador sobre o que buscar *em seguida*.

```html
<!-- Preload: critical for the current navigation, fetch immediately -->
<link rel="modulepreload" href="/assets/editor.4f2a9c.js">

<!-- Prefetch: likely for the next navigation, fetch during idle time -->
<link rel="prefetch" href="/assets/reports.b7e31d.js">
```

Preload sacrifica parte da economia no carregamento inicial para evitar um waterfall quando a próxima interação acontece. Use com moderação — apenas para chunks que o usuário provavelmente precisará em breve.

## Trade-offs e Armadilhas

| Armadilha | Consequência | Mitigação |
|---|---|---|
| **Over-splitting** | Centenas de chunks pequenos causam overhead de requisições e sobrecarregam a rede | Divida no nível de rota primeiro; mescle chunks menores que ~1–2 KB |
| **Waterfalls de carregamento** | Um chunk que importa outro chunk causa viagens de ida e volta sequenciais | Use `modulepreload` em chunks críticos; mantenha a profundidade dos chunks baixa |
| **Flash de UI de carregamento** | Usuários veem spinners em vez de conteúdo | Telas de skeleton; renderize um fallback rápido enquanto o chunk carrega |
| **Erros de chunks desatualizados** | Após um deploy, URLs de chunks antigos retornam 404 para abas abertas | Nomes de arquivo com hash de conteúdo; error boundaries com instruções de recarregamento |
| **Risco de SEO** | Rotas lazy totalmente renderizadas no cliente podem não ser rastreadas | Use SSR/SSG (Next.js, Remix) para rotas públicas de marketing |
| **Overhead de análise de bundle** | O time perde o controle do que está onde | Mantenha orçamentos de tamanho de bundle no CI; revise com um visualizador |

### Exemplo de waterfall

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

## Melhores Práticas

1. **Divida nos limites de rota primeiro.** É o maior ganho com a menor complexidade.
2. **Depois divida os componentes folha pesados** — bibliotecas de gráficos, editores, visualizadores 3D, visualizadores de PDF — que só aparecem após a interação do usuário.
3. **Mantenha os chunks de vendor estáveis.** Agrupe bibliotecas de terceiros separadamente para que o hash delas não mude quando o código do aplicativo mudar, e vice-versa.
4. **Defina um orçamento de performance.** Um ponto de partida comum: ≤ 200 KB gzipados de JavaScript para a rota inicial.
5. **Faça preload do que a próxima interação precisa.** Quando o usuário passa o mouse sobre um botão que abre um modal, faça preload desse chunk.
6. **Trate falhas de chunk.** Sempre envolva limites lazy em error boundaries.
7. **Use hashes de conteúdo.** Nomes de arquivo com `[contenthash]` permitem que CDNs armazenem chunks em cache indefinidamente até que o conteúdo realmente mude.
8. **Evite dividir módulos minúsculos.** Dividir não é gratuito; cada chunk custa uma requisição. Se um módulo tem menos de alguns kilobytes, deixe-o no bundle pai.
9. **Faça lazy loading de mídia com `loading="lazy"` e `width`/`height`** para evitar layout shift.
10. **Meça em uma rede com throttling.** Teste com "Slow 4G" do Chrome DevTools e throttling de CPU; a banda larga de desktop esconde a maioria dos problemas de performance.

## Medindo o Impacto

Verifique se a divisão realmente ajuda. Use o mesmo conjunto de ferramentas que você usa em produção:

```bash
# webpack — emit a stats file and visualize
npx webpack --profile --json > dist/stats.json
npx webpack-bundle-analyzer dist/stats.json

# Vite — visualize the build output
npx vite-bundle-visualizer
```

Acompanhe estas métricas antes e depois:

- **Tamanho inicial do JS** (gzipado) — por rota, não apenas o entry
- **LCP** — deve permanecer estável ou melhorar
- **INP / TBT** — menor latência de interação, porque menos código é executado antecipadamente
- **Número de requisições** — fique atento a regressões por excesso de divisão
- **Tempo de segundo carregamento em cache** — chunks de vendor devem tornar visitas repetidas quase instantâneas

Lighthouse no CI (com verificações de Core Web Vitals) é uma boa maneira de evitar regressões quando rotas são adicionadas.

## Quando Não Usar

- **Aplicações minúsculas** com menos de ~50 KB gzipados: a divisão adiciona overhead de requisições sem ganho mensurável.
- **Páginas de marketing renderizadas no servidor** onde a maior parte do conteúdo é HTML estático: faça lazy loading apenas do aprimoramento interativo, não do shell da página.
- **Aplicativos offline-first** que precisam estar totalmente disponíveis sem rede: considere agrupar os caminhos críticos e armazená-los em cache por meio de um service worker.

## Leitura Complementar

- [MDN: Dynamic import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
- [React Docs: Code Splitting](https://react.dev/reference/react/lazy)
- [webpack: Code Splitting](https://webpack.js.org/guides/code-splitting/)
- [Vite: Dynamic Import and Build Output](https://vite.dev/guide/features#dynamic-import)
- [Next.js: next/dynamic](https://nextjs.org/docs/pages/building-your-application/optimization/lazy-loading)
- [web.dev: Lazy loading images and video](https://web.dev/articles/lazy-loading-images)