# Day 25 — Components, Templates, Bindings & Content Projection

> 🎯 **Mục tiêu**: Master template syntax: bindings, events, content projection, host bindings, view encapsulation.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Binding types

```html
<!-- Property binding (DOM property, not HTML attribute) -->
<img [src]="imageUrl()" [alt]="title()">
<button [disabled]="loading()">Submit</button>

<!-- Attribute binding (rare; for HTML attrs without DOM property) -->
<div [attr.aria-label]="label()" [attr.data-id]="id()"></div>

<!-- Class binding -->
<div [class.active]="isActive()" [class]="cssClasses()"></div>
<div [ngClass]="{ active: isActive(), disabled: !enabled() }"></div>

<!-- Style binding -->
<div [style.color]="textColor()" [style.font-size.px]="size()"></div>

<!-- Event binding -->
<button (click)="handleClick($event)">Click</button>
<input (input)="onInput($any($event.target).value)">

<!-- Two-way (with signal-based forms or ngModel) -->
<input [(ngModel)]="name">
<input [value]="name()" (input)="name.set($any($event.target).value)">

<!-- Template ref -->
<input #nameInput>
<button (click)="nameInput.focus()">Focus</button>

<!-- Interpolation -->
<p>Hello, {{ user().name }}! You have {{ count() }} items.</p>
```

### 2. View encapsulation

```typescript
@Component({
  encapsulation: ViewEncapsulation.Emulated,  // default — scoped CSS
  // ViewEncapsulation.None    — global CSS leaks!
  // ViewEncapsulation.ShadowDom — true Shadow DOM
})
```

### 3. Host bindings — applied to component element itself

```typescript
@Component({
  selector: 'app-card',
  host: {
    'class': 'card',
    '[class.elevated]': 'elevated()',
    '[attr.role]': '"region"',
    '(click)': 'onClick()',
    '(keydown.enter)': 'onClick()'
  },
  template: `<ng-content/>`
})
export class CardComponent {
  elevated = input(false);
  onClick() { /* ... */ }
}
```

→ render thành `<app-card class="card elevated" role="region"></app-card>`.

### 4. Content projection — `<ng-content>`

```typescript
@Component({
  selector: 'app-modal',
  template: `
    <div class="overlay">
      <header>
        <ng-content select="[modal-header]" />
      </header>
      <main>
        <ng-content />            <!-- default slot -->
      </main>
      <footer>
        <ng-content select="[modal-footer]" />
      </footer>
    </div>
  `
})
export class ModalComponent {}
```

Use:
```html
<app-modal>
  <h2 modal-header>Confirm</h2>
  <p>Are you sure?</p>
  <div modal-footer>
    <button (click)="cancel()">Cancel</button>
    <button (click)="confirm()">OK</button>
  </div>
</app-modal>
```

### 5. `@let` — template variables (Angular 18+)

```html
@let total = items().reduce((sum, i) => sum + i.price, 0);
@let formatted = total | currency:'USD';

<p>Total: {{ formatted }}</p>
<p>Tax (10%): {{ total * 0.1 | currency:'USD' }}</p>
```

So với `*ngIf="x as y"` hack cũ — sạch hơn nhiều.

### 6. `@defer` — lazy template parts (Angular 17+)

```html
@defer (on viewport) {
  <heavy-chart [data]="chartData()" />
} @placeholder {
  <div class="placeholder">Chart will load when visible...</div>
} @loading (minimum 200ms) {
  <spinner/>
} @error {
  <p>Failed to load chart</p>
}

<!-- Triggers: -->
@defer (on idle)              { ... }  <!-- requestIdleCallback -->
@defer (on viewport)          { ... }  <!-- IntersectionObserver -->
@defer (on interaction)       { ... }  <!-- click/keydown anywhere in placeholder -->
@defer (on hover)             { ... }
@defer (on timer(2s))         { ... }
@defer (on immediate)         { ... }
@defer (when isReady())       { ... }  <!-- signal-based -->
@defer (when ready(); prefetch on idle) { ... } <!-- prefetch chunk earlier -->
```

→ Code-split + lazy load + defer hydration. Massive perf win.

---

## 🧪 Code-along (120 min)

### Step 1: Reusable Card component

