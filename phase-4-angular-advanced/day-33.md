# Day 33 — State Management với NgRx Signal Store

> 🎯 **Mục tiêu**: Hiểu khi nào cần state management, master NgRx Signal Store (modern, signals-first), so sánh với @ngrx/store cổ điển.

⏱️ **Time budget**: 6-7 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Khi nào cần state management?

**Không cần** khi:
- Local component state (signal trong component)
- Parent-child state (input/output, model)
- Service-singleton state nhỏ (1 service với signals)

**Cần** khi:
- State chia sẻ qua nhiều component không cùng tree
- Logic business phức tạp (multiple async flows, side effects)
- Đông editors → cần predictability + debugging tools
- Time-travel debug, persistence, undo/redo

### 2. NgRx ecosystem 2026

- `@ngrx/store` (Redux-style, Action/Reducer/Effect) — vẫn dùng cho enterprise legacy
- `@ngrx/signals` (Signal Store) — **modern, recommended** cho greenfield
- `@ngrx/component-store` — between signal-store và full store, deprecated cho new code

### 3. NgRx Signal Store — concepts

```typescript
import { signalStore, withState, withMethods, withComputed, patchState } from '@ngrx/signals';
import { computed, inject } from '@angular/core';

type CounterState = { count: number; step: number };
const initialState: CounterState = { count: 0, step: 1 };

export const CounterStore = signalStore(
  { providedIn: 'root' },              // singleton; bỏ để per-component
  withState(initialState),
  withComputed(({ count, step }) => ({
    isEven: computed(() => count() % 2 === 0),
    next: computed(() => count() + step()),
  })),
  withMethods((store) => ({
    increment() { patchState(store, { count: store.count() + store.step() }); },
    decrement() { patchState(store, { count: store.count() - store.step() }); },
    setStep(s: number) { patchState(store, { step: s }); },
    reset() { patchState(store, initialState); }
  }))
);

// Usage
@Component({...})
export class Counter {
  store = inject(CounterStore);
  // Read: store.count(), store.isEven(), store.next()
  // Write: store.increment(), etc.
}
```

### 4. Async với rxMethod

```typescript
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { pipe, switchMap, tap } from 'rxjs';
import { tapResponse } from '@ngrx/operators';

export const UserStore = signalStore(
  { providedIn: 'root' },
  withState({ users: [] as User[], loading: false, error: null as string | null }),
  withMethods((store, api = inject(UserApi)) => ({
    loadAll: rxMethod<void>(
      pipe(
        tap(() => patchState(store, { loading: true, error: null })),
        switchMap(() => api.getAll().pipe(
          tapResponse({
            next: (users) => patchState(store, { users, loading: false }),
            error: (err: Error) => patchState(store, { error: err.message, loading: false })
          })
        ))
      )
    )
  })),
  withHooks({
    onInit({ loadAll }) { loadAll(); }
  })
);
```

`rxMethod<T>` returns function callable với T parameter, pipes nó qua RxJS chain.

### 5. withEntities (CRUD pattern)

```typescript
import { entityConfig, withEntities, addEntity, updateEntity, removeEntity, setAllEntities } from '@ngrx/signals/entities';

const userConfig = entityConfig({
  entity: type<User>(),
  collection: 'users',           // optional namespace
  selectId: (u: User) => u.id,
});

export const UserStore = signalStore(
  withEntities(userConfig),       // adds users, usersEntities, usersIds
  withMethods((store, api = inject(UserApi)) => ({
    add(user: User) { patchState(store, addEntity(user, userConfig)); },
    edit(user: User) { patchState(store, updateEntity({ id: user.id, changes: user }, userConfig)); },
    remove(id: string) { patchState(store, removeEntity(id, userConfig)); },
    setAll(users: User[]) { patchState(store, setAllEntities(users, userConfig)); },
  }))
);

// Read: store.users() (array), store.usersEntities() (record by id)
```

### 6. Composition (custom features)

```typescript
import { signalStoreFeature } from '@ngrx/signals';

export function withTimestamps() {
  return signalStoreFeature(
    withState({ createdAt: Date.now(), updatedAt: Date.now() }),
    withMethods((store) => ({
      touch() { patchState(store, { updatedAt: Date.now() }); }
    }))
  );
}

// Use:
export const MyStore = signalStore(
  withState({...}),
  withTimestamps(),
  withMethods(...)
);
```

### 7. So sánh @ngrx/store cổ điển vs Signal Store

| | @ngrx/store | @ngrx/signals |
|---|---|---|
| API | Action / Reducer / Effect / Selector | signalStore + features |
| Verbose | Cao (lots of boilerplate) | Thấp (direct methods) |
| DevTools | Built-in (great) | Plugin available |
| Time-travel | Yes | Yes (with plugin) |
| Best for | Large enterprise, complex flows | Modern apps, signals-first |
| Learning curve | Steeper | Smoother |

→ Greenfield 2026: chọn Signal Store. Migrating: phụ thuộc.

### 8. State persistence

