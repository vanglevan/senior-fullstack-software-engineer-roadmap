# Day 32 — RxJS Essentials (in a Signals world)

> 🎯 **Mục tiêu**: Hiểu RxJS đủ dùng trong Angular 21+: khi nào cần (HTTP, events, streams), operators core (map, filter, switchMap, debounceTime, takeUntilDestroyed), interop với signals.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Vai trò của RxJS năm 2026

Với signals làm reactive default, RxJS không còn "everywhere" như xưa. Bạn vẫn cần biết khi:
- HttpClient (default returns Observable)
- DOM events streams (mousemove, keypress) cần debounce/throttle
- WebSocket / SSE
- Form `valueChanges` / `statusChanges`
- Multi-value async (signals = single value)

### 2. Observable cơ bản

```typescript
import { Observable, of, from, fromEvent, interval, timer } from 'rxjs';

// Static
const a = of(1, 2, 3);                          // emit 1,2,3 then complete
const b = from([10, 20, 30]);                   // from array/promise
const c = from(fetch('/api'));                  // from promise

// Hot/cold
const d = fromEvent(document, 'click');         // hot, never completes
const e = interval(1000);                        // emit 0,1,2... every 1s
const f = timer(2000, 1000);                     // wait 2s, then every 1s

// Custom
const g = new Observable<number>(sub => {
  sub.next(1);
  setTimeout(() => sub.next(2), 1000);
  return () => console.log('unsub');  // cleanup
});

// Subscribe
g.subscribe({
  next: v => console.log(v),
  error: e => console.error(e),
  complete: () => console.log('done')
});
```

### 3. Operators core

```typescript
import { map, filter, tap, take, debounceTime, distinctUntilChanged,
         switchMap, mergeMap, concatMap, exhaustMap,
         catchError, retry, finalize,
         combineLatest, withLatestFrom, startWith, scan } from 'rxjs/operators';

source$.pipe(
  filter(x => x > 0),
  map(x => x * 2),
  take(5),
).subscribe(...);
```

### 4. switchMap vs mergeMap vs concatMap vs exhaustMap

| | Behavior |
|---|---|
| `switchMap` | Cancel previous, switch to new (search-as-you-type) |
| `mergeMap` (flatMap) | Run all in parallel (autocomplete with caching) |
| `concatMap` | Queue, run sequentially (ordered API calls) |
| `exhaustMap` | Ignore new while previous running (login button spam) |

```typescript
// Search-as-you-type: switchMap (cancel stale)
search$ = this.input$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(q => this.api.search(q))
);

// Login: exhaustMap (ignore double-click)
login$ = this.click$.pipe(
  exhaustMap(() => this.api.login(creds))
);
```

### 5. Subjects

```typescript
import { Subject, BehaviorSubject, ReplaySubject, AsyncSubject } from 'rxjs';

// Subject: multicast, no initial value, no replay
const events = new Subject<string>();
events.next('hello');           // ignored if no subscribers yet
events.subscribe(v => ...);     // gets future emissions

// BehaviorSubject: requires initial, replays last to new subscribers
const state = new BehaviorSubject(0);
state.subscribe(v => console.log(v));  // immediately gets 0
state.next(5);                          // logs 5
console.log(state.value);               // 5

// ReplaySubject(n): replay last n
const log = new ReplaySubject<string>(3);
```

⚠️ Năm 2026: thay `BehaviorSubject` bằng `signal()` trong app code. Subject vẫn hữu ích cho event bus.

### 6. takeUntilDestroyed (Angular 16+) — KEY!

```typescript
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({...})
export class MyComp {
  data$ = this.api.getData().pipe(takeUntilDestroyed());

  // Hoặc trong field initializer
  private clicks = fromEvent(window, 'click').pipe(takeUntilDestroyed())
    .subscribe(...);
}
```

→ Tự unsubscribe khi component destroy. Không cần `Subject` `destroy$` bằng tay nữa!

### 7. Interop với signals

```typescript
import { toSignal, toObservable } from '@angular/core/rxjs-interop';

// Observable → Signal
data = toSignal(this.api.getData(), { initialValue: [] });
// hoặc requireSync: true (throw if no sync emission)

// Signal → Observable
search$ = toObservable(this.searchQuery);
// emits when signal changes (effect-driven)
```

Pattern phổ biến:
```typescript
// User types → signal → debounced observable → API → signal of results
query = signal('');
results = toSignal(
  toObservable(this.query).pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap(q => this.api.search(q))
  ),
  { initialValue: [] }
);
```

### 8. Combining streams

