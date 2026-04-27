# Day 30 — Signal Forms (Angular 21+)

> 🎯 **Mục tiêu**: Hiểu Signal Forms (developer preview/stable in Angular 22), so sánh với Reactive Forms, migration patterns.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (75 min)

### 1. Why Signal Forms?

Reactive Forms tốt nhưng:
- API verbose (FormBuilder, get(), valueChanges...)
- Type safety chưa hoàn hảo (null permeates)
- Lệch khỏi signal-first paradigm của Angular 21+
- Async validators dùng RxJS pipe phức tạp

**Signal Forms** (preview Angular 19, stable Angular 22) cung cấp:
- API ngắn gọn dựa trên signals
- Type-safe end-to-end
- Async validators dùng `resource()`/Promises
- Tự nhiên hơn với `linkedSignal`, `computed`

### 2. Status & API stability

⚠️ **Trạng thái**: Tại Angular 21.2 (April 2026), Signal Forms ở **developer preview** có thể có breaking changes. Angular 22 (May 2026) dự kiến stable.

→ **Khuyến nghị production**: Reactive Forms vẫn là default. Dùng Signal Forms cho:
- Greenfield projects
- POC/internal tools
- Projects có thể accept update churn

### 3. Core API (preview)

```typescript
import { form, validate, required, email, minLength } from '@angular/forms/signals';
import { signal } from '@angular/core';

const userSignal = signal({ name: '', email: '', age: 0 });

const myForm = form(userSignal, (path) => {
  required(path.name, { message: 'Name is required' });
  required(path.email);
  email(path.email);
  validate(path.age, ({ value }) =>
    value() >= 18 ? null : { tooYoung: 'Must be 18+' }
  );
});

// Read state
console.log(myForm.valid());
console.log(myForm.value());
console.log(myForm.errors());
console.log(myForm.controls.name.value());
console.log(myForm.controls.name.errors());
console.log(myForm.controls.name.touched());
```

### 4. Template binding

```html
<form (ngSubmit)="submit()">
  <input [field]="myForm.controls.name">
  @if (myForm.controls.name.touched() && myForm.controls.name.errors().length) {
    <span>{{ myForm.controls.name.errors()[0].message }}</span>
  }

  <input type="email" [field]="myForm.controls.email">
  <input type="number" [field]="myForm.controls.age">

  <button [disabled]="!myForm.valid()">Submit</button>
</form>
```

### 5. Async validation với resource()

```typescript
const myForm = form(userSignal, (path) => {
  validateAsync(path.email, ({ value }) => httpResource(() => ({
    url: `/api/check-email?q=${value()}`
  })), {
    errors: (result) => result.taken ? { taken: 'Email exists' } : null
  });
});
```

### 6. Conditional validation

```typescript
form(state, (path) => {
  required(path.password);

  // Only require if signupType === 'email'
  applyWhen(() => state().signupType === 'email', () => {
    required(path.email);
    email(path.email);
  });

  // Cross-field
  validate(path, ({ value }) => {
    return value().password === value().confirm
      ? null : { mismatch: 'Passwords differ' };
  });
});
```

### 7. Dynamic arrays

Signal Forms work natively với arrays trong source signal:

```typescript
const items = signal([{ name: '', qty: 1 }]);

const myForm = form(items, (path) => {
  // Apply to each element via path.element
  required(path.element.name);
  validate(path.element.qty, ({ value }) =>
    value() > 0 ? null : { invalidQty: true }
  );
});

// Add/remove
items.update(arr => [...arr, { name: '', qty: 1 }]);
items.update(arr => arr.filter((_, i) => i !== idx));
```

### 8. Migration: Reactive → Signal Forms

| Reactive | Signal Forms |
|---|---|
| `FormGroup` | `form(signal(...))` |
| `Validators.required` | `required(path.x)` |
| `formControlName` | `[field]` |
| `form.controls.x.errors` | `form.controls.x.errors()` |
| `form.valueChanges` | `form.value` (signal) |
| `AsyncValidator` | `validateAsync(...)` |

### 9. Khi nào KHÔNG dùng Signal Forms (yet)

- Library code cần stable API
- Team không thoải mái với churn
- Cần feature chưa support (multi-step wizards với state machine, custom drivers)
- Form rất lớn với perf characteristics đã prove với Reactive

---

