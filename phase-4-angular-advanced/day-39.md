# Day 39 — i18n & Accessibility (a11y)

> 🎯 **Mục tiêu**: Setup i18n (Angular built-in + ngx-translate alternatives), basic a11y (semantic HTML, ARIA, focus management, screen reader testing).

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Phần 1: i18n (60 min)

### 1. 2 approaches

**Built-in Angular i18n (compile-time)**:
- ✅ Best perf (SSR-ready, no runtime overhead)
- ❌ Build per locale (multiple bundles)
- ❌ Khó switch language runtime

**Transloco / ngx-translate (runtime)**:
- ✅ Switch language không reload
- ✅ 1 bundle
- ❌ Slight runtime overhead

→ Multi-language SSR app: built-in. SPA với user toggle: Transloco.

### 2. Built-in i18n

Setup:
```bash
ng add @angular/localize
```

Mark text:
```html
<h1 i18n="Welcome message@@welcome">Welcome to my app</h1>
<p i18n>Hello, {{name}}</p>
<button i18n-aria-label aria-label="Close dialog">×</button>
```

Extract:
```bash
ng extract-i18n --output-path=src/locale
# Generates messages.xlf
```

Translate (manually or with tool like POEditor):
```xml
<trans-unit id="welcome">
  <source>Welcome to my app</source>
  <target>Chào mừng đến với ứng dụng</target>
</trans-unit>
```

Build per locale:
```json
// angular.json
"i18n": {
  "sourceLocale": "en-US",
  "locales": {
    "vi": { "translation": "src/locale/messages.vi.xlf" },
    "ja": { "translation": "src/locale/messages.ja.xlf" }
  }
},
"projects.myapp.architect.build.configurations": {
  "vi": { "localize": ["vi"] },
  "ja": { "localize": ["ja"] }
}
```

```bash
ng build --localize
# Outputs: dist/myapp/en-US/, dist/myapp/vi/, dist/myapp/ja/
```

Deploy: subpath per locale. Configure server redirect dựa trên Accept-Language.

### 3. Transloco (runtime alternative)

```bash
ng add @jsverse/transloco
```

```typescript
// app.config.ts
provideTransloco({
  config: {
    availableLangs: ['en', 'vi'],
    defaultLang: 'en',
  },
  loader: TranslocoHttpLoader  // load from /assets/i18n/{lang}.json
})
```

Use:
```html
<h1>{{ 'welcome' | transloco }}</h1>
<p>{{ 'greeting' | transloco: { name: userName() } }}</p>
```

Switch:
```typescript
import { TranslocoService } from '@jsverse/transloco';

constructor() {
  this.transloco.setActiveLang('vi');
}
```

### 4. Date/Number formatting

Angular pipes locale-aware:
```html
{{ price | currency: 'VND' }}
{{ today | date: 'mediumDate' }}
{{ count | number }}
```

Configure locale globally:
```typescript
import { LOCALE_ID } from '@angular/core';
import { registerLocaleData } from '@angular/common';
import localeVi from '@angular/common/locales/vi';

registerLocaleData(localeVi, 'vi-VN');
providers: [{ provide: LOCALE_ID, useValue: 'vi-VN' }]
```

---

## 📚 Phần 2: Accessibility (75 min)

### 5. Why a11y matters

- ~15% global population có disability
- Legal: WCAG AA required ở nhiều nước
- SEO: tốt cho a11y = tốt cho crawlers
- Better UX cho mọi người (keyboard nav, mobile, low-vision)

### 6. Semantic HTML first

```html
<!-- ✅ Good -->
<button (click)="save()">Save</button>
<a routerLink="/home">Home</a>
<nav><ul><li>...</li></ul></nav>
<main>
  <h1>Page title</h1>
  <article>...</article>
</main>

<!-- ❌ Bad -->
<div (click)="save()" class="btn">Save</div>  <!-- Not focusable, no enter key -->
<span (click)="goHome()">Home</span>
<div class="nav">...</div>
```

Rule: nếu hành vi giống button/link, **dùng** `<button>` / `<a>`.

### 7. Headings hierarchy

1 `<h1>` per page. Nested levels logical:
```html
<h1>Page Title</h1>
  <h2>Section 1</h2>
    <h3>Subsection</h3>
  <h2>Section 2</h2>
```

Skip levels = problem cho screen readers.

### 8. ARIA (use sparingly)

> First rule of ARIA: don't use ARIA. Use semantic HTML.

Khi cần:
```html
<!-- Custom widget -->
<div role="tablist">
  <button role="tab" [attr.aria-selected]="active() === 1" (click)="active.set(1)">Tab 1</button>
  <button role="tab" [attr.aria-selected]="active() === 2" (click)="active.set(2)">Tab 2</button>
</div>
<div role="tabpanel" [attr.aria-hidden]="active() !== 1">Content 1</div>

<!-- Loading announcement -->
<div role="status" aria-live="polite">{{ status() }}</div>

<!-- Icon button -->
<button aria-label="Close dialog" (click)="close()"><x-icon/></button>

<!-- Modal -->
<div role="dialog" aria-modal="true" aria-labelledby="title">
  <h2 id="title">Confirm action</h2>
  ...
</div>
```

### 9. Focus management

