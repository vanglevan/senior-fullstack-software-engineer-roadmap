# Day 31 — HttpClient & Interceptors

> 🎯 **Mục tiêu**: Master HttpClient, functional interceptors, error handling, retry, request cancellation, httpResource, HTTP context.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (75 min)

### 1. Setup

```typescript
// app.config.ts
import { provideHttpClient, withInterceptors, withFetch } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withFetch(),                            // dùng fetch API thay vì XHR
      withInterceptors([authInterceptor, errorInterceptor]),
    ),
  ]
};
```

`withFetch()` → server-side rendering tốt hơn, AbortController support.

### 2. Basic GET/POST/PUT/DELETE

```typescript
import { HttpClient, HttpParams, HttpHeaders } from '@angular/common/http';
import { inject } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private base = 'https://api.example.com';

  getAll(query?: string) {
    let params = new HttpParams();
    if (query) params = params.set('q', query);
    return this.http.get<User[]>(`${this.base}/users`, { params });
  }

  getById(id: string) {
    return this.http.get<User>(`${this.base}/users/${id}`);
  }

  create(user: NewUser) {
    return this.http.post<User>(`${this.base}/users`, user);
  }

  update(id: string, patch: Partial<User>) {
    return this.http.patch<User>(`${this.base}/users/${id}`, patch);
  }

  delete(id: string) {
    return this.http.delete<void>(`${this.base}/users/${id}`);
  }
}
```

### 3. Interceptors (functional, Angular 15+)

```typescript
// auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.token();

  if (token && !req.url.includes('/public')) {
    req = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  }
  return next(req);
};
```

### 4. Error interceptor + retry

```typescript
import { catchError, retry, timer, throwError } from 'rxjs';

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);
  const toast = inject(ToastService);

  return next(req).pipe(
    retry({
      count: 2,
      delay: (err, attempt) => {
        if (err.status >= 500) return timer(Math.pow(2, attempt) * 500);
        throw err;
      }
    }),
    catchError((err) => {
      if (err.status === 401) {
        router.navigate(['/login']);
      } else if (err.status === 403) {
        toast.error('Forbidden');
      } else if (err.status >= 500) {
        toast.error('Server error');
      }
      return throwError(() => err);
    })
  );
};
```

### 5. Loading interceptor (track in-flight)

```typescript
@Injectable({ providedIn: 'root' })
export class LoadingService {
  private count = signal(0);
  loading = computed(() => this.count() > 0);
  inc() { this.count.update(n => n + 1); }
  dec() { this.count.update(n => n - 1); }
}

export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const loading = inject(LoadingService);
  loading.inc();
  return next(req).pipe(finalize(() => loading.dec()));
};
```

### 6. HTTP context (skip interceptor cho specific request)

```typescript
import { HttpContextToken, HttpContext } from '@angular/common/http';

export const SKIP_AUTH = new HttpContextToken<boolean>(() => false);

// In service
this.http.get('/public/data', {
  context: new HttpContext().set(SKIP_AUTH, true)
});

// In interceptor
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.context.get(SKIP_AUTH)) return next(req);
  // ... add token
  return next(req);
};
```

### 7. httpResource (Angular 21+) - signal-first HTTP

```typescript
import { httpResource } from '@angular/common/http';

@Component({...})
export class UserList {
  query = signal('');

  users = httpResource<User[]>(() => ({
    url: `/api/users`,
    params: { q: this.query() },
    method: 'GET'
  }));

  // Template:
  // @if (users.isLoading()) { <spinner/> }
  // @if (users.error()) { <error :err="users.error()"/> }
  // @for (u of users.value(); track u.id) { ... }
}
```

Auto re-fetches when reactive deps change. Auto-cancels previous request (with `withFetch`).

### 8. File upload

```typescript
upload(file: File) {
  const fd = new FormData();
  fd.append('file', file);
  return this.http.post<UploadResp>('/api/upload', fd, {
    reportProgress: true,
    observe: 'events'
  });
}

// In component
uploadFile(file: File) {
  this.api.upload(file).subscribe(event => {
    if (event.type === HttpEventType.UploadProgress) {
      this.progress.set(Math.round(100 * event.loaded / (event.total ?? 1)));
    } else if (event instanceof HttpResponse) {
      this.result.set(event.body);
    }
  });
}
```

