# Phase 12 — Advanced Frontend (Days 131–145)

> **Senior path** | 15 days | Prerequisite: Phase 11

---

## 🎯 Outcome cuối phase

Mentee có thể:
- Architect **micro-frontends** với Module Federation.
- Build **WCAG 2.2 AA-compliant** UI (real accessibility, không lip service).
- Implement **i18n** đầy đủ (RTL, locale formatting).
- Add **real-time collab** với CRDTs (Yjs).
- Build **PWA** offline-capable + push notifications.
- Use **WebAssembly** strategically (compute-heavy clients).
- Integrate **WebRTC** for video/audio.
- Lead **frontend architecture** decisions cho team.

---

## 📅 Day-by-day Outline

### Tuần 1: Architecture + Quality (Days 131–137)

**Day 131 — Micro-Frontends + Module Federation**
- Why MFE (and when NOT — most cases)
- Webpack 5 Module Federation
- Native Federation (Angular)
- Single-SPA approach
- Shared dependencies + version conflicts
- Routing strategies (host-based, sub-app)
- Deployment independence
- 🧪 EX: Split TaskFlow into shell + 2 micro-frontends

**Day 132 — Accessibility (WCAG 2.2 AA)**
- WCAG levels: A, AA, AAA — what to target
- Semantic HTML first (use `<button>` not `<div onclick>`)
- ARIA: when to use, when NOT (first rule of ARIA)
- Keyboard navigation (focus management, traps)
- Screen reader testing (VoiceOver, NVDA, JAWS)
- Color contrast tools
- Forms accessibility (label, error association)
- Live regions
- 🧪 EX: Audit + fix TaskFlow to WCAG 2.2 AA (axe + manual)

**Day 133 — Internationalization (i18n)**
- Beyond translation: RTL (Arabic, Hebrew), date/number/currency formats, plurals
- Angular i18n (built-in vs Transloco / ngx-translate)
- Locale fallback chains
- Dynamic locale switching
- Translation workflow (Crowdin, Lokalise, Weblate)
- Locale-aware components (Material I18n)
- 🧪 EX: Add 3 languages (EN, VI, AR/RTL) to TaskFlow

**Day 134 — Design Systems**
- Design tokens (colors, spacing, typography as data)
- Style Dictionary, Tokens Studio
- Component library architecture (atomic design)
- Storybook with stories + tests + a11y addon
- Visual regression (Chromatic, Loki, Percy)
- Versioning + breaking change policy
- Cross-framework (Web Components for portability)
- 🧪 EX: Build TaskFlow design system + Storybook

**Day 135 — Animation Engineering**
- CSS animations vs Web Animations API vs JS libs
- GPU acceleration (transform, opacity only — avoid layout)
- 60 FPS budget (16ms per frame)
- Reduced motion preferences (`@media (prefers-reduced-motion)`)
- Spring physics (Framer Motion concepts)
- View Transitions API (modern approach)
- 🧪 EX: Add purposeful animation to 3 TaskFlow interactions

**Day 136 — Real-time Communication: WebSockets + SSE**
- WebSocket lifecycle + reconnection patterns
- Server-Sent Events (one-way, simpler)
- WebSocket vs SSE vs polling decision
- Heartbeats + zombie connections
- Backpressure + buffering
- Scaling WebSocket servers (sticky sessions OR Redis pub-sub)
- 🧪 EX: Build robust WebSocket client with auto-reconnect

**Day 137 — Real-time Collaboration with CRDTs**
- The collab problem: concurrent edits, conflict resolution
- Operational Transformation (OT) — Google Docs approach (complex)
- CRDTs — modern simpler approach
- Yjs library (production-grade)
- Awareness (cursors, selections, presence)
- Persistence (IndexedDB) + sync (server)
- Conflict-free everything
- 🧪 EX: Add real-time collab to TaskFlow task descriptions with Yjs

### Tuần 2: PWA + WebAssembly + Capstone (Days 138–145)

**Day 138 — WebRTC Basics**
- Peer-to-peer video/audio architecture
- ICE, STUN, TURN servers
- Signaling (you build it — usually WebSocket)
- Data channels (P2P data transfer)
- MediaStream API
- Limitations (NAT, mobile)
- 🧪 EX: Add 1-on-1 video call to TaskFlow