```typescript
import { withHooks } from '@ngrx/signals';
import { effect } from '@angular/core';

export const SettingsStore = signalStore(
  withState(loadFromStorage() ?? defaultSettings),
  withMethods((store) => ({
    setTheme(theme: 'light'|'dark') { patchState(store, { theme }); }
  })),
  withHooks({
    onInit(store) {
      effect(() => {
        const snapshot = { theme: store.theme(), lang: store.lang() };
        localStorage.setItem('settings', JSON.stringify(snapshot));
      });
    }
  })
);

function loadFromStorage(): Settings | null {
  try { return JSON.parse(localStorage.getItem('settings') ?? ''); } catch { return null; }
}
```

---

## 🧪 Code-along (120 min)

### Demo 1 — TodoStore với Signal Store

```typescript
import { signalStore, withState, withComputed, withMethods, patchState } from '@ngrx/signals';

type Todo = { id: number; title: string; done: boolean };
type TodoState = {
  todos: Todo[];
  filter: 'all' | 'active' | 'done';
};

export const TodoStore = signalStore(
  { providedIn: 'root' },
  withState<TodoState>({ todos: [], filter: 'all' }),
  withComputed(({ todos, filter }) => ({
    visible: computed(() => {
      switch (filter()) {
        case 'active': return todos().filter(t => !t.done);
        case 'done': return todos().filter(t => t.done);
        default: return todos();
      }
    }),
    stats: computed(() => ({
      total: todos().length,
      active: todos().filter(t => !t.done).length,
      done: todos().filter(t => t.done).length,
    }))
  })),
  withMethods((store) => ({
    add(title: string) {
      patchState(store, { todos: [...store.todos(), { id: Date.now(), title, done: false }] });
    },
    toggle(id: number) {
      patchState(store, {
        todos: store.todos().map(t => t.id === id ? { ...t, done: !t.done } : t)
      });
    },
    remove(id: number) {
      patchState(store, { todos: store.todos().filter(t => t.id !== id) });
    },
    setFilter(filter: 'all'|'active'|'done') { patchState(store, { filter }); },
    clearDone() { patchState(store, { todos: store.todos().filter(t => !t.done) }); }
  }))
);
```

### Demo 2 — UserStore với async + entities

```typescript
const userConfig = entityConfig({ entity: type<User>(), selectId: (u) => u.id });

export const UserStore = signalStore(
  { providedIn: 'root' },
  withEntities(userConfig),
  withState({ loading: false, error: null as string | null }),
  withMethods((store, api = inject(UserApi)) => ({
    load: rxMethod<void>(pipe(
      tap(() => patchState(store, { loading: true })),
      switchMap(() => api.getAll().pipe(
        tapResponse({
          next: (users) => patchState(store, setAllEntities(users, userConfig), { loading: false }),
          error: (err: Error) => patchState(store, { error: err.message, loading: false })
        })
      ))
    )),
    addUser: rxMethod<NewUser>(pipe(
      switchMap(u => api.create(u).pipe(
        tapResponse({
          next: (created) => patchState(store, addEntity(created, userConfig)),
          error: (err: Error) => patchState(store, { error: err.message })
        })
      ))
    ))
  })),
  withHooks({ onInit({ load }) { load(); } })
);
```

### Demo 3 — Component-level store (per-instance)

```typescript
@Component({
  selector: 'app-product-detail',
  providers: [ProductDetailStore],   // per-instance, KHÔNG providedIn:'root'
  template: `...`
})
export class ProductDetail {
  store = inject(ProductDetailStore);
}
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: CounterStore
- count, step
- methods: inc, dec, reset
- 2 components share state

### Ex 2: AuthStore
- user, isAuthenticated computed
- login(creds) rxMethod, logout()

### Ex 3: ThemeStore với persist
- theme signal + effect ghi localStorage

---

## 🟡 Bài tập trung bình (90 min)

### Ex 4: ProductStore với search/filter/sort
- withEntities cho products
- computed: filtered (theo query), sorted (theo field+dir)
- rxMethod load với debounce

### Ex 5: ShoppingCartStore
- items[], computed total/count/tax
- add, remove, updateQty
- Persist to localStorage
- Sync với backend qua rxMethod (optimistic update + rollback on error)

---

## 🔴 Bài tập nâng cao (120 min)

### Ex 6: Multi-feature store với composition
- `withLogger()` feature: log mọi method call
- `withUndoRedo()` feature: keep history, undo() / redo()
- Combine vào TodoStore. Test undo sau 5 actions.

---

## 🤖 AI Pair Programming (45 min)

**Prompt**:
> "Convert state này từ BehaviorSubject service (paste) sang NgRx Signal Store với withEntities cho list of items. Acceptance:
> - Same public API (or document changes)
> - All methods preserved + typed
> - Tests pass"

---

## ✅ Self-check

- [ ] Build basic Signal Store với state/computed/methods
- [ ] Async với rxMethod + tapResponse
- [ ] withEntities cho CRUD
- [ ] Custom feature via signalStoreFeature
- [ ] Phân biệt root vs component-level store

---

## 📎 References

- NgRx Signal Store: https://ngrx.io/guide/signals
- "Modern State Management in Angular" - Marko Stanimirović
- Examples repo: https://github.com/ngrx/platform/tree/main/projects/example-app

---

## 📝 Daily journal

1. State bạn từng quản bằng nhiều BehaviorSubject — Signal Store có cleaner không?
2. Khi nào bạn vẫn cần Redux-style (Action/Reducer)?
