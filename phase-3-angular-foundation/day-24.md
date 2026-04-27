# Day 24 — Angular 21 Architecture & Standalone Components

> 🎯 **Mục tiêu**: Hiểu Angular 21 modern architecture (zoneless, standalone-only, signals-based). Bootstrap app từ scratch.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Angular evolution — từ NgModule đến Signals

| Era | Pattern | Key feature |
|---|---|---|
| Angular 2-13 | NgModules | TypeScript + RxJS |
| Angular 14-15 | Standalone preview | Reduced boilerplate |
| Angular 16-17 | Signals + new control flow | Reactive primitive |
| Angular 18-19 | Zoneless preview, hydration | Performance |
| Angular 20-21 | Zoneless stable, signals-first | Modern reactivity |
| Angular 22 (May 2026) | Selectorless components, stable Signal Forms |

### 2. Standalone components — the only way

```typescript
// ❌ Old: NgModule
@NgModule({
  declarations: [UserComponent],
  imports: [CommonModule, FormsModule],
  exports: [UserComponent]
})
export class UserModule {}

// ✅ Modern: standalone
@Component({
  selector: 'app-user',
  imports: [CommonModule, FormsModule],
  templateUrl: './user.component.html'
})
export class UserComponent {}
```

Không còn `app.module.ts`. Bootstrap qua `bootstrapApplication`.

### 3. Bootstrap — `main.ts`

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors, withFetch } from '@angular/common/http';
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';
import { AppComponent } from './app/app.component';
import { routes } from './app/app.routes';
import { authInterceptor } from './app/auth.interceptor';

bootstrapApplication(AppComponent, {
  providers: [
    provideExperimentalZonelessChangeDetection(), // zoneless mode
    provideRouter(routes),
    provideHttpClient(
      withFetch(),
      withInterceptors([authInterceptor])
    ),
    provideAnimationsAsync(),
  ]
}).catch(err => console.error(err));
```

### 4. Zoneless — what changed?

**Zone.js** đã monkey-patch async APIs (setTimeout, fetch, addEventListener) để Angular biết khi nào re-render. Tốn memory + bug khó debug.

**Zoneless**: Angular tracks signal changes natively. Re-render khi signal đọc trong template thay đổi. Không patch async.

```typescript
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(), // 🎉 Angular 20+
    // ...
  ]
};
```

Bonus: smaller bundle (~30KB), faster startup, tương thích Server Components future.

### 5. Project structure (best practice 2026)

```
src/
├── main.ts
├── app/
│   ├── app.component.ts
│   ├── app.routes.ts
│   ├── app.config.ts                ← providers
│   ├── core/                         ← singletons (auth, error, logging)
│   │   ├── interceptors/
│   │   ├── guards/
│   │   └── services/
│   ├── shared/                       ← reusable UI, pipes, directives
│   │   ├── ui/
│   │   └── utils/
│   ├── features/                     ← lazy-loaded feature modules
│   │   ├── auth/
│   │   ├── posts/
│   │   └── dashboard/
│   └── layouts/                      ← page layouts
└── styles/
```

### 6. Angular CLI 21 — important commands

```bash
# Create new app
ng new my-app --standalone --routing --style=scss --ssr=false --strict

# Generate component
ng g component features/posts/post-list --standalone --change-detection=OnPush

# Generate service
ng g service core/services/auth

# Generate guard (functional)
ng g guard core/guards/auth --functional

# Generate interceptor (functional)
ng g interceptor core/interceptors/auth --functional

# Build production
ng build --configuration=production

# Serve with HMR
ng serve --hmr

# Update Angular
ng update @angular/core @angular/cli
```

---

## 🧪 Code-along (90 min)

### Step 1: Tạo new project

```bash
ng new taskflow-frontend \
  --standalone \
  --routing \
  --style=scss \
  --ssr=true \
  --strict

cd taskflow-frontend
```

### Step 2: app.config.ts

```typescript
import { ApplicationConfig, provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, withComponentInputBinding, withViewTransitions } from '@angular/router';
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
import { provideClientHydration, withEventReplay } from '@angular/platform-browser';

import { routes } from './app.routes';
import { authInterceptor } from './core/interceptors/auth.interceptor';
import { errorInterceptor } from './core/interceptors/error.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(
      routes,
      withComponentInputBinding(),  // route params → component @Input()
      withViewTransitions()          // smooth nav animations
    ),
    provideHttpClient(
      withFetch(),
      withInterceptors([authInterceptor, errorInterceptor])
    ),
    provideClientHydration(withEventReplay()),
  ]
};
```

### Step 3: app.routes.ts (functional, lazy)

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    loadComponent: () => import('./features/home/home.component').then(m => m.HomeComponent)
  },
  {
    path: 'auth',
    loadChildren: () => import('./features/auth/auth.routes').then(m => m.routes)
  },
  {
    path: 'tasks',
    loadChildren: () => import('./features/tasks/tasks.routes').then(m => m.routes),
    canMatch: [authGuard]
  },
  {
    path: '**',
    loadComponent: () => import('./shared/not-found.component').then(m => m.NotFoundComponent)
  }
];
```

### Step 4: app.component.ts