```typescript
import { ElementRef, ViewChild, AfterViewInit } from '@angular/core';

@Component({...})
export class Modal implements AfterViewInit {
  @ViewChild('firstInput') firstInput!: ElementRef<HTMLInputElement>;

  ngAfterViewInit() {
    this.firstInput.nativeElement.focus();
  }
}
```

Trap focus trong modal: dùng `@angular/cdk/a11y` `FocusTrap` + `cdkTrapFocus` directive.

### 10. Keyboard navigation

Test mọi feature bằng keyboard only:
- Tab / Shift+Tab → traverse
- Enter / Space → activate buttons
- Arrow keys → navigate within widgets (tabs, menus)
- Escape → close dialogs

```typescript
@HostListener('keydown.escape')
onEscape() { this.close(); }
```

### 11. Form accessibility

```html
<!-- ✅ Label associated -->
<label for="email">Email</label>
<input id="email" type="email" [attr.aria-invalid]="emailInvalid()" aria-describedby="email-error">
<span id="email-error" *ngIf="emailInvalid()">Invalid email</span>

<!-- Required -->
<input required aria-required="true">

<!-- Disabled state distinct from invalid -->
<input disabled aria-disabled="true">
```

### 12. Color contrast

WCAG AA: text contrast ratio ≥ 4.5:1 (normal), ≥ 3:1 (large). Tools: Lighthouse, axe DevTools, Chrome DevTools color picker.

Đừng dùng color làm sole indicator (e.g., red = error). Combine với icon/text.

### 13. Testing tools

- **axe DevTools** (Chrome/Firefox extension) → instant audit
- **Lighthouse** A11y category
- **NVDA** (Windows) / **VoiceOver** (Mac) screen readers
- **Playwright + axe**:
  ```typescript
  import { test, expect } from '@playwright/test';
  import AxeBuilder from '@axe-core/playwright';

  test('home is accessible', async ({ page }) => {
    await page.goto('/');
    const results = await new AxeBuilder({ page }).analyze();
    expect(results.violations).toEqual([]);
  });
  ```

---

## 🧪 Code-along (75 min)

### Demo 1 — Setup Transloco

```bash
ng add @jsverse/transloco
```

Translate 5 keys, switch language, verify update reactive.

### Demo 2 — A11y audit + fix

Pick existing component (form). Run axe → list violations. Fix:
- Missing labels
- Color contrast
- Heading levels
- Button vs div

### Demo 3 — Modal với focus trap + escape

```typescript
import { A11yModule } from '@angular/cdk/a11y';

@Component({
  imports: [A11yModule],
  template: `
    @if (isOpen()) {
      <div class="overlay" (click)="close()">
        <div class="modal" cdkTrapFocus cdkTrapFocusAutoCapture
             role="dialog" aria-modal="true"
             (click)="$event.stopPropagation()"
             (keydown.escape)="close()">
          <h2>Confirm</h2>
          <button (click)="confirm()">OK</button>
          <button (click)="close()">Cancel</button>
        </div>
      </div>
    }
  `
})
```

---

## 🟢 Bài tập cơ bản (45 min)

### Ex 1: i18n basic
- Mark 10 strings với `i18n`
- Extract + translate sang Vietnamese
- Build with --localize

### Ex 2: A11y semantic
- Tìm 5 chỗ dùng `<div (click)>` → convert sang `<button>` hoặc `<a>`

### Ex 3: Form labels
- Audit 1 form → mọi input có `<label for>` + `aria-describedby` cho errors

---

## 🟡 Bài tập trung bình (75 min)

### Ex 4: Multi-language switch
- Setup Transloco
- Header có language switcher (3 langs)
- 1 page với ≥ 20 translation keys
- Date/number formatted theo locale

### Ex 5: A11y full audit + fix
- Pick page complex (dashboard với chart + table + form)
- Lighthouse a11y trước (bao nhiêu điểm?)
- Fix all critical/serious issues
- Lighthouse sau (target ≥ 95)

---

## 🔴 Bài tập nâng cao (90 min)

### Ex 6: Custom accessible widget
- Build dropdown từ scratch (no Material)
- Đầy đủ keyboard support: Arrow, Enter, Esc, Home, End, type-ahead
- Screen reader announces selection
- Focus management proper
- Test với Playwright + axe

---

## 🤖 AI Pair Programming (30 min)

**Prompt**:
> "Audit a11y component này (paste). Output:
> 1. WCAG AA violations
> 2. Severity (critical / serious / moderate)
> 3. Fix với code snippet
> 4. Test cases (Playwright + axe)"

---

## ✅ Self-check

- [ ] Setup i18n (built-in or Transloco) hoạt động 2 langs
- [ ] Date/Number/Currency formatted by locale
- [ ] Lighthouse a11y ≥ 90
- [ ] Test page bằng keyboard only (no mouse) — tất cả features accessible
- [ ] Modal với focus trap + Escape
- [ ] No "div as button" trong codebase

---

## 📎 References

- Angular i18n: https://angular.dev/guide/i18n
- Transloco: https://jsverse.github.io/transloco/
- WCAG quick ref: https://www.w3.org/WAI/WCAG21/quickref/
- A11y cheatsheet: https://moritzgiessmann.de/accessibility-cheatsheet/
- "Inclusive Components" - Heydon Pickering

---

## 📝 Daily journal

1. A11y issue surprising nhất bạn tìm ra?
2. i18n strategy nào chọn cho project hiện tại — và tại sao?
