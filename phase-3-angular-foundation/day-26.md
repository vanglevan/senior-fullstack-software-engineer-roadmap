# Day 26 — Signals Deep Dive

> 🎯 **Mục tiêu**: Master signals, computed, effect, linkedSignal, resource API; hiểu reactivity model của Angular 21.

⏱️ **Time budget**: 6-7 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Signals = reactive primitive

Signals thay thế `BehaviorSubject` + `async pipe` cho phần lớn use case. Chúng là **synchronous, glitch-free, fine-grained**.

```typescript
import { signal, computed, effect } from '@angular/core';

// Writable signal
const count = signal(0);

// Read
console.log(count());      // 0

// Write
count.set(5);              // replace
count.update(v => v + 1);  // transform

// Computed (derived, memoized, lazy)
const doubled = computed(() => count() * 2);

// Effect (side-effect when deps change)
effect(() => {
  console.log('count is', count());
});
```

### 2. Equality function

Mặc định, signal dùng `Object.is` để so sánh. Custom equality giúp tránh re-compute khi value "logically same":

```typescript
const user = signal({ id: 1, name: 'Alice' }, {
  equal: (a, b) => a.id === b.id && a.name === b.name
});
```

### 3. Computed: lazy + memoized

```typescript
const items = signal([1, 2, 3, 4, 5]);

const sum = computed(() => {
  console.log('computing sum');  // chỉ chạy khi cần
  return items().reduce((a, b) => a + b, 0);
});

console.log(sum());  // computing sum → 15
console.log(sum());  // 15 (cached)

items.update(arr => [...arr, 6]);
console.log(sum());  // computing sum → 21
```

**Glitch-free**: nếu A → B → C, khi A thay đổi, C chỉ tính 1 lần (sau khi B settled).

### 4. Effect: imperative side effects

```typescript
@Component({...})
export class MyComponent {
  query = signal('');

  constructor() {
    // Effect tự động cleanup khi component destroy
    effect((onCleanup) => {
      const q = this.query();
      const timer = setTimeout(() => {
        console.log('search:', q);
      }, 300);

      onCleanup(() => clearTimeout(timer));
    });
  }
}
```

⚠️ **Effect KHÔNG được set signal** mặc định (loop risk). Nếu cần, dùng `allowSignalWrites: true` (rare).

### 5. linkedSignal (Angular 19+)

`linkedSignal` = writable signal được derive từ source, có thể overwrite tạm thời:

```typescript
const products = signal([{id:1, name:'A'}, {id:2, name:'B'}]);

const selectedId = linkedSignal({
  source: products,
  computation: (list) => list[0]?.id ?? null
});

// User chọn id=2
selectedId.set(2);

// Nếu products thay đổi → reset về first
products.set([{id:5, name:'C'}]);  // selectedId tự về 5
```

### 6. resource() API

`resource()` quản lý async data với loading/error/value states (signals):

```typescript
import { resource } from '@angular/core';
import { httpResource } from '@angular/common/http';

@Component({...})
export class UserList {
  query = signal('');

  // httpResource (recommended cho HTTP)
  users = httpResource<User[]>(() => ({
    url: `/api/users?q=${this.query()}`,
    method: 'GET'
  }));

  // Trong template:
  // @if (users.isLoading()) { ... }
  // @if (users.error()) { ... }
  // @for (u of users.value(); track u.id) { ... }
}
```

### 7. Signal Inputs / Outputs / model (Angular 21)

```typescript
import { input, output, model, signal } from '@angular/core';

@Component({...})
export class Counter {
  // Input as signal
  initial = input<number>(0);
  // Required input
  label = input.required<string>();
  // Aliased + transformed
  step = input(1, { alias: 'incrementBy', transform: numberAttribute });

  // Output (event emitter alternative)
  changed = output<number>();

  // Model = two-way binding via signal
  value = model<number>(0);

  increment() {
    this.value.update(v => v + this.step());
    this.changed.emit(this.value());
  }
}
```

Usage: `<app-counter [(value)]="count" [incrementBy]="2" label="Items"/>`.

---

## 🧪 Code-along (90 min)

### Demo 1 — Counter cổ điển → signal version

```bash
ng generate component counter --standalone
```

```typescript
import { Component, signal, computed } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <div>
      <p>Count: {{ count() }} | Doubled: {{ doubled() }} | Even: {{ isEven() ? 'Yes' : 'No' }}</p>
      <button (click)="inc()">+1</button>
      <button (click)="dec()">-1</button>
      <button (click)="reset()">Reset</button>
    </div>
  `
})
export class Counter {
  count = signal(0);
  doubled = computed(() => this.count() * 2);
  isEven = computed(() => this.count() % 2 === 0);

