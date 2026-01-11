# Frontend Exercises

Comprehensive exercises to verify all Vue 3 + Nuxt knowledge from the Frontend Program.

---

## 📋 Exercise Overview

| Day | Exercise | Time | Skills Verified |
|-----|----------|------|-----------------|
| 1 | Todo App | 2-3h | Vue reactivity, components, Pinia |
| 2 | Blog with Auth | 3-4h | Nuxt routing, data fetching, middleware |
| 3 | Dashboard + Forms | 2-3h | Shadcn-Vue, Zod validation, Lighthouse |
| 4 | Pick 1-2 Advanced | 2-3h | Full application skills |

---

## 📅 Day 1 Exercise: Todo App

Build a complete Todo application to verify Vue 3 fundamentals.

### Requirements

| Feature | Skills Practiced |
|---------|-----------------|
| Add/delete todos | `ref()`, `v-for`, `v-model`, event handling |
| Toggle complete | Conditional classes, state mutation |
| Filter (All/Active/Done) | `computed()` getters |
| Persist to localStorage | `watch()` with `deep: true` |
| Counter component | `defineProps()`, `defineEmits()` |

### Project Structure

```
src/
├── components/
│   ├── TodoItem.vue      # Single todo with checkbox
│   ├── TodoList.vue      # List of todos
│   ├── TodoInput.vue     # Add new todo
│   └── TodoFilter.vue    # Filter tabs
├── stores/
│   └── todo.ts           # Pinia store
└── App.vue               # Main app
```

### Success Criteria

**✅ Composition API:**
- [ ] Uses `ref()` for reactive state
- [ ] Uses `computed()` for filtered todos and counts
- [ ] Uses `watch()` for localStorage sync

**✅ Components:**
- [ ] Props passed correctly (no mutations)
- [ ] Events emitted for actions
- [ ] Clean component separation

**✅ Pinia Store:**
- [ ] Store manages all todo state
- [ ] Uses `storeToRefs()` in components
- [ ] Actions for add, delete, toggle

### Verification Questions

Answer these before marking complete:

1. Why do you access `count.value` in script but just `count` in template?
2. What happens if you mutate a prop directly?
3. Why use `storeToRefs()` instead of destructuring the store?

---

## 📅 Day 2 Exercise: Blog with Auth

Build a Nuxt blog with authentication to verify SSR and routing concepts.

### Requirements

| Feature | Skills Practiced |
|---------|-----------------|
| Home page with posts list | `useFetch()`, loading states |
| Post detail `/posts/[id]` | Dynamic routes, `useRoute()` |
| Login/Register pages | Form handling, navigation |
| Protected dashboard | Middleware, `navigateTo()` |
| Navbar layout | `layouts/`, `<slot />` |

### Project Structure

```
pages/
├── index.vue           # Posts list
├── posts/[id].vue      # Post detail (dynamic)
├── login.vue           # Login form
├── register.vue        # Register form
└── dashboard.vue       # Protected page
layouts/
└── default.vue         # Navbar + footer
middleware/
└── auth.ts             # Route protection
stores/
└── auth.ts             # Auth state
```

### Success Criteria

**✅ Nuxt Routing:**
- [ ] File-based routes work correctly
- [ ] Dynamic `[id]` route extracts params
- [ ] `NuxtLink` for navigation (no page reload)

**✅ Data Fetching:**
- [ ] `useFetch()` loads posts from API
- [ ] Loading and error states handled
- [ ] SSR works (check view-source)

**✅ Auth Flow:**
- [ ] Middleware redirects if not logged in
- [ ] Login sets cookie/token  
- [ ] Dashboard accessible after login

### API Endpoints (JSONPlaceholder)

```typescript
// Posts list
useFetch<Post[]>('https://jsonplaceholder.typicode.com/posts?_limit=10')

// Single post
useFetch<Post>(`https://jsonplaceholder.typicode.com/posts/${id}`)

// User (for dashboard)
useFetch<User>('https://jsonplaceholder.typicode.com/users/1')
```

### Verification Questions

1. Why use `useFetch()` instead of regular `fetch()`?
2. How do you protect a page with middleware?
3. What's the difference between `useRoute()` and `useRouter()`?

---

## 📅 Day 3 Exercise: Dashboard + Validated Form

Build a dashboard with Shadcn-Vue components and validated forms.

### Requirements

| Feature | Skills Practiced |
|---------|-----------------|
| Dashboard layout | Shadcn sidebar, cards |
| Data table | Shadcn Table component |
| Create/Edit form | Zod + VeeValidate |
| Lighthouse audit | Performance optimization |

### Project Structure

```
components/
├── ui/                  # Shadcn components
│   ├── button/
│   ├── card/
│   ├── table/
│   └── form/
├── UserForm.vue         # Validated form
└── UserTable.vue        # Data table
pages/
├── dashboard/
│   ├── index.vue        # Dashboard home
│   └── users.vue        # User management
```

### Form Validation Schema

```typescript
import { z } from 'zod'
import { toTypedSchema } from '@vee-validate/zod'

