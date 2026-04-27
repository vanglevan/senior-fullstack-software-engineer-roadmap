# Day 38 — Performance Optimization

> 🎯 **Mục tiêu**: Master Angular perf: change detection (zoneless, OnPush), trackBy/track, Image directive, perf budget, Lighthouse audit, Web Vitals.

⏱️ **Time budget**: 6-7 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Web Vitals (Core)

| Metric | Target | What |
|---|---|---|
| **LCP** (Largest Contentful Paint) | < 2.5s | Largest visible element rendered |
| **INP** (Interaction to Next Paint) | < 200ms | Tap-to-response latency (replaced FID 2024) |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Visual stability |
| **TTFB** (Time to First Byte) | < 800ms | Server response |
| **FCP** (First Contentful Paint) | < 1.8s | First text/image visible |

### 2. Angular Change Detection (CD)

Angular 21 mặc định **zoneless mode** (with `provideZonelessChangeDetection()`). Trong zoneless:
- CD chỉ trigger bởi: signals updates, `markForCheck()`, async pipe, event listener (manual)
- KHÔNG còn Zone.js patches setTimeout, fetch, etc.
- Faster, less memory, predictable

```typescript
// app.config.ts
import { provideZonelessChangeDetection } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection(), ...]
};
```

### 3. OnPush strategy (legacy compat)

Nếu code legacy còn dùng zone.js, OnPush components only re-render khi:
- @Input thay đổi (referentially)
- Event in component template
- Manual `markForCheck()` / `detectChanges()`
- Async pipe emits new value

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  ...
})
```

→ Năm 2026, signal-based + zoneless thay thế OnPush. Với signals, CD tự fine-grained.

### 4. Track function trong @for

```html
<!-- ✅ Track by id (stable identity) -->
@for (item of items(); track item.id) { ... }

<!-- ❌ Track by index (re-renders all on insert) -->
@for (item of items(); track $index) { ... }
```

Track sai → list re-render khi 1 item thay đổi → DOM thrashing.

### 5. NgOptimizedImage

```html
<img ngSrc="hero.jpg" width="1200" height="800" priority>
<!-- Auto: lazy loading, srcset, dimensions, fetchpriority -->
```

```typescript
import { provideImgixLoader, NgOptimizedImage } from '@angular/common';

providers: [provideImgixLoader('https://cdn.example.com')]
```

### 6. Standalone + lazy load (Day 34)

Reminder:
- Lazy routes
- `@defer` blocks
- `loadChildren` for subtrees

### 7. computed() + memoization

```typescript
// ❌ Function trong template re-runs every CD cycle
@Component({
  template: `<p>{{ getTotal() }}</p>`,
  ...
})
class C {
  items = signal([...]);
  getTotal() { return this.items().reduce((a,b) => a + b.price, 0); }
}

// ✅ Computed memoized
class C {
  items = signal([...]);
  total = computed(() => this.items().reduce((a,b) => a + b.price, 0));
}
// template: {{ total() }}
```

### 8. Virtual scrolling (CDK)

```bash
npm i @angular/cdk
```

```html
<cdk-virtual-scroll-viewport itemSize="50" style="height: 400px">
  @for (user of users; track user.id) {
    <div class="user" style="height: 50px">{{ user.name }}</div>
  }
</cdk-virtual-scroll-viewport>
```

→ Render chỉ visible items + buffer. Cần thiết cho list >> 100 items.

### 9. Avoid expensive operations

- ❌ `JSON.parse(JSON.stringify(obj))` deep clone hot path → use `structuredClone()`
- ❌ Heavy computations trong template → move to computed
- ❌ Subscribing to same observable nhiều places → `share()` / multicast / signal
- ❌ Big lib mà chỉ dùng 1 function → import direct (`lodash-es/get` not `lodash`)
- ❌ Synchronous heavy work trong `ngOnInit` → defer hoặc Web Worker

### 10. Performance budget

`angular.json`:
```json
"budgets": [
  { "type": "initial", "maximumWarning": "500kb", "maximumError": "800kb" },
  { "type": "anyComponentStyle", "maximumWarning": "2kb", "maximumError": "4kb" }
]
```

→ Build fails nếu vượt → CI catches regression.

### 11. Lighthouse audit

```bash
npm i -g lighthouse
lighthouse http://localhost:4200 --view --preset=desktop
```

Hoặc Chrome DevTools → Lighthouse tab. Run mode: Mobile (slow CPU + 4G). Target ≥ 90.

### 12. Profile với Angular DevTools

Chrome ext "Angular DevTools" → Profiler tab. Record interactions → see CD passes per component.

---

## 🧪 Code-along (120 min)

### Demo 1 — Migrate sang zoneless

```typescript
// app.config.ts
import { provideZonelessChangeDetection } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection(), ...]
};

