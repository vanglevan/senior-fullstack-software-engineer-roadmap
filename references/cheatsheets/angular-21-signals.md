# 🅰️ Angular 21 + Signals Cheatsheet

> Reference cho Angular 21 (April 2026). Standalone-first, Signals-first, new control flow.

---

## 1. Project bootstrap

```bash
# Install latest Angular CLI
pnpm dlx @angular/cli@21 new my-app \
  --standalone \
  --routing \
  --style=scss \
  --strict \
  --ssr \
  --package-manager=pnpm

cd my-app
pnpm start                    # dev server
pnpm build                    # production
pnpm test                     # unit tests
pnpm e2e                      # if Playwright setup
```

---

## 2. Signals — core API

```typescript
import { signal, computed, effect } from '@angular/core';

// Writable signal
const count = signal(0);
count();          // read: 0
count.set(5);     // write
count.update(v => v + 1);     // 6
count.asReadonly();           // expose readonly to outside

// Computed (derived, lazy, cached)
const doubled = computed(() => count() * 2);
doubled();                    // 12

// Effect — side effects
const ref = effect(() => {
  console.log('count is', count());
});
ref.destroy();   // cleanup

// untracked — read without tracking
import { untracked } from '@angular/core';
effect(() => {
  console.log(count(), untracked(() => doubled()));
});
```

---

## 3. Standalone Component (no NgModule)

```typescript
import { Component, ChangeDetectionStrategy, signal, computed, input, output } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,                          // (default in Angular 19+)
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ title() }}</h2>
    <button (click)="dec()">-</button>
    <span>{{ count() }}</span>
    <button (click)="inc()">+</button>
    <p>Doubled: {{ doubled() }}</p>
  `,
  styles: [`button { padding: 4px 12px; }`]
})
export class CounterComponent {
  // Input as signal (Angular 17.1+)
  title = input.required<string>();
  startAt = input<number>(0);

  // Output as signal-like
  changed = output<number>();

  // Internal state
  count = signal(this.startAt());            // careful: input might not be ready in field initializer
  doubled = computed(() => this.count() * 2);

  inc() {
    this.count.update(v => v + 1);
    this.changed.emit(this.count());
  }
  dec() { this.count.update(v => v - 1); }
}
```

> **Note**: `input()` field initializer reads default. To use input in derived signal, do it inside `computed`.

---

## 4. New Control Flow (Angular 17+)

```html
<!-- @if -->
@if (user(); as u) {
  <p>Hello, {{ u.name }}</p>
} @else if (loading()) {
  <p>Loading...</p>
} @else {
  <p>No user</p>
}

<!-- @for (track is REQUIRED) -->
@for (item of items(); track item.id; let i = $index, e = $even) {
  <div [class.even]="e">{{ i + 1 }}. {{ item.name }}</div>
} @empty {
  <p>No items</p>
}

<!-- @switch -->
@switch (status()) {
  @case ('loading') { <spinner /> }
  @case ('error')   { <error-msg /> }
  @default          { <content /> }
}

<!-- @defer (lazy load) -->
@defer (on viewport) {
  <heavy-comp />
} @placeholder { <skeleton /> }
@loading (after 100ms; minimum 500ms) { <spinner /> }
@error { <p>Failed to load</p> }

<!-- Triggers: on idle, on viewport, on hover, on interaction, on timer(2s), when condition() -->
```

---

## 5. Inputs / Outputs / Models / Queries (signal API)

```typescript
import { input, model, output, viewChild, contentChildren } from '@angular/core';

export class MyComp {
  // Input
  name = input<string>('default');
  required = input.required<number>();
  withTransform = input(0, { transform: (v: string) => parseInt(v, 10) });

  // Two-way binding (model)
  value = model<number>(0);                  // can [(value)]="x"
  required = model.required<string>();

  // Output
  saved = output<User>();
  closed = output<void>();

