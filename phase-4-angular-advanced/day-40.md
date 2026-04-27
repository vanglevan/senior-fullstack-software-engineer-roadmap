# Day 40 — Mini-project: Analytics Dashboard (Angular 21)

> **Phase 4 Capstone Mini-project**: Tổng hợp tất cả kiến thức Angular 21 advanced.

## 🎯 Mục tiêu hôm nay

Build một **Analytics Dashboard** hoàn chỉnh, gói gọn 8 ngày Phase 4:
- **Signal Store** quản lý state (filters, data, UI state)
- **Lazy load** + `@defer` cho widgets
- **SSR + Hydration** cho landing/dashboard public
- **Component testing** với Vitest cho ≥3 components
- **E2E test** với Playwright cho 1 user flow chính
- **Performance**: Lighthouse score ≥90, Web Vitals trong ngưỡng tốt
- **A11y**: axe scan 0 critical violations, keyboard navigable
- **i18n**: VI + EN với Transloco

**Time budget**: 6-8 giờ (có thể chia 2 ngày nếu cần)

---

## 📚 Spec sản phẩm

### User stories
- **US-1**: Là người dùng, tôi xem được tổng quan KPI (revenue, users, conversion, churn) ở trang Dashboard.
- **US-2**: Tôi lọc dữ liệu theo khoảng thời gian (7d / 30d / 90d / custom).
- **US-3**: Tôi xem chart line cho revenue trend; chart bar cho top products.
- **US-4**: Tôi export báo cáo CSV.
- **US-5**: Tôi chuyển ngôn ngữ VI ↔ EN, dark/light theme.

### Tech requirements
- Angular 21 (zoneless mode)
- NgRx Signal Store (no NgRx classic)
- Standalone components, functional routing
- Tailwind CSS 4 hoặc Angular Material 20
- Mock backend bằng JSON Server (port 4300) để focus Frontend
- Test coverage ≥70% statements, ≥60% branches

---

## 🧪 Project bootstrap (15 min)

```bash
# Tạo workspace
ng new analytics-dashboard --standalone --style=scss --ssr=true --strict
cd analytics-dashboard

# Cài dependencies
npm install @ngrx/signals @ngrx/operators
npm install @jsverse/transloco
npm install ngx-charts d3
npm install -D vitest @analogjs/vitest-angular @testing-library/angular @testing-library/user-event jsdom
npm install -D @playwright/test
npm install -D json-server@1.0.0-beta.3

# Tạo mock data
mkdir mock && cat > mock/db.json <<'EOF'
{
  "kpi": [
    {"id": "revenue", "label": "Revenue", "value": 123456, "delta": 0.12},
    {"id": "users", "label": "Active Users", "value": 8421, "delta": -0.03},
    {"id": "conversion", "label": "Conversion %", "value": 3.4, "delta": 0.08},
    {"id": "churn", "label": "Churn %", "value": 1.2, "delta": -0.02}
  ],
  "revenueTrend": [
    {"date": "2026-04-01", "value": 12000},
    {"date": "2026-04-02", "value": 13500}
  ],
  "topProducts": [
    {"name": "Pro Plan", "revenue": 45000},
    {"name": "Team Plan", "revenue": 32000}
  ]
}
EOF

# Add scripts vào package.json
# "mock": "json-server mock/db.json --port 4300"
# "test": "vitest"
# "e2e": "playwright test"
```

### Folder structure đề xuất

```
src/app/
├── core/
│   ├── api/
│   │   ├── dashboard.api.ts          # HTTP service (httpResource)
│   │   └── api.types.ts
│   ├── i18n/
│   │   └── transloco.config.ts
│   └── theme/
│       └── theme.service.ts
├── features/
│   └── dashboard/
│       ├── dashboard.routes.ts        # lazy
│       ├── dashboard-shell.component.ts
│       ├── store/
│       │   └── dashboard.store.ts     # Signal Store
│       ├── components/
│       │   ├── kpi-card/
│       │   ├── filter-bar/
│       │   ├── revenue-chart/        # @defer
│       │   └── top-products-chart/   # @defer
│       └── dashboard.component.ts
├── shared/
│   ├── ui/                            # button, card, skeleton
│   └── pipes/
└── app.routes.ts
```