```typescript
import { Component, input, output, ChangeDetectionStrategy } from '@angular/core';

@Component({
  selector: 'app-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  host: {
    'class': 'card',
    '[class.card--elevated]': 'elevated()',
    '[class.card--clickable]': 'clickable()',
    '[attr.tabindex]': 'clickable() ? 0 : null',
    '(click)': 'clickable() && cardClick.emit()',
    '(keydown.enter)': 'clickable() && cardClick.emit()'
  },
  template: `
    @if (title()) {
      <header class="card__header">
        <h3>{{ title() }}</h3>
        @if (badge()) {
          <span class="card__badge">{{ badge() }}</span>
        }
      </header>
    }
    <div class="card__body">
      <ng-content />
    </div>
    <ng-content select="[card-footer]" />
  `,
  styles: [`
    :host {
      display: block;
      border: 1px solid var(--border);
      border-radius: 0.5rem;
      padding: 1rem;
      background: var(--bg);
      transition: all 0.2s;
    }
    :host(.card--elevated) {
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    :host(.card--clickable):hover {
      transform: translateY(-2px);
    }
    .card__header { display: flex; justify-content: space-between; }
    .card__badge { background: var(--accent); padding: 2px 8px; border-radius: 1rem; font-size: 0.875rem; }
  `]
})
export class CardComponent {
  title = input<string>();
  badge = input<string>();
  elevated = input(false);
  clickable = input(false);

  cardClick = output<void>();
}
```

### Step 2: Form input wrapper

```typescript
@Component({
  selector: 'app-input',
  imports: [],
  template: `
    <label [for]="inputId()">
      {{ label() }}
      @if (required()) { <span class="required">*</span> }
    </label>
    <input
      [id]="inputId()"
      [type]="type()"
      [value]="value()"
      [placeholder]="placeholder()"
      [disabled]="disabled()"
      [class.invalid]="error()"
      (input)="onInput($event)"
      (blur)="touched.emit()"
    />
    @if (error()) {
      <small class="error">{{ error() }}</small>
    } @else if (hint()) {
      <small class="hint">{{ hint() }}</small>
    }
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class InputComponent {
  label = input.required<string>();
  type = input<'text' | 'email' | 'password' | 'number'>('text');
  value = input('');
  placeholder = input('');
  required = input(false);
  disabled = input(false);
  error = input<string>();
  hint = input<string>();

  valueChange = output<string>();
  touched = output<void>();

  inputId = computed(() => `input-${crypto.randomUUID()}`);

  onInput(event: Event) {
    const target = event.target as HTMLInputElement;
    this.valueChange.emit(target.value);
  }
}
```

### Step 3: Conditional rendering với @defer

```typescript
@Component({
  template: `
    <h1>Dashboard</h1>

    <!-- Important content: render immediately -->
    <app-summary [data]="summary()" />

    <!-- Heavy chart: defer until visible -->
    @defer (on viewport; prefetch on idle) {
      <app-chart [data]="chartData()" />
    } @placeholder (minimum 100ms) {
      <div class="chart-skeleton">Loading chart...</div>
    } @loading {
      <app-spinner />
    }

    <!-- Modal: only load when triggered -->
    @if (showHelp()) {
      @defer (on immediate) {
        <app-help-modal (close)="showHelp.set(false)" />
      }
    }
  `
})
export class DashboardComponent {
  summary = signal<Summary | null>(null);
  chartData = signal<ChartData | null>(null);
  showHelp = signal(false);
}
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **Reusable Button component**: variants (primary, secondary, danger), sizes (sm, md, lg), `loading` state.
2. **Modal với content projection**: header, body, footer slots.
3. **Tabs component**: dynamic tabs với content projection (`<app-tab title="...">...</app-tab>`).

## 🟡 Bài tập trung bình (90 min)

**Design system mini lib**:
- Components: Button, Input, Select, Card, Modal, Toast, Spinner
- Mỗi component: input signals cho props, OnPush, host bindings cho theming
- Use CSS variables cho theme: `--primary`, `--bg`, `--text`, `--border`
- Demo page hiển thị tất cả với code snippets
- Document props bằng JSDoc

## 🔴 Bài tập nâng cao (90 min)

**Drag-and-drop list**:
- Component `<app-sortable-list [items]="items()" (reorder)="onReorder($event)">`
- Templated với `@for` + `track`
- HTML5 drag/drop API hoặc CDK
- Accessible: keyboard support (arrow keys to move)
- ARIA roles & live region announcements
- Animations: smooth reorder transitions

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Design a flexible Table component for Angular 21 with:
> - Generic types: `<app-table [data]="users()" [columns]="cols">`
> - Column config: `{ key, header, sortable, formatter? }`
> - Content projection for custom cell templates
> - Sort signal: 'asc' | 'desc' | null per column
> - Empty state slot
> - Loading state with skeleton rows
> - Accessibility: ARIA roles, keyboard nav
> - OnPush, signals API
>
> Provide full source + usage example. Justify design choices."

Implement, then review AI's API design — có ergonomic không? Type-safe?

---

## ✅ Self-check

- [ ] Property/attribute/class/style/event bindings
- [ ] `@if`/`@for`/`@switch` với block scope
- [ ] `@let` template variables
- [ ] `@defer` với triggers (viewport, idle, hover, when)
- [ ] Content projection (`ng-content` + select)
- [ ] Host bindings với new `host: {}` syntax
- [ ] View encapsulation
- [ ] Template reference variables `#name`

## 📎 References

- Angular Templates Guide: https://angular.dev/guide/templates
- @defer: https://angular.dev/guide/templates/defer
- Component reference: https://angular.dev/guide/components
- "Angular University" by Vasco Cavalheiro

## 📝 Journal prompt

"Component reusable nhất mình từng viết là gì? Refactor lại với signals + content projection + host bindings — code shorter / clearer hơn không?"