```typescript
import { combineLatest, merge, forkJoin, race, zip } from 'rxjs';

// Combine: emit when ALL emitted at least once, then on any emit
combineLatest([users$, products$]).subscribe(([users, products]) => ...);

// Merge: emit each as they come (any source)
merge(saveSuccess$, saveError$).subscribe(...);

// ForkJoin: wait for ALL to complete (parallel HTTP)
forkJoin({
  user: this.userApi.get(id),
  orders: this.orderApi.getByUser(id)
}).subscribe(({ user, orders }) => ...);
```

### 9. Error handling

```typescript
this.api.getData().pipe(
  retry({ count: 3, delay: 1000 }),
  catchError(err => {
    console.error(err);
    return of([]);   // fallback value
  }),
  finalize(() => this.loading.set(false))
).subscribe(...);
```

---

## 🧪 Code-along (90 min)

### Demo 1 — Search-as-you-type (RxJS classic)

```typescript
@Component({...})
export class Search {
  query = new FormControl('');

  results = toSignal(
    this.query.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      filter(q => !!q && q.length >= 2),
      switchMap(q => this.api.search(q!).pipe(
        catchError(() => of([]))
      )),
      takeUntilDestroyed()
    ),
    { initialValue: [] }
  );
}
```

### Demo 2 — Drag-and-drop với fromEvent

```typescript
@Component({
  selector: 'app-drag',
  template: `<div #box style="position:absolute" [style.left.px]="x" [style.top.px]="y">Drag me</div>`
})
export class DragBox {
  @ViewChild('box', { static: true }) box!: ElementRef;
  x = 0; y = 0;

  ngAfterViewInit() {
    const el = this.box.nativeElement;
    const down$ = fromEvent<MouseEvent>(el, 'mousedown');
    const move$ = fromEvent<MouseEvent>(window, 'mousemove');
    const up$ = fromEvent<MouseEvent>(window, 'mouseup');

    down$.pipe(
      switchMap(start => move$.pipe(
        map(m => ({ x: m.clientX - start.offsetX, y: m.clientY - start.offsetY })),
        takeUntil(up$)
      )),
      takeUntilDestroyed()
    ).subscribe(pos => { this.x = pos.x; this.y = pos.y; });
  }
}
```

### Demo 3 — Polling with stop condition

```typescript
import { timer, switchMap, takeWhile } from 'rxjs';

const status$ = timer(0, 5000).pipe(
  switchMap(() => this.api.getStatus()),
  takeWhile(s => s !== 'completed', true),  // include final
  takeUntilDestroyed()
);
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Convert Promise → Observable
- Wrap `fetch('/api/x')` thành Observable
- Subscribe + unsubscribe đúng cách

### Ex 2: Counter với interval
- Mỗi 1s tăng counter
- Stop khi đạt 10

### Ex 3: distinctUntilChanged
- Stream input ('a', 'a', 'b', 'b', 'c') → log 'a','b','c' only

---

## 🟡 Bài tập trung bình (75 min)

### Ex 4: Auto-complete signals + RxJS bridge
- input signal → toObservable → debounce → API → toSignal results
- Test với typing nhanh: chỉ 1 request fired

### Ex 5: Event bus service
- `EventBus.emit(event)` / `EventBus.on(eventType)` returns Observable
- Subject under the hood
- Demo: 2 components communicate

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Build polling utility
```typescript
function pollUntil<T>(
  source: () => Observable<T>,
  predicate: (v: T) => boolean,
  intervalMs: number
): Observable<T>
```
- Test: poll job status until "done" or "failed"
- Backoff: tăng interval nếu vẫn pending sau N lần
- Cleanup khi unsubscribe

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Tôi có code RxJS rối (paste). Tasks:
> 1. Identify subscribers không cleanup (memory leak risk)
> 2. Convert nơi nào có thể về signals (giữ semantics)
> 3. Đề xuất operator chain ngắn hơn nếu có"

---

## ✅ Self-check

- [ ] Distinguish 4 *Map operators và use case
- [ ] Hiểu Subject vs BehaviorSubject vs signal
- [ ] Áp dụng `takeUntilDestroyed()` đúng nơi
- [ ] Bridge signal ↔ observable với toSignal/toObservable
- [ ] Implement search-as-you-type production-quality

---

## 📎 References

- RxJS docs: https://rxjs.dev
- "Learn RxJS" interactive: https://www.learnrxjs.io
- RxJS interop: https://angular.dev/guide/signals/rxjs-interop
- "Marbles testing": https://rxjs.dev/guide/testing/marble-testing

---

## 📝 Daily journal

1. Code RxJS nào bạn từng "không hiểu" — giờ đã clear chưa?
2. Sau Day 26-32, bạn convert được bao nhiêu % code sang signals? Cái còn lại tại sao phải giữ RxJS?
3. Phase 3 done! Tự rate signal-fluency 1-10.
