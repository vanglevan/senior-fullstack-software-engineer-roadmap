# Mini-Project Week 5: Angular 21 Crypto Dashboard

**Days**: 38-40 (cuối Phase 4)
**Effort**: ~8 hours
**Skill check**: NgRx Signal Store, lazy loading, SSR, performance, charts

## 🎯 Mục tiêu

Realtime crypto price dashboard với watchlist, charts, alerts.

## 🌐 Features

1. **Markets page** (`/markets`):
   - Top 50 coins theo market cap
   - Realtime prices (WebSocket from Binance public stream)
   - Sortable columns
   - Search
   - Sparkline 24h

2. **Coin detail** (`/coins/:id`):
   - Price chart (1h / 24h / 7d / 30d) — use Chart.js / Recharts
   - Stats: market cap, volume, supply
   - Latest news (mock data)

3. **Watchlist** (`/watchlist`):
   - Add/remove coins
   - Persist localStorage
   - Show only watchlisted in real-time

4. **Alerts** (`/alerts`):
   - Set price alert: "Notify me when BTC > 100k"
   - Browser notification when triggered
   - Manage active/triggered alerts

5. **Settings** (`/settings`):
   - Currency display (USD/EUR/VND)
   - Refresh rate
   - Theme (light/dark)

## 📦 Tech

- Angular 21
- NgRx Signal Store
- Lazy loading per feature (`loadComponent` / `loadChildren`)
- @defer cho heavy components (charts)
- Angular SSR + hydration
- Chart.js
- Tailwind
- WebSocket client
- Vitest + Playwright

## 🏗️ Store structure

```typescript
// markets.store.ts
export const MarketsStore = signalStore(
  withState({
    coins: [] as Coin[],
    loading: false,
    error: null as string | null,
    searchQuery: '',
    sortKey: 'marketCap' as 'marketCap' | 'price' | 'change24h',
    sortDir: 'desc' as 'asc' | 'desc',
  }),
  withComputed((state) => ({
    filteredCoins: computed(() => {
      const q = state.searchQuery().toLowerCase();
      return state.coins()
        .filter(c => c.symbol.toLowerCase().includes(q) || c.name.toLowerCase().includes(q))
        .sort(/* by sortKey + sortDir */);
    }),
  })),
  withMethods((store, api = inject(CoinService)) => ({
    loadMarkets: rxMethod<void>(/* fetch */),
    updatePriceTick: (tick: PriceTick) => { /* patch one coin */ },
    setSearch: (q: string) => patchState(store, { searchQuery: q }),
  })),
  withHooks({
    onInit(store) { store.loadMarkets(); },
  })
);
```

## ✅ Acceptance criteria

- [ ] Realtime updates work (visible price changes, no flicker)
- [ ] Routes lazy-loaded (Network tab shows separate chunks)
- [ ] SSR works: view-source shows pre-rendered HTML
- [ ] Lighthouse ≥ 85 Performance
- [ ] Bundle initial < 250 KB gzipped
- [ ] Alerts trigger correctly (test: hardcode price < threshold)
- [ ] Theme persists across reload
- [ ] Currency conversion works (use exchange rate API mock)
- [ ] Mobile responsive

## 🧪 Tests

- [ ] Signal store tests (input → state changes)
- [ ] Component tests: charts render without crash
- [ ] E2E: add coin to watchlist → visible on watchlist page
- [ ] E2E: set alert → simulate trigger → notification

## 🔴 Stretch

- [ ] Drag-reorder watchlist
- [ ] Compare 2 coins side-by-side chart
- [ ] CSV export portfolio
- [ ] Historical alerts log
- [ ] Connect to real exchange API for portfolio tracking

## 🤖 AI Pair task

- AI generate Signal Store boilerplate
- AI suggest performance optimizations sau Lighthouse audit
- AI generate Playwright tests từ user stories

## 📤 Submission

Deploy to Vercel. Public URL + repo + README + 3-min screencast.
