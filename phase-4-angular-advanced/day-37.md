# Day 37 — E2E Testing với Playwright

> 🎯 **Mục tiêu**: Setup Playwright, viết E2E tests, page object pattern, test multiple browsers, debug, CI integration.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (75 min)

### 1. E2E vs Component test

| | Component | E2E |
|---|---|---|
| Scope | 1 component, mock deps | Full app, real browser |
| Speed | ms-seconds | seconds-minutes |
| Reliability | High | Lower (flaky risk) |
| Cost | Cheap | Expensive (run time, infra) |
| When | Logic + UI behavior | Critical user journeys |

→ Quy tắc: 70% unit/component tests, 20% integration, 10% E2E (test pyramid).

### 2. Why Playwright (vs Cypress, Selenium)?

- Multi-browser real (Chromium, Firefox, WebKit)
- Auto-wait (less flaky)
- Network mocking, geolocation, mobile emulation
- Trace viewer (time-travel debug)
- Parallel by default
- Microsoft maintained, mature

### 3. Setup

```bash
npm init playwright@latest
# Choose: TypeScript, tests dir, GitHub Actions yes
```

Generates:
- `playwright.config.ts`
- `tests/example.spec.ts`
- `playwright-report/`

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  reporter: [['html'], ['list']],
  use: {
    baseURL: 'http://localhost:4200',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  webServer: {
    command: 'npm start',
    url: 'http://localhost:4200',
    reuseExistingServer: !process.env.CI,
  },
  projects: [
    { name: 'chromium', use: devices['Desktop Chrome'] },
    { name: 'firefox', use: devices['Desktop Firefox'] },
    { name: 'webkit', use: devices['Desktop Safari'] },
    { name: 'mobile-chrome', use: devices['Pixel 5'] },
  ],
});
```

### 4. First test

```typescript
import { test, expect } from '@playwright/test';

test('homepage loads', async ({ page }) => {
  await page.goto('/');
  await expect(page).toHaveTitle(/My App/);
  await expect(page.getByRole('heading', { name: /welcome/i })).toBeVisible();
});

test('user can login', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('test@example.com');
  await page.getByLabel('Password').fill('password123');
  await page.getByRole('button', { name: 'Sign in' }).click();

  await expect(page).toHaveURL('/dashboard');
  await expect(page.getByText('Welcome, Test')).toBeVisible();
});
```

### 5. Locators (priority order)

```typescript
// 1. By role (preferred — accessible)
page.getByRole('button', { name: 'Submit' })

// 2. By label
page.getByLabel('Email')

// 3. By placeholder
page.getByPlaceholder('Enter email')

// 4. By text
page.getByText('Welcome')

// 5. By test ID (if no semantic alternative)
page.getByTestId('submit-btn')

// AVOID: CSS/XPath selectors (fragile)
page.locator('.btn-primary')   // last resort
```

### 6. Auto-waiting

```typescript
// Playwright tự đợi element actionable trước khi click
await page.getByRole('button', { name: 'Submit' }).click();

// Custom wait
await expect(page.getByText('Loaded')).toBeVisible({ timeout: 10000 });
await page.waitForURL('/success');
await page.waitForResponse(r => r.url().includes('/api/users'));
```

### 7. Network mocking

```typescript
test('shows error on API fail', async ({ page }) => {
  await page.route('**/api/users', route => route.fulfill({ status: 500 }));

  await page.goto('/users');
  await expect(page.getByText(/server error/i)).toBeVisible();
});

test('mocks user list', async ({ page }) => {
  await page.route('**/api/users', route =>
    route.fulfill({ json: [{ id: 1, name: 'Test User' }] })
  );

  await page.goto('/users');
  await expect(page.getByText('Test User')).toBeVisible();
});
```

### 8. Page Object Model

```typescript
// pages/login.page.ts
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitBtn: Locator;
  readonly errorMsg: Locator;

  constructor(public page: Page) {
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.submitBtn = page.getByRole('button', { name: 'Sign in' });
    this.errorMsg = page.getByRole('alert');
  }

  async goto() { await this.page.goto('/login'); }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitBtn.click();
  }
}

// e2e/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/login.page';

test('login success', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login('test@x.com', 'password');
  await expect(page).toHaveURL('/dashboard');
});

test('login fails with wrong password', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login('test@x.com', 'wrong');
  await expect(login.errorMsg).toContainText('Invalid credentials');
});
```

### 9. Auth state reuse

Tránh login lại mọi test:

```typescript
// global-setup.ts
import { chromium } from '@playwright/test';

async function globalSetup() {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('http://localhost:4200/login');
  await page.getByLabel('Email').fill('test@x.com');
  await page.getByLabel('Password').fill('password');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.waitForURL('/dashboard');
  await page.context().storageState({ path: 'auth.json' });
  await browser.close();
}

