# Day 36 — Component Testing (Vitest + Angular Testing Library)

> 🎯 **Mục tiêu**: Master testing components với Vitest, Angular Testing Library (RTL-style), TestBed; test signals, forms, async, harnesses.

⏱️ **Time budget**: 6-7 giờ

---

## 📚 Lý thuyết (75 min)

### 1. Test runner landscape 2026

- ❌ **Karma**: Deprecated. Đừng dùng cho project mới.
- ✅ **Vitest** (recommended): Fast, ESM-native, watchmode tốt. Angular 20+ first-class support qua `@angular/build`.
- ✅ **Jest**: Vẫn dùng nhiều ở enterprise; chạy chậm hơn Vitest.
- ✅ **Web Test Runner**: Browser real, ít phổ biến.

### 2. Angular + Vitest setup

```bash
ng add @analogjs/platform   # Optional, cung cấp Vitest preset
# Hoặc manual:
npm i -D vitest @analogjs/vitest-angular jsdom
```

`vitest.config.ts`:
```typescript
import { defineConfig } from 'vitest/config';
import angular from '@analogjs/vite-plugin-angular';

export default defineConfig({
  plugins: [angular()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['src/test-setup.ts'],
  }
});
```

`src/test-setup.ts`:
```typescript
import '@analogjs/vitest-angular/setup-zone';
import { getTestBed } from '@angular/core/testing';
import { BrowserDynamicTestingModule, platformBrowserDynamicTesting } from '@angular/platform-browser-dynamic/testing';

getTestBed().initTestEnvironment(BrowserDynamicTestingModule, platformBrowserDynamicTesting());
```

### 3. TestBed essentials

```typescript
import { TestBed, ComponentFixture } from '@angular/core/testing';
import { describe, it, expect, beforeEach } from 'vitest';
import { Counter } from './counter';

describe('Counter', () => {
  let fixture: ComponentFixture<Counter>;
  let component: Counter;

  beforeEach(() => {
    TestBed.configureTestingModule({ imports: [Counter] });
    fixture = TestBed.createComponent(Counter);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('starts at 0', () => {
    expect(component.count()).toBe(0);
  });

  it('increments', () => {
    component.inc();
    fixture.detectChanges();
    expect(component.count()).toBe(1);
  });
});
```

### 4. Test với Angular Testing Library

```bash
npm i -D @testing-library/angular @testing-library/jest-dom
```

```typescript
import { render, screen, fireEvent } from '@testing-library/angular';

describe('Counter', () => {
  it('increments via button click', async () => {
    await render(Counter);

    const btn = screen.getByRole('button', { name: /\+1/i });
    expect(screen.getByText(/count: 0/i)).toBeInTheDocument();

    fireEvent.click(btn);

    expect(screen.getByText(/count: 1/i)).toBeInTheDocument();
  });
});
```

→ Test theo "user perspective" (queries by role/text), tránh implementation details.

### 5. Mock dependencies

```typescript
import { TestBed } from '@angular/core/testing';

class MockUserApi {
  getAll = vi.fn().mockReturnValue(of([{id:1,name:'A'}]));
}

beforeEach(() => {
  TestBed.configureTestingModule({
    imports: [UserList],
    providers: [{ provide: UserApi, useClass: MockUserApi }]
  });
});
```

Hoặc với `provideHttpClientTesting()`:
```typescript
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting, HttpTestingController } from '@angular/common/http/testing';

beforeEach(() => {
  TestBed.configureTestingModule({
    imports: [UserList],
    providers: [provideHttpClient(), provideHttpClientTesting()]
  });
});

it('loads users', () => {
  const httpMock = TestBed.inject(HttpTestingController);
  fixture.detectChanges();
  const req = httpMock.expectOne('/api/users');
  req.flush([{id:1, name:'A'}]);
  // Now assert UI
  httpMock.verify();
});
```

### 6. Test signals

```typescript
it('computed updates when source changes', () => {
  const c = TestBed.createComponent(Counter);
  c.componentInstance.count.set(5);
  c.detectChanges();
  expect(c.componentInstance.doubled()).toBe(10);
});
```

### 7. Test async / fakeAsync / waitForAsync

```typescript
import { fakeAsync, tick, flush } from '@angular/core/testing';

it('debounced search', fakeAsync(() => {
  fixture.detectChanges();
  component.queryControl.setValue('abc');
  tick(299);
  expect(component.results().length).toBe(0);
  tick(1);  // total 300ms
  expect(component.results().length).toBeGreaterThan(0);
}));
```

### 8. Test forms

```typescript
it('shows error on invalid email', () => {
  const ctrl = component.form.controls.email;
  ctrl.setValue('not-an-email');
  ctrl.markAsTouched();
  fixture.detectChanges();

  const error = fixture.nativeElement.querySelector('.error');
  expect(error?.textContent).toContain('Invalid email');
});
```

### 9. Component Harnesses (Material)

```typescript
import { MatButtonHarness } from '@angular/material/button/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';

it('clicks via harness', async () => {
  const loader = TestbedHarnessEnvironment.loader(fixture);
  const btn = await loader.getHarness(MatButtonHarness.with({ text: 'Save' }));
  await btn.click();
  expect(component.saved).toBe(true);
});
```