// Remove Zone.js polyfill from polyfills array (or angular.json)
```

Test: chạy app, navigate, click. Compare bundle size + perf trước/sau.

⚠️ Nếu app dùng async pipe nặng / setTimeout, có thể cần fix:
```typescript
// Old: setTimeout triggers CD via Zone
setTimeout(() => this.data = newData, 1000);

// Zoneless: cần signal + manual cdr.markForCheck if not signal
this.data.set(newData);  // signal updates → CD auto
```

### Demo 2 — trackBy fix

```typescript
@Component({
  template: `
    @for (item of items(); track item.id) {
      <item-row [item]="item" (click)="select(item)"/>
    }
  `
})
class List {
  items = signal<Item[]>([...big array]);

  select(item: Item) {
    // Mutate creates new ref but same id → only this row re-renders
    this.items.update(arr => arr.map(i => i.id === item.id ? {...i, selected: true} : i));
  }
}
```

Compare DOM updates với và không track.

### Demo 3 — Virtual scroll 10k items

```typescript
import { ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  imports: [ScrollingModule],
  template: `
    <cdk-virtual-scroll-viewport itemSize="60" style="height: 600px">
      @for (user of users; track user.id) {
        <div style="height: 60px">{{ user.name }} - {{ user.email }}</div>
      }
    </cdk-virtual-scroll-viewport>
  `
})
class Users {
  users = Array.from({length: 10000}, (_, i) => ({ id: i, name: `User ${i}`, email: `u${i}@x.com` }));
}
```

DevTools Performance: trước (no virtual) vs sau.

### Demo 4 — NgOptimizedImage demo

```html
<!-- Before -->
<img src="hero.jpg" alt="Hero">

<!-- After -->
<img ngSrc="hero.jpg" width="1200" height="800" alt="Hero" priority>
```

Lighthouse: LCP improvement.

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Lighthouse current app
- Run audit, screenshot results
- Identify top 3 issues

### Ex 2: Fix trackBy in 3 lists
- Audit @for blocks → all use stable id
- Profile trước/sau

### Ex 3: Convert function calls to computed
- Find 3 templates với `{{ method() }}` → migrate to computed signal

---

## 🟡 Bài tập trung bình (90 min)

### Ex 4: Migrate to zoneless
- Existing project (any size)
- Remove Zone.js
- Fix all CD issues
- Verify perf improvement (bundle size, LCP)

### Ex 5: Optimize image-heavy page
- 10+ images trên page
- Apply NgOptimizedImage (priority cho hero, lazy cho rest)
- LCP < 2.5s mobile

---

## 🔴 Bài tập nâng cao (120 min)

### Ex 6: Achieve all-green Lighthouse
- Target: Performance ≥ 90, Accessibility ≥ 95, SEO ≥ 95, Best Practices ≥ 95 (mobile)
- Allowed techniques: lazy load, SSR/prerender, image optimization, defer, virtual scroll, bundle split
- Document the changes (before/after metrics)

---

## 🤖 AI Pair Programming (45 min)

**Prompt**:
> "Performance audit của Angular app này (paste main.html, key components, route config). Output:
> 1. Top 5 bottlenecks (estimated impact)
> 2. Concrete fixes (code diffs)
> 3. Order of priority (effort/impact ratio)"

---

## ✅ Self-check

- [ ] Lighthouse Performance ≥ 90 mobile
- [ ] All @for blocks dùng stable track
- [ ] Migrated to zoneless OR all components OnPush
- [ ] NgOptimizedImage cho hero/featured images
- [ ] Bundle size < 500KB initial
- [ ] Hiểu Web Vitals: LCP, INP, CLS

---

## 📎 References

- Angular performance guide: https://angular.dev/guide/best-practices
- Web.dev vitals: https://web.dev/articles/vitals
- NgOptimizedImage: https://angular.dev/api/common/NgOptimizedImage
- Zoneless: https://angular.dev/guide/experimental/zoneless

---

## 📝 Daily journal

1. Bottleneck thực sự ở đâu (network, CD, DOM)?
2. Trade-off bạn từ chối: (e.g., không SSR vì over-engineering cho SaaS B2B internal)
