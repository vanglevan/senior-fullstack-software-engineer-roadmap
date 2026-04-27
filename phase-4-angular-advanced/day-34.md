# Day 34 — Lazy Loading & `@defer`

> 🎯 **Mục tiêu**: Master code splitting với lazy routes, `@defer` blocks, prefetching strategies, bundle analysis.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (75 min)

### 1. Bundle problem

Mặc định Angular bundle hết → app size lớn → chậm initial load.

**Goal**: Chỉ load code user thực sự cần ngay. Defer rest.

### 2. Lazy routes (đã đụng Day 28)

```typescript
// app.routes.ts
export const routes: Routes = [
  { path: '', loadComponent: () => import('./home/home').then(m => m.Home) },
  { path: 'admin',
    loadChildren: () => import('./admin/admin.routes').then(m => m.adminRoutes) },
  { path: 'reports',
    loadComponent: () => import('./reports/reports').then(m => m.Reports) },
];
```

→ Mỗi `import()` tạo separate chunk.

### 3. `@defer` blocks (Angular 17+, stable 18+)

`@defer` defer rendering 1 component cho đến khi điều kiện thỏa mãn:

```html
@defer (on viewport) {
  <heavy-chart [data]="data()"/>
} @placeholder (minimum 500ms) {
  <div class="skeleton">Loading chart...</div>
} @loading (after 100ms; minimum 1s) {
  <div>Fetching...</div>
} @error {
  <div>Failed to load chart</div>
}
```

→ `<heavy-chart>` chỉ load khi scroll đến viewport.

### 4. `@defer` triggers

| Trigger | When |
|---|---|
| `on idle` (default) | Khi browser idle |
| `on viewport` | Khi enter viewport |
| `on viewport(elementRef)` | Watch specific element |
| `on interaction(button)` | Click, keydown, focus |
| `on hover` | Mouse hover |
| `on immediate` | Ngay sau render initial |
| `on timer(2s)` | Sau khoảng thời gian |
| `when condition` | Khi expression true |

```html
@defer (on hover) { ... }
@defer (when isReady()) { ... }
@defer (on interaction; prefetch on idle) { ... }
```

### 5. Prefetch (load sớm, render sau)

```html
@defer (on viewport; prefetch on idle) {
  <chat-widget/>
}
```

→ Code download khi browser idle, render khi user scroll đến → instant.

### 6. Multiple triggers (OR)

```html
@defer (on viewport; on hover) {
  <comments-section/>
}
```

### 7. Bundle analysis với `source-map-explorer`

```bash
ng build --source-map=true
npx source-map-explorer dist/myapp/browser/*.js
```

Mở browser → thấy size mỗi chunk. Tìm:
- Lib quá lớn (consider replace: moment → date-fns)
- Code lazy mà nhảy vào main bundle (sai import)

### 8. Treeshaking pitfalls

```typescript
// ❌ Side effects barrel imports cản treeshake
import { Foo } from './lib';  // ./lib/index.ts re-exports everything → all loaded

// ✅ Direct import
import { Foo } from './lib/foo';
```

`package.json`: `"sideEffects": false` → Webpack/esbuild treeshake aggressive.

### 9. Preloading strategies

```typescript
import { provideRouter, withPreloading, PreloadAllModules } from '@angular/router';

provideRouter(routes, withPreloading(PreloadAllModules));
// → Sau initial render, preload tất cả lazy chunks. Tốt cho SPAs nhỏ-vừa.
```

Custom strategy:
```typescript
import { PreloadingStrategy, Route } from '@angular/router';
import { Observable, of } from 'rxjs';

export class SelectivePreload implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    return route.data?.['preload'] ? load() : of(null);
  }
}

// Use:
{ path: 'admin', loadChildren: ..., data: { preload: true } }
provideRouter(routes, withPreloading(SelectivePreload))
```

### 10. SSR-friendly defer

`@defer` trong SSR: Angular renders placeholder, defer load on client. Configure `prefetchConfig` to download chunk during SSR if needed.

---

## 🧪 Code-along (90 min)

### Demo 1 — Lazy routes + bundle analysis

Setup project với 5 routes (3 lazy):
```bash
ng new lazy-demo --standalone --routing
ng generate component home --standalone
ng generate component dashboard --standalone
ng generate component reports --standalone
ng generate component settings --standalone
```

Lazy load 3:
```typescript
{ path: 'dashboard', loadComponent: ... },
{ path: 'reports', loadComponent: ... },
{ path: 'settings', loadComponent: ... },
```

Build, run analyzer, ghi initial bundle size.

### Demo 2 — `@defer` viewport

```html
<!-- main.html -->
<header>...</header>
<main>
  <h1>Dashboard</h1>

  <!-- Always loaded -->
  <quick-stats/>

  <!-- Defer until scroll -->
  @defer (on viewport; prefetch on idle) {
    <heavy-chart [data]="chartData()"/>
  } @placeholder {
    <div class="chart-skeleton" style="height: 400px"></div>
  }

  @defer (on viewport) {
    <recent-activity/>
  } @placeholder {
    <div>Loading activity...</div>
  }
</main>
```

DevTools Network → confirm chunks load chỉ khi scroll xuống.

### Demo 3 — `@defer` on interaction

```html
<button #shareBtn>Share</button>

@defer (on interaction(shareBtn); prefetch on idle) {
  <share-modal [item]="item()"/>
} @placeholder { }
```

→ Modal code không tải đến khi user click Share → modal popup ngay (prefetched).

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Lazy 3 routes
- Build + analyze: initial < 200KB
- Confirm 3 chunks tách

### Ex 2: `@defer` chart widget
- Component "fake-heavy" với delay 1s import
- Use `@defer (on viewport)` + placeholder

### Ex 3: Prefetch on hover
- Sidebar có 5 menu items
- `@defer (on interaction(item); prefetch on hover)` → load module khi hover

---

## 🟡 Bài tập trung bình (75 min)

### Ex 4: Selective preload strategy
- Preload routes có `data: { preload: true }`
- Test với 2 lazy routes (1 preload, 1 không)

### Ex 5: Modal lazy load
- AppShell luôn loaded
- Modal (form 5 fields) defer on interaction
- Đo: bundle size giảm bao nhiêu?

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Optimize 1 page → < 100KB initial JS
- Pick page có 3rd-party deps lớn (charts, maps...)
- Apply: lazy routes, `@defer`, dynamic import 3rd party
- Document trước/sau bundle sizes
- Lighthouse score > 90 mobile

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Phân tích bundle output này (paste source-map-explorer JSON). Đề xuất:
> 1. Top 3 modules nên lazy
> 2. Routes cần `@defer` blocks
> 3. Imports nào có thể direct (avoid barrel)
> Output: actionable diff."

---

## ✅ Self-check

- [ ] Lazy load 3+ routes thành công
- [ ] `@defer` với 3 trigger khác nhau (viewport, interaction, idle)
- [ ] Run source-map-explorer, đọc kết quả
- [ ] Implement custom preload strategy
- [ ] Bundle initial < 250KB cho app medium

---

## 📎 References

- `@defer`: https://angular.dev/guide/templates/defer
- Lazy loading: https://angular.dev/guide/routing/common-router-tasks#lazy-loading-feature-modules
- source-map-explorer: https://github.com/danvk/source-map-explorer
- Bundle Buddy / Bundle Analyzer

---

## 📝 Daily journal

1. Trang nào bundle bị "fat"? Strategy nào hiệu quả nhất?
2. `@defer` UX edge case: skeleton hiện chớp tắt khi load nhanh — fix sao?