---

## 🛠 Code skeleton (chi tiết các phần lõi)

### 1. Signal Store cho dashboard

```ts
// features/dashboard/store/dashboard.store.ts
import { signalStore, withState, withMethods, withComputed, patchState } from '@ngrx/signals';
import { computed, inject } from '@angular/core';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { pipe, switchMap, tap } from 'rxjs';
import { tapResponse } from '@ngrx/operators';
import { DashboardApi } from '../../../core/api/dashboard.api';

export type DateRange = '7d' | '30d' | '90d' | 'custom';

interface DashboardState {
  range: DateRange;
  customFrom: string | null;
  customTo: string | null;
  kpi: Kpi[];
  revenueTrend: TrendPoint[];
  topProducts: ProductRevenue[];
  loading: boolean;
  error: string | null;
}

const initialState: DashboardState = {
  range: '30d',
  customFrom: null,
  customTo: null,
  kpi: [],
  revenueTrend: [],
  topProducts: [],
  loading: false,
  error: null,
};

export const DashboardStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withComputed((s) => ({
    totalRevenue: computed(() =>
      s.revenueTrend().reduce((sum, p) => sum + p.value, 0)
    ),
    isCustom: computed(() => s.range() === 'custom'),
  })),
  withMethods((store, api = inject(DashboardApi)) => ({
    setRange(range: DateRange) {
      patchState(store, { range });
    },
    setCustomDates(from: string, to: string) {
      patchState(store, { range: 'custom', customFrom: from, customTo: to });
    },
    load: rxMethod<void>(
      pipe(
        tap(() => patchState(store, { loading: true, error: null })),
        switchMap(() =>
          api.getDashboard({
            range: store.range(),
            from: store.customFrom(),
            to: store.customTo(),
          }).pipe(
            tapResponse({
              next: (data) => patchState(store, { ...data, loading: false }),
              error: (err: Error) => patchState(store, { loading: false, error: err.message }),
            })
          )
        )
      )
    ),
  }))
);
```

### 2. API service với httpResource

```ts
// core/api/dashboard.api.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient, httpResource } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class DashboardApi {
  private http = inject(HttpClient);
  private base = '/api';

  getDashboard(params: {
    range: string;
    from: string | null;
    to: string | null;
  }): Observable<{ kpi: Kpi[]; revenueTrend: TrendPoint[]; topProducts: ProductRevenue[] }> {
    return this.http.get<any>(`${this.base}/dashboard`, { params: params as any });
  }
}
```

### 3. Filter bar component (signal inputs/outputs)

```ts
// components/filter-bar/filter-bar.component.ts
import { ChangeDetectionStrategy, Component, input, output } from '@angular/core';
import { TranslocoModule } from '@jsverse/transloco';

type Range = '7d' | '30d' | '90d' | 'custom';

@Component({
  selector: 'app-filter-bar',
  imports: [TranslocoModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="flex gap-2 items-center" role="group" [attr.aria-label]="'dashboard.filterLabel' | transloco">
      @for (r of ranges; track r) {
        <button
          type="button"
          [class.active]="r === selected()"
          [attr.aria-pressed]="r === selected()"
          (click)="rangeChange.emit(r)">
          {{ 'dashboard.range.' + r | transloco }}
        </button>
      }
    </div>
  `,
})
export class FilterBarComponent {
  selected = input.required<Range>();
  rangeChange = output<Range>();
  ranges: Range[] = ['7d', '30d', '90d', 'custom'];
}
```

### 4. Dashboard shell với @defer

```ts
// dashboard.component.ts
import { ChangeDetectionStrategy, Component, inject, OnInit } from '@angular/core';
import { DashboardStore } from './store/dashboard.store';
import { KpiCardComponent } from './components/kpi-card/kpi-card.component';
import { FilterBarComponent } from './components/filter-bar/filter-bar.component';