### 9. Cancellation

Với `withFetch()`, unsubscribe = AbortController.abort():

```typescript
private cancel$ = new Subject<void>();

search(q: string) {
  this.cancel$.next();  // cancel previous
  this.api.search(q).pipe(takeUntil(this.cancel$)).subscribe(...);
}
```

Với httpResource, tự động cancel khi deps change.

### 10. Convert Observable → Signal

```typescript
import { toSignal } from '@angular/core/rxjs-interop';

users = toSignal(this.userSvc.getAll(), { initialValue: [] });
```

---

## 🧪 Code-along (90 min)

### Demo 1 — Full UserService

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private base = inject(API_URL);

  list(filters: { q?: string; page: number; size: number }) {
    let params = new HttpParams()
      .set('page', filters.page)
      .set('size', filters.size);
    if (filters.q) params = params.set('q', filters.q);

    return this.http.get<Page<User>>(`${this.base}/users`, { params });
  }

  // ... CRUD methods
}
```

### Demo 2 — Auth + Loading + Error interceptors

Setup chained interceptors trong `app.config.ts`:

```typescript
provideHttpClient(
  withInterceptors([
    authInterceptor,      // adds bearer
    loadingInterceptor,   // tracks count
    errorInterceptor,     // handles 4xx/5xx
  ])
)
```

### Demo 3 — Resource pattern cho master-detail

```typescript
@Component({...})
export class UserMasterDetail {
  page = signal(1);
  selectedId = signal<string | null>(null);

  list = httpResource<Page<User>>(() => ({
    url: '/api/users',
    params: { page: this.page() }
  }));

  selected = httpResource<User | null>(() => {
    const id = this.selectedId();
    return id ? { url: `/api/users/${id}` } : undefined;  // skip if null
  });
}
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: ProductService CRUD
- 5 methods, all typed
- Tests với HttpTestingController

### Ex 2: Auth interceptor
- Inject token from AuthService
- Skip cho `/auth/login`, `/public/*`

### Ex 3: 401 handler
- Khi 401: clear token, navigate to /login với returnUrl

---

## 🟡 Bài tập trung bình (75 min)

### Ex 4: Cache interceptor
- Cache GET requests in-memory bằng Map<url, response>
- TTL 30s
- Skip cache nếu request có context `SKIP_CACHE = true`

### Ex 5: Retry với exponential backoff
- Retry 5xx 3 lần (delays: 500ms, 1s, 2s)
- KHÔNG retry 4xx
- Toast "Retrying..." khi retry

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Refresh token interceptor
- Khi 401 → call `/auth/refresh` với refresh token
- Trong khi refresh: queue các pending requests, replay sau khi refresh xong
- Nếu refresh fail → logout
- Concurrent 401s → chỉ trigger 1 lần refresh

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Audit interceptor chain (paste code). Find:
> 1. Race conditions với refresh token
> 2. Memory leaks (subscribers not cleaned)
> 3. Order issues (auth before logging?)
> Output: list of issues + suggested fixes (diff)."

---

## ✅ Self-check

- [ ] Implement được full CRUD service typed
- [ ] Functional interceptor với inject
- [ ] HTTP context để skip behavior
- [ ] httpResource cho list + detail
- [ ] Hiểu cancellation với AbortController

---

## 📎 References

- HttpClient: https://angular.dev/guide/http
- Functional interceptors: https://angular.dev/api/common/http/HttpInterceptorFn
- httpResource: https://angular.dev/api/common/http/httpResource
- HttpTestingController: https://angular.dev/api/common/http/testing/HttpTestingController

---

## 📝 Daily journal

1. Interceptor order matter — bạn debug thế nào khi sai thứ tự?
2. Khi nào dùng `httpResource` vs `inject(HttpClient)` trực tiếp?
