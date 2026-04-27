# Day 35 — SSR & Hydration (Angular Universal evolved)

> 🎯 **Mục tiêu**: Hiểu SSR, hydration types (full, incremental, partial), TransferState, common pitfalls (window, localStorage), debug.

⏱️ **Time budget**: 6-7 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Vì sao SSR?

- **SEO**: Crawler thấy HTML đầy đủ ngay (Google đã JS-render được nhưng SSR giúp các bot khác)
- **Time-to-First-Contentful-Paint (FCP)** nhanh hơn
- **Social link previews** (OG tags rendered)
- Trade-off: server cost, complexity, **window/document undefined**

### 2. Hydration là gì?

Sau khi browser nhận HTML server-rendered, Angular "rehydrate" — gắn event listeners, không re-render lại DOM. Trước hydration: DOM có sẵn HTML; client tải JS rồi "claim" nó.

### 3. Hydration types Angular 21

- **Full hydration** (default): toàn app rehydrate ngay → biggest JS up front
- **Incremental hydration** (Angular 19+, stable 20+): hydrate per `@defer` block khi trigger fire → less JS

### 4. Setup SSR

```bash
ng add @angular/ssr
```

Tự thêm:
- `server.ts` (Express server)
- Build config cho `ssr` target
- `provideClientHydration()` trong app config
- `@angular/ssr` package

```typescript
// app.config.ts
import { provideClientHydration, withEventReplay } from '@angular/platform-browser';

export const appConfig: ApplicationConfig = {
  providers: [
    provideClientHydration(withEventReplay()),
    // ...
  ]
};
```

`withEventReplay()`: Angular ghi events trước hydration (clicks etc) và replay sau khi hydration done → no lost interactions.

### 5. Incremental hydration (Angular 21)

```typescript
import { provideClientHydration, withIncrementalHydration } from '@angular/platform-browser';

provideClientHydration(withIncrementalHydration())
```

Trong template:
```html
@defer (hydrate on viewport) {
  <heavy-chart [data]="data"/>
}

@defer (hydrate on interaction(button)) {
  <comments-panel/>
}

@defer (hydrate never) {
  <static-content/>     <!-- Never hydrate, stay as static HTML -->
}
```

→ Chỉ JS cần cho component gốc + visible blocks load ngay; chunks khác load on-demand. Killer feature cho large apps.

### 6. SSR pitfalls

```typescript
// ❌ Sẽ throw on server
constructor() {
  if (window.innerWidth < 768) ...
  localStorage.getItem('x');
  document.cookie;
}
```

**Fix với DOCUMENT injection token + isPlatformBrowser**:

```typescript
import { isPlatformBrowser, DOCUMENT } from '@angular/common';
import { PLATFORM_ID, inject } from '@angular/core';

@Component({...})
export class MyComp {
  private doc = inject(DOCUMENT);
  private platformId = inject(PLATFORM_ID);

  ngOnInit() {
    if (isPlatformBrowser(this.platformId)) {
      const w = this.doc.defaultView!.innerWidth;
      localStorage.getItem('x');
    }
  }
}
```

Hoặc skip block SSR-only:
```html
@if (isBrowser()) { <browser-only-thing/> }
```

### 7. TransferState — share data SSR → client

Tránh fetch data 2 lần (server + client):

```typescript
import { TransferState, makeStateKey } from '@angular/core';

const USERS_KEY = makeStateKey<User[]>('users');

@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private transfer = inject(TransferState);
  private platformId = inject(PLATFORM_ID);

  getAll() {
    if (this.transfer.hasKey(USERS_KEY)) {
      const data = this.transfer.get(USERS_KEY, []);
      this.transfer.remove(USERS_KEY);
      return of(data);
    }

    return this.http.get<User[]>('/api/users').pipe(
      tap(data => {
        if (!isPlatformBrowser(this.platformId)) {
          this.transfer.set(USERS_KEY, data);
        }
      })
    );
  }
}
```

`provideHttpClient(withFetch())` + Angular SSR: tự động transfer state cho HTTP cache (không cần code thủ công cho mọi GET).

### 8. Prerendering (SSG)

```bash
ng build --prerender
```

Pre-build HTML cho list URLs (configured in `prerender` array). Output static HTML files → deploy CDN.

→ Khi nào dùng:
- Marketing/landing pages (static-ish)
- Blog/docs

### 9. Server routes config

