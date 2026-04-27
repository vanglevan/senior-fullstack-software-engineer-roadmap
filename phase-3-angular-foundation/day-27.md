# Day 27 — Services & Dependency Injection với `inject()`

> 🎯 **Mục tiêu**: Master Angular DI: providers, hierarchical injectors, `inject()` function, injection contexts, `provideX()` pattern.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (75 min)

### 1. Vì sao DI?

- Decouple class khỏi việc khởi tạo dependency
- Test dễ (mock)
- Singleton hoặc per-component lifecycle
- Hierarchical: child có thể override parent

### 2. Service mặc định (root-singleton)

```typescript
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class UserService {
  getUsers() { return []; }
}
```

`providedIn: 'root'` = tree-shakeable, singleton toàn app.

### 3. `inject()` function vs constructor

```typescript
// Cũ (vẫn hỗ trợ)
@Component({...})
export class OldWay {
  constructor(private http: HttpClient, private user: UserService) {}
}

// Mới (preferred from Angular 14+)
import { inject } from '@angular/core';

@Component({...})
export class NewWay {
  private http = inject(HttpClient);
  private user = inject(UserService);
}
```

**Lợi ích**:
- Có thể dùng trong functions (guards, resolvers, interceptors functional)
- Class cha không cần forward constructor args
- Cleaner inheritance

### 4. Injection contexts

`inject()` chỉ hoạt động trong **injection context**:
- Constructor của class injectable
- Field initializer của class injectable
- Factory function (`useFactory`)
- Functional guards/resolvers/interceptors
- `runInInjectionContext()` callback

```typescript
// ❌ Sai: lifecycle hook không phải injection context
ngOnInit() {
  const svc = inject(MyService);  // throws!
}

// ✅ Đúng:
private svc = inject(MyService);

// Hoặc dùng runInInjectionContext (rare):
import { EnvironmentInjector, runInInjectionContext } from '@angular/core';
private envInj = inject(EnvironmentInjector);
ngOnInit() {
  runInInjectionContext(this.envInj, () => {
    const svc = inject(MyService);
  });
}
```

### 5. Hierarchical injection

```typescript
@Component({
  selector: 'parent',
  providers: [{ provide: LoggerService, useClass: VerboseLogger }],
  template: `<child/>`
})
export class Parent {}

@Component({
  selector: 'child',
  // Inherits parent's logger
})
export class Child {
  log = inject(LoggerService);  // = VerboseLogger
}
```

Override per-component: dùng `providers: []` trên component đó.

### 6. `provideX()` pattern

Thay vì `providers: [{ provide: ..., useFactory: ... }]`, Angular team encourages `provideX()` factory functions:

```typescript
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor])),
    provideAnimationsAsync(),
  ]
};
```

### 7. Custom `provideX` cho feature

```typescript
import { EnvironmentProviders, makeEnvironmentProviders } from '@angular/core';

export interface FeatureConfig { apiUrl: string; debug: boolean; }
export const FEATURE_CONFIG = new InjectionToken<FeatureConfig>('FEATURE_CONFIG');

export function provideMyFeature(config: FeatureConfig): EnvironmentProviders {
  return makeEnvironmentProviders([
    { provide: FEATURE_CONFIG, useValue: config },
    MyFeatureService,
  ]);
}

// Usage:
// providers: [provideMyFeature({ apiUrl: '...', debug: true })]
```

### 8. InjectionToken cho config/non-class deps

```typescript
import { InjectionToken } from '@angular/core';

export const API_URL = new InjectionToken<string>('API_URL');

// app.config.ts
providers: [{ provide: API_URL, useValue: 'https://api.example.com' }]

// Service
@Injectable({ providedIn: 'root' })
export class ApiService {
  private url = inject(API_URL);
}
```

### 9. Multi providers

```typescript
export const VALIDATORS = new InjectionToken<Validator[]>('VALIDATORS');

providers: [
  { provide: VALIDATORS, useValue: emailValidator, multi: true },
  { provide: VALIDATORS, useValue: minLengthValidator, multi: true },
]

// Inject: const all = inject(VALIDATORS); // Validator[]
```

---

## 🧪 Code-along (90 min)

### Demo 1 — TodoService với BehaviorSubject → signals

