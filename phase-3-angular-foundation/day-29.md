# Day 29 — Reactive Forms

> 🎯 **Mục tiêu**: Master Reactive Forms: FormGroup/FormControl/FormArray, validators (sync + async), dynamic forms, custom validators, typed forms.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (75 min)

### 1. Reactive vs Template-driven

| | Reactive | Template-driven |
|---|---|---|
| Setup | TS class | HTML directives |
| Type safety | Strong (typed forms) | Weak |
| Async validation | Easy | Awkward |
| Best for | Complex/dynamic forms | Simple forms |

→ Use Reactive cho production, Template-driven chỉ cho prototype/very simple.

### 2. Setup

```typescript
// In standalone component
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  imports: [ReactiveFormsModule],
  ...
})
```

### 3. FormBuilder + typed FormGroup (Angular 14+)

```typescript
private fb = inject(FormBuilder);

form = this.fb.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required, Validators.minLength(8)]],
  age: this.fb.control<number | null>(null, Validators.min(0)),
  agree: [false, Validators.requiredTrue],
});

// Type: FormGroup<{
//   email: FormControl<string | null>,
//   password: FormControl<string | null>,
//   age: FormControl<number | null>,
//   agree: FormControl<boolean | null>,
// }>
```

**Loại bỏ null**: dùng `nonNullable: true` hoặc `fb.nonNullable.group({...})`:

```typescript
form = this.fb.nonNullable.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', Validators.required],
});
// email type = FormControl<string> (no null)
```

### 4. Template binding

```html
<form [formGroup]="form" (ngSubmit)="onSubmit()">
  <input formControlName="email" placeholder="Email">
  @if (form.controls.email.touched && form.controls.email.errors) {
    <span class="error">
      @if (form.controls.email.errors['required']) { Required }
      @if (form.controls.email.errors['email']) { Invalid email }
    </span>
  }
  <input type="password" formControlName="password">
  <button [disabled]="form.invalid">Submit</button>
</form>
```

### 5. Built-in validators

```typescript
Validators.required
Validators.requiredTrue
Validators.email
Validators.min(0)
Validators.max(100)
Validators.minLength(3)
Validators.maxLength(50)
Validators.pattern(/^[a-z]+$/)
Validators.compose([Validators.required, Validators.minLength(3)])
```

### 6. Custom validators

**Sync**:
```typescript
import { ValidatorFn, AbstractControl, ValidationErrors } from '@angular/forms';

export function strongPassword(): ValidatorFn {
  return (ctrl: AbstractControl): ValidationErrors | null => {
    const v = ctrl.value as string;
    if (!v) return null;
    const hasUpper = /[A-Z]/.test(v);
    const hasNum = /\d/.test(v);
    const hasLen = v.length >= 8;
    return (hasUpper && hasNum && hasLen) ? null : { strongPassword: true };
  };
}

// Use:
password: ['', [Validators.required, strongPassword()]]
```

**Async**:
```typescript
import { AsyncValidatorFn } from '@angular/forms';
import { of } from 'rxjs';
import { map, debounceTime, switchMap, first } from 'rxjs/operators';

export function uniqueEmail(api: ApiService): AsyncValidatorFn {
  return (ctrl) => ctrl.valueChanges.pipe(
    debounceTime(300),
    switchMap(v => api.checkEmail(v)),
    map(taken => taken ? { uniqueEmail: true } : null),
    first()
  );
}

// Use:
email: ['', [Validators.required], [uniqueEmail(this.api)]]
```

**Cross-field validator** (group-level):
```typescript
export function passwordsMatch(group: AbstractControl): ValidationErrors | null {
  const p = group.get('password')?.value;
  const c = group.get('confirm')?.value;
  return p === c ? null : { passwordsMismatch: true };
}

form = this.fb.group({
  password: ['', Validators.required],
  confirm: ['', Validators.required],
}, { validators: passwordsMatch });
```

### 7. FormArray (dynamic lists)

```typescript
form = this.fb.group({
  name: [''],
  emails: this.fb.array<FormControl<string>>([])
});

get emails() { return this.form.controls.emails; }

addEmail() {
  this.emails.push(this.fb.control('', Validators.email));
}
removeEmail(i: number) {
  this.emails.removeAt(i);
}
```

```html
<div formArrayName="emails">
  @for (ctrl of emails.controls; track $index) {
    <input [formControlName]="$index">
    <button (click)="removeEmail($index)">×</button>
  }
</div>
<button (click)="addEmail()">Add email</button>
```

### 8. Status & valueChanges

```typescript
form.valueChanges.subscribe(v => console.log('value:', v));
form.statusChanges.subscribe(s => console.log('status:', s)); // VALID|INVALID|PENDING|DISABLED

// As signals (Angular 16+)
import { toSignal } from '@angular/core/rxjs-interop';
formValue = toSignal(this.form.valueChanges, { initialValue: this.form.value });
```

### 9. Disable/Enable, Reset, PatchValue

