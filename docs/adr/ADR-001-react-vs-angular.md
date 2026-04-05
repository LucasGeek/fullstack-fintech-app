# ADR-001: React vs Angular para o Dashboard

**Data**: 2024-03-01
**Status**: Aceito

## Contexto

O frontend precisa de um dashboard financeiro em tempo real com gráficos, tabelas de transações e autenticação OAuth2. Avaliamos React 18 e Angular 17 como frameworks para o SPA.

## Decisão

**Adotamos React 18 com TypeScript.**

## Argumentação

### Comparação de critérios

| Critério | React 18 | Angular 17 |
|---|---|---|
| Curva de aprendizado | Menor — apenas a lib de UI | Maior — framework completo (DI, modules, decorators) |
| Bundle size (base) | ~45KB (react + react-dom) | ~150KB (framework completo) |
| Flexibilidade de libs | Total — escolha livre de state, routing, forms | Guiada — Angular Material, Reactive Forms, RxJS |
| TypeScript | Suportado, opcional | Nativo, obrigatório |
| Performance (concurrent) | React 18 Concurrent Features (Suspense, transitions) | Change Detection otimizado (signals no v17) |
| Ecossistema de charts | Recharts, Nivo, Victory (muitas opções) | ngx-charts, ng2-charts |
| OAuth2/OIDC SPA | Biblioteca: oidc-client-ts, auth0-spa-js | Biblioteca: angular-oauth2-oidc |
| Adoção em fintechs | Alta (Nubank, Stripe, Coinbase) | Alta (sistemas corporativos, bancos enterprise) |

### Fator determinante: velocidade de desenvolvimento e flexibilidade

Para um projeto de demonstração técnica fullstack, React permite **compor exatamente o que é necessário** sem carregar funcionalidades de framework que não serão usadas. O bundle menor e o ecossistema de charts mais variado são relevantes para um dashboard financeiro.

Angular seria melhor escolha em:
- Times grandes (5+ devs frontend) que se beneficiam de convenções rígidas
- Sistemas enterprise onde a estrutura opinativa do Angular reduz debates de arquitetura
- Times já experientes em RxJS e o modelo mental de observables

### Stack frontend resultante

```
React 18              # UI library (concurrent features)
TypeScript 5          # Type safety
Vite 5                # Build tool (HMR rápido)
React Router 6        # Client-side routing
TanStack Query 5      # Server state (cache, refetch, loading states)
Recharts              # Gráficos financeiros
TailwindCSS           # Styling utility-first
oidc-client-ts        # OAuth2 PKCE flow
Zustand               # Client state (leve, sem boilerplate)
```

## Consequências

- Bundle final (~180KB gzipped) menor do que Angular equivalente
- Liberdade de escolha das libs de estado e routing introduz decisões adicionais (documentadas aqui)
- TanStack Query gerencia cache do servidor — evita estado global desnecessário
- React 18 Suspense simplifica loading states no dashboard
- Time de produto pode contribuir com código frontend sem conhecer Angular