```typescript
import { Injectable, signal, computed } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class TodoStore {
  private _todos = signal<Todo[]>([]);
  readonly todos = this._todos.asReadonly();
  readonly count = computed(() => this._todos().length);
  readonly active = computed(() => this._todos().filter(t => !t.done));

  add(title: string) {
    this._todos.update(arr => [...arr, { id: Date.now(), title, done: false }]);
  }
  toggle(id: number) {
    this._todos.update(arr => arr.map(t => t.id === id ? {...t, done: !t.done} : t));
  }
  remove(id: number) {
    this._todos.update(arr => arr.filter(t => t.id !== id));
  }
}
```

Component:
```typescript
@Component({...})
export class TodoList {
  store = inject(TodoStore);

  add(title: string) {
    if (title.trim()) this.store.add(title);
  }
}
```

### Demo 2 — Functional interceptor với inject()

```typescript
// auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from './auth.service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.token();

  if (token) {
    req = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  }
  return next(req);
};

// app.config.ts
provideHttpClient(withInterceptors([authInterceptor]))
```

### Demo 3 — Logger với @Inject token + multi providers

```typescript
export interface LogTransport { log(level: string, msg: string): void; }
export const LOG_TRANSPORT = new InjectionToken<LogTransport[]>('LOG_TRANSPORT');

class ConsoleTransport implements LogTransport {
  log(level: string, msg: string) { console.log(`[${level}]`, msg); }
}
class HttpTransport implements LogTransport {
  log(level: string, msg: string) { fetch('/log', {method:'POST', body:JSON.stringify({level,msg})}); }
}

@Injectable({ providedIn: 'root' })
export class Logger {
  private transports = inject(LOG_TRANSPORT);
  info(msg: string) { this.transports.forEach(t => t.log('INFO', msg)); }
}

// app.config.ts
providers: [
  { provide: LOG_TRANSPORT, useClass: ConsoleTransport, multi: true },
  { provide: LOG_TRANSPORT, useClass: HttpTransport, multi: true },
]
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: AuthService với signal
- Methods: `login(user, pwd)`, `logout()`, `isAuthenticated()`.
- Signal `currentUser`, computed `isAdmin`.

### Ex 2: ThemeService
- Signal theme `'light'|'dark'`.
- Effect ghi vào localStorage + body class.
- `inject(DOCUMENT)` để sửa attribute.

### Ex 3: API_URL token
- Tạo `API_URL` token với `useValue: environment.apiBaseUrl`.
- Inject vào ProductService.

---

## 🟡 Bài tập trung bình (75 min)

### Ex 4: NotificationService (toast)
- `show(msg, type, duration)`
- Signal queue, auto-remove sau duration
- Component `<app-toaster/>` ở root render notifications

### Ex 5: Custom feature provider
- Tạo `provideAnalytics({ apiKey: string, debug: boolean })`
- Internal: ANALYTICS_CONFIG token, AnalyticsService
- Sử dụng trong `app.config.ts`

---

## 🔴 Bài tập nâng cao (75 min)

### Ex 6: Hierarchical theming
- Root provider: default theme
- Component-level providers cho dark mode subtree
- 1 component child inject ThemeService → tự động lấy đúng instance theo level
- Viết test verify đúng instance

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Generate `provideMyFeature(config: { apiUrl: string, retries: number })`: returns EnvironmentProviders with a config token + a service that uses both. Include unit test mocking the token."

So sánh với pattern từ Angular Material (`provideAnimationsAsync()`) — AI có theo convention không?

---

## ✅ Self-check

- [ ] Convert được 1 service từ constructor injection sang `inject()`
- [ ] Tạo InjectionToken với generic type
- [ ] Hiểu khi nào injection context valid/invalid
- [ ] Viết được 1 functional interceptor dùng `inject()`
- [ ] Implement được `provideX()` cho feature module

---

## 📎 References

- DI guide: https://angular.dev/guide/di
- `inject()`: https://angular.dev/api/core/inject
- `provideX` pattern: Sander Elias's blogs
- "Angular Architects DI Deep Dive"

---

## 📝 Daily journal

1. Service nào bạn từng viết "trông như Spring Bean" — cấu trúc DI có khác gì?
2. Khi nào `providedIn: 'root'` không phù hợp?