export default globalSetup;

// playwright.config.ts
export default defineConfig({
  globalSetup: './global-setup.ts',
  use: { storageState: 'auth.json' }
});
```

### 10. Debugging

```bash
# Run specific test in headed mode
npx playwright test login.spec.ts --headed

# UI mode (interactive)
npx playwright test --ui

# Debug single test
npx playwright test login.spec.ts --debug

# Trace viewer (after CI failure)
npx playwright show-trace trace.zip
```

---

## 🧪 Code-along (90 min)

### Demo 1 — Test happy path: signup → login → access dashboard

```typescript
import { test, expect } from '@playwright/test';

test.describe('Signup → Login flow', () => {
  test('user signs up and accesses dashboard', async ({ page }) => {
    const email = `test-${Date.now()}@x.com`;

    // Signup
    await page.goto('/signup');
    await page.getByLabel('Username').fill('testuser');
    await page.getByLabel('Email').fill(email);
    await page.getByLabel('Password', { exact: true }).fill('Password1!');
    await page.getByLabel('Confirm').fill('Password1!');
    await page.getByLabel(/i agree/i).check();
    await page.getByRole('button', { name: /sign up/i }).click();

    // Auto-redirected to dashboard
    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByText(`Welcome, testuser`)).toBeVisible();

    // Logout
    await page.getByRole('button', { name: 'Logout' }).click();
    await expect(page).toHaveURL('/');

    // Login
    await page.goto('/login');
    await page.getByLabel('Email').fill(email);
    await page.getByLabel('Password').fill('Password1!');
    await page.getByRole('button', { name: 'Sign in' }).click();
    await expect(page).toHaveURL('/dashboard');
  });
});
```

### Demo 2 — Test forms validation

```typescript
test('signup validation', async ({ page }) => {
  await page.goto('/signup');

  // Submit empty
  await page.getByRole('button', { name: /sign up/i }).click();
  await expect(page.getByText(/required/i).first()).toBeVisible();

  // Invalid email
  await page.getByLabel('Email').fill('not-email');
  await page.getByLabel('Email').blur();
  await expect(page.getByText(/invalid email/i)).toBeVisible();

  // Short password
  await page.getByLabel('Password', { exact: true }).fill('123');
  await page.getByLabel('Password', { exact: true }).blur();
  await expect(page.getByText(/min 8/i)).toBeVisible();
});
```

### Demo 3 — Test với mocked API

```typescript
test('dashboard handles API failure', async ({ page }) => {
  await page.route('**/api/dashboard/stats', route => route.fulfill({ status: 500 }));

  await page.goto('/dashboard');
  await expect(page.getByText(/server error/i)).toBeVisible();
  await expect(page.getByRole('button', { name: 'Retry' })).toBeVisible();
});
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: Smoke test homepage
- Title đúng
- Nav links visible
- Footer present

### Ex 2: Login page test
- Empty form → button disabled
- Wrong creds → error message
- Right creds → redirect dashboard

### Ex 3: Search functionality
- Type "test" → results filter
- Empty query → no results message

---

## 🟡 Bài tập trung bình (90 min)

### Ex 4: Page Object Model cho 3 pages
- HomePage, LoginPage, DashboardPage
- Refactor 5 tests dùng pages
- Reuse helpers (login() utility)

### Ex 5: Auth state reuse
- Setup global-setup login 1 lần
- 3 tests dùng authenticated context
- Đo: thời gian giảm bao nhiêu?

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Critical journey full coverage
- Pick 1 user journey: search product → add to cart → checkout → confirmation
- Test happy path + 3 error scenarios (out of stock, payment fail, invalid form)
- Run trên 3 browsers + mobile
- CI integration với GitHub Actions

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Generate Playwright POM cho these pages (paste UI screenshots/HTML). Output:
> - Page class với typed Locators
> - 3-5 actions per page
> - Sample spec file dùng pages"

---

## ✅ Self-check

- [ ] Setup Playwright + chạy first test
- [ ] Dùng locators by role/label (no CSS selectors)
- [ ] Mock API với route()
- [ ] Page Object Model cho ≥ 3 pages
- [ ] Auth state reuse (storageState)
- [ ] Debug 1 test bằng UI mode

---

## 📎 References

- Playwright docs: https://playwright.dev
- Best practices: https://playwright.dev/docs/best-practices
- "Test like a user": https://kentcdodds.com/blog/testing-implementation-details
- Trace viewer: https://playwright.dev/docs/trace-viewer

---

## 📝 Daily journal

1. E2E test nào flaky nhất? Lý do (timing, network, env)?
2. Coverage E2E của bạn target bao nhiêu % critical journeys?
