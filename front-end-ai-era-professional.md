# Frontend Development Curriculum: AI-Era Edition 2026

**Version**: 1.0 Professional
**Date**: January 2026
**Status**: Ready for Release

---

## Curriculum Overview

This curriculum teaches modern frontend development emphasizing architectural judgment over API memorization. Students work with Claude as a coding partner, focusing on the 30% of skills that require human judgment: design decisions, security reasoning, performance optimization, and code review.

### Philosophy

In the AI era, developers must:
- **Understand** why technologies exist (not memorize their syntax)
- **Delegate** to AI routine tasks (syntax, boilerplate, configuration)
- **Judge** whether AI-generated code is correct and secure
- **Design** scalable architectures
- **Test** thoroughly to find edge cases AI misses

### Outcomes

Upon completion, students will:
- Make architectural decisions with confidence
- Review code for security vulnerabilities
- Optimize applications for performance
- Integrate AI tools into professional workflows
- Build production-ready applications

---

## Table of Contents

1. [How to Learn in the AI Era](#how-to-learn-in-the-ai-era)
2. [Frontend Stack](#frontend-stack)
3. [Day 1: Vue 3 Core](#day-1-vue-3-core)
4. [Day 2: Nuxt 3 & Architecture](#day-2-nuxt-3--architecture)
5. [Day 3: Security, Performance & Resilience](#day-3-security-performance--resilience)
6. [Day 4: Capstone Application](#day-4-capstone-application)
7. [Deployment Checklist](#deployment-checklist)
8. [Developer Tools](#developer-tools)
9. [Learning Resources](#learning-resources)

---

## How to Learn in the AI Era

### The Learning Paradox

AI generates code instantly, but understanding requires time. This curriculum teaches concepts first, then shows how to use AI tools effectively.

### Three-Phase Learning Cycle

For each topic:

**Phase 1: Understand (20 minutes)**
- Read the concept explanation
- Ask yourself: "Why does this exist?"
- Write 1-2 sentences explaining the concept
- Don't write code yet

**Phase 2: Generate & Review (30 minutes)**
- Ask Claude: "Explain [concept] with a simple example"
- Read generated code line-by-line
- Ask: "Why is each line here?"
- If you can't answer, re-read the concept

**Phase 3: Hands-On Practice (30+ minutes)**
- Ask Claude: "Generate code WITH these specific requirements"
- Review the generated code
- Make intentional mistakes to understand how they break
- Document what you learned

### Self-Assessment Checklist

Before moving to the next topic, verify you can:

- [ ] Explain the concept without looking at code
- [ ] Write a simple example from memory
- [ ] Identify bugs in someone else's code
- [ ] Explain your design choices to others

If unable to do all four, review the concept again.

### When to Ask Claude

Ask for:
- Syntax and APIs (`How do I center a div with Tailwind?`)
- Boilerplate code (`Generate a form component...`)
- Configuration (`Set up TypeScript path aliases`)

Don't ask for:
- Concept explanation (read the guide first)
- Architecture decisions (think first)
- Security analysis (learn the patterns first)

---

## Frontend Stack

### Core Technologies

| Layer | Technology | Purpose |
|-------|------------|---------|
| **UI Framework** | Vue 3 | Component reactivity and composition |
| **Meta-Framework** | Nuxt 4 | Server-side rendering, routing |
| **Styling** | Tailwind CSS v4 | Utility-first CSS |
| **Components** | Shadcn Vue | Accessible component library |
| **State Management** | Pinia | Global state with composition API |
| **Validation** | Zod | Runtime schema validation |
| **Form Handling** | VeeValidate | Form state management |

---

## Day 1: Vue 3 Core

### Learning Objectives

By the end of this day, you will understand:

1. Why Vue uses reactive systems (not just what `ref()` does)
2. How to design component APIs (props, emits, slots)
3. When to extract logic into composables
4. How Pinia manages shared state
5. How to protect routes with guards

---

### 1. Composition API: Reactive Systems

#### The Problem You're Solving

Traditional programming requires manual updates:
```javascript
let count = 5
console.log('Count is ' + count)  // "Count is 5"

count = 10
console.log('Count is ' + count)  // Manually print again
```

Vue solves this with reactivity:
```vue
<script setup>
const count = ref(5)
</script>

<template>
  <p>{{ count }}</p>
  <button @click="count++">Increment</button>
</template>
```

When `count` changes, the template updates automatically.

#### Three Core Concepts

| Concept | Purpose | Use When |
|---------|---------|----------|
| **ref()** | Single reactive value | Primitives: count, name, isOpen |
| **reactive()** | Reactive object | Complex objects: form data, user |
| **computed()** | Derived reactive value | Calculated values: fullName, doubled |

#### Understanding Each Concept

**ref() - Single Values**

```typescript
const count = ref(0)
const name = ref("Alice")

// In template (no .value needed)
<p>{{ count }}</p>

// In script (needs .value)
count.value++
```

Why `.value`? Vue tracks changes only through the `.value` property.

**reactive() - Objects**

```typescript
const form = reactive({
  name: "",
  email: "",
  password: ""
})

// No .value needed for objects
form.name = "Bob"
```

**computed() - Derived Values**

```typescript
const doubled = computed(() => count.value * 2)
```

Why not a function? Computed values cache the result—they only recalculate when dependencies change.

#### Exercise 1: Build a Counter

Create a Vue counter component that:
- Displays current count
- Increments by 1 on button click
- Shows "even" or "odd" status

Ask Claude:
```
Create a Vue counter component using:
- ref() for the count
- computed() for even/odd check
```

Review the code and modify it to count by 5 instead of 1.

---

### 2. Component Patterns: Designing APIs

#### The Design Question

Before coding any component, ask: "What's the contract between parent and child?"

| Data Flow | Mechanism | Why |
|-----------|-----------|-----|
| Parent → Child | Props | Unidirectional, predictable |
| Child → Parent | Emit | Clear communication |
| Parent provides template | Slots | Maximum flexibility |

#### Designing Props

Props define what data a component needs:

```typescript
interface TaskItemProps {
  id: string
  title: string
  completed: boolean
}

defineProps<TaskItemProps>()
```

Important: Props are read-only. Tell the parent to change data through events.

#### Designing Slots

Use slots when the parent provides custom content:

```vue
<!-- Button component -->
<button>
  <slot />
</button>

<!-- Usage -->
<MyButton>Click me</MyButton>
<MyButton>Save</MyButton>
```

#### Exercise 2: Design a TaskCard Component

Before coding, answer:
- What props does the parent provide?
- What events does the child emit?
- What slots does the component have?

Ask Claude for implementation, then verify the design makes sense.

---

### 3. Composables: Reusable Logic

#### The Problem

Code duplication when multiple components need the same logic:

```typescript
// Component A
const { data: users } = useFetch('/api/users')

// Component B
const { data: users } = useFetch('/api/users')

// Component C
const { data: users } = useFetch('/api/users')
```

#### The Solution: Extract to Composable

```typescript
// composables/useUsers.ts
export function useUsers() {
  const { data: users, pending, error } = useFetch('/api/users')
  return { users, pending, error }
}

// Now use in any component
const { users } = useUsers()
```

#### When to Create Composables

- Logic used in 2+ components
- Complex logic (fetch, transform, validate)
- Logic needs testing

---

### 4. Type Safety Throughout

#### Typing Components

```typescript
interface Props {
  title: string
  userId: string
  onUpdate?: (data: User) => void
}

const props = withDefaults(defineProps<Props>(), {
  onUpdate: () => {}
})
```

#### Typing Stores

```typescript
interface User {
  id: string
  name: string
  email: string
}

export const useUserStore = defineStore('user', () => {
  const user = ref<User | null>(null)
  const isLoading = ref(false)

  return { user, isLoading }
})
```

---

### 5. Pinia: State Management

#### The Decision

| Situation | Use Composable | Use Pinia |
|-----------|---|---|
| State in 1 component | ✅ | ❌ |
| State in 2-3 components | Maybe | Maybe |
| State in 5+ components | ❌ | ✅ |
| State persists across pages | ❌ | ✅ |
| Global state (user, theme) | ❌ | ✅ |

#### Pattern: User Store

```typescript
export const useUserStore = defineStore('user', () => {
  const user = ref<User | null>(null)
  const isLoading = ref(false)

  async function loadUser() {
    isLoading.value = true
    user.value = await $fetch('/api/user')
    isLoading.value = false
  }

  return { user, isLoading, loadUser }
})

// Use in any component
const userStore = useUserStore()
```

#### Exercise 3: Build a Task Store

Create a Pinia store for tasks with:
- State: tasks (list)
- Actions: addTask, toggleTask, deleteTask
- Getters: completedCount, pendingCount

Use it in three different components and verify they all see the same data.

---

### 6. Vue Router: Navigation & Guards

#### Route Guards Concept

Protect routes by checking conditions before navigation:

```typescript
router.beforeEach((to, from, next) => {
  if (to.meta.requiresAuth && !isLoggedIn.value) {
    return navigateTo('/login')
  }
})
```

#### Pattern: Auth Guard

```typescript
// Mark routes that require authentication
const routes = [
  { path: '/dashboard', component: Dashboard, meta: { requiresAuth: true } },
  { path: '/login', component: Login, meta: { requiresAuth: false } }
]

// Guard checks before navigation
router.beforeEach((to, from, next) => {
  if (to.meta.requiresAuth && !userStore.isLoggedIn) {
    return navigateTo('/login')
  }
})
```

#### Exercise 4: Protect Routes

Protect /dashboard, /profile, /settings to require login.
Test: Try accessing /dashboard without logging in—you should be redirected.

---

### Day 1 Capstone: Todo App with Authentication

Build a todo application with:

**Requirements**:
- Login/logout authentication
- Each user sees only their todos
- Add, complete, delete todos
- Protected routes (can't access /todos without login)

**Components needed**:
- LoginForm
- TodoList
- AddTodoForm
- Navbar (shows user, logout button)

**Architecture focus**:
- Composables for reusable logic
- Pinia for shared state
- Route guards for protection
- Clear component APIs (props/emits)

---

## Day 2: Nuxt 3 & Architecture

### Learning Objectives

1. Understand why server-side rendering matters
2. Make decisions about data fetching strategy
3. Design middleware for security
4. Structure layouts and pages

---

### 1. File-Based Routing

Files in the `pages/` directory automatically become routes:

```
pages/
├── index.vue          → /
├── about.vue          → /about
├── users/
│   ├── index.vue      → /users
│   └── [id].vue       → /users/123, /users/456
```

Dynamic routes use `[param].vue` syntax.

---

### 2. Server-Side Rendering (SSR)

#### The Problem: Client-Side Rendering

```
1. User visits /users
2. Browser downloads empty HTML
3. JavaScript loads
4. API request sent (network delay)
5. Page renders
Result: Users see blank page while waiting
```

#### The Solution: Server-Side Rendering

```
1. User visits /users
2. Server fetches data (instant, same machine)
3. Server renders HTML with data
4. Browser receives complete page
Result: Users see content immediately
```

This improves performance, SEO, and user experience.

#### Data Fetching: Choose One

| Method | Use | Why |
|--------|-----|-----|
| `useFetch()` | Page loads data | SSR-safe, reactive |
| `useAsyncData()` | Complex logic | More control |
| `$fetch()` | Form submissions | One-off requests |

```typescript
// Page loads data (useFetch - SSR safe)
const { data: users } = useFetch('/api/users')

// Form submission ($fetch - simple)
const onSubmit = async (values) => {
  await $fetch('/api/users', { method: 'POST', body: values })
}
```

---

### 3. Layouts & Middleware

#### Layouts: Shared Structure

Use layouts when multiple pages need the same header/footer/sidebar:

```vue
<!-- layouts/default.vue -->
<template>
  <Navbar />
  <main>
    <slot />
  </main>
  <Footer />
</template>
```

All pages automatically get this structure:
```vue
<script setup>
definePageMeta({ layout: 'default' })
</script>
```

#### Middleware: Route Protection

Middleware runs before navigation:

```typescript
// middleware/auth.ts
export default defineRouteMiddleware((to, from) => {
  if (!userStore.isLoggedIn) {
    return navigateTo('/login')
  }
})

// Use in page
definePageMeta({ middleware: 'auth' })
```

#### API Design Patterns

Your frontend needs to work with APIs. Understand patterns:

**REST Endpoints**:
- `GET /api/users` → Fetch all users
- `GET /api/users/:id` → Fetch one user
- `POST /api/users` → Create user
- `PUT /api/users/:id` → Update user
- `DELETE /api/users/:id` → Delete user

**Error Responses**:
```json
{
  "error": true,
  "message": "User not found",
  "statusCode": 404
}
```

**Authentication**:
- Frontend sends credentials
- API returns JWT token
- Token stored in httpOnly cookie
- Cookie sent automatically with requests
- Server validates token

---

### Exercise: Dashboard with Auth

Build a dashboard with:
- Navbar (app name, user profile, logout)
- Sidebar (navigation menu)
- Protected pages: /dashboard, /dashboard/settings

Use:
- File-based routing
- Layouts
- Middleware for auth
- SSR data fetching

---

## Day 3: Security, Performance & Resilience

### Learning Objectives

1. Understand client and server validation
2. Know Core Web Vitals metrics
3. Reason about performance trade-offs
4. Identify security vulnerabilities
5. Handle errors gracefully

---

### 1. Form Validation & Security

#### The Principle

Always validate twice: client (UX) and server (security).

Client validation is easily bypassed:
```javascript
// Attacker opens DevTools
document.querySelector('input').value = 'invalid'
// Submits invalid data
```

Server validation can't be bypassed:
```typescript
// Client: Fast feedback
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8)
})

// Server: Actual protection
const result = await schema.parseAsync(req.body)
if (!result.success) {
  throw createError({ status: 400 })
}
```

#### Exercise: Secure Signup Form

Create a form with:
- Email and password fields
- Client-side Zod validation
- Server-side Zod validation
- Clear error messages

Test: Try to bypass client validation using DevTools—server should reject it.

---

### 2. Error Handling & Resilience

#### Three Levels of Errors

**Validation Errors** (User input)
```typescript
const { data, error } = await $fetch('/api/users').catch(e => ({ error: e }))
if (error) {
  // Show validation error to user
  showError(error.data?.message)
}
```

**API Errors** (Network failures)
```typescript
const fetchUsers = async () => {
  try {
    return await $fetch('/api/users')
  } catch (error) {
    if (error.status === 401) {
      // Unauthorized - redirect to login
      navigateTo('/login')
    } else if (error.status >= 500) {
      // Server error - show fallback
      showError('Service temporarily unavailable')
    }
  }
}
```

**Application Errors** (Runtime)
```vue
<template>
  <div v-if="error" class="error">{{ error.message }}</div>
  <UserList v-else :users="users" />
</template>
```

#### Error Handling Pattern

```typescript
const isLoading = ref(false)
const error = ref<string | null>(null)

const loadData = async () => {
  isLoading.value = true
  error.value = null
  try {
    data.value = await $fetch('/api/data')
  } catch (e) {
    error.value = e.data?.message || 'Failed to load data'
  } finally {
    isLoading.value = false
  }
}
```

---

### 3. Testing Fundamentals

#### Why Test?

- Catch bugs before users find them
- Document how code should work
- Enable safe refactoring

#### Three Types of Tests

**Unit Tests** - Test logic in isolation
```typescript
it('increments count', () => {
  const wrapper = mount(Counter)
  expect(wrapper.find('p').text()).toBe('0')
  wrapper.find('button').trigger('click')
  expect(wrapper.find('p').text()).toBe('1')
})
```

**Integration Tests** - Test components together
```typescript
it('loads and displays users', async () => {
  const wrapper = mount(UserList)
  await wrapper.vm.$nextTick()
  expect(wrapper.findAll('li')).toHaveLength(3)
})
```

**E2E Tests** - Test full user journeys
```typescript
it('user can login and see dashboard', async () => {
  await page.goto('/login')
  await page.fill('input[type="email"]', 'user@example.com')
  // ... complete flow
})
```

#### Minimal Testing Strategy

Focus on:
- Authentication flows
- Critical business logic
- Error handling
- API integrations

Don't test:
- Framework code (Vue, Nuxt)
- Simple getters/setters
- Third-party libraries

---

### 4. Core Web Vitals & Performance

#### Three Metrics That Matter

| Metric | Target | Measures |
|--------|--------|----------|
| **LCP** | ≤2.5s | Time until largest element loads |
| **INP** | ≤200ms | How responsive to clicks |
| **CLS** | ≤0.1 | Layout stability |

#### Measuring with Lighthouse

```bash
# Method 1: Chrome DevTools
# Press F12 → Lighthouse tab → Analyze

# Method 2: CLI
npm install -g lighthouse
lighthouse http://localhost:3000 --view
```

#### Performance Trade-Offs

**Option A: Fast First Paint**
- Load everything upfront
- Fast initial page appearance
- Slower interactions
- Use for: Marketing websites

**Option B: Fast Interactions**
- Load what's needed
- Slower initial load
- Responsive interactions
- Use for: Web applications

```typescript
// Eager load (above fold)
<NuxtImg src="/hero.webp" loading="eager" fetchpriority="high" />

// Lazy load (below fold)
<NuxtImg src="/gallery.webp" loading="lazy" />
```

#### Common Optimizations

| Issue | Fix | Impact |
|-------|-----|--------|
| Large images | WebP + NuxtImg | 90% smaller |
| Heavy components | Lazy load | Smaller bundle |
| Large lists | Virtual scrolling | Only render visible |
| Bundle bloat | Code splitting | Load per route |

---

### 5. Security: Vulnerabilities & Fixes

#### Vulnerability #1: XSS (Cross-Site Scripting)

**The Attack**:
```typescript
// User enters: <img src=x onerror="stealToken()">
// Your code renders with v-html
// JavaScript executes, token stolen
```

**The Fix**:
```vue
<!-- Don't do this -->
<div v-html="userInput"></div>

<!-- Do this instead -->
<div>{{ userInput }}</div>
```

Vue escapes HTML, preventing code execution.

#### Vulnerability #2: Authorization Bypass

**The Attack**:
```typescript
// User Bob visits /api/account/alice-id
// No permission check
// Gets Alice's private data
```

**The Fix**:
```typescript
export default defineEventHandler(async (event) => {
  const userId = getUserId(event)  // From auth token
  const accountId = getRouterParam(event, 'id')

  if (accountId !== userId) {
    throw createError({ status: 403, message: 'Forbidden' })
  }

  return getAccount(accountId)
})
```

Always check permissions on the server.

#### Vulnerability #3: Weak Validation

**The Attack**:
```javascript
// Attacker uses DevTools to bypass client validation
// Server accepts invalid data
```

**The Fix**:
Validate on both client and server:
```typescript
// Client: Fast feedback
const schema = z.string().email()
if (!schema.safeParse(email).success) {
  showError('Invalid email')
}

// Server: Actual protection
const result = await schema.parseAsync(req.body.email)
```

#### Security Checklist

- [ ] Validate ALL user input (client + server)
- [ ] Check permissions on SERVER
- [ ] Never use v-html with user content
- [ ] Use httpOnly cookies for tokens
- [ ] Never store tokens in localStorage
- [ ] Sanitize user-generated content
- [ ] Log security events

#### Code Review Exercises

**Exercise 1: Spot the XSS**

```vue
<script setup>
const comments = ref([])
const comment = ref('')

const submit = () => {
  comments.value.push(comment.value)
  comment.value = ''
}
</script>

<template>
  <input v-model="comment" />
  <button @click="submit">Submit</button>
  <p v-for="c in comments" :key="c" v-html="c"></p>
</template>
```

Issues: Uses v-html with user input. Fix: Use `{{ c }}` instead.

**Exercise 2: Spot the Authorization Bypass**

```typescript
export default defineEventHandler(async (event) => {
  const todoId = getRouterParam(event, 'id')
  await deleteTodo(todoId)
  return { success: true }
})
```

Issues: No permission check. User can delete other users' todos.
Fix: Check ownership before deleting.

---

## Day 4: Capstone Application

### Requirements

Build a complete application demonstrating:

**Architecture**:
- [ ] Components with clear APIs
- [ ] Appropriate state management
- [ ] Protected routes
- [ ] Proper error handling
- [ ] Clear data flow

**Security**:
- [ ] No critical vulnerabilities
- [ ] Client + server validation
- [ ] Permission checks
- [ ] No XSS vectors
- [ ] Secure authentication

**Performance**:
- [ ] Lighthouse score 90+
- [ ] LCP ≤ 2.5s
- [ ] INP ≤ 200ms
- [ ] Optimized images

**Quality**:
- [ ] No `any` types
- [ ] Proper error handling
- [ ] Edge cases handled
- [ ] New developer can understand code

### Evaluation Criteria

**Security Audit**: 0 critical issues
**Performance**: 90+ Lighthouse score
**Code Review**: Architecture decisions documented and justified
**Completeness**: All features working end-to-end

---

## Deployment Checklist

Before releasing to production:

**Configuration**:
- [ ] Environment variables set (.env.production)
- [ ] API endpoints configured for production
- [ ] Build process working (npm run build)
- [ ] No console errors/warnings

**Security**:
- [ ] Audit complete (npm audit)
- [ ] No critical vulnerabilities
- [ ] Authentication tokens configured
- [ ] HTTPS enabled
- [ ] CORS configured correctly

**Performance**:
- [ ] Lighthouse audit passed (90+)
- [ ] Images optimized
- [ ] Bundle size acceptable
- [ ] Caching headers set

**Quality**:
- [ ] Tests passing
- [ ] Code review complete
- [ ] Edge cases tested
- [ ] Error handling verified

**Monitoring**:
- [ ] Error logging configured
- [ ] Performance monitoring enabled
- [ ] Security monitoring active
- [ ] Backup plan documented

---

## Developer Tools

### Essential Tools

| Tool | Purpose | Setup |
|------|---------|-------|
| **VSCode** | Code editor | Download + Prettier extension |
| **Chrome DevTools** | Debugging | Press F12 |
| **Lighthouse** | Performance audit | Built-in to Chrome |

### Daily Workflow

```bash
# Before coding
npm run lint        # Check for issues
npm run type-check  # Check TypeScript

# After coding
npm run dev         # Test locally
npm run build       # Build for production

# Before deploying
npm audit           # Check vulnerabilities
lighthouse http://localhost:3000  # Performance
```

---

## Learning Resources

| Topic | Resource |
|-------|----------|
| Reactivity | [Vue Guide: Reactivity](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) |
| Components | [Vue Guide: Props](https://vuejs.org/guide/components/props.html) |
| Pinia | [Pinia Documentation](https://pinia.vuejs.org/) |
| Nuxt | [Nuxt Guide](https://nuxt.com/docs/getting-started/introduction) |
| Tailwind | [Tailwind CSS](https://tailwindcss.com/) |
| Zod | [Zod Documentation](https://zod.dev/) |
| Security | [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/) |
| Performance | [Core Web Vitals](https://web.dev/vitals/) |

---

## Program Completion

### What You've Learned

- Vue 3 reactivity and component design (not syntax)
- Nuxt 3 server-side rendering and routing
- Form validation (client and server)
- Error handling and resilience
- Core Web Vitals and performance optimization
- Security vulnerabilities and fixes
- Testing fundamentals
- Code review skills

### What You Haven't Memorized (and don't need to)

- All Vue lifecycle hooks (ask Claude)
- All Tailwind classes (ask Claude)
- All Zod validators (ask Claude)
- All API details (documentation exists)
- All implementation details (that's what Claude is for)

### What You Will Do Now

- Ask Claude for syntax and boilerplate
- Review Claude's code for correctness
- Make architectural decisions with confidence
- Find and fix security vulnerabilities
- Optimize for performance
- Build production-ready applications

### Success Criteria

You've completed the program when you can:

- [ ] Explain each concept to another person
- [ ] Design application architecture from scratch
- [ ] Spot security issues in code
- [ ] Make reasoned performance decisions
- [ ] Build an app with 90+ Lighthouse score
- [ ] Guide others through code review
- [ ] Deploy an application to production

---

## Conclusion

In the AI era, the valuable skill is not writing code—it's knowing when code is good. This curriculum teaches judgment over syntax, architecture over boilerplate, and reasoning over memorization.

Your superpower is not your ability to type quickly. It's your ability to ask: "Does this design make sense? Is this secure? Could this break under load? Is there a simpler way?"

The rest is Claude.

---

**Version**: 1.0 Professional Edition
**Last Updated**: January 2026
**Status**: Ready for Release