```typescript
// app.routes.server.ts
import { RenderMode, ServerRoute } from '@angular/ssr';

export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },
  { path: 'about', renderMode: RenderMode.Prerender },
  { path: 'product/:id', renderMode: RenderMode.Server },     // dynamic SSR
  { path: 'admin/**', renderMode: RenderMode.Client },        // CSR only
];
```

### 10. Debugging SSR

- Browser network: response HTML → check rendered content
- `node --inspect dist/server.mjs` → debug server-side
- `@angular/ssr` logs: enable verbose
- Common: "Unsupported value for HostBinding" → có DOM access trong constructor

---

## 🧪 Code-along (120 min)

### Demo 1 — Add SSR to existing app

```bash
ng add @angular/ssr
ng build
ng serve:ssr
```

Open `view-source` → confirm HTML có content (not just `<app-root></app-root>`).

### Demo 2 — Fix `window` / `localStorage`

```typescript
// theme.service.ts
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private platformId = inject(PLATFORM_ID);
  theme = signal<'light'|'dark'>(this.loadInitial());

  private loadInitial(): 'light'|'dark' {
    if (!isPlatformBrowser(this.platformId)) return 'light';
    return (localStorage.getItem('theme') as any) ?? 'light';
  }

  toggle() {
    this.theme.update(t => t === 'light' ? 'dark' : 'light');
    if (isPlatformBrowser(this.platformId)) {
      localStorage.setItem('theme', this.theme());
    }
  }
}
```

### Demo 3 — Incremental hydration với @defer

```typescript
// app.config.ts
provideClientHydration(withIncrementalHydration(), withEventReplay())
```

```html
<!-- home.html -->
<header>...</header>
<hero-banner/>

@defer (hydrate on viewport) {
  <product-list/>
}

@defer (hydrate on interaction; on viewport) {
  <newsletter-signup/>
}

@defer (hydrate never) {
  <footer/>
}
```

DevTools → Network: confirm component chunks không tải ngay; tải khi scroll/interact.

### Demo 4 — TransferState cho HTTP

```typescript
// httpClient với withFetch tự transfer state
provideHttpClient(withFetch())  // đủ rồi cho GET cache
```

Bằng cách dùng `withFetch()`, Angular wraps HTTP calls in TransferState automatically. Server fetches once, ships data in HTML, client uses cached.

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Add SSR
- Existing project nhỏ → `ng add @angular/ssr`
- Build + verify view-source

### Ex 2: Fix DOM access
- Identify 3 nơi dùng `window`/`document` → wrap với platform check

### Ex 3: Prerender list of routes
- Configure `app.routes.server.ts` với 5 static routes prerender

---

## 🟡 Bài tập trung bình (90 min)

### Ex 4: Incremental hydration cho landing page
- Hero + nav: hydrate immediate
- Features section: `@defer (hydrate on viewport)`
- Reviews: `@defer (hydrate on viewport; prefetch on idle)`
- Footer: `@defer (hydrate never)`
- Đo bundle JS ban đầu trước/sau

### Ex 5: TransferState manual cho 1 endpoint
- 1 API call dùng makeStateKey
- Verify network: client không gọi lại API sau hydration

---

## 🔴 Bài tập nâng cao (120 min)

### Ex 6: Migrate full project sang SSR-friendly
- Project có sẵn (CSR-only)
- Audit: list nơi dùng `window`, `document`, `localStorage`, `navigator`...
- Refactor: dùng DOCUMENT, isPlatformBrowser, defer, TransferState
- Verify Lighthouse SEO + Performance > 90 mobile

---

## 🤖 AI Pair Programming (45 min)

**Prompt**:
> "Audit codebase này (paste vài files) cho SSR readiness. Find:
> - Direct `window`/`document` access
> - 3rd-party libs SSR-incompatible
> - Components nên dùng `@defer (hydrate on ...)`
> Output: list issues + fix patches."

---

## ✅ Self-check

- [ ] Setup SSR thành công, view-source có HTML
- [ ] Fix all DOM-access errors (no `window is not defined`)
- [ ] Implement incremental hydration ≥ 1 block
- [ ] TransferState working cho 1 API call
- [ ] Prerender 1 page, deploy được lên hosting tĩnh

---

## 📎 References

- SSR: https://angular.dev/guide/ssr
- Hydration: https://angular.dev/guide/hydration
- Incremental hydration: https://angular.dev/guide/incremental-hydration
- TransferState: https://angular.dev/api/core/TransferState

---

## 📝 Daily journal

1. SSR fix nào tốn nhất thời gian (window? library? routing?)
2. Incremental hydration giúp bundle giảm bao nhiêu so với full?
