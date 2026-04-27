# Mini-Project Week 4: Angular 21 Pomodoro Timer + Task List

**Days**: 27-29 (giữa Phase 3)
**Effort**: ~6 hours
**Skill check**: Angular 21, Signals, components, services

## 🎯 Mục tiêu

Single-page app Pomodoro timer + task list, all client-side (no backend).

## 🌐 Features

1. **Timer**:
   - 25/5/15 min cycles (work/short break/long break)
   - Customizable durations (settings panel)
   - Start/pause/reset
   - Notification (browser API) on cycle complete
   - Sound alert (optional)

2. **Task list**:
   - Add task (name + estimated pomodoros)
   - Mark task as current (only 1 active)
   - Increment completed pomodoros khi cycle done
   - Mark task complete khi reach estimated count
   - Filter: active / done / all

3. **Stats**:
   - Today: total pomodoros, total time
   - This week: chart (bar, by day)
   - Streak: consecutive days với ≥ 1 pomodoro

4. **Persist**:
   - Tasks + stats lưu IndexedDB (Dexie.js)
   - Offline-first (works without network)

## 📦 Tech

- Angular 21 + Signals
- Standalone components, no NgModule
- Functional router
- Tailwind CSS hoặc Angular Material
- Dexie.js cho IndexedDB
- Vitest cho unit tests
- Playwright cho 1-2 critical E2E flows
- ng-mocks for component testing

## 🏗️ Architecture

```
src/app/
├── app.routes.ts                  -- functional router
├── core/
│   ├── timer.service.ts           -- signal-based timer
│   ├── task.service.ts            -- task CRUD + signals
│   ├── stats.service.ts           -- aggregations (computed)
│   └── storage.service.ts         -- Dexie wrapper
├── features/
│   ├── timer/
│   │   ├── timer.component.ts     -- countdown display
│   │   └── timer-controls.component.ts
│   ├── tasks/
│   │   ├── task-list.component.ts
│   │   ├── task-form.component.ts
│   │   └── task-item.component.ts
│   ├── stats/
│   │   └── stats-page.component.ts
│   └── settings/
│       └── settings.component.ts
└── shared/
    ├── icons/
    └── ui/                        -- button, input, card primitives
```

## ✅ Acceptance criteria

- [ ] Timer countdown accurate (drift < 1s after 25 min)
- [ ] Pause + resume works correctly
- [ ] Browser notifications work (cần user permission)
- [ ] Data persists (refresh page → state restored)
- [ ] Settings change reflects immediately (signal updates)
- [ ] Task list reactive: add/remove → UI updates without refresh
- [ ] Stats page chart renders correctly
- [ ] Mobile responsive (test trên thiết bị thật)
- [ ] Lighthouse Performance ≥ 90, Accessibility ≥ 95
- [ ] Bundle size ≤ 200 KB gzipped

## 🧪 Tests

- [ ] Service unit tests (≥ 20)
- [ ] Component tests cho timer + task list
- [ ] E2E: complete 1 pomodoro cycle (use fake timer in Playwright)
- [ ] Coverage ≥ 75%

## 🔴 Stretch

- [ ] Dark mode toggle
- [ ] Keyboard shortcuts (Space = start/pause)
- [ ] Export tasks/stats to JSON
- [ ] PWA installable
- [ ] i18n (English + Vietnamese)
- [ ] Service worker offline support

## 🤖 AI Pair task

- Generate component skeleton từ spec
- AI suggest accessibility improvements
- AI write E2E test cases dựa trên user stories

## 📤 Submission

Deploy to Netlify/Vercel/GitHub Pages. Public URL + repo + README.