### 10. Best practices

- **Test behavior, not implementation**. RTL queries (getByRole, getByText) > CSS selectors
- **1 assertion per concept**, không phải 1 assertion per `it`
- **AAA pattern**: Arrange / Act / Assert
- **Isolation**: mỗi test độc lập, không shared state
- **Coverage > 80%** cho domain code, không cần 100%

---

## 🧪 Code-along (120 min)

### Demo 1 — Counter test full

```typescript
import { render, screen, fireEvent } from '@testing-library/angular';
import { describe, it, expect } from 'vitest';
import { Counter } from './counter';

describe('Counter', () => {
  it('renders initial 0', async () => {
    await render(Counter);
    expect(screen.getByText(/count: 0/i)).toBeInTheDocument();
  });

  it('increments on +1 click', async () => {
    await render(Counter);
    fireEvent.click(screen.getByRole('button', { name: /\+1/i }));
    expect(screen.getByText(/count: 1/i)).toBeInTheDocument();
  });

  it('resets', async () => {
    await render(Counter);
    fireEvent.click(screen.getByRole('button', { name: /\+1/i }));
    fireEvent.click(screen.getByRole('button', { name: /reset/i }));
    expect(screen.getByText(/count: 0/i)).toBeInTheDocument();
  });

  it('shows even/odd', async () => {
    await render(Counter);
    expect(screen.getByText(/even: yes/i)).toBeInTheDocument();
    fireEvent.click(screen.getByRole('button', { name: /\+1/i }));
    expect(screen.getByText(/even: no/i)).toBeInTheDocument();
  });
});
```

### Demo 2 — UserList với HTTP mock

```typescript
describe('UserList', () => {
  let httpMock: HttpTestingController;

  beforeEach(async () => {
    await render(UserList, {
      providers: [provideHttpClient(), provideHttpClientTesting()]
    });
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify());

  it('loads and displays users', async () => {
    const req = httpMock.expectOne('/api/users');
    req.flush([
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Bob' }
    ]);

    expect(await screen.findByText('Alice')).toBeInTheDocument();
    expect(screen.getByText('Bob')).toBeInTheDocument();
  });

  it('shows error on 500', async () => {
    httpMock.expectOne('/api/users').flush('Server error', { status: 500, statusText: 'Error' });
    expect(await screen.findByText(/error/i)).toBeInTheDocument();
  });
});
```

### Demo 3 — Form test

```typescript
describe('Signup form', () => {
  it('validates email + shows error', async () => {
    await render(Signup);
    const emailInput = screen.getByPlaceholderText(/email/i);
    fireEvent.input(emailInput, { target: { value: 'invalid' } });
    fireEvent.blur(emailInput);
    expect(await screen.findByText(/invalid email/i)).toBeInTheDocument();
  });

  it('enables submit when form valid', async () => {
    await render(Signup);
    fireEvent.input(screen.getByPlaceholderText(/email/i), { target: { value: 'a@b.c' } });
    fireEvent.input(screen.getByPlaceholderText(/password/i), { target: { value: 'Aa1!1234' } });
    fireEvent.click(screen.getByLabelText(/i agree/i));

    const submit = screen.getByRole('button', { name: /sign up/i });
    expect(submit).not.toBeDisabled();
  });
});
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Test todo app
- Add, toggle, delete
- 3 tests, mỗi test 1 hành vi

### Ex 2: Test auth service
- login() update signal
- logout() clear signal

### Ex 3: Test custom validator
- Pure function — test happy path + 3 edge cases

---

## 🟡 Bài tập trung bình (90 min)

### Ex 4: Test UserListComponent với store
- Mock UserStore
- Test: rendered list khi store has data
- Test: shows loading state
- Test: shows error state

### Ex 5: Test interceptor
- Mock auth.token() → fixture run real interceptor
- Verify Authorization header added (skip cho /public)

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Test SignalStore với rxMethod
- TodoStore với loadAll() rxMethod
- Mock API
- Test: loading toggles, data populated, error handled
- Test: rapid load() calls cancel previous (switchMap)

---

## 🤖 AI Pair Programming (45 min)

**Prompt**:
> "Generate Vitest + @testing-library/angular tests cho component này (paste). Cover:
> - All visible behaviors (user-facing)
> - Each input/output combination
> - Error/loading states
> - 1 a11y check (getByRole)
> Acceptance: ≥ 80% line coverage."

---

## ✅ Self-check

- [ ] Setup Vitest cho Angular project
- [ ] Test component với getByRole/getByText (no querySelector)
- [ ] Mock HTTP với HttpTestingController
- [ ] fakeAsync + tick cho debounce
- [ ] Test FormGroup behavior

---

## 📎 References

- Angular Testing: https://angular.dev/guide/testing
- Angular Testing Library: https://testing-library.com/docs/angular-testing-library/intro
- Vitest: https://vitest.dev
- Common queries: https://testing-library.com/docs/queries/about/#priority

---

## 📝 Daily journal

1. Test nào fragile (đổi UI là vỡ)? Sao tránh?
2. Coverage % vs confidence — bạn ưu tiên cái nào?