```typescript
form.controls.email.disable();   // disabled control sẽ không có trong form.value (use getRawValue)
form.controls.email.enable();
form.reset({ email: 'a@b.c' });  // reset to initial
form.patchValue({ email: 'new@x.y' });  // partial update
form.setValue({ /* must match shape exactly */ });
```

---

## 🧪 Code-along (90 min)

### Demo 1 — Signup form đầy đủ

```typescript
@Component({
  selector: 'app-signup',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <label>Username
        <input formControlName="username">
        @if (showError('username', 'required')) { <span>Required</span> }
        @if (showError('username', 'minlength')) { <span>Min 3 chars</span> }
      </label>

      <label>Email
        <input formControlName="email">
        @if (showError('email', 'email')) { <span>Invalid email</span> }
        @if (showError('email', 'uniqueEmail')) { <span>Email taken</span> }
        @if (form.controls.email.pending) { <span>Checking...</span> }
      </label>

      <div formGroupName="passwords">
        <input type="password" formControlName="password" placeholder="Password">
        <input type="password" formControlName="confirm" placeholder="Confirm">
        @if (form.controls.passwords.errors?.['passwordsMismatch']) {
          <span>Passwords don't match</span>
        }
      </div>

      <label><input type="checkbox" formControlName="agree"> I agree</label>

      <button [disabled]="form.invalid || submitting()">
        {{ submitting() ? 'Submitting...' : 'Sign up' }}
      </button>
    </form>
  `
})
export class Signup {
  private fb = inject(FormBuilder);
  private api = inject(ApiService);
  submitting = signal(false);

  form = this.fb.nonNullable.group({
    username: ['', [Validators.required, Validators.minLength(3)]],
    email: ['', [Validators.required, Validators.email], [uniqueEmail(this.api)]],
    passwords: this.fb.group({
      password: ['', [Validators.required, strongPassword()]],
      confirm: ['', Validators.required],
    }, { validators: passwordsMatch }),
    agree: [false, Validators.requiredTrue],
  });

  showError(name: string, err: string): boolean {
    const c = this.form.get(name);
    return !!c && c.touched && !!c.errors?.[err];
  }

  async submit() {
    if (this.form.invalid) { this.form.markAllAsTouched(); return; }
    this.submitting.set(true);
    try {
      await this.api.signup(this.form.getRawValue());
    } finally {
      this.submitting.set(false);
    }
  }
}
```

### Demo 2 — Dynamic FormArray (invoice items)

```typescript
@Component({...})
export class Invoice {
  fb = inject(FormBuilder);

  form = this.fb.nonNullable.group({
    customer: ['', Validators.required],
    items: this.fb.array([this.newItem()]),
  });

  get items() { return this.form.controls.items as FormArray; }

  newItem() {
    return this.fb.nonNullable.group({
      desc: ['', Validators.required],
      qty: [1, [Validators.required, Validators.min(1)]],
      price: [0, [Validators.required, Validators.min(0)]],
    });
  }

  add() { this.items.push(this.newItem()); }
  remove(i: number) { this.items.removeAt(i); }

  // Computed total
  total = computed(() => {
    const items = toSignal(this.items.valueChanges, { initialValue: this.items.value })();
    return items.reduce((sum: number, it: any) => sum + it.qty * it.price, 0);
  });
}
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Login form
- email + password, validators
- Hiện error message dưới mỗi field

### Ex 2: Profile edit
- name, bio (textarea), age (number)
- patchValue từ existing user data

### Ex 3: Custom validator `noWhitespaceOnly`
- Reject string toàn whitespace

---

## 🟡 Bài tập trung bình (75 min)

### Ex 4: Address form với autocomplete
- Country dropdown → đổi list city (filter theo country)
- Validators conditional (zipcode required nếu country = US)

### Ex 5: Survey với FormArray nested
- Câu hỏi đa dạng (text/radio/checkbox)
- Render dynamically từ JSON config

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Build form từ JSON Schema
- Input: JSON schema mô tả fields (name, type, validators)
- Output: form generator function tạo FormGroup tương ứng
- Render template động

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Tôi paste form Bootstrap HTML. Generate đúng FormGroup typed + custom validators tương ứng. Acceptance: nonNullable, no `any`, tests cover happy path + 1 error case mỗi field."

---

## ✅ Self-check

- [ ] Tạo được typed FormGroup với nonNullable
- [ ] Viết custom sync + async validator
- [ ] Cross-field validator
- [ ] FormArray add/remove dynamic
- [ ] markAllAsTouched + show errors

---

## 📎 References

- Reactive Forms: https://angular.dev/guide/forms/reactive-forms
- Typed forms: https://angular.dev/guide/forms/typed-forms
- Custom validators: https://angular.dev/guide/forms/form-validation

---

## 📝 Daily journal

1. Form complex nhất bạn từng viết: pattern nào giúp giảm boilerplate?
2. Validators async có UX issues gì? (debounce, race conditions?)
