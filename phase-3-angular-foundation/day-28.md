# Day 28 — Routing (Functional)

> 🎯 **Mục tiêu**: Master Angular Router 21: lazy routes, guards/resolvers functional, params, nested routes, withComponentInputBinding.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (75 min)

### 1. Setup router (Angular 21 way)

```typescript
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', loadComponent: () => import('./home/home').then(m => m.Home) },
  { path: 'users', loadChildren: () => import('./users/users.routes').then(m => m.usersRoutes) },
  { path: '**', loadComponent: () => import('./not-found/not-found').then(m => m.NotFound) },
];

// app.config.ts
import { provideRouter, withComponentInputBinding, withViewTransitions } from '@angular/router';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes,
      withComponentInputBinding(),     // route params/data → @Input
      withViewTransitions(),           // smooth navigation
    ),
  ]
};
```

### 2. Lazy load components/routes

```typescript
{ path: 'admin',
  loadChildren: () => import('./admin/admin.routes').then(m => m.adminRoutes),
  canActivate: [authGuard, adminGuard]
}
```

`loadComponent` cho 1 component, `loadChildren` cho subtree (returns `Routes`).

### 3. Route params + `withComponentInputBinding()`

```typescript
// routes
{ path: 'users/:id', loadComponent: () => import('./user-detail/user-detail').then(m => m.UserDetail) }

// component
import { input } from '@angular/core';

@Component({...})
export class UserDetail {
  // Tự bind từ route param!
  id = input.required<string>();      // route param
  q = input<string>();                 // query param
  data = input<any>();                 // route data
}
```

Không cần `inject(ActivatedRoute)` + subscribe nữa.

### 4. Functional guards (replace class guards)

```typescript
// auth.guard.ts
import { CanActivateFn, Router } from '@angular/router';
import { inject } from '@angular/core';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isAuthenticated()) return true;
  return router.createUrlTree(['/login'], { queryParams: { returnUrl: state.url } });
};
```

### 5. Functional resolvers

```typescript
import { ResolveFn } from '@angular/router';

export const userResolver: ResolveFn<User> = (route) => {
  const id = route.paramMap.get('id')!;
  return inject(UserService).getById(id);
};

// route
{ path: 'users/:id',
  resolve: { user: userResolver },
  loadComponent: ...
}

// component
data = input<{user: User}>();  // route.data binding
```

### 6. Nested routes (children)

```typescript
export const usersRoutes: Routes = [
  { path: '', loadComponent: () => import('./user-list/user-list').then(m => m.UserList) },
  { path: ':id',
    loadComponent: () => import('./user-detail/user-detail').then(m => m.UserDetail),
    children: [
      { path: '', redirectTo: 'profile', pathMatch: 'full' },
      { path: 'profile', loadComponent: () => import('./user-profile/user-profile').then(m => m.UserProfile) },
      { path: 'settings', loadComponent: () => import('./user-settings/user-settings').then(m => m.UserSettings) },
    ]
  }
];
```

Component cần `<router-outlet/>` để render child.

### 7. Navigation API

```typescript
import { Router } from '@angular/router';

export class MyComponent {
  router = inject(Router);

  goToUser(id: string) {
    this.router.navigate(['/users', id], { queryParams: { tab: 'profile' } });
  }

  // Hoặc string URL
  goHome() {
    this.router.navigateByUrl('/home');
  }
}
```

Trong template: `<a routerLink="/users/123" [queryParams]="{tab: 'profile'}">Link</a>`.

### 8. RouterLink active class

```html
<a routerLink="/home" routerLinkActive="active" [routerLinkActiveOptions]="{exact: true}">Home</a>
```

### 9. View transitions API

`withViewTransitions()` enables smooth animations giữa routes (browser support: Chrome 111+, Edge 111+, Safari TP).

```css
::view-transition-old(root) { animation: fade-out 0.2s; }
::view-transition-new(root) { animation: fade-in 0.2s; }
```

---

## 🧪 Code-along (90 min)

### Demo 1 — Setup full routing

```bash
ng generate component home --standalone
ng generate component user-list --standalone
ng generate component user-detail --standalone
ng generate component login --standalone
```

```typescript
// app.routes.ts (full example)
export const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', loadComponent: () => import('./home/home').then(m => m.Home), title: 'Home' },
  { path: 'login', loadComponent: () => import('./login/login').then(m => m.Login), title: 'Login' },
  { path: 'users',
    canActivate: [authGuard],
    loadChildren: () => import('./users/users.routes').then(m => m.usersRoutes)
  },
  { path: '**', loadComponent: () => import('./not-found/not-found').then(m => m.NotFound) },
];
```

### Demo 2 — User detail with input binding

```typescript
@Component({
  selector: 'app-user-detail',
  template: `
    <h1>User {{ id() }}</h1>
    @if (user(); as u) {
      <p>Email: {{ u.email }}</p>
    }
  `
})
export class UserDetail {
  id = input.required<string>();      // from :id

  private userSvc = inject(UserService);
  user = computed(() => this.userSvc.findById(this.id()));
}
```

### Demo 3 — Auth flow with returnUrl

```typescript
// auth.guard.ts
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isAuthenticated() ? true :
    router.createUrlTree(['/login'], { queryParams: { returnUrl: state.url } });
};

// login.ts
@Component({...})
export class Login {
  returnUrl = input<string>('/');

  onLogin() {
    this.auth.login(this.username(), this.password());
    this.router.navigateByUrl(this.returnUrl());
  }
}
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: 3-tab app
- `/`, `/about`, `/contact`. Navbar với routerLinkActive.

### Ex 2: Lazy admin module
- `/admin` với 3 child routes, lazy loaded
- adminGuard: check role admin

### Ex 3: 404 page
- Wildcard route `**` → NotFound component

---

## 🟡 Bài tập trung bình (75 min)

### Ex 4: Master-detail with resolver
- `/products` list
- `/products/:id` detail
- `productResolver` fetch trước khi navigate
- Loading bar khi resolver pending (use `Router.events`)

### Ex 5: Query param sync
- Search page với `?q=...&page=...`
- `withComponentInputBinding`: `q = input<string>()`, `page = input(1, {transform: numberAttribute})`
- Update URL khi user filter (router.navigate với queryParamsHandling: 'merge')

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Route-level prefetching
- Custom `PreloadingStrategy` chỉ preload routes có `data: { preload: true }`
- Apply vào `provideRouter(routes, withPreloading(SelectivePreloadStrategy))`

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Convert these class-based guards/resolvers (paste code) to functional with `inject()`. Keep tests passing. Show diff only."

Verify AI có:
- Dùng `inject()` không phải constructor
- Trả về đúng `CanActivateFn`/`ResolveFn<T>` type
- Cleanup unused class

---

## ✅ Self-check

- [ ] Setup được lazy routes
- [ ] Convert class guard → functional guard
- [ ] Dùng `withComponentInputBinding()` thay vì subscribe ActivatedRoute
- [ ] Implement returnUrl pattern
- [ ] Hiểu khác biệt loadComponent vs loadChildren

---

## 📎 References

- Router: https://angular.dev/guide/routing
- Functional guards: https://angular.dev/api/router/CanActivateFn
- View transitions: https://developer.chrome.com/docs/web-platform/view-transitions/

---

## 📝 Daily journal

1. Bạn dùng resolvers cho route nào? Có thực sự cần thiết không hay component tự fetch tốt hơn?
2. Lazy load những gì để bundle ban đầu < 200KB?
