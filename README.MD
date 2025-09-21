# 1-Oylik Monster-Level Roadmap: JavaScript + React

> Maqsad: 1 oy ichida **frontend (JS + React)** bo'yicha intervyuga to'liq tayyor bo'lish — nafaqat oson savollarga javob bera olasiz, balki interviewerni hayratda qoldiradigan darajada chuqur va amaliy bilimga ega bo'lasiz. Har bir tushuncha ortidan darhol amaliy mashq/mini-project berilgan

## Umumiy tuzilma va kundalik ritm

- **Kunlik vaqt taqsimoti (tavsiya)**: 09:00–11:30 — nazariya + kod misollari; 12:30–16:00 — amaliy mashqlar / mini-task; 18:00–20:00 — review, kata-quiz/algoritm yoki mock-interview.
- **Har kuni**: 30 daqiqa kodni refaktor qilish va 15 daqiqa README / doc yozish odatini shakllantiring.
- **Qoida**: Har bir yangi mavzu uchun _3_ narsani bajaring: (1) tushuncha o'qing, (2) kod misolini yozing, (3) 20–60 daqiqalik amaliy mashq.

---

## 1-hafta — JavaScript: Chuqqur (Core + internals)

### Kun 1: JS fundamentals review (1) — Scope, hoisting, var/let/const

- Nazariya: scope chain, lexical vs dynamic scope, temporal dead zone.
- Amaliy: 10 snippet yozib `var/let/const` xatti-harakatini taxmin qiling va chiqishini tushuntiring.
- Mini-task: `scope-tester` — kichik console app: funksiya ichida closure orqali counter yarating.

### Kun 2: This, call/apply/bind, execution context

- Nazariya: calling context qachon `this` null/undefined, strict mode, arrow functions va `this`.
- Amaliy: 6 misol bilan `bind` va arrow-function o'rtasidagi farqni amalda ko'rsating.
- Mini-task: `this-playground` — class methodni event handlerga uzatganda `this` ni to'g'ri bog'lang.

### Kun 3: Closures, currying, partial application, module pattern

- Nazariya & nazorat: memory retention, garbage collection, memory leak misollari.
- Amaliy: closure bilan bir nechta factory funksiyalar yozing (counter, memoizer).
- Mini-task: `memoize` funksiyasini yozing va ishlash vaqtini solishtiring.

### Kun 4: Prototypes, prototype chain, classes, inheritance

- Nazariya: prototypal inheritance vs class sugar; `Object.create`, `__proto__`, `prototype`.
- Amaliy: prototype-based `Person` va `Employee` yozing; method sharing va memory footprint ni tushuntiring.
- Mini-task: `micro-oo` — mixin bilan qo'shimcha xususiyat berish.

### Kun 5: Event loop, microtasks vs macrotasks, promise internals

- Nazariya: call stack, task queue, microtask queue, rendering pipeline, requestAnimationFrame.
- Amaliy: qator Promise/async misollarini chizing va `console.log` ketma-ketligini taxmin qiling.
- Mini-task: `tick-tock` — setTimeout(0) vs Promise.resolve().then(...) misollarini yozing.

### Kun 6: Asynchronous JS — callbacks, promises, async/await, error handling

- Nazariya: error propagation, Promise.allSettled, cancellation patterns (AbortController).
- Amaliy: API fetch wrapper yozing with timeout + retry logic (exponential backoff).
- Mini-task: `fetch-with-timeout` — real API o'rniga mock promise bilan test qiling.

### Kun 7: DOM, events, reflow/repaint, performance

- Nazariya: event delegation, passive listeners, DOM diffing (React-ga kirishtayoqroq).
- Amaliy: kichik interactive widget: `todo` (vanilla JS) with delegation and minimal reflows.
- Mini-task: performance audit checklist yozing (Lighthouse asosiy points).

---

## 2-hafta — React Fundamentals & Patterns

### Kun 8: React basics — JSX, components, props, state

- Nazariya: virtual DOM nimani anglatadi; key prop vazifasi.
- Amaliy: functional component + class component yozib ularning farqini amalda ko'rsating.
- Mini-task: `Mini-Widget` — simple counter with props controlling initial value.

### Kun 9: Hooks — useState, useEffect (chuqur), Rules of hooks

- Nazariya: deps array, cleanup, stale closures, common pitfalls (infinite loop).
- Amaliy: useEffect misollar — subscription, debounce inside effect, async effect pattern.
- Mini-task: `effect-play` — app: search input with debounce implemented via useEffect.

### Kun 10: More hooks — useRef, useMemo, useCallback, useLayoutEffect

- Nazariya: when to use memo vs callback, ref for DOM vs ref for mutable value, layout vs effect.
- Amaliy: optimize list rendering with useMemo/useCallback and measure improvement.
- Mini-task: `perf-list` — 1000-item list with memoization and explain re-render traces.

### Kun 11: Component composition, children, render props, HOCs

- Nazariya: composition over inheritance, presentational vs container components.
- Amaliy: small library: `WithLoading` HOC and render-prop component vs hooks-based approach.
- Mini-task: convert HOC to hook.

### Kun 12: Forms — controlled vs uncontrolled, validation patterns

- Nazariya: formik vs react-hook-form tradeoffs; performance with many inputs.
- Amaliy: multi-step form with validation + accessibility.
- Mini-task: `multi-form` — save draft to localStorage and restore.

### Kun 13: Routing + code-splitting

- Nazariya: react-router basics, dynamic imports, React.lazy + Suspense.
- Amaliy: route-based code-splitting with fallback loader.
- Mini-task: `spa-router` — 3-route app with lazy loaded pages.

### Kun 14: State management options overview (Context, Redux Toolkit, Zustand)