## 🧪 Code-along (90 min)

### Demo 1 — Login form Signal Forms style

```typescript
import { Component, signal } from '@angular/core';
import { form, required, email } from '@angular/forms/signals';

@Component({
  selector: 'app-login',
  template: `
    <form (ngSubmit)="submit()">
      <input [field]="loginForm.controls.email" placeholder="Email">
      @if (showError('email')) {
        <span>{{ loginForm.controls.email.errors()[0].message }}</span>
      }

      <input type="password" [field]="loginForm.controls.password" placeholder="Password">
      @if (showError('password')) {
        <span>{{ loginForm.controls.password.errors()[0].message }}</span>
      }

      <button [disabled]="!loginForm.valid()">Login</button>
    </form>
  `
})
export class Login {
  state = signal({ email: '', password: '' });

  loginForm = form(this.state, (p) => {
    required(p.email, { message: 'Email required' });
    email(p.email, { message: 'Invalid email' });
    required(p.password, { message: 'Password required' });
  });

  showError(field: 'email' | 'password') {
    const c = this.loginForm.controls[field];
    return c.touched() && c.errors().length > 0;
  }

  submit() {
    if (this.loginForm.valid()) {
      console.log(this.loginForm.value());
    }
  }
}
```

### Demo 2 — Sign-up với cross-field + async

```typescript
const state = signal({ email: '', password: '', confirm: '' });

const myForm = form(state, (p) => {
  required(p.email);
  email(p.email);
  validateAsync(p.email, ({ value }) =>
    httpResource(() => ({ url: `/api/email-taken?e=${value()}` })),
    { errors: r => r?.taken ? { taken: 'Email taken' } : null }
  );

  required(p.password);
  validate(p.password, ({ value }) =>
    value().length >= 8 ? null : { tooShort: 'Min 8 chars' }
  );

  required(p.confirm);
  // Cross-field
  validate(p, ({ value }) => {
    const v = value();
    return v.password === v.confirm ? null : { mismatch: "Passwords don't match" };
  });
});
```

### Demo 3 — Compare side by side

Tạo `login.reactive.ts` và `login.signals.ts`. Highlight:
- Số dòng
- Type safety (hover thấy types)
- Imports needed
- Test setup

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Convert simple form
- Lấy form 3 fields từ Day 29 (login)
- Convert sang Signal Forms
- Both versions side by side

### Ex 2: Validators chain
- Required + minLength + custom regex (no special chars)

### Ex 3: Auto-save effect
- Effect: khi form.value thay đổi và valid → debounce 500ms → save vào localStorage

---

## 🟡 Bài tập trung bình (75 min)

### Ex 4: Multi-step wizard
- 3 steps (personal, address, payment)
- Each step có riêng validation
- Next/Back buttons disable theo step.valid()

### Ex 5: Dynamic items array
- Invoice với items[]
- Add/remove items
- Total = computed sum
- Validate ít nhất 1 item

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: JSON Schema → Signal Form
- Function `buildFormFromSchema(schema)` returns `{ state, form }`
- Hỗ trợ types: string, number, email, enum, array
- Render template động (component hiển thị fields)
- Test 3 schemas khác nhau

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Tôi có Reactive Form (paste). Convert sang Signal Forms (Angular 21 dev preview). Acceptance: identical UX, all validators preserved, no `any`. Cảnh báo nếu feature nào chưa stable trong Signal Forms."

Verify AI:
- Có warning về preview status không?
- Có giữ async validators đúng signal-first không?

---

## ✅ Self-check

- [ ] Hiểu Signal Forms vs Reactive Forms differences
- [ ] Build login + signup với Signal Forms
- [ ] Convert được 1 Reactive Form sang Signal
- [ ] Hiểu `applyWhen()` cho conditional validation
- [ ] Hiểu trade-offs: khi nào nên/không nên dùng

---

## 📎 References

- Signal Forms: https://angular.dev/guide/forms/signal-forms
- "Signal Forms in Angular" - ngconf 2025 talks
- RFC: https://github.com/angular/angular/discussions/53485
- Migration guide (when GA)

---

## 📝 Daily journal

1. Bạn sẽ adopt Signal Forms trong project mới hay đợi stable?
2. API nào của Reactive Forms bạn miss khi viết Signal Forms?
3. Ergonomics overall: tăng/giảm bao nhiêu code?