  // Queries
  inputEl = viewChild<ElementRef>('input');                 // signal
  inputElRequired = viewChild.required<ElementRef>('input');
  items = contentChildren<ItemComp>(ItemComp);              // Signal<readonly ItemComp[]>
}
```

Usage in template:

```html
<my-comp
  name="Alice"
  [required]="42"
  [(value)]="counter"                 <!-- two-way -->
  (saved)="onSaved($event)"
/>
```

---

## 6. Dependency Injection — `inject()`

```typescript
import { inject, Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);

  getAll() { return this.http.get<User[]>('/api/users'); }
}

// In component
export class UserListComponent {
  private svc = inject(UserService);
  users = signal<User[]>([]);

  constructor() {
    this.svc.getAll().subscribe(u => this.users.set(u));
  }
}

// inject() works in:
// - constructor
// - field initializer
// - factory functions (provideXxx)
// - functional guards / interceptors / resolvers
```

---

## 7. Routing (functional)

```typescript
// app.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from './core/guards/auth.guard';

export const routes: Routes = [
  { path: '', loadComponent: () => import('./home/home').then(m => m.Home) },
  {
    path: 'admin',
    canActivate: [authGuard('ADMIN')],
    loadChildren: () => import('./admin/admin.routes').then(m => m.routes)
  },
  { path: 'users/:id', loadComponent: () => import('./user/user-detail') },
  { path: '**', redirectTo: '' }
];

// app.config.ts
import { ApplicationConfig, provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),                    // experimental zoneless
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(withInterceptors([authInterceptor])),
  ]
};

// Functional guard
export const authGuard = (role?: string): CanActivateFn => () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  if (!auth.isLoggedIn()) {
    router.navigate(['/login']);
    return false;
  }
  if (role && !auth.hasRole(role)) {
    router.navigate(['/forbidden']);
    return false;
  }
  return true;
};
```

Component receives route params as inputs (with `withComponentInputBinding`):

```typescript
export class UserDetail {
  id = input.required<string>();           // from `:id` in route
  user = computed(() => this.svc.getById(this.id()));
}
```

---

## 8. HttpClient + Interceptors

```typescript
// Functional interceptor
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.token();
  if (!token) return next(req);

  const cloned = req.clone({
    setHeaders: { Authorization: `Bearer ${token}` }
  });
  return next(cloned);
};

// Service
export class UserService {
  private http = inject(HttpClient);

  getAll(params?: { q?: string; page?: number }) {
    let p = new HttpParams();
    if (params?.q) p = p.set('q', params.q);
    return this.http.get<Page<User>>('/api/users', { params: p });
  }

  create(req: CreateUserReq) {
    return this.http.post<User>('/api/users', req);
  }
}

// Resource API (Angular 19+) — declarative async
import { resource } from '@angular/core';

export class UsersPage {
  q = signal('');
  page = signal(0);

  users = resource({
    request: () => ({ q: this.q(), page: this.page() }),
    loader: ({ request, abortSignal }) =>
      fetch(`/api/users?q=${request.q}&page=${request.page}`, { signal: abortSignal })
        .then(r => r.json())
  });

  // Template: @if (users.isLoading()) {...} @if (users.value(); as data) {...}
}
```

---

## 9. Reactive Forms

```typescript
import { FormBuilder, Validators, ReactiveFormsModule } from '@angular/forms';

