# Frontend Program

## Table of Contents

- [Frontend Stack Overview](#frontend-stack-overview)
- [Day 1: Vue 3 Core](#day-1-vue-3-core)
- [Day 2: Nuxt 3 + Shadcn-Vue](#day-2-nuxt-3--shadcn-vue)
- [Day 3: Forms, Performance & Security](#day-3-forms-performance--security)
- [Day 4: Advanced Exercises](#day-4-advanced-exercises)
- [Basic Frontend Patterns](#basic-frontend-patterns)
- [Security](#security)
- [Developer Tools](#developer-tools)

---

## Frontend Stack Overview

### Core Technologies

| Layer | Technology | Purpose |
|-------|------------|---------|
| **UI Framework** | Vue 3 | Composition API, reactivity |
| **Meta-Framework** | Nuxt 4 | SSR, routing, auto-imports |
| **Styling** | Tailwind CSS v4 | Utility-first, AI-friendly |
| **UI Component Library** | Shadcn Vue | Component installation, theming, customization |
| **State Management** | Pinia | Lightweight, type-safe stores |

---
### 📖 Learning Resources

| # | Resource | What You'll Learn |
|---|----------|-------------------|
| 1 | <a href="https://vuejs.org/tutorial/" target="_blank">Vue Tutorial</a> | Interactive intro (~1h), use **Composition API** mode |
| 2 | <a href="https://vuejs.org/guide/quick-start.html" target="_blank">Vue Guide</a> | Learn basic concepts |
| 3 | <a href="https://router.vuejs.org/" target="_blank">Vue Router</a> | Navigation, route guards, dynamic routes |
| 4 | <a href="https://pinia.vuejs.org/" target="_blank">Pinia Docs</a> | State management with stores, actions, getters |


## Day 1: Vue 3 Core

This section covers the foundation of modern Vue development. This is the most critical day - everything else builds on these concepts.

### Learning Objectives

By the end of this section, you will be able to:

1. ✅ Build components with Vue 3 Composition API
2. ✅ Understand `ref`, `reactive`, `computed`, and `watch`
3. ✅ Define props, emits, and use slots
4. ✅ Manage state with Pinia stores
5. ✅ Configure Vue Router with navigation guards

---

### Warmup: Getting Started

Before diving into code, let's scaffold a Vue project and explore its structure.

##### **Step 1:** Scaffold a Vue Project

```bash
# Create new Vue project with Vite
pnpm create vue@latest my-vue-app

# Navigate and start
cd my-vue-app
pnpm install
pnpm dev
```

> 📖 See also: <a href="https://vuejs.org/guide/quick-start.html" target="_blank">Vue Quick Start Guide</a>

##### **Step 2:** Reflect & Explore

- **Questions**:

  - 1. What did you just do? What is "scaffolding" a project?
  - 2. Open the `src/` folder - what files do you see? What might each one do?
  - 3. Does this structure seem familiar to any projects you've seen before?

---

### Core Concepts

This section contains the **essential Vue 3 knowledge** for quick adaptation. Focus on understanding these concepts first before building complex features.

---

#### 1. Composition API

> 📖 <a href="https://vuejs.org/guide/extras/composition-api-faq" target="_blank">Why Composition API?</a> · <a href="https://vuejs.org/guide/essentials/reactivity-fundamentals.html" target="_blank">Reactivity</a>

**What**: A way to organize component logic by feature/concern, not by option type.

**Why**: Cleaner code, better TypeScript support, reusable logic (composables).

| Concept | What It Does | Example |
|---------|--------------|---------|
| `ref()` | Reactive primitive value | `const count = ref(0)` |
| `reactive()` | Reactive object | `const user = reactive({ name: '' })` |
| `computed()` | Cached derived value | `computed(() => count.value * 2)` |
| `watch()` | React to changes | `watch(count, (val) => console.log(val))` |

**Keywords**: `ref()` · `.value` · `reactive()` · `computed()` · `watch()` · `<script setup>`

** Verify**: Why do you need `.value` in script but not in template?

---

#### 2. Component Patterns

> 📖 <a href="https://vuejs.org/guide/components/props.html" target="_blank">Props</a> · <a href="https://vuejs.org/guide/components/events.html" target="_blank">Events</a> · <a href="https://vuejs.org/guide/components/slots.html" target="_blank">Slots</a>

**What**: How components communicate with each other.

| Pattern | Direction | Use Case |
|---------|-----------|----------|
| `props` | Parent → Child | Pass data down |
| `emit` | Child → Parent | Send events up |
| `slots` | Parent → Child | Pass template content |
| `provide/inject` | Ancestor → Descendant | Skip prop drilling |

**Keywords**: `defineProps()` · `defineEmits()` · `slot` · `provide()` · `inject()`

** Verify**: Why should you never mutate props directly?

---

#### 3. Lifecycle Hooks

> 📖 <a href="https://vuejs.org/guide/essentials/lifecycle.html" target="_blank">Lifecycle Diagram</a>

**What**: Functions that run at specific moments in a component's life.

| Hook | When It Runs | Common Use |
|------|--------------|------------|
| `onMounted()` | After DOM is ready | Fetch data, init libraries |
| `onUnmounted()` | Before component is destroyed | Cleanup (intervals, listeners) |
| `onUpdated()` | After reactive data changes | DOM-dependent logic |

**Keywords**: `onMounted()` · `onUnmounted()` · `onBeforeMount()` · `onUpdated()`

** Verify**: Why fetch data in `onMounted()` instead of `<script setup>` directly?

---

#### 4. Composables

> 📖 <a href="https://vuejs.org/guide/reusability/composables.html" target="_blank">Composables Guide</a>

**What**: Functions that encapsulate and reuse stateful logic.

**Why**: Extract logic from components, share between components, easier testing.

```typescript
// composables/useCounter.ts
export function useCounter(initial = 0) {
  const count = ref(initial)
  const increment = () => count.value++
  return { count, increment }
}
```

**Keywords**: `use` prefix · `composables/` folder · return reactive refs

** Verify**: What's the naming convention for composables? Why?

---

#### 5. Pinia (State Management)

> 📖 <a href="https://pinia.vuejs.org/getting-started.html" target="_blank">Getting Started</a> · <a href="https://pinia.vuejs.org/core-concepts/" target="_blank">Core Concepts</a>

**What**: Vue's official state management library.

**Why**: Share state between components without prop drilling.

| Concept | What It Does |
|---------|--------------|
| `defineStore()` | Create a store |
| `state` (refs) | Reactive data |
| `getters` (computed) | Derived values |
| `actions` (functions) | Modify state |

**Keywords**: `defineStore()` · `storeToRefs()` · `actions` · `getters`

** Verify**: Why use `storeToRefs()` when destructuring a store?

---

#### 6. Vue Router

> 📖 <a href="https://router.vuejs.org/guide/" target="_blank">Getting Started</a> · <a href="https://router.vuejs.org/guide/advanced/navigation-guards.html" target="_blank">Navigation Guards</a>

**What**: Maps URLs to components (pages).

**Why**: SPA navigation, browser history support, route protection.

| Concept | What It Does |
|---------|--------------|
| `useRoute()` | Read current route (params, query) |
| `useRouter()` | Navigate programmatically |
| `<RouterLink>` | Link component |
| `beforeEach` | Guard (auth check) |

**Keywords**: `useRoute()` · `useRouter()` · `router.push()` · `beforeEach` · `meta`

** Verify**: What's the difference between `useRoute()` and `useRouter()`?

---

### Exercise: Vue 3 Fundamentals

> 📝 **Complete the [Day 1: Todo App](/training/front-end-exercises#day-1-exercise-todo-app) exercise** to verify your Vue 3 knowledge.

---

## Day 2: Nuxt 3 + Shadcn-Vue

Nuxt is a meta-framework built on Vue 3. It adds file-based routing, SSR, auto-imports, and data fetching composables.

### Learning Objectives

By the end of this section, you will be able to:

1. ✅ Create pages with file-based routing
2. ✅ Fetch data with `useFetch()` and `useAsyncData()`
3. ✅ Build layouts and use middleware
4. ✅ Set up Shadcn-Vue components
5. ✅ Build forms and tables with Shadcn

### 📖 Learning Resources

| # | Resource | What You'll Learn |
|---|----------|-------------------|
| 1 | <a href="https://nuxt.com/docs/getting-started/introduction" target="_blank">Nuxt Guide</a> | Project setup, directory structure |
| 2 | <a href="https://nuxt.com/docs/getting-started/data-fetching" target="_blank">Data Fetching</a> | `useFetch`, `useAsyncData`, SSR |
| 3 | <a href="https://nuxt.com/docs/guide/directory-structure/middleware" target="_blank">Middleware</a> | Route protection, auth guards |
| 4 | <a href="https://www.shadcn-vue.com/docs/introduction" target="_blank">Shadcn-Vue</a> | Component installation, theming |

---

### Core Concepts

| Step | Focus | Goal |
|------|-------|------|
| 1️⃣ | Nuxt Basics | File routing, layouts, auto-imports |
| 2️⃣ | Data Fetching | SSR-safe data loading |
| 3️⃣ | Shadcn-Vue | Beautiful, accessible UI components |

---

#### 1. File-Based Routing

> 📖 <a href="https://nuxt.com/docs/guide/directory-structure/pages" target="_blank">Pages Guide</a>

**What**: Files in `pages/` become routes automatically.

| File | URL |
|------|-----|
| `pages/index.vue` | `/` |
| `pages/about.vue` | `/about` |
| `pages/users/[id].vue` | `/users/123` (dynamic) |

**Keywords**: `pages/` · `[id].vue` · `NuxtLink` · `useRoute()`

** Verify**: How do you create a dynamic route like `/users/123`?

---

#### 2. Data Fetching

> 📖 <a href="https://nuxt.com/docs/getting-started/data-fetching" target="_blank">Data Fetching Guide</a>

**What**: SSR-safe composables that fetch data on server and hydrate on client.

| Composable | Use Case |
|------------|----------|
| `useFetch()` | Simple fetching with URL |
| `useAsyncData()` | Complex logic, custom keys |
| `$fetch()` | Manual fetch (no SSR benefits) |

**Keywords**: `useFetch()` · `pending` · `error` · `refresh()` · `useAsyncData()`

** Verify**: Why use `useFetch()` instead of regular `fetch()`?

---

#### 3. Layouts & Middleware

> 📖 <a href="https://nuxt.com/docs/guide/directory-structure/layouts" target="_blank">Layouts</a> · <a href="https://nuxt.com/docs/guide/directory-structure/middleware" target="_blank">Middleware</a>

**What**: Layouts wrap pages; middleware runs before navigation.

| Concept | Purpose |
|---------|---------|
| `layouts/default.vue` | Shared navbar, footer |
| `middleware/auth.ts` | Protect routes |
| `definePageMeta()` | Apply middleware to pages |

**Keywords**: `layouts/` · `<slot />` · `middleware/` · `navigateTo()` · `definePageMeta()`

** Verify**: How do you protect a page so only logged-in users can access it?

---


#### 4. Tailwind CSS v4

> 📖 <a href="https://tailwindcss.com/docs" target="_blank">Tailwind v4</a>

**What**: Utility-first CSS framework, now with CSS-first configuration.

**Why v4**: Faster builds, no JS config needed, native CSS features.

**Keywords**: `@theme` · `oklch()` · CSS variables · `@import "tailwindcss"`

** Verify**: Why is CSS-first config better for AI-assisted development?

#### 5. Shadcn-Vue

> 📖 <a href="https://www.shadcn-vue.com/docs/installation" target="_blank">Installation</a>

**What**: Copy-paste component library built on Radix Vue.

**Why**: Full control over components (unlike npm packages), beautiful defaults.

**Keywords**: `shadcn-vue` · `components/ui/` · `cn()` · Radix Vue

** Verify**: Why does Shadcn copy components instead of installing via npm?

---

### Exercise: Nuxt + Shadcn Dashboard

> 📝 **Complete the [Day 2: Blog with Auth](/training/front-end-exercises#day-2-exercise-blog-with-auth) exercise** to verify your Nuxt knowledge.


## Day 3: Forms, Performance & Security

This day covers form validation, Core Web Vitals optimization, and security patterns for production-ready apps.

> 📖 **Deep Dive**: See [Frontend Foundation](/frontend/01-frontend-foundation#lighthouse-performance-auditing) for comprehensive performance & security patterns with code examples.

### Learning Objectives

By the end of this section, you will be able to:

1. ✅ Build validated forms with Zod + VeeValidate
2. ✅ Measure and optimize Core Web Vitals
3. ✅ Achieve 90+ Lighthouse score
4. ✅ Implement security patterns (XSS, cookies)

### 📖 Learning Resources

| # | Resource | What You'll Learn |
|---|----------|-------------------|
| 1 | <a href="https://zod.dev/" target="_blank">Zod</a> | Schema-based validation |
| 2 | <a href="https://vee-validate.logaretm.com/v4/" target="_blank">VeeValidate</a> | Vue form validation |
| 3 | <a href="https://web.dev/vitals/" target="_blank">Core Web Vitals</a> | LCP, INP, CLS metrics |
| 4 | <a href="https://developer.chrome.com/docs/lighthouse/" target="_blank">Lighthouse</a> | Performance auditing |

---

### Core Concepts

| Step | Focus | Goal |
|------|-------|------|
| 1️⃣ | Form Validation | Client + server validation with Zod |
| 2️⃣ | Performance | 90+ Lighthouse score |
| 3️⃣ | Security | Protect against XSS, secure auth |

---

#### 1. Form Validation (Zod + VeeValidate)

> 📖 <a href="https://zod.dev/" target="_blank">Zod</a> · <a href="https://vee-validate.logaretm.com/v4/" target="_blank">VeeValidate</a>

**What**: Schema-first validation that works on client AND server.

**Why**: Single source of truth for validation rules, type-safe, reusable.

| Concept | What It Does |
|---------|-------------|
| `z.object()` | Define form schema |
| `toTypedSchema()` | Bridge Zod → VeeValidate |
| `useForm()` | Manage form state |
| `handleSubmit()` | Validate before submit |

**Keywords**: `Zod` · `toTypedSchema()` · `useForm()` · `defineField()` · `errors`

** Verify**: Why validate on BOTH client AND server?

---

#### 2. Core Web Vitals

> 📖 <a href="https://web.dev/vitals/" target="_blank">Core Web Vitals</a>

**What**: Google's metrics for user experience that affect SEO ranking.

**Why**: 53% of users abandon sites taking >3 seconds. Performance directly impacts conversion rates.

| Metric | Target | What It Measures |
|--------|--------|------------------|
| **LCP** | ≤2.5s | Largest element load time |
| **INP** | ≤200ms | Interaction responsiveness |
| **CLS** | ≤0.1 | Visual stability |

**Basic Keywords**: `LCP` · `INP` · `CLS` · `Lighthouse` · `lazy loading`

**🔥 Advanced Keywords**: `TTFB` · `FCP` · `TBT` · `RUM (Real User Monitoring)` · `Lighthouse CI`

** Verify**: Why did INP replace FID in 2024?

---

#### 3. Performance Optimization

> 📖 <a href="https://nuxt.com/docs/getting-started/deployment" target="_blank">Nuxt Deployment</a>

**What**: Techniques to achieve 90+ Lighthouse score.

**Basic Techniques**:

| Technique | Impact |
|-----------|--------|
| `NuxtImg` | Optimized images, WebP/AVIF |
| `defineAsyncComponent()` | Lazy load heavy components |
| `nuxi analyze` | Find bundle size issues |

**Additional Techniques**:

| Technique | Impact |
|-----------|--------|
| Font preloading | Prevent FOIT, faster LCP |
| Virtual scrolling | Handle large lists (>100 items) |
| Route prerendering | Instant page loads |

**Basic Keywords**: `NuxtImg` · `defineAsyncComponent()` · `nuxi analyze` · `lazy loading`

**🔥 Advanced Keywords**: `prerender` · `manualChunks` · `viewTransition` · `LightningCSS` · `payloadExtraction`

** Verify**: Why use `NuxtImg` instead of regular `<img>`?

---

#### 4. Security Patterns

> 📖 <a href="https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html" target="_blank">XSS Prevention</a>

**What**: Protect your app from common vulnerabilities.

**Basic Patterns**:

| Pattern | Purpose |
|---------|---------|
| Zod validation | Sanitize all user input |
| `httpOnly` cookies | Prevent XSS token theft |
| Avoid `v-html` | Prevent XSS injection |

**Additional Patterns**:

| Pattern | Purpose |
|---------|---------|
| CSP headers | Restrict script sources |
| CORS config | Control cross-origin requests |
| HTTPS only | Encrypt data in transit |

**Basic Keywords**: `XSS` · `httpOnly` · `secure` · `Zod` · `v-html` danger

**🔥 Advanced Keywords**: `CSP` · `CSRF tokens` · `rate limiting` · `CORS` · `SameSite cookies`

**🔒 Quick Security Checklist**:
- [ ] Validate ALL user input with Zod (client + server)
- [ ] Use `httpOnly` + `secure` cookies for auth tokens
- [ ] Never use `v-html` with user content
- [ ] Configure CSP headers in production

** Verify**: Why validate on BOTH client AND server?

---

#### 5. Error Handling

> 📖 <a href="https://nuxt.com/docs/getting-started/error-handling" target="_blank">Nuxt Error Handling</a>

**What**: Graceful error handling for better UX.

**Why**: Users should never see raw error messages or broken UIs.

| Pattern | Use Case |
|---------|---------|
| `<NuxtErrorBoundary>` | Wrap components, show fallback UI |
| `useFetch` error state | Handle API failures |
| `createError()` | Throw typed errors |
| `error.vue` | Global error page |

**API Error Pattern:**

```typescript
const { data, error, pending } = await useFetch<User[]>('/api/users')

// In template
<template>
  <div v-if="pending">Loading...</div>
  <div v-else-if="error" class="text-red-500">
    {{ error.message || 'Something went wrong' }}
  </div>
  <div v-else>{{ data }}</div>
</template>
```

**Keywords**: `NuxtErrorBoundary` · `createError()` · `error.vue` · fallback UI

** Verify**: Why should you never expose raw error messages to users?

---

### Exercise: Lighthouse Optimization

> 📝 **Complete the [Day 3: Dashboard + Forms](/training/front-end-exercises#day-3-exercise-dashboard--validated-form) exercise** to verify your form and performance skills.

## Day 4: Advanced Exercises

Self-paced projects to consolidate Days 1-3 learning. Pick 1-2 exercises based on interest.

### Learning Objectives

By the end of this section, you will be able to:

1. ✅ Apply all Vue 3 + Nuxt concepts in real projects
2. ✅ Use VueUse composables for common patterns
3. ✅ Build complete features end-to-end

### 📖 Learning Resources

| # | Resource | What You'll Learn |
|---|----------|-------------------|
| 1 | <a href="https://vueuse.org/" target="_blank">VueUse</a> | Ready-made composables |
| 2 | <a href="https://pinia.vuejs.org/" target="_blank">Pinia Docs</a> | Advanced state patterns |
| 3 | <a href="https://vitest.dev/" target="_blank">Vitest</a> | Unit testing Vue components |

---

### Exercise Options (Pick 1-2)

| Exercise | Time | Skills Practiced |
|----------|------|------------------|
| **4A: User Profile** | 2h | Fetch data, Shadcn cards, form edit |
| **4B: Cart System** | 2.5h | Pinia store, computed totals |
| **4C: Search + Filters** | 2h | Debounce, URL params, composables |
| **4D: Dark Mode** | 1.5h | Theme store, localStorage |
| **4E: Infinite Scroll** | 2h | Pagination, loading states |

**Keywords**: `VueUse` · `useDebounceFn` · `useInfiniteScroll` · `Vitest`

---

## Basic Frontend Patterns

> 📖 **Official Docs**: <a href="https://vitejs.dev/guide/" target="_blank">Vite</a> · <a href="https://www.typescriptlang.org/docs/" target="_blank">TypeScript</a>

### Why Bundlers?

| Problem | Solution | Tool |
|---------|----------|------|
| Too many HTTP requests | Bundle files | Vite |
| Large file sizes | Minification | esbuild |
| Browser compatibility | Transpile | TypeScript |
| Dev experience | HMR | Vite |

### Keywords by Priority

| Priority | Keywords |
|----------|----------|
| 🔴 | `Vite` · `ES Modules` · `TypeScript` · `HMR` |
| 🟡 | `tree-shaking` · `minification` · `source maps` |
| 🟢 | `Rolldown` · `esbuild` · `SWC` |

###  Verification Questions

1. **Why** bundlers in modern frontend?
2. **Why** tree-shaking matters?
3. **Why** TypeScript over JavaScript?
4. **Why** Vite uses ES modules in dev?
5. **Why** HMR is essential?

**What You Should Know:**

| Concept | Why It Matters |
|---------|----------------|
| Build output | Understand `.output/` folder structure |
| Environment variables | `NUXT_PUBLIC_*` for client-side |
| Build modes | Dev vs Production differences |
| Bundle analysis | `npx nuxi analyze` for optimization |

**Nuxt Config (Minimal):**

```typescript
// nuxt.config.ts - That's it!
export default defineNuxtConfig({
  modules: ['@pinia/nuxt'],
  css: ['~/assets/css/main.css'],
  devtools: { enabled: true }
})
```
### Performance

| Question | Key Points |
|----------|------------|
| What are Core Web Vitals? | LCP (≤2.5s), INP (≤200ms), CLS (≤0.1) |
| How to optimize LCP? | Preload critical assets, optimize images, SSR |
| Why lazy load components? | Reduce initial bundle, faster first paint |
| What is tree-shaking? | Remove unused code from bundle |

### Security

| Question | Key Points |
|----------|------------|
| How to prevent XSS in Vue? | Avoid `v-html`, sanitize user input, use Zod validation |
| Why httpOnly cookies? | JavaScript can't access them, prevents XSS token theft |
| Client vs server validation? | Both needed—client for UX, server for security |

---

## Security

### Keywords

| Priority | Keywords |
|----------|----------|
| 🔴 Must Know | `Zod schema` · `input validation` · `XSS` · `HTTPS` |
| 🟡 Should Know | `CSP` · `sanitize` · `httpOnly cookies` · `CORS` |
| 🟢 Good to Know | `CSRF tokens` · `rate limiting` |

### Security Checklist

**🔐 Input Validation**
- [ ] Use Zod schemas for ALL user input
- [ ] Validate on BOTH client AND server
- [ ] Never trust client-side data

**🛡️ Output Security**
- [ ] Avoid `v-html` (XSS risk)
- [ ] Escape user content before rendering
- [ ] Sanitize HTML if `v-html` is required

**🔑 Authentication**
- [ ] Use `httpOnly` cookies for tokens
- [ ] Set `secure` flag for HTTPS
- [ ] Implement token expiry

### Form Validation with Zod

```typescript
import { toTypedSchema } from '@vee-validate/zod'
import { z } from 'zod'

const formSchema = toTypedSchema(z.object({
  email: z.string().email('Invalid email'),
  password: z.string()
    .min(8, 'Min 8 characters')
    .regex(/[A-Z]/, 'Needs uppercase')
    .regex(/[0-9]/, 'Needs number')
}))
```

### Why Questions

1. Why validate on BOTH client AND server?
2. Why is `v-html` dangerous?
3. Why `httpOnly` cookies for tokens?



---

## 🛠️ Developer Tools

Essential tools to boost your productivity. Install these before starting Day 1 to ensure a smooth development experience.

### Extensions & Tools

| Extension | Purpose | Type |
|-----------|---------|------|
| <a href="https://insomnia.rest/" target="_blank">Insomnia</a> | API testing, GraphQL support | App |
| <a href="https://yaak.app/" target="_blank">Yaak</a> | Lightweight HTTP client | App |
| <a href="https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint" target="_blank">ESLint</a> | Code linting, error detection | VSC |
| <a href="https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode" target="_blank">Prettier</a> | Code formatting, consistent style | VSC |
| <a href="https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarlint-vscode" target="_blank">SonarLint</a> | Real-time code quality & security | VSC |
| <a href="https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens" target="_blank">Error Lens</a> | Inline error highlighting | VSC |
| <a href="https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens" target="_blank">GitLens</a> | Git blame, history, code lens | VSC |
| <a href="https://marketplace.visualstudio.com/items?itemName=Codeium.codeium" target="_blank">Codeium</a> | AI code completion | VSC |
| <a href="https://marketplace.visualstudio.com/items?itemName=nicekiwi.console-ninja" target="_blank">Console Ninja</a> | Inline console output | VSC |
| <a href="https://marketplace.visualstudio.com/items?itemName=wix.vscode-import-cost" target="_blank">Import Cost</a> | Show import sizes | VSC |
| <a href="https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd" target="_blank">Vue DevTools</a> | Component inspection, state debugging | Chrome |
| <a href="https://chromewebstore.google.com/detail/pesticide-without-hover-b/ibaidbcedfbojihflojeekadmebnlbpb" target="_blank">Pesticide (without hover bar)</a> | Visualize CSS layout boxes | Chrome |
| <a href="https://chromewebstore.google.com/detail/core-web-vitals-test/aaldphpndekiaclbcmfgbghngcmeeeaf" target="_blank">Core Web Vitals Test</a> | Real-time Core Web Vitals metrics | Chrome |
| <a href="https://chromewebstore.google.com/detail/mobile-simulator/ckejmhbmlajgoklhgbapkiccekfoccmk" target="_blank">Mobile Simulator</a> | Test responsive design on devices | Chrome |
| <a href="https://chromewebstore.google.com/detail/chroma/gefgglgjdlddcpcapigheknbacbmmggp" target="_blank">Chroma</a> | Eyedropper & color picker | Chrome |
| <a href="https://chromewebstore.google.com/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh" target="_blank">JSON Viewer</a> | Format JSON responses | Chrome |
| <a href="https://daily.dev/" target="_blank">daily.dev</a> | Personalized dev news feed | Chrome |
---