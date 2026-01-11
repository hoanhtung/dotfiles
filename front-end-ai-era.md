# Frontend Program (AI-Era Edition 2026)

> **NEW**: This is the optimized AI-era version of the frontend curriculum.
> Focuses on decision-making, security reasoning, and performance judgment.
> API details delegated to Claude (ask when needed).

## Table of Contents

- [How to Learn in the AI Era](#how-to-learn-in-the-ai-era)
- [Frontend Stack Overview](#frontend-stack-overview)
- [Day 1: Vue 3 Core](#day-1-vue-3-core)
- [Day 2: Nuxt 3 + Shadcn-Vue](#day-2-nuxt-3--shadcn-vue)
- [Day 3: Forms, Performance & Security](#day-3-forms-performance--security)
- [Day 4: Advanced Exercises](#day-4-advanced-exercises)
- [Code Review Workshop](#code-review-workshop)
- [Developer Tools](#developer-tools)

---

## 🧠 How to Learn in the AI Era

**The Paradox**: AI generates code instantly, but understanding takes time.

### Why This Matters
In the old era: Learn syntax → memorize APIs → apply patterns
In the AI era: Understand concepts → ask Claude for syntax → review the answer

**You will NOT memorize API details.** You will learn judgment.

---

### The 3-Phase Learning Cycle (Per Topic)

#### Phase 1: Understand (20 minutes)
```
□ Read the concept explanation below
□ Watch linked resource (first 5 min only)
□ Write 1-2 sentences explaining it to yourself
□ DON'T write code yet
```

#### Phase 2: Generate & Review (30 minutes)
```
□ Ask Claude: "Explain [concept] with a simple example"
□ Read the generated code line-by-line
□ For EACH line, ask: "Why is this here?"
□ If you can't answer, reread the concept
```

#### Phase 3: Hands-On (30+ minutes)
```
□ Ask Claude to generate code WITH A TWIST
  Example: "Add validation to this form"
□ Review Claude's code (don't copy blindly)
□ Make 1-2 intentional mistakes and debug them
□ Write what you learned in a document
```

### ⚠️ Red Flags (You're Learning Wrong!)

- [ ] Copy-pasting Claude code without reading it
- [ ] Moving to next topic before you can explain current topic
- [ ] Ignoring errors—debugging is learning
- [ ] Not asking "why" about generated code

### ✅ Verification Checklist (Before Moving On)

- [ ] Can you explain this concept WITHOUT looking at code?
- [ ] Can you write a simple example from memory?
- [ ] Can you spot bugs in someone else's code?
- [ ] Did you make at least 1 intentional mistake and fix it?

**If NO to any → Review the concept again**

### When to Ask Claude

Instead of searching documentation:

```
✅ DO ASK:
"How do I center a div with Tailwind?"
"Add password validation with Zod"
"Generate a Nuxt page with SSR data fetching"

❌ DON'T ASK:
"Explain what useState is" (Use concept section)
"What's the Composition API?" (Read guide first)
"How does Vue reactivity work?" (Read guide first)
```

---

## 📖 Frontend Stack Overview

### Core Technologies

| Layer | Technology | Purpose |
|-------|------------|---------|
| **UI Framework** | Vue 3 | Composition API, reactivity |
| **Meta-Framework** | Nuxt 4 | SSR, routing, auto-imports |
| **Styling** | Tailwind CSS v4 | Utility-first, AI-friendly |
| **UI Component Library** | Shadcn Vue | Component installation, theming, customization |
| **State Management** | Pinia | Lightweight, type-safe stores |

### 📚 Learning Resources

| Resource | What You'll Learn | When to Use |
|---|----------|-------------|
| <a href="https://vuejs.org/tutorial/" target="_blank">Vue Tutorial</a> | Interactive intro (~1h), Composition API | Start here |
| <a href="https://vuejs.org/guide/quick-start.html" target="_blank">Vue Guide</a> | Deep dive into concepts | Reference |
| <a href="https://router.vuejs.org/" target="_blank">Vue Router Docs</a> | Routing patterns | When building routes |
| <a href="https://pinia.vuejs.org/" target="_blank">Pinia Docs</a> | State management | When centralizing state |

---

## 🎯 Day 1: Vue 3 Core

### Learning Objectives

By the end of this day, you will understand:

1. ✅ Why Vue uses reactivity (not just what `ref()` does)
2. ✅ How to design component APIs (props, emits, slots)
3. ✅ When to extract logic into composables
4. ✅ How Pinia manages shared state
5. ✅ Why navigation guards protect routes

---

### 1. Composition API: Why Reactivity?

> 📖 <a href="https://vuejs.org/guide/essentials/reactivity-fundamentals.html" target="_blank">Reactivity Fundamentals</a> · <a href="https://vuejs.org/guide/extras/composition-api-faq.html" target="_blank">Why Composition API?</a>

**The Problem You're Solving**

Traditional programming: You change data, you manually update the UI
```javascript
// Old way (imperative)
const count = 5
console.log('Count is ' + count)  // Print: "Count is 5"

count = 10
console.log('Count is ' + count)  // Manually print again
```

Vue's solution: Change data, UI updates automatically
```vue
<!-- Vue way (reactive) -->
<script setup>
const count = ref(5)
</script>

<template>
  <p>{{ count }}</p>  <!-- Prints: "Count is 5" -->
  <!-- Change count, <p> updates automatically -->
</template>
```

**Why This Matters**
- Less code to write (no manual updates)
- Fewer bugs (can't forget to update UI)
- More readable (data and UI stay in sync)

**The Three Core Concepts**

| Concept | What It Does | When to Use |
|---------|--------------|------------|
| **ref()** | Single reactive value | Primitives: count, name, isOpen |
| **reactive()** | Reactive object | Complex objects: form data, user |
| **computed()** | Derived reactive value | Calculated: doubled, fullName |

---

### Understanding Each Concept

#### ref() - Single Values

```typescript
// ✅ Good: Single value
const count = ref(0)
const name = ref("Alice")
const isOpen = ref(false)

// ✅ Template access (no .value needed!)
<p>{{ count }}</p>  <!-- Prints: 0 -->
<button @click="count++">+</button>

// ⚠️ Script access (needs .value!)
count.value++  // Must use .value in code
```

**Why .value exists**: Vue tracks changes only if you go through .value

#### reactive() - Objects

```typescript
// ✅ Good: Complex object
const form = reactive({
  name: "",
  email: "",
  password: ""
})

// ✅ No .value needed (object properties tracked)
<input v-model="form.name" />
form.name = "Bob"  // No .value needed!
```

#### computed() - Derived Values

```typescript
// Don't do this (runs every render):
const doubled = ref(0)
// Must manually update doubled when count changes ❌

// Do this (automatic):
const doubled = computed(() => count.value * 2)
// Automatically updates when count changes ✅
```

**Question**: Why use computed() instead of a function?
**Answer**: It caches the result (runs only when count changes)

---

### Exercise 1: Build a Counter

**Scenario**: Create a counter that counts up, shows if it's even/odd

**Ask Claude**:
```
Create a Vue counter component with:
- Display current count
- Increment button
- Show "even" or "odd"
Use: ref() for count, computed() for even/odd check
```

**Review Claude's code**:
- Where's ref()? Why count needs it?
- Where's computed()? Why not a function?
- Can you manually update count in devtools and see the template update?

**Your task**: Modify it to count by 5 instead of 1

---

### 2. Component Patterns: Designing APIs

> 📖 <a href="https://vuejs.org/guide/components/props.html" target="_blank">Props</a> · <a href="https://vuejs.org/guide/components/events.html" target="_blank">Emits</a> · <a href="https://vuejs.org/guide/components/slots.html" target="_blank">Slots</a>

**The Design Question**

Before coding ANY component, ask: "What's the contract between parent and child?"

| Data Flow | Use This | Why |
|-----------|----------|-----|
| Parent → Child data | Props | Unidirectional, predictable |
| Child → Parent event | Emit | Clear communication |
| Parent → Child template | Slots | Maximum flexibility |

---

### Designing Props

**Question**: What should props be?
**Answer**: Everything the parent needs to pass in

```typescript
// ✅ Good component design
interface TaskItemProps {
  id: string
  title: string
  completed: boolean
  onToggle: (id: string) => void
}

// Parent knows:
// - I must provide: id, title, completed
// - I must handle: onToggle event
// - Clear contract!
```

**Question**: Can I mutate props?
**Answer**: NO! Props are read-only. Tell parent to change it.

```typescript
// ❌ WRONG: Mutating parent data
props.completed = true  // Don't do this!

// ✅ RIGHT: Ask parent to change it
emit('toggle', props.id)
// Parent receives event, updates data
```

---

### Designing Slots

**Question**: When should I use slots?
**Answer**: When the parent needs to provide custom template content

```typescript
// Example 1: Button component
<button>
  <slot />  // Parent decides button text
</button>

// Parent uses:
<MyButton>Click me</MyButton>
<MyButton>Save</MyButton>

// Example 2: Card component with header, content, footer
<div class="card">
  <div class="header">
    <slot name="header" />  // Named slot
  </div>
  <div class="body">
    <slot />  // Default slot
  </div>
  <div class="footer">
    <slot name="footer" />
  </div>
</div>
```

---

### Exercise 2: Design a TaskCard Component

**Your task**: Design the component API (BEFORE coding)

Answer these questions:
- [ ] What data does parent provide as props?
- [ ] What events does parent handle from child?
- [ ] What slots does the component have?
- [ ] Can parent customize the task card?

**Ask Claude**:
```
Create a TaskCard component showing:
- Task title
- Task description
- Complete button
- Delete button

Design: What are props? What are emits? What are slots?
```

**Review**: Does Claude's design make sense? Could you use this component for other tasks?

---

### 3. Composables: Extracting Logic

> 📖 <a href="https://vuejs.org/guide/reusability/composables.html" target="_blank">Composables Guide</a>

**The Problem**: Code duplication

```typescript
// Component A: Fetch users
const { data: users, loading, error } = await useFetch('/api/users')

// Component B: Fetch users (same code!)
const { data: users, loading, error } = await useFetch('/api/users')

// Component C: Same again
```

**The Solution**: Extract into a composable

```typescript
// composables/useUsers.ts
export function useUsers() {
  const { data: users, loading, error } = useFetch('/api/users')
  return { users, loading, error }
}

// Now use in any component:
const { users, loading, error } = useUsers()
```

**When to Create a Composable**

| Situation | Solution |
|-----------|----------|
| Logic used in 2+ components | Extract to composable |
| Logic is complex (fetch, transform, validate) | Extract to composable |
| Logic is used in tests | Extract to composable |
| Logic is simple one-liner | Keep in component |

---

### Exercise 3: Create a useForm Composable

**Scenario**: Multiple forms (signup, login, profile) all need:
- Form state (values)
- Validation (errors)
- Submit handler

**Ask Claude**:
```
Create a composable useForm that:
- Takes initial values
- Tracks form state
- Tracks validation errors
- Returns: values, errors, reset, submit

Use in signup, login, profile forms
```

**Your task**: Use it in 2 different forms. Do they work the same way?

---

### 4. Pinia: State Management

> 📖 <a href="https://pinia.vuejs.org/getting-started.html" target="_blank">Getting Started</a> · <a href="https://pinia.vuejs.org/core-concepts/" target="_blank">Core Concepts</a>

**The Decision: Composable vs. Pinia Store**

| Situation | Use Composable | Use Pinia |
|-----------|---|---|
| State used in 1 component | ✅ | ❌ |
| State used in 2-3 components | Maybe | Maybe |
| State used in 5+ components | ❌ | ✅ |
| State needs to persist across pages | ❌ | ✅ |
| State is global (current user, theme) | ❌ | ✅ |

**Question**: When should I centralize state?
**Answer**: When multiple unrelated components need the same data

```typescript
// Example: Current user
// Needed in: Navbar, ProfilePage, SettingsPage, DashboardPage
// Solution: Use Pinia store (not composable)

export const useUserStore = defineStore('user', () => {
  const user = ref(null)
  const isLoading = ref(false)

  async function loadUser() {
    isLoading.value = true
    user.value = await $fetch('/api/user')
    isLoading.value = false
  }

  return { user, isLoading, loadUser }
})

// Use in any component:
const userStore = useUserStore()
// Can access: userStore.user, userStore.isLoading, userStore.loadUser()
```

**Key Patterns**

| Pattern | Why |
|---------|-----|
| State = `ref()` | Reactive |
| Getters = `computed()` | Derived values |
| Actions = functions | Change state |

---

### Exercise 4: Build a Task Store

**Scenario**: Todo app with:
- Multiple components show tasks
- Add task from one place, show in all
- Mark complete, delete

**Ask Claude**:
```
Create a Pinia store for tasks with:
- tasks state (list of tasks)
- addTask action
- completeTask action
- deleteTask action
- completedCount getter (how many done)

Use in components: TaskForm, TaskList, StatsCard
```

**Your task**: Use it in 3 different components. Does changing tasks in one component update all others?

---

### 5. Vue Router: Navigation & Guards

> 📖 <a href="https://router.vuejs.org/guide/" target="_blank">Getting Started</a> · <a href="https://router.vuejs.org/guide/advanced/navigation-guards.html" target="_blank">Navigation Guards</a>

**The Core Concept: Guards**

Navigation guard = "Check something before navigating"

```typescript
// Without guard:
User clicks /admin
❌ Route loads, shows admin page
❌ But user isn't admin!

// With guard:
User clicks /admin
Guard checks: Is user admin?
✅ YES → Show page
❌ NO → Redirect to /login
```

**Why Guards Matter**
- Protect routes from unauthorized access
- Redirect unauthenticated users
- Prevent accidental navigation
- Enforce business logic

---

### The Guard Pattern

```typescript
// Typical auth guard
router.beforeEach((to, from, next) => {
  // Question: Does this route require authentication?
  if (to.meta.requiresAuth) {
    // Question: Is user logged in?
    if (!isLoggedIn.value) {
      // Answer: No → Redirect to login
      return navigateTo('/login')
    }
  }
  // Answer: Yes or no auth required → Allow
  return true
})
```

**Question**: How do I mark a route as "requires auth"?
**Answer**: Use `meta`

```typescript
const routes = [
  { path: '/dashboard', component: Dashboard, meta: { requiresAuth: true } },
  { path: '/login', component: Login, meta: { requiresAuth: false } }
]
```

---

### Exercise 5: Protect Routes

**Scenario**: Only logged-in users can see /dashboard, /profile, /settings

**Ask Claude**:
```
Create auth guards that:
- Redirect unauthenticated users to /login
- Allow only admins to /admin
- Allow only users to see their own /profile/:id

Use meta: { requiresAuth, requiresAdmin, ownProfile }
```

**Your task**: Try to access /dashboard without logging in. Does it redirect? ✅

---

### Day 1 Exercise: Todo App with Auth

**Build**: Todo app with users, each user has private todos

**Components needed**:
- LoginForm (logs in a user)
- TodoList (shows current user's todos)
- AddTodoForm (adds todo)
- Navbar (shows current user, logout button)

**Requirements**:
- [ ] Use composables for reusable logic
- [ ] Use Pinia for shared state (tasks, current user)
- [ ] Use guards to protect routes
- [ ] Can't access /todos without login
- [ ] Each user sees only their tasks

**Ask Claude** for component scaffolding. You focus on: Does the design make sense?

---

## 📱 Day 2: Nuxt 3 + Shadcn-Vue

### Learning Objectives

1. ✅ Understand why SSR matters (not just "how to fetch data")
2. ✅ Decide: useRouter vs navigateTo vs NuxtLink
3. ✅ Design middleware for real security needs
4. ✅ Choose when to use Layouts
5. ✅ Understand Shadcn (copy-paste > npm)

---

### 1. File-Based Routing (Concept Only)

> 📖 <a href="https://nuxt.com/docs/guide/directory-structure/pages" target="_blank">Pages Guide</a>

**The Concept**: Files become routes automatically

```
pages/
├── index.vue        → /
├── about.vue        → /about
├── users/
│   ├── index.vue    → /users
│   └── [id].vue     → /users/123, /users/456, etc.
```

**Question**: How do I create a dynamic route?
**Answer**: Use `[param].vue`

**That's it!** Don't memorize the routing API. Ask Claude when you need it.

---

### 2. SSR: Server vs. Client

> 📖 <a href="https://nuxt.com/docs/getting-started/data-fetching" target="_blank">Data Fetching Guide</a>

**The Problem You're Solving**

Traditional SPA (Client-Side Rendering):
```
1. User visits /users
2. Browser downloads empty HTML
3. JavaScript loads
4. Fetch /api/users (network request)
5. Render UI with data
❌ Slow: Users see blank page while waiting
```

Nuxt (Server-Side Rendering):
```
1. User visits /users
2. Server fetches /api/users (instant, same server)
3. Server renders HTML with data
4. Browser receives fully-rendered page
✅ Fast: Users see content immediately
```

**The Decision: useFetch() vs. useAsyncData() vs. $fetch()**

| Method | Use When | Why |
|--------|----------|-----|
| `useFetch()` | Simple HTTP GET | SSR-safe, reactive |
| `useAsyncData()` | Complex logic | More control |
| `$fetch()` | Inside actions | Simple one-off |

---

### When to Use Each

```typescript
// ✅ Page loads users (useFetch)
export default definePageMeta({ layout: 'default' })

const { data: users } = useFetch('/api/users')

// ✅ Form submits data ($fetch)
const submitForm = async (values) => {
  const result = await $fetch('/api/users', {
    method: 'POST',
    body: values
  })
}

// ✅ Complex: Fetch + transform + cache (useAsyncData)
const { data } = useAsyncData('users', async () => {
  const raw = await $fetch('/api/users')
  return raw.map(u => ({ ...u, fullName: u.name }))
})
```

**Question**: Why SSR-safe?
**Answer**: Without SSR safety, your page might:
- Fetch data on server AND browser (double requests)
- Show data on server, lose it on browser (hydration mismatch)

---

### 3. Layouts & Middleware

> 📖 <a href="https://nuxt.com/docs/guide/directory-structure/layouts" target="_blank">Layouts</a> · <a href="https://nuxt.com/docs/guide/directory-structure/middleware" target="_blank">Middleware</a>

**Layouts: Wrapping Pages**

```vue
<!-- layouts/default.vue -->
<template>
  <Navbar />
  <main>
    <slot />  <!-- Page content goes here -->
  </main>
  <Footer />
</template>
```

**Decision**: Do I need a layout?
- Layout = same header/footer on multiple pages
- No layout = custom structure per page

---

### Middleware: Protecting Routes

```typescript
// middleware/auth.ts
export default defineRouteMiddleware((to, from) => {
  if (!userStore.isLoggedIn) {
    return navigateTo('/login')
  }
})

// Use in page:
definePageMeta({
  middleware: 'auth'
})
```

**When to use middleware**:
- Authentication checks
- Permission checks
- Redirects based on user state

---

### 4. Shadcn-Vue: Copy-Paste Components

> 📖 <a href="https://www.shadcn-vue.com/docs/introduction" target="_blank">Shadcn Introduction</a>

**The Concept**: Copy-paste component library

```bash
# Install Shadcn setup
pnpx shadcn-vue@latest init

# Add a component
pnpx shadcn-vue@latest add button
# → Creates components/ui/Button.vue (in your project!)
```

**Why copy-paste?**
- Full control (modify component as you want)
- No version conflicts
- Easy to customize

**Ask Claude**:
```
Add Shadcn button to my project with variants
```

**Don't memorize**: Shadcn components. Ask Claude when needed.

---

### 5. Tailwind CSS v4: Utility-First

> 📖 <a href="https://tailwindcss.com/" target="_blank">Tailwind CSS</a>

**The Concept**: Write CSS using class names

```vue
<!-- Instead of writing CSS: -->
<style>
.button {
  background: blue;
  padding: 10px 20px;
  border-radius: 5px;
}
</style>

<!-- Use classes: -->
<button class="bg-blue px-5 py-2 rounded">Click</button>
```

**Ask Claude** for Tailwind classes:
```
"Style a button with: blue background, white text, rounded corners, hover effect"
Claude: "bg-blue-600 text-white rounded px-4 py-2 hover:bg-blue-700"
```

**Don't memorize**: Tailwind classes. Ask Claude.

---

### Exercise: Dashboard Layout

**Build**: Dashboard with navbar, sidebar, content

**Components needed**:
- Navbar (navigation)
- Sidebar (menu)
- DashboardLayout (combines above)
- Pages: /dashboard, /dashboard/settings, /dashboard/profile

**Use**:
- Layouts (shared navbar/sidebar)
- SSR data fetching (load user on server)
- Middleware (protect dashboard routes)
- Shadcn Button, Card components

**Ask Claude** for structure. You focus on: Does layout make sense?

---

## 🔒 Day 3: Forms, Performance & Security

### Learning Objectives

1. ✅ Understand why validate client AND server
2. ✅ Know the Core Web Vitals metrics (LCP, INP, CLS)
3. ✅ Reason about performance trade-offs
4. ✅ Think like a security attacker
5. ✅ Identify and fix vulnerabilities

---

### 1. Form Validation: Security First

> 📖 <a href="https://zod.dev/" target="_blank">Zod</a> · <a href="https://vee-validate.logaretm.com/v4/" target="_blank">VeeValidate</a>

**The Security Problem**

```typescript
// ❌ VULNERABLE: Client-only validation
const schema = z.string().min(8, 'Must be 8+ chars')

// Attacker: Opens DevTools
// Runs: document.querySelector('input').value = 'abc'
// Submits form
// ❌ Your validation never ran!
```

**The Solution: Validate BOTH**

```typescript
// Client: Fast feedback
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8)
})

const { handleSubmit } = useForm({
  validationSchema: toTypedSchema(schema)
})

// Server: Actual protection
// server/api/signup.post.ts
const result = await schema.parseAsync(req.body)
if (!result.success) {
  throw createError({ status: 400 })
}
```

**Question**: Why client AND server?
**Answer**: Client = UX (fast feedback). Server = Security (can't bypass).

---

### 2. Core Web Vitals: Measuring UX

> 📖 <a href="https://web.dev/vitals/" target="_blank">Core Web Vitals</a> · <a href="https://developer.chrome.com/docs/lighthouse/" target="_blank">Lighthouse</a>

**The Three Metrics**

| Metric | Target | What It Measures |
|--------|--------|------------------|
| **LCP** (Largest Contentful Paint) | ≤2.5s | When largest element loads |
| **INP** (Interaction to Next Paint) | ≤200ms | How responsive to clicks |
| **CLS** (Cumulative Layout Shift) | ≤0.1 | How stable is the layout |

**Why Measure?**
- 53% of users abandon sites taking >3s
- Performance directly affects SEO ranking
- Bad UX = fewer conversions

---

### Measuring with Lighthouse

```bash
# Method 1: Chrome DevTools
1. Open your app in Chrome
2. Press F12 (DevTools)
3. Go to "Lighthouse" tab
4. Click "Analyze page load"

# Method 2: CLI
npm install -g lighthouse
lighthouse http://localhost:3000 --view
```

**What You'll See**:
- Performance score (0-100)
- Each metric (LCP, INP, CLS)
- Issues to fix

---

### 3. Performance: Understanding Trade-Offs

**The Decision You'll Make**

**Option A: Fast First Paint** (load everything now)
- Pros: Page appears instantly
- Cons: Large bundle, slow interactions
- Use: Marketing websites

**Option B: Fast Interactions** (load what's needed)
- Pros: Small bundle, responsive
- Cons: Page loads slower
- Use: Apps (Gmail, Twitter)

**Example**: Hero Image

```typescript
// Option A: Eager load (above fold)
<NuxtImg
  src="/hero.webp"
  loading="eager"
  fetchpriority="high"
/>
// Result: Fast LCP, but larger initial bundle

// Option B: Lazy load (below fold)
<NuxtImg
  src="/gallery-1.webp"
  loading="lazy"
/>
// Result: Small initial bundle, but slower gallery
```

---

### Common Performance Optimizations

| Issue | Fix | Why |
|-------|-----|-----|
| **Large images** | Use WebP + NuxtImg | 90% smaller |
| **Heavy components** | Lazy load with defineAsyncComponent | Smaller bundle |
| **Large lists** | Virtual scrolling | Only render visible items |
| **Bundle bloat** | Code split by route | Each page loads only its code |

**Ask Claude** for implementation:
```
"Optimize my hero image: WebP format, 1200px width, preload"
Claude: [generates NuxtImg code]
```

**Don't memorize**: Implementation details. Focus on the decision.

---

### Exercise: Performance Audit

**Given**: A slow app (45 Lighthouse)

**Your task**:
1. [ ] Run Lighthouse audit
2. [ ] Identify 3 bottlenecks
3. [ ] Choose 1-2 to fix (consider trade-offs)
4. [ ] Implement fixes
5. [ ] Measure improvement

**Questions to ask Claude**:
```
"My app LCP is 5s because hero image is 5MB.
How do I optimize it?"
→ Claude suggests WebP + lazy load

"My bundle is 250KB. Where's the bloat?"
→ Run: npx nuxi analyze
→ Claude identifies culprits
```

**Your judgment**: Is this optimization worth it? What's the trade-off?

---

### 4. Security: Thinking Like an Attacker

> 📖 <a href="https://cheatsheetseries.owasp.org/" target="_blank">OWASP Cheat Sheets</a>

**The Mindset**: "How would I break this app?"

---

### Threat #1: XSS (Cross-Site Scripting)

**The Attack**

```typescript
// User enters: <img src=x onerror="stealToken()">
// Your app: <div v-html="userInput"></div>
// Result: JavaScript executes ❌

// How:
1. Attacker submits comment with malicious code
2. Your app renders with v-html
3. Browser executes the code
4. stealToken() runs and sends token to attacker
5. Attacker can now impersonate you
```

**The Fixes**

```typescript
// Fix 1: Never use v-html with user input
<div>{{ userInput }}</div>  // Safe (Vue escapes)
<div v-html="userInput"></div>  // Dangerous!

// Fix 2: Validate input
const schema = z.object({
  comment: z.string().max(500).regex(/^[a-zA-Z0-9\s.,!?-]*$/)
  // Only alphanumeric + punctuation
  // Rejects: <, >, ", ', ;, script, onerror, etc.
})
```

---

### Threat #2: Authorization Bypass

**The Attack**

```typescript
// Your app has: /account/123 (user Alice's account)
// User Bob visits: /account/789 (user Alice's account)

// ❌ Without check:
export default defineEventHandler(async (event) => {
  const accountId = getRouterParam(event, 'id')
  const account = await getAccount(accountId)
  return account  // Returns Alice's data! ❌
})

// ✅ With check:
export default defineEventHandler(async (event) => {
  const userId = getUserId(event)  // From auth token
  const accountId = getRouterParam(event, 'id')
  const account = await getAccount(accountId)

  // Check ownership!
  if (account.userId !== userId) {
    throw createError({ status: 403, message: 'Forbidden' })
  }

  return account
})
```

**The Pattern**: Always check permissions on the SERVER

---

### Threat #3: Weak Validation

**The Attack**

```typescript
// Form accepts any email:
<input type="email">  // ❌ Browser validation, easily bypassed

// Attacker:
1. DevTools: document.querySelector('input').value = 'notanemail'
2. Form submits
3. ❌ Server accepts it (no validation)
```

**The Fix**:

```typescript
// Client: Zod validation
const schema = z.object({
  email: z.string().email('Invalid email')
})

// Server: Validate again!
const result = await schema.parseAsync(req.body)
if (!result.success) {
  throw createError({ status: 400 })
}
```

---

### 🔍 Code Review Workshop: Finding Vulnerabilities

**Skill**: Learn to audit code for security issues

#### Exercise 1: Spot the XSS

```vue
<script setup>
const comment = ref('')
const comments = ref([])

const submit = () => {
  comments.value.push(comment.value)
  comment.value = ''
}
</script>

<template>
  <input v-model="comment" />
  <button @click="submit">Submit</button>

  <div v-for="c in comments" :key="c">
    <p v-html="c"></p>  <!-- Vulnerability! -->
  </div>
</template>
```

**Your analysis**:
- [ ] Can attacker inject code? YES
- [ ] How? Via comment input
- [ ] What's the fix? Use {{ c }} instead of v-html
- [ ] Why does it work? Vue escapes HTML

#### Exercise 2: Spot the Authorization Bypass

```typescript
// server/api/todos/[id].delete.ts
export default defineEventHandler(async (event) => {
  const todoId = getRouterParam(event, 'id')
  await deleteTodo(todoId)
  return { success: true }
})
```

**Your analysis**:
- [ ] Is there permission check? NO
- [ ] Can user delete other users' todos? YES
- [ ] What's the fix? Check ownership on server
- [ ] Why? User is not trusted

---

### Security Checklist

- [ ] Validate ALL user input (client + server)
- [ ] Check permissions on SERVER (not client)
- [ ] Never use v-html with user content
- [ ] Use httpOnly cookies for tokens
- [ ] Sanitize user-generated content
- [ ] Use Zod for schema validation

---

### Exercise: Secure Form

**Build**: Signup form with email + password

**Requirements**:
- [ ] Client validation with Zod (fast feedback)
- [ ] Server validation with Zod (actual protection)
- [ ] Password must be: 8+ chars, uppercase, number
- [ ] If validation fails: show error, don't submit
- [ ] If server rejects: show user-friendly message (not raw error)

**Ask Claude**:
```
Create secure signup form:
- Zod validation (8+ chars, uppercase, number)
- VeeValidate for form handling
- Server-side validation
- Proper error handling
```

**Your focus**: Does the validation work? Can you bypass it?

---

## 🚀 Day 4: Advanced Exercises & Code Review

### Learning Objectives

1. ✅ Apply all Day 1-3 concepts in real projects
2. ✅ Review AI-generated code critically
3. ✅ Make architectural decisions
4. ✅ Find and fix security/performance issues

---

### Code Review Skills (NEW)

**Why review code?** Find bugs before they reach users.

#### What to Look For

| Category | Question |
|----------|----------|
| **Security** | Are user inputs validated? Permissions checked on server? |
| **Performance** | Any N+1 queries? Unoptimized re-renders? |
| **Type Safety** | Any `any` types? Proper interfaces? |
| **Readability** | Can a new dev understand this? |
| **Edge Cases** | What if list is empty? API fails? |

#### Exercise: Review AI Code

**Ask Claude**:
```
Create a user list component with:
- Fetch users from API
- Show in table
- Search/filter
```

**Claude generates code. Your task**:

Review checklist:
- [ ] Does it handle loading state?
- [ ] Does it handle error state?
- [ ] Are API calls SSR-safe?
- [ ] Is data validated?
- [ ] Could there be N+1 queries?
- [ ] Are permissions checked?

Ask Claude follow-up:
```
"Add error handling for failed API calls"
"What if the API times out?"
"How would this scale with 1000 users?"
```

---

### Day 4 Exercise: Build Your Idea

**No more guided exercises.** Now you design.

**Your task**:
- [ ] Propose an app idea (todo, notes, bookmarks, etc.)
- [ ] Design architecture (components, stores, routes)
- [ ] Build with Claude assistance (ask for scaffolding)
- [ ] Code review: Fix security, performance, type issues
- [ ] Performance: Achieve 90+ Lighthouse
- [ ] Security: No vulnerabilities

**Example**:
```
App: Bookmarks manager
Features:
- Save URLs with tags
- Search by tag
- Share collections with others
- Dark mode

Ask Claude for scaffolding.
Review each generated component.
Ask: "What if someone deletes my shared collection?"
```

---

## 🧪 Code Review Workshop

### Finding Real Vulnerabilities

#### Scenario 1: Comment System

```vue
<script setup>
const userComment = ref('')
const comments = ref([])

const addComment = async () => {
  await $fetch('/api/comments', {
    method: 'POST',
    body: { text: userComment.value }
  })
  comments.value.push({
    text: userComment.value,
    author: currentUser.value.name
  })
  userComment.value = ''
}
</script>

<template>
  <textarea v-model="userComment" placeholder="Add comment..." />
  <button @click="addComment">Submit</button>

  <div v-for="c in comments" :key="c.author">
    <p v-html="c.text"></p>  <!-- ❌ XSS risk -->
    <small>— {{ c.author }}</small>
  </div>
</template>
```

**Your Analysis**:

1. **XSS Vulnerability** (CRITICAL)
   - Location: `v-html` with user input
   - Attack: `<img src=x onerror="stealToken()">`
   - Fix: Use `{{ c.text }}` instead

2. **No Validation**
   - Client accepts any text
   - Server should validate too
   - Fix: Add Zod schema validation

3. **Race Condition**
   - Submits to server, then adds to local list
   - What if server rejects?
   - Fix: Wait for server response before updating UI

---

#### Scenario 2: Todo Deletion

```typescript
// API Route: /api/todos/[id].delete.ts
export default defineEventHandler(async (event) => {
  const todoId = getRouterParam(event, 'id')
  const todo = await getTodo(todoId)

  // Delete it
  await deleteTodo(todoId)
  return { success: true }
})

// Component:
const deleteTodo = async (id) => {
  if (confirm('Sure?')) {
    await $fetch(`/api/todos/${id}`, { method: 'DELETE' })
  }
}
```

**Your Analysis**:

1. **Authorization Bypass** (CRITICAL)
   - No check: Does user own this todo?
   - Attack: Delete other user's todos
   - Fix: Check ownership on server

2. **Weak UI Confirmation**
   - User might accidentally click delete
   - Fix: Add form-based confirmation (not just `confirm()`)

3. **No Error Handling**
   - What if delete fails?
   - Fix: Show error to user

---

### Code Review Checklist

```markdown
## Security Review
- [ ] All user inputs validated (Zod schema)?
- [ ] Permissions checked on SERVER?
- [ ] No v-html with user content?
- [ ] httpOnly cookies for tokens?
- [ ] SQL injection risk? (Usually handled by ORM)

## Performance Review
- [ ] Heavy components lazy-loaded?
- [ ] Large lists virtual-scrolled?
- [ ] Images optimized (WebP, NuxtImg)?
- [ ] N+1 queries avoided?
- [ ] Unnecessary re-renders?

## Type Safety Review
- [ ] No `any` types?
- [ ] Props typed with interfaces?
- [ ] API responses validated?
- [ ] Proper error handling?

## Edge Cases Review
- [ ] Empty list handled?
- [ ] API timeout handled?
- [ ] Permission denied handled?
- [ ] Invalid data handled?
```

---

## 🛠️ Developer Tools (Essential Only)

### The 5 Essential Tools

| Tool | Purpose | Setup |
|------|---------|-------|
| **VSCode + Prettier** | Code formatting | 1-click install |
| **Chrome DevTools** | Debugging | Press F12 |
| **Vue DevTools** | Component debugging | Chrome extension |
| **Lighthouse** | Performance audit | Built into Chrome |
| **ESLint** | Code quality | npm install |

**Others?** Ask Claude: "What tool should I use for X?"

### Daily Workflow

```bash
# Before coding
npm run lint        # Check for issues
npm run type-check  # Check TypeScript

# After coding
npm run dev         # Test locally
npm run build       # Check build works

# Before deploying
npm audit           # Security vulnerabilities?
lighthouse http://localhost:3000  # Performance check?
```

---

## 📚 Key Learning Resources

**Don't memorize.** Reference when needed.

| Topic | Resource |
|-------|----------|
| Reactivity | [Vue Guide](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) |
| Components | [Vue Props](https://vuejs.org/guide/components/props.html) |
| Pinia | [Pinia Docs](https://pinia.vuejs.org/) |
| Nuxt | [Nuxt Guide](https://nuxt.com/docs/getting-started/introduction) |
| Shadcn | [Shadcn Docs](https://www.shadcn-vue.com/) |
| Tailwind | [Tailwind Docs](https://tailwindcss.com/) |
| Security | [OWASP](https://cheatsheetseries.owasp.org/) |
| Performance | [Web.dev](https://web.dev/vitals/) |

---

## ✅ Program Completion

### What You've Learned

- ✅ Vue 3 reactivity and components (not just syntax)
- ✅ Nuxt 3 and SSR implications
- ✅ Form validation (client + server)
- ✅ Performance reasoning (trade-offs)
- ✅ Security mindset (think like attacker)
- ✅ Code review skills (find vulnerabilities)

### What You Haven't Memorized (and don't need to)

- ❌ All 7 lifecycle hooks (ask Claude)
- ❌ All Tailwind classes (ask Claude)
- ❌ All Zod validation rules (ask Claude)
- ❌ All VueUse functions (ask Claude)
- ❌ All API details (documentation exists)

### What You WILL Do Now

- ✅ Ask Claude for syntax
- ✅ Review Claude's code
- ✅ Make architectural decisions
- ✅ Find and fix bugs
- ✅ Build secure, performant apps

---

## 🎓 Your Capstone Challenge

**Build a complete app that demonstrates**:

1. **Architecture**: Components, state, routing designed well
2. **Security**: No vulnerabilities (validated inputs, permission checks)
3. **Performance**: 90+ Lighthouse score
4. **Code Quality**: Can a new dev understand your code?

**Evaluation Criteria**:
- [ ] Security audit: 0 critical issues
- [ ] Performance: 90+ Lighthouse
- [ ] Code review: All comments addressed
- [ ] Design: Makes sense for the problem

---

## Final Notes

**In the AI Era**:

- You don't memorize syntax (Claude knows it)
- You understand concepts (Claude can't teach this)
- You make decisions (Claude generates options)
- You review code (Claude writes first draft)
- You test thoroughly (Claude misses edge cases)

**Your Superpower**: Judgment.

The ability to look at code and ask:
- "Does this make sense architecturally?"
- "Is this secure?"
- "Could this break under load?"
- "Is there a simpler way?"

That's what you've learned. Everything else is Google + Claude.

---

**Good luck. Ask Claude anything. Review everything. Think deeply.**