  inc() { this.count.update(v => v + 1); }
  dec() { this.count.update(v => v - 1); }
  reset() { this.count.set(0); }
}
```

### Demo 2 — Search-as-you-type với debounced effect

```typescript
import { Component, signal, effect, inject, DestroyRef } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-search',
  template: `
    <input [value]="query()" (input)="query.set($any($event.target).value)" placeholder="Search...">
    @if (loading()) { <p>Loading...</p> }
    @for (item of results(); track item.id) {
      <div>{{ item.name }}</div>
    }
  `
})
export class Search {
  query = signal('');
  results = signal<{id:number,name:string}[]>([]);
  loading = signal(false);

  constructor() {
    effect((onCleanup) => {
      const q = this.query();
      if (!q) { this.results.set([]); return; }

      this.loading.set(true);
      const timer = setTimeout(async () => {
        const res = await fetch(`/api/search?q=${q}`);
        const data = await res.json();
        this.results.set(data);
        this.loading.set(false);
      }, 300);

      onCleanup(() => clearTimeout(timer));
    });
  }
}
```

### Demo 3 — Shopping cart với computed

```typescript
type Item = { id: number; name: string; price: number; qty: number };

@Component({...})
export class Cart {
  items = signal<Item[]>([
    {id:1, name:'Book', price:10, qty:2},
    {id:2, name:'Pen', price:2, qty:5}
  ]);

  subtotal = computed(() =>
    this.items().reduce((sum, it) => sum + it.price * it.qty, 0)
  );

  tax = computed(() => this.subtotal() * 0.1);
  total = computed(() => this.subtotal() + this.tax());

  itemCount = computed(() =>
    this.items().reduce((n, it) => n + it.qty, 0)
  );

  updateQty(id: number, qty: number) {
    this.items.update(arr =>
      arr.map(it => it.id === id ? { ...it, qty } : it)
    );
  }

  remove(id: number) {
    this.items.update(arr => arr.filter(it => it.id !== id));
  }
}
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Toggle dark mode
- Signal `isDark`. Computed `theme` returning `'dark' | 'light'`.
- Effect: ghi vào `document.body.dataset.theme`.

### Ex 2: Form validator real-time
- 2 signals: `email`, `password`.
- 3 computed: `emailValid`, `passwordValid`, `formValid`.
- Disable submit khi `!formValid()`.

### Ex 3: Counter với history
- Signal `count`, signal `history` array.
- Effect: mỗi khi count thay đổi, push vào history (cẩn thận loop! → dùng `untracked()` hoặc `allowSignalWrites`).

---

## 🟡 Bài tập trung bình (90 min)

### Ex 4: Todo app với filter
Yêu cầu:
- `todos = signal<Todo[]>(...)`
- `filter = signal<'all'|'active'|'done'>('all')`
- `visible = computed(...)` áp filter
- `stats = computed(() => ({total, active, done}))`
- Add/toggle/delete/clearCompleted methods
- Persist vào localStorage qua effect

### Ex 5: Pagination signals
- `data = signal<T[]>([])`, `page = signal(1)`, `pageSize = signal(10)`
- `totalPages = computed(...)`, `currentPage = computed(...)` slice data
- `next()`, `prev()`, `goto(n)` với validation (clamp)

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Build mini state container
Tạo factory `createStore<T>(initial: T)` returning:
- `state: Signal<T>` (readonly)
- `update(fn: (s: T) => T): void`
- `select<K>(selector: (s: T) => K): Signal<K>` (memoized)
- `subscribe(fn): () => void` (cleanup)

Dùng để quản lý 1 view có ≥ 5 fields. Viết test với Vitest.

---

## 🤖 AI Pair Programming (45 min)

**Prompt to Claude Code**:
> "Ở repo này, refactor `src/app/old/` từ pattern BehaviorSubject + async pipe sang signals. Acceptance: 0 RxJS imports trừ HttpClient, tất cả templates dùng `()` thay vì `| async`, tests pass. Output unified diff trước, đợi tôi confirm."

Sau đó so sánh: AI có giữ đúng equality custom không? Có miss subscription cleanup nào không?

---

## ✅ Self-check

- [ ] Hiểu sự khác nhau giữa `set` vs `update`
- [ ] Biết khi nào dùng `computed` vs `effect`
- [ ] Implement được debounced search bằng effect+cleanup
- [ ] Hiểu `linkedSignal` dùng cho derived-but-overridable state
- [ ] Convert được 1 `BehaviorSubject` chain sang signals

---

## 📎 References

- Angular Signals: https://angular.dev/guide/signals
- httpResource: https://angular.dev/api/common/http/httpResource
- linkedSignal: https://angular.dev/api/core/linkedSignal
- "Angular Signals Deep Dive" - Decoded Frontend YouTube
- RxJS interop: `toSignal()`, `toObservable()` from `@angular/core/rxjs-interop`

---

## 📝 Daily journal

1. Mental model nào của RxJS bạn phải "unlearn" để code signals tốt?
2. Effect nào suýt gây loop hôm nay? Bạn debug ra sao?
3. Có signal nào bạn dùng nhưng nên là `computed` không?