@Component({
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <input formControlName="name" />
      @if (form.controls.name.errors?.['required']) { <span>Required</span> }

      <input formControlName="email" type="email" />
      <button [disabled]="form.invalid">Save</button>
    </form>
  `
})
export class UserForm {
  private fb = inject(FormBuilder);
  form = this.fb.group({
    name: ['', [Validators.required, Validators.maxLength(100)]],
    email: ['', [Validators.required, Validators.email]],
    age: [18, [Validators.min(18), Validators.max(120)]]
  });

  submit() {
    if (this.form.invalid) return;
    console.log(this.form.getRawValue());
  }
}
```

---

## 10. Signal Forms (Angular 21+, stable in 22)

```typescript
import { form, control, validators as v } from '@angular/forms/signals';

export class SignalUserForm {
  signupForm = form({
    name: control('', { validators: [v.required(), v.maxLength(100)] }),
    email: control('', { validators: [v.required(), v.email()] }),
    password: control('', { validators: [v.required(), v.minLength(8)] }),
  });

  // Read state via signals
  name = computed(() => this.signupForm.controls.name.value());
  isValid = this.signupForm.valid;
  errors = computed(() => this.signupForm.controls.email.errors());
}
```

> Signal Forms is **the future**. Reactive Forms remains supported for backward compat.

---

## 11. NgRx Signal Store

```typescript
import { signalStore, withState, withComputed, withMethods, patchState } from '@ngrx/signals';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { computed, inject } from '@angular/core';

interface UserState {
  users: User[];
  loading: boolean;
  filter: string;
}

export const UserStore = signalStore(
  { providedIn: 'root' },
  withState<UserState>({ users: [], loading: false, filter: '' }),
  withComputed(({ users, filter }) => ({
    filtered: computed(() =>
      users().filter(u => u.name.includes(filter()))
    ),
    count: computed(() => users().length)
  })),
  withMethods((store, svc = inject(UserService)) => ({
    setFilter(filter: string) { patchState(store, { filter }); },
    loadAll: rxMethod<void>(pipe(
      tap(() => patchState(store, { loading: true })),
      switchMap(() => svc.getAll()),
      tap(users => patchState(store, { users, loading: false }))
    ))
  }))
);

// Use
export class UsersPage {
  store = inject(UserStore);
  // template: store.filtered(), store.count(), store.setFilter(...)
}
```

---

## 12. RxJS — when still useful

```typescript
import { Subject, debounceTime, distinctUntilChanged, switchMap } from 'rxjs';
import { toSignal, toObservable } from '@angular/core/rxjs-interop';

// Debounced search
search$ = new Subject<string>();
results = toSignal(
  this.search$.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap(q => this.svc.search(q))
  ),
  { initialValue: [] }
);

onInput(q: string) { this.search$.next(q); }

// Bridge: signal → observable
query = signal('');
query$ = toObservable(this.query);   // emits when query() changes
```

> **Rule**: signals cho **state**. RxJS cho **events** (debounce, throttle, retry, websocket).

---

## 13. Component lifecycle (signal-friendly)

```typescript
import { afterNextRender, afterRender, OnInit, OnDestroy, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class MyComp implements OnInit, OnDestroy {
  private destroyRef = inject(DestroyRef);

  constructor() {
    afterNextRender(() => {
      // DOM is ready — first render done
      // Browser-only (skips on SSR)
    });

    afterRender(() => {
      // After every render
    });

    interval(1000)
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(/* ... */);
  }

  ngOnInit() {}
  ngOnDestroy() {}
}
```

---

## 14. Testing (Vitest + Angular Testing Library)

```typescript
import { render, screen } from '@testing-library/angular';
import { Counter } from './counter';

test('increments', async () => {
  const { fixture } = await render(Counter, {
    inputs: { title: 'Test', startAt: 5 }
  });

  expect(screen.getByText('5')).toBeInTheDocument();
  await user.click(screen.getByText('+'));
  expect(screen.getByText('6')).toBeInTheDocument();
});

// Service test
describe('UserService', () => {
  let svc: UserService, http: HttpTestingController;
  beforeEach(() => {
    TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting()] });
    svc = TestBed.inject(UserService);
    http = TestBed.inject(HttpTestingController);
  });
  it('fetches users', () => {
    svc.getAll().subscribe(u => expect(u).toHaveLength(2));
    http.expectOne('/api/users').flush([{}, {}]);
  });
});
```

---

## 15. SSR + Hydration

```bash
# When creating new app
pnpm dlx @angular/cli@21 new my-app --ssr

# Or add to existing
ng add @angular/ssr
```

```typescript
// app.config.ts
import { provideClientHydration, withEventReplay } from '@angular/platform-browser';

providers: [
  provideClientHydration(withEventReplay()),       // capture clicks before hydration
  provideHttpClient(withFetch()),
]
```

```bash
pnpm build && pnpm serve:ssr           # production SSR
```

---

## 16. Performance tips

✅ `OnPush` everywhere (default with new schematics).
✅ Signals don't need `OnPush` consideration — auto-track.
✅ `@defer` for below-fold content.
✅ `loadComponent` / `loadChildren` for routes.
✅ Image: `<img ngSrc>` (NgOptimizedImage) → priority, srcset, lazy.
✅ Bundle analysis: `pnpm build --stats-json && npx esbuild-visualizer`.
✅ Tree-shake: import individual functions (`import { map } from 'rxjs'`, not `import * from 'rxjs'`).

---

## 17. Forms validation patterns

```typescript
// Async validator
export const emailUniqueValidator = (svc: UserService): AsyncValidatorFn =>
  (ctrl) => svc.checkEmail(ctrl.value).pipe(
    map(taken => taken ? { emailTaken: true } : null),
    catchError(() => of(null))
  );

// Custom sync
export const passwordMatch: ValidatorFn = (g) => {
  const p = g.get('password')?.value;
  const c = g.get('confirm')?.value;
  return p === c ? null : { mismatch: true };
};
```

---

## 18. Animations (Angular 17+)

```typescript
import { trigger, transition, style, animate } from '@angular/animations';
import { provideAnimations } from '@angular/platform-browser/animations';

@Component({
  animations: [
    trigger('fade', [
      transition(':enter', [
        style({ opacity: 0 }),
        animate('200ms', style({ opacity: 1 }))
      ])
    ])
  ],
  template: `<div @fade>...</div>`
})
```

---

## 19. i18n (built-in)

```html
<h1 i18n="@@home.title">Welcome</h1>
<p i18n="@@items.count">{count, plural, =0 {no items} one {1 item} other {{{count}} items}}</p>
```

```bash
ng extract-i18n --output-path=src/locale
# Translate src/locale/messages.fr.xlf
ng build --localize
```

---

## 20. Common pitfalls

❌ Subscribe in template: `{{ user$ | async }}` works, but `{{ user() }}` is cleaner with signals.
❌ Calling signal in `@for` track: `track item.id` ✅, `track item()` ❌ (unless really needed).
❌ Mutating array signal: `users().push(x)` doesn't trigger update. Use `users.update(arr => [...arr, x])`.
❌ Effect for state derivation: use `computed` instead. `effect` is for side effects only.
❌ Reading signal inside `untracked` and expecting reactivity.
❌ `CommonModule` import — not needed with new control flow.
❌ `*ngIf`, `*ngFor` — old syntax. Use `@if`, `@for`.

---

## 21. CLI commands cheatsheet

```bash
ng generate component my-comp --standalone --change-detection=OnPush
ng g c features/users/user-list                     # short form
ng g s core/services/user                            # service
ng g d shared/directives/tooltip                     # directive
ng g pipe shared/pipes/truncate                      # pipe
ng g g core/guards/auth                              # guard (functional)
ng g i core/interceptors/auth                        # interceptor (functional)

ng build --configuration=production
ng test --watch=false --browsers=ChromeHeadless
ng lint
ng update                                            # check updates
ng update @angular/core@21 @angular/cli@21
ng add @angular/material
ng deploy                                            # if configured
```

---

> 📚 [Angular docs](https://angular.dev/) | [NgRx Signals](https://ngrx.io/guide/signals) | [Angular CDK](https://material.angular.io/cdk/categories)