**Day 139 — PWA Advanced**
- Service Worker beyond caching: background sync, push
- Push notifications (VAPID, subscription)
- Background sync (queue offline actions)
- App install banners
- Manifest deep dive (shortcuts, share_target)
- Trusted Web Activity (PWA → Android Play Store)
- 🧪 EX: Make TaskFlow installable PWA with offline + push

**Day 140 — WebAssembly Basics**
- What WASM is (and isn't)
- When useful: compute-heavy (image, crypto, parsing, simulation)
- Compile target: Rust, AssemblyScript, C/C++
- WASI for non-browser
- Interop with JS (memory, types)
- Use cases: Figma, Photoshop Web, Google Earth
- Bundle size implications
- 🧪 EX: Compile a Rust function to WASM, call from Angular

**Day 141 — Mobile via Web (Capacitor)**
- Capacitor (Ionic's successor) — write web, deploy iOS/Android
- Native plugins (camera, biometric, file system)
- Build pipeline (CI for app stores)
- Limitations vs native
- React Native / Flutter brief comparison
- 🧪 EX: Build TaskFlow mobile app shell with Capacitor

**Day 142 — Native Mobile Awareness**
- React Native architecture (Hermes, JSI, Fabric, TurboModules)
- Flutter architecture (Skia, Dart, widgets)
- When to choose which (vs Capacitor vs native)
- Senior FE engineer should be able to discuss intelligently
- 🧪 EX: Build same simple screen in 3 frameworks, compare DX

**Day 143 — 3D + Canvas (Three.js intro)**
- When 3D in product (data viz, configurator, gaming)
- Three.js basics: scene, camera, lights, mesh
- Performance (instances, LOD, geometry merging)
- Canvas 2D + WebGL fundamentals
- 🧪 EX: Build 3D task board visualization

**Day 144 — Browser Extensions**
- Manifest V3
- Content scripts vs background workers
- Permissions model
- Chrome / Firefox / Safari differences
- Distribution
- 🧪 EX: Build TaskFlow Chrome extension (quick task add)

**Day 145 — Capstone: Real-time Collab Feature for TaskFlow**

Build full feature end-to-end:

**Feature**: "Live task description editing"
- Multiple users edit task description simultaneously
- See others' cursors + selections (awareness)
- Offline edits queue + sync on reconnect
- Mobile-friendly (touch, soft keyboard)
- Accessible (screen reader announces changes)
- i18n-ready (RTL works)
- < 100ms perceived latency
- Tested with 2+ concurrent users

**Tech**:
- Yjs for CRDT
- WebSocket transport
- IndexedDB persistence
- Storybook stories
- Playwright tests with multi-context (simulate 2 users)
- Lighthouse 90+ all categories
- WCAG 2.2 AA

**Deliverable**:
- Working feature in TaskFlow
- Architecture doc (5 pages)
- Demo video (3 min) with 2 users editing live
- Performance + a11y test results

---

## 🛠️ Tools & Resources

📘 **Books**:
- *Inclusive Components* — Heydon Pickering (free online)
- *Web Accessibility, 2nd Ed.* — Laura Kalbag
- *High Performance Browser Networking* — Ilya Grigorik (free)
- *CSS in Depth, 2nd Ed.* — Keith Grant

🛠️ **Tools**:
- axe DevTools (a11y)
- Lighthouse, WebPageTest
- Storybook + addons
- Yjs + y-websocket
- Workbox (PWA)
- Module Federation

🌐 **Sites**:
- [web.dev](https://web.dev/) — Google's web hub
- [a11yproject.com](https://www.a11yproject.com/)
- [smashingmagazine.com](https://www.smashingmagazine.com/)

---

## 🎯 Phase 12 Self-Assessment

- [ ] Architect MFE setup with Module Federation
- [ ] Pass WCAG 2.2 AA on a real app
- [ ] Build i18n with RTL support
- [ ] Implement real-time collab with CRDTs
- [ ] Build installable PWA with push notifications
- [ ] Compile + integrate WASM module
- [ ] Lead frontend architecture decisions

---

## ➡️ Next: Phase 13 — Data Engineering (Days 146–160)