```typescript
import { Component, ChangeDetectionStrategy } from '@angular/core';
import { RouterOutlet, RouterLink } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, RouterLink],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <header>
      <a routerLink="/">Home</a>
      <a routerLink="/tasks">Tasks</a>
      <a routerLink="/auth/login">Login</a>
    </header>
    <main>
      <router-outlet />
    </main>
    <footer>© 2026</footer>
  `,
  styles: [`
    header { display: flex; gap: 1rem; padding: 1rem; }
    main   { padding: 2rem; }
  `]
})
export class AppComponent {}
```

### Step 5: First standalone component

```typescript
import { Component, signal, computed, ChangeDetectionStrategy } from '@angular/core';

@Component({
  selector: 'app-counter',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <p>Count: {{ count() }}</p>
    <p>Doubled: {{ doubled() }}</p>
    <button (click)="increment()">+</button>
    <button (click)="decrement()">-</button>
    <button (click)="reset()">Reset</button>
  `
})
export class CounterComponent {
  count = signal(0);
  doubled = computed(() => this.count() * 2);

  increment() { this.count.update(n => n + 1); }
  decrement() { this.count.update(n => n - 1); }
  reset()     { this.count.set(0); }
}
```

### Step 6: New control flow `@if` / `@for` / `@switch`

```typescript
@Component({
  template: `
    @if (user(); as currentUser) {
      <p>Hello, {{ currentUser.name }}!</p>
    } @else if (loading()) {
      <p>Loading...</p>
    } @else {
      <p>Not logged in</p>
    }

    @for (task of tasks(); track task.id) {
      <li>{{ task.title }}</li>
    } @empty {
      <p>No tasks yet</p>
    }

    @switch (status()) {
      @case ('pending') { <span class="pending">⏳</span> }
      @case ('done')    { <span class="done">✅</span> }
      @default          { <span>?</span> }
    }
  `
})
```

So với `*ngIf`, `*ngFor`:
- ✅ Native syntax — không cần import
- ✅ Block-scoped variables (`as currentUser` works correctly)
- ✅ `@empty` block (zero items)
- ✅ Mandatory `track` cho `@for` (perf)
- ✅ ~30% smaller bundle

### Step 7: Input/Output signals

```typescript
import { Component, input, output, computed } from '@angular/core';

@Component({
  selector: 'app-task-card',
  template: `
    <div class="card" [class.completed]="task().completed">
      <h3>{{ task().title }}</h3>
      <p>Priority: {{ priorityLabel() }}</p>
      <button (click)="onComplete()">Mark Done</button>
    </div>
  `
})
export class TaskCardComponent {
  // Required input
  task = input.required<Task>();
  // Optional with default
  showDetails = input(false);
  // Transformed input
  size = input(0, { transform: (v: string | number) => Number(v) });

  // Output
  completed = output<number>();

  priorityLabel = computed(() => {
    const p = this.task().priority;
    return p === 1 ? '🔥 High' : p === 2 ? '⚡ Med' : '📋 Low';
  });

  onComplete() {
    this.completed.emit(this.task().id);
  }
}
```

Use:
```html
<app-task-card
  [task]="myTask()"
  [showDetails]="true"
  (completed)="markDone($event)" />
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **Bootstrap zoneless app**: tạo project mới, verify zoneless mode working (kiểm tra `provideZonelessChangeDetection`).
2. **Counter component** với signals, OnPush, no zone.
3. **Convert NgIf → @if**: viết 3 ví dụ với new control flow.

## 🟡 Bài tập trung bình (90 min)

**Mini app — TodoList**:
- `TodoListComponent` (parent): manages signal `todos = signal<Todo[]>([])`
- `TodoItemComponent` (child): input `todo`, output `toggle`, `delete`
- `TodoFormComponent` (child): output `add` với title
- All standalone, OnPush, signals-based, new control flow
- Filter: All / Active / Completed (use computed signal)

## 🔴 Bài tập nâng cao (90 min)

**Refactor existing NgModule app sang standalone**:
- Find a small NgModule app (or create one)
- Migrate step-by-step:
  1. `bootstrapApplication` thay `platformBrowserDynamic().bootstrapModule`
  2. Mỗi component: add `standalone: true`, move dependencies to `imports[]`
  3. Remove NgModule wrapper
  4. Convert `*ngIf`/`*ngFor` → `@if`/`@for`
  5. Functional guards/interceptors
  6. Enable zoneless
- Document gotchas trong journal

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Convert this Angular NgModule-based component to modern Angular 21 patterns:
> - Standalone component
> - Signal-based inputs/outputs
> - OnPush change detection
> - New control flow (@if/@for/@switch)
> - Replace lifecycle injection with `inject()`
> - Replace EventEmitter with `output()`
>
> [paste old code]
>
> Provide diff with explanations. Flag any RxJS that should become signals."

Test conversion, kiểm tra behavior preserved.

---

## ✅ Self-check

- [ ] Setup Angular 21 project với standalone, signals, zoneless
- [ ] `bootstrapApplication` thay NgModule
- [ ] `provideRouter`, `provideHttpClient`, `provideZonelessChangeDetection`
- [ ] Project structure: core/shared/features/layouts
- [ ] `@if`, `@for`, `@switch` syntax
- [ ] `input()`, `input.required()`, `output()` signals API
- [ ] `OnPush` change detection mặc định
- [ ] CLI commands cho generate/build

## 📎 References

- Angular Docs: https://angular.dev/
- Angular 21 release notes: https://blog.angular.dev/
- Standalone migration: https://angular.dev/reference/migrations/standalone
- Zoneless: https://angular.dev/guide/zoneless

## 📝 Journal prompt

"Mental model của Angular thay đổi thế nào từ NgModule → Standalone + Signals? Cái gì confused nhất? Project cũ nếu migrate thì estimate effort thế nào?"