@Component({
  selector: 'app-dashboard',
  imports: [KpiCardComponent, FilterBarComponent],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <header class="dash-header">
      <h1>{{ 'dashboard.title' | transloco }}</h1>
      <app-filter-bar
        [selected]="store.range()"
        (rangeChange)="onRangeChange($event)" />
    </header>

    <section class="kpi-grid" aria-label="KPI overview">
      @for (k of store.kpi(); track k.id) {
        <app-kpi-card [data]="k" />
      } @empty {
        <p>No data</p>
      }
    </section>

    <section class="charts-grid">
      @defer (on viewport; prefetch on idle) {
        <app-revenue-chart [data]="store.revenueTrend()" />
      } @placeholder {
        <div class="skeleton" style="height:320px"></div>
      } @loading (after 100ms; minimum 300ms) {
        <p>Loading chart...</p>
      }

      @defer (on interaction) {
        <app-top-products-chart [data]="store.topProducts()" />
      } @placeholder {
        <button>Show top products</button>
      }
    </section>
  `,
})
export class DashboardComponent implements OnInit {
  protected store = inject(DashboardStore);

  ngOnInit() {
    this.store.load();
  }

  onRangeChange(r: '7d' | '30d' | '90d' | 'custom') {
    this.store.setRange(r);
    this.store.load();
  }
}
```

### 5. Lazy route

```ts
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    loadComponent: () => import('./features/landing/landing.component'),
  },
  {
    path: 'dashboard',
    loadChildren: () => import('./features/dashboard/dashboard.routes'),
  },
];
```

### 6. SSR config

```ts
// server.ts (auto-generated by ng new --ssr)
// Đảm bảo: useHttpClientTransfer + provideClientHydration(withIncrementalHydration())
// trong app.config.ts
```

---

## 🟢 Bài tập cơ bản

### Ex 1: Build KPI cards (45 min)
- Tạo `KpiCardComponent` nhận `data: Kpi` qua `input.required`
- Hiển thị value formatted theo locale (`Intl.NumberFormat`)
- Delta arrow up/down với màu green/red
- A11y: dùng `aria-label` mô tả KPI cho screen reader

### Ex 2: Implement filter bar (30 min)
- 4 nút range, active state visible
- Khi click → emit ra parent → store update → reload data
- Keyboard: arrow left/right để chuyển nút, Enter để chọn

### Ex 3: Wire up Signal Store (45 min)
- Ghép DashboardStore vào dashboard.component
- Khi mount → load
- Khi range thay đổi → reload
- Skeleton loading khi `store.loading()` true

---

## 🟡 Bài tập trung bình

### Ex 4: Charts với @defer (90 min)
- `RevenueChartComponent` dùng ngx-charts line chart, lazy load via `@defer (on viewport)`
- `TopProductsChartComponent` lazy load via `@defer (on interaction)`
- Chart phải responsive, dùng `ResizeObserver`
- Verify trong `dist/`: chart bundle là chunk riêng

### Ex 5: i18n + Theme toggle (60 min)
- Setup Transloco với `vi` (default) và `en`
- Tất cả text trong UI dùng `| transloco`
- Theme service: signal `theme: 'light' | 'dark'`, persist vào localStorage qua effect
- Toggle button ở header

### Ex 6: Custom date range picker (60 min)
- Khi range = 'custom' → hiển thị 2 input date
- Validate: from ≤ to, range ≤ 365 ngày
- Hiển thị error inline, button "Apply" disabled khi invalid

---

## 🔴 Bài tập nâng cao

### Ex 7: CSV Export với Web Worker (90 min)
- Khi user click "Export CSV":
  - Spawn Web Worker để build CSV string (tránh block main thread)
  - Trả về Blob → download qua `URL.createObjectURL`
- Với dataset 10,000 rows, main thread không freeze
- Kiểm chứng bằng Chrome DevTools Performance tab

```ts
// csv.worker.ts
addEventListener('message', ({ data }) => {
  const { rows, headers } = data;
  const csv = [headers.join(',')]
    .concat(rows.map((r: any) => headers.map((h: string) => JSON.stringify(r[h] ?? '')).join(',')))
    .join('\n');
  postMessage(csv);
});
```

```ts
// usage trong component
const worker = new Worker(new URL('./csv.worker.ts', import.meta.url), { type: 'module' });
worker.onmessage = ({ data }) => download('report.csv', data);
worker.postMessage({ rows: this.store.revenueTrend(), headers: ['date', 'value'] });
```

---

## 🤖 AI Pair Programming Task (mandatory, 90 min)

### Mục tiêu: dùng Claude Code để hoàn tất phần testing + perf audit

**Workflow:**

1. **Tạo CLAUDE.md** ở root:
   ```md
   # Project: Analytics Dashboard
   - Angular 21, zoneless, signal-first
   - NgRx Signal Store
   - Vitest + @testing-library/angular for component tests
   - Playwright for E2E
   - Tailwind CSS 4
   - Coverage targets: 70% statements, 60% branches
   - Naming: *.component.ts, *.store.ts, *.api.ts
   ```

2. **Plan-first prompt**:
   > "Đề xuất kế hoạch test cho DashboardStore và DashboardComponent: list ra các test case (happy path, error, edge case) trước khi viết code. Tôi sẽ duyệt rồi bảo bạn implement."

3. **Test-driven prompt** (sau khi duyệt plan):
   > "Implement các test case 1-3 cho DashboardStore. Dùng `TestBed`, mock DashboardApi với `provideHttpClientTesting`. Đừng đụng vào component tests vội."

4. **Diff-only prompt** cho fix:
   > "Test 'load handles error' đang fail vì store không reset loading khi error. Show diff fix cho store, đừng rewrite cả file."

5. **Critique-loop**:
   > "Đánh giá code coverage report. Tìm 3 nhánh chưa cover và đề xuất test bổ sung."

6. **Performance audit prompt**:
   > "Chạy `npm run build` và đọc bundle stats. Kể tên 3 chunk lớn nhất và đề xuất giảm bundle size. KHÔNG implement, chỉ đề xuất."

**Deliverable**: 
- Ít nhất 8 unit tests (store + 2 components) pass
- 1 E2E test Playwright pass (user filter range + view chart)
- File `AI_LOG.md` ghi lại 5 prompt + đánh giá output

---

## ✅ Self-check checklist

- [ ] Project chạy được với `npm start` + `npm run mock`
- [ ] Dashboard hiển thị 4 KPI + 2 charts đúng dữ liệu
- [ ] Đổi range filter → data reload
- [ ] Charts lazy load: kiểm chứng trong Network tab (chunk tải riêng)
- [ ] SSR: view-source HTML có chứa text "Revenue" (không chỉ là `<app-root>`)
- [ ] Lighthouse Performance ≥ 90, A11y ≥ 95
- [ ] axe DevTools: 0 violations critical/serious
- [ ] Đổi VI ↔ EN: tất cả text đổi, không còn key raw
- [ ] Dark/light toggle hoạt động, persist sau reload
- [ ] CSV export: file tải về đúng format, không block UI
- [ ] Coverage ≥ 70%: `npm test -- --coverage`
- [ ] Playwright E2E pass trên `chromium` + `firefox`
- [ ] Tất cả components dùng `OnPush` + signals
- [ ] Không có `any` (trừ chỗ thật sự cần, có comment)
- [ ] AI_LOG.md có đủ 5 prompt + reflection

---

## 📎 References

- ngx-charts: https://swimlane.github.io/ngx-charts/
- Transloco: https://jsverse.gitbook.io/transloco/
- NgRx Signals examples: https://github.com/ngrx/platform/tree/main/projects/example-app
- Web Workers in Angular: https://angular.dev/ecosystem/web-workers
- Lighthouse CI: https://github.com/GoogleChrome/lighthouse-ci

---

## 📝 Daily journal

Hôm nay viết 5 đoạn:
1. **Cấu trúc**: Bạn tổ chức folder thế nào? Nếu làm lại sẽ thay đổi gì?
2. **Signal Store**: Khó nhất khi viết store là gì? Khi nào thấy nó "đáng giá" hơn service + RxJS thuần?
3. **Performance**: Trước & sau optimization, Lighthouse score chênh bao nhiêu? Thay đổi nào tác động lớn nhất?
4. **A11y**: 3 điều bạn đã sửa sau khi chạy axe.
5. **AI usage**: AI giúp được phần nào nhất? Phần nào AI gây tốn thời gian hơn là tự làm?

---

## 🎉 Bạn vừa hoàn thành Phase 4!

Sang Phase 5 — **Fullstack Integration** — nơi backend Spring Boot 4 và frontend Angular 21 sẽ "kết duyên".