const userSchema = toTypedSchema(z.object({
  name: z.string().min(2, 'Name too short'),
  email: z.string().email('Invalid email'),
  role: z.enum(['admin', 'user', 'guest']),
  age: z.number().min(18, 'Must be 18+').optional()
}))
```

### Success Criteria

**✅ Shadcn-Vue:**
- [ ] Components installed with `shadcn-vue add`
- [ ] Uses `cn()` for class merging
- [ ] Consistent theming

**✅ Form Validation:**
- [ ] Zod schema defines all rules
- [ ] VeeValidate handles form state
- [ ] Error messages display correctly
- [ ] Form submits only when valid

**✅ Performance:**
- [ ] Lighthouse Performance: 90+
- [ ] Lighthouse Accessibility: 90+
- [ ] No layout shifts (CLS < 0.1)

### Verification Questions

1. Why does Shadcn copy components instead of npm install?
2. Why validate on BOTH client AND server?
3. What's the difference between LCP, INP, and CLS?

---

## 📅 Day 4 Exercise Options

Pick 1-2 based on interest. Each should take 2-3 hours.

### 4A: User Profile Page

**Goal**: Fetch and display user data with edit functionality.

| Feature | Skills |
|---------|--------|
| Fetch user by ID | `useFetch()`, dynamic routes |
| Profile card UI | Shadcn Card, Avatar |
| Edit form | Zod validation |
| Update API call | `$fetch()` POST |

---

### 4B: Shopping Cart

**Goal**: Product list with cart functionality.

| Feature | Skills |
|---------|--------|
| Product grid | `v-for`, Shadcn Cards |
| Add to cart | Pinia actions |
| Cart sidebar | Computed totals |
| Persist cart | localStorage watch |

---

### 4C: Search with Filters

**Goal**: Searchable list with URL-synced filters.

| Feature | Skills |
|---------|--------|
| Search input | Debounced with VueUse |
| Category filter | Dropdown component |
| URL sync | `useRoute()` query params |
| Loading states | Pending indicator |

---

### 4D: Dark Mode Toggle

**Goal**: Theme switching with persistence.

| Feature | Skills |
|---------|--------|
| Theme store | Pinia |
| Toggle UI | Shadcn Switch |
| CSS variables | Tailwind theming |
| Persist | localStorage |

---

### 4E: Infinite Scroll

**Goal**: Paginated list with scroll loading.

| Feature | Skills |
|---------|--------|
| Initial load | `useFetch()` |
| Load more | VueUse `useInfiniteScroll` |
| Skeleton UI | Loading components |
| Empty/error | State handling |

---

### 4F: Testing Basics

**Goal**: Write unit tests for Vue components and composables.

| Feature | Skills |
|---------|--------|
| Test a composable | Vitest, reactive testing |
| Test a component | Vue Test Utils, mounting |
| Mock API calls | `vi.mock()`, `vi.fn()` |
| Coverage basics | `vitest --coverage` |

> 📖 <a href="https://vitest.dev/" target="_blank">Vitest</a> · <a href="https://test-utils.vuejs.org/" target="_blank">Vue Test Utils</a>

**Example Test:**

```typescript
// composables/__tests__/useCounter.test.ts
import { describe, it, expect } from 'vitest'
import { useCounter } from '../useCounter'

describe('useCounter', () => {
  it('increments count', () => {
    const { count, increment } = useCounter()
    expect(count.value).toBe(0)
    increment()
    expect(count.value).toBe(1)
  })
})
```

---

## 🏆 Capstone Project (Optional)

**Time**: 4-6 hours | **For**: Motivated interns who want a full project

### TaskFlow: Mini Project Management App

Combine everything from Days 1-4 into one cohesive application.

| Feature | Skills Combined |
|---------|-----------------|
| Auth (login/register) | Middleware, Pinia auth store, form validation |
| Dashboard | Shadcn layout, cards, navigation |
| Task CRUD | `useFetch()`, Zod schemas, error handling |
| Task list with filters | Computed, URL params, search |
| Dark mode | Theme store, localStorage |

### Requirements

**✅ Core Features:**
- [ ] Login/Register with form validation
- [ ] Protected dashboard route
- [ ] Create, edit, delete tasks
- [ ] Filter by status (todo/done/all)
- [ ] Persist tasks to localStorage

**✅ Bonus Features:**
- [ ] Dark/light mode toggle
- [ ] Due date with validation
- [ ] Drag-and-drop reordering
- [ ] Lighthouse score 90+

### Project Structure

```
pages/
├── index.vue           # Landing/login
├── register.vue
└── dashboard/
    ├── index.vue       # Task overview
    └── tasks/
        ├── index.vue   # Task list
        └── [id].vue    # Task detail/edit
components/
├── TaskCard.vue
├── TaskForm.vue
└── TaskFilters.vue
stores/
├── auth.ts
└── tasks.ts
```

### Success Criteria

- [ ] All CRUD operations work
- [ ] Forms validate before submit  
- [ ] Errors handled gracefully
- [ ] Works on mobile (responsive)
- [ ] Code is clean and organized

---

## ✅ Final Checklist

Before completing the Frontend Program, verify you can:

| Concept | Can You... |
|---------|------------|
| **Vue Reactivity** | Explain why `.value` is needed in script? |
| **Components** | Pass data down with props, up with emits? |
| **Composables** | Extract shared logic into `use` functions? |
| **Pinia** | Create stores with state, getters, actions? |
| **Nuxt Routing** | Create pages, dynamic routes, middleware? |
| **Data Fetching** | Use `useFetch()` with loading/error states? |
| **Shadcn-Vue** | Add and customize components? |
| **Validation** | Build Zod schemas for forms? |
| **Performance** | Achieve 90+ Lighthouse score? |
| **Security** | Explain `httpOnly` cookies and XSS? |
| **TypeScript** | Write typed props, emits, and refs? |
| **Testing** | Write basic unit tests for composables? |