- Nazariya: when not to use global state; normalized state.
- Amaliy: build small global counter with Context and then refactor to Redux Toolkit slice.
- Mini-task: `state-compare` — implement same feature with Context, Redux Toolkit, and Zustand; record pros/cons.

---

## 3-hafta — Advanced React + Ecosystem

### Kun 15: Performance — reconciliation, keys, avoiding re-renders

- Nazariya: React fiber basics, profiling, memoization anti-patterns.
- Amaliy: use React Profiler to identify bottleneck and fix it.
- Mini-task: `perf-fix` — profile an app and implement fixes (memo, splitting, virtualization).

### Kun 16: Testing — Jest + React Testing Library, E2E intro (Cypress)

- Nazariya: unit vs integration vs E2E; testing implementation details not UI snapshots only.
- Amaliy: write tests for component behavior and async flows.
- Mini-task: `test-suite` — 80% coverage goal for a small component (form + submit flow).

### Kun 17: TypeScript with React — types, generics, utility types

- Nazariya: typing props, hooks, forwardRef, discriminated unions, `as` prop patterns.
- Amaliy: convert a JS component to TS, handle generics in a `useFetch<T>` hook.
- Mini-task: `ts-migrate` — migrate a small app and fix type errors.

### Kun 18: Next.js / SSR & SSG basics

- Nazariya: getServerSideProps, getStaticProps, ISR, SSR tradeoffs.
- Amaliy: create small Next.js blog with SSG and ISR.
- Mini-task: `next-blog` — add meta tags, sitemap, and basic SEO checks.

### Kun 19: Advanced patterns — Suspense, Concurrent (overview), PWA basics

- Nazariya: Suspense for data fetching (React 18+), koop vs streaming.
- Amaliy: make a small PWA shell: service worker, offline-first cache strategy.
- Mini-task: `pwa-shell` — add offline indicator and basic caching.

### Kun 20: Styling — Tailwind, CSS Modules, CSS-in-JS, design tokens

- Nazariya: advantages of utility-first vs component styles; critical CSS.
- Amaliy: style an app with Tailwind + responsive utilities.
- Mini-task: `design-token` — create theme tokens and switch dark/light mode.

### Kun 21: Accessibility & Internationalization basics

- Nazariya: semantic HTML, ARIA roles, keyboard navigation, focus management.
- Amaliy: audit a page with axe or manual checks and fix issues.
- Mini-task: `a11y-fix` — convert non-accessible widget to accessible one.

---

## 4-hafta — Interview Mastery, System Design, Final Monster Project

### Kun 22: Algorithms & Data Structures for frontend interviews

- Nazariya: O(n) vs O(n log n), common patterns: two pointers, sliding window, hashmap.
- Amaliy: solve 5 typical frontend algorithm problems (array dedupe, chunking, merge intervals, debounce implementation, LRU cache simple).
- Mini-task: daily 45-min leetcode-like practice (easy → medium). Focus on JS solutions.

### Kun 23: Browser internals, networking, security essentials

- Nazariya: HTTP/2 basics, TLS handshake (overview), CORS, CSP, XSS, CSRF defense patterns.
- Amaliy: implement secure fetch wrapper handling tokens + refresh, set proper headers.
- Mini-task: `secure-api` — mock token refresh flow with AbortController.

### Kun 24: System design for frontend — scalable app architecture

- Nazariya: micro-frontends overview, monorepo layout, bundling strategy (code-splitting), CI/CD essentials.
- Amaliy: design a deployment plan for a medium SPA: stages, feature flags, migration strategy.
- Mini-task: draw architecture diagram and write README explaining decisions.

### Kun 25: Final Monster Project kickoff — specs & milestones

**Project suggestion (impressing interviewer):** Collaborative Kanban app (Trello-like) with:

- Real-time updates (WebSocket or WebRTC), optimistic UI
- Authentication (OAuth + JWT), role-based permissions
- Drag & drop, large lists virtualization
- Offline support (PWA), service worker, sync on reconnect
- Tests (unit + integration), CI, Lighthouse score > 90
- Deployed (Vercel/Netlify + serverless backend or simple Node/Express)

**Milestones (3 days to MVP):**

- Day 1: auth + basic boards + CRUD
- Day 2: real-time sync + optimistic UI + drag/drop
- Day 3: offline support + tests + deploy

### Kun 26–28: Mock interviews, behavioral + system design

- Nazariya: STAR method for behavioral; articulate tradeoffs when designing.
- Amaliy: 3 live mock interviews (pair-program with friend or record yourself) — coding + design + behavioral.
- Mini-task: record answers to 10 common behavioral questions and refine.

### Kun 29: Polish, portfolio, resume, Github profile

- Nazariya: write crisp README, production screenshots, architecture doc, live demo link.
- Amaliy: prepare 3 interview talking points per project: challenge, decision, result + metrics.
- Mini-task: push final project, create PR with changelog, write deployment notes.

### Kun 30: Final review & self-assessment

- Do full timed whiteboard (coding) + system design.
- Run `lighthouse` and fix top 3 issues.
- Prepare 20 flashcards: JS quirks, React hooks rules, performance tips, testing patterns.

---

## Kichik, ammo muhim "micro-topics" (hamma kunlarga spread qilinsin)

- Event loop: microtask vs macrotask (detailed examples).
- Garbage collection va leak manbalari (listeners, closures, large caches).
- Debounce vs throttle; implement both.
- Currying, composition, point-free style.
- Immutable patterns, structural sharing.
- Browser rendering: reflow vs repaint; layout thrashing misollar.
- CSS paint containment va will-change performance hints.
- HTTP caching headers va SW cache strategies.
- Accessibility: focus trap, skip-links, ARIA-l
