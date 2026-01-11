# Frontend for Interns: The AI-Era Way (2026)

> **Welcome!** This guide is designed for you—an intern learning modern frontend development with AI as your coding partner.
>
> **No syntax memorization required.** Focus on understanding concepts and making good decisions.

---

## Table of Contents

1. [How This Course Works](#how-this-course-works)
2. [Day 1: Vue 3 Reactivity](#day-1-vue-3-reactivity)
3. [Day 2: Building Apps with Nuxt](#day-2-building-apps-with-nuxt)
4. [Day 3: Forms & Security](#day-3-forms--security)
5. [Day 4: Your First Real App](#day-4-your-first-real-app)
6. [Quick Claude Prompts](#quick-claude-prompts)
7. [Checklists & Verification](#checklists--verification)

---

## How This Course Works

### 🤝 Your Learning Partner: Claude

You have Claude Code. It knows:
- ✅ All Vue/Nuxt syntax
- ✅ All library APIs (Zod, VeeValidate, Tailwind, etc.)
- ✅ Boilerplate code generation
- ✅ Configuration setup

You learn:
- ✅ **Why** things matter (not what they are)
- ✅ **When** to use each tool (not how it works)
- ✅ **How to judge** generated code (is it good?)
- ✅ **How to spot** problems (security, performance, bugs)

### 🎯 The Learning Loop (Per Topic)

#### Step 1: Understand (15 minutes)
- Read the concept explanation below
- Ask yourself: "Why would I need this?"
- Don't write code yet

#### Step 2: See an Example (10 minutes)
- Ask Claude to show you a simple example
- Read it line-by-line
- Ask: "Why is each line there?"

#### Step 3: Build Something (30 minutes)
- Ask Claude to generate code WITH YOUR REQUIREMENTS
- Review what it generated
- Modify it slightly to understand it better

#### Step 4: Verify You Got It (5 minutes)
- Explain the concept to yourself WITHOUT looking at code
- If you can't → Go back to Step 1

### ❌ Red Flags (You're Doing It Wrong)

- [ ] Copy-pasting Claude code without reading it
- [ ] Skipping to the next topic without understanding current one
- [ ] Ignoring errors (errors are learning!)
- [ ] Not asking "why?" about generated code

### ✅ Green Flags (You're Learning Right)

- [ ] You can explain concepts in your own words
- [ ] You spot bugs in generated code
- [ ] You ask questions about decisions
- [ ] You intentionally break code to understand it better

---

## Day 1: Vue 3 Reactivity

### What You'll Learn Today

By end of today, you'll understand:
- Why Vue updates the page automatically (reactivity)
- How to structure components so they work together
- When to share data between components (state management)
- How to protect routes from unauthorized access

### Concept 1: Reactivity (The Magic of Vue)

#### The Problem
In normal JavaScript, you have to manually update things:

```javascript
// Old way (you have to do everything)
let count = 5
console.log('Count is ' + count)     // Print: "Count is 5"

count = 10
console.log('Count is ' + count)     // Manually print again
```

#### Vue's Solution
Vue watches your data and updates automatically:

```vue
<script setup>
const count = ref(5)
</script>

<template>
  <p>Count is {{ count }}</p>  <!-- Auto-updates when count changes -->
  <button @click="count++">Increase</button>
</template>
```

When you click, `count` changes → Vue sees it → Page updates automatically ✨

#### Why This Matters
- Less code (no manual updates)
- Fewer bugs (harder to forget updates)
- More responsive UI (always in sync)

---

### Task 1.1: Your First Vue Component

**What you'll do**: Create a counter that counts up

**Ask Claude**:
```
Create a Vue 3 component with Composition API that:
- Shows a number starting at 0
- Has a button to increase the number
- Shows if the number is even or odd

Use: ref() for the count, computed() for the even/odd check
```

**Questions to ask yourself** (while reviewing Claude's code):
- [ ] Where does `ref()` go? Why does count need it?
- [ ] Why use `computed()` for even/odd? (Hint: It caches the result)
- [ ] Can you manually change the number in browser DevTools and see the page update?
- [ ] Can you modify it to count by 5 instead of 1?

**Verification**: Can you explain WHY Vue uses `ref()` without looking at the code?

---

### Concept 2: Components Talk to Each Other

#### The Problem
As apps grow, components need to communicate:

```
Parent Component (has the data)
    ↓ sends data down
Child Component (uses the data)
    ↑ sends events up
Parent Component (updates data)
```

#### The Solution: Props & Emits
- **Props**: Parent → Child (one-way)
- **Emits**: Child → Parent (events)

```vue
<!-- Parent -->
<TaskCard
  :title="task.title"
  :completed="task.completed"
  @toggle="toggleTask(task.id)"
/>

<!-- Child (TaskCard) -->
<script setup>
defineProps(['title', 'completed'])
defineEmits(['toggle'])
</script>
```

#### Why This Pattern
- Predictable (data flows one direction)
- Reusable (component works in different places)
- Testable (clear input/output)

---

### Task 1.2: Build a Task Card Component

**What you'll do**: Create a reusable task card

**Before asking Claude**, design it:
- [ ] What data does the parent pass in? (title, description, due date, etc.)
- [ ] What can the user do? (mark done, delete, edit, etc.)
- [ ] What events happen? (completed, deleted, etc.)
- [ ] Can the parent customize the card? (slots)

**Ask Claude**:
```
Create a TaskCard component with:
- Props: title (string), description (string), completed (boolean)
- Events: complete (emit boolean), delete (emit id)
- Show a checkbox to toggle completion status
- Show a delete button
- Show the description only if it's not too long

Make it reusable across different places in the app
```

**Review Claude's code**:
- [ ] Are props read-only? (parents control data)
- [ ] Are events clear? (parent knows what can happen)
- [ ] Could you use this in 3 different parts of an app?

**Your modification**: Change it to add an "edit" button that emits the task data

---

### Concept 3: Shared State (Pinia Stores)

#### The Problem
When many components need the same data, passing props gets messy:

```
CurrentUser needed in:
  - Navbar (show user name)
  - ProfilePage (show user data)
  - SettingsPage (edit user)
  - DashboardPage (personalize content)

Passing props through 5 levels? Nightmare.
```

#### The Solution: Centralized Store (Pinia)

```typescript
// stores/user.ts
export const useUserStore = defineStore('user', () => {
  const user = ref(null)

  async function loadUser() {
    user.value = await fetch('/api/user').then(r => r.json())
  }

  return { user, loadUser }
})

// Use in any component:
const userStore = useUserStore()
const user = userStore.user  // Access from anywhere!
```

#### When to Use Pinia
- Data used in 5+ components
- Data needs to persist across pages
- Global state (current user, theme, settings)

#### When NOT to Use Pinia
- Data only used in 1-2 components
- Data is temporary

---

### Task 1.3: Build a Todo Store

**What you'll do**: Create a store that multiple components can use

**Ask Claude**:
```
Create a Pinia store for todos with:
- State: todos (list of {id, title, completed, dueDate})
- Actions: addTodo, toggleTodo, deleteTodo
- Getters: completedCount, pendingCount

Include an async loadTodos action that fetches from API
```

**Use in components**:
- [ ] TodoForm (add new todo)
- [ ] TodoList (show all todos)
- [ ] TodoStats (show "5/10 completed")

**Verification**: If you add a todo in TodoForm, does it immediately appear in TodoList and update TodoStats?

---

### Concept 4: Route Guards (Protecting Routes)

#### The Problem
Some pages should only be visible to logged-in users:

```
User visits /admin
Without guard: Admin page loads (even if user isn't admin!)
With guard: Check if user is admin → show page or redirect
```

#### The Solution: Route Guards

```typescript
// router/index.ts
router.beforeEach((to, from, next) => {
  if (to.meta.requiresAuth && !userStore.isLoggedIn) {
    return navigateTo('/login')  // Redirect to login
  }
})
```

#### Why It Matters
- Security (unauthorized users can't see protected pages)
- UX (users aren't confused by seeing pages they can't use)
- Business logic (enforce who can do what)

---

### Task 1.4: Protect Routes

**What you'll do**: Make only logged-in users see the dashboard

**Ask Claude**:
```
Create route guards that:
- Require login for /dashboard, /profile, /settings
- Redirect to /login if not authenticated
- Show an error message if user lacks permissions

Use meta: { requiresAuth: true }
```

**Test it**:
- [ ] Try to visit /dashboard without logging in → redirects to login ✓
- [ ] Log in → can visit /dashboard ✓

---

## Day 1 Final Exercise: Mini Todo App

### Build a Complete Todo App with:

**Features**:
- Login form (fake authentication is fine)
- Todo list (shows current user's todos)
- Add todo form
- Mark done / delete
- User navbar (shows current user, logout button)

**What to focus on**:
- [ ] Data flows correctly (parent → child → parent)
- [ ] State is centralized in Pinia
- [ ] Protected routes (can't see /todos without login)
- [ ] Each component is simple and reusable

**Ask Claude for component scaffolding**. Your job is to:
1. Design the architecture first (draw it on paper)
2. Ask Claude to generate the components
3. Review: Does each component have a clear job?
4. Ensure props/emits make sense

**Verification Checklist**:
- [ ] Can you add a todo and see it appear everywhere?
- [ ] Can you log out and get redirected to login?
- [ ] Can you explain why you used Pinia instead of passing props?

---

## Day 2: Building Apps with Nuxt

### What You'll Learn Today

By end of today, you'll understand:
- Why Nuxt apps are faster (server rendering)
- How files become routes automatically
- How to fetch data safely for servers
- How to build layouts that work across pages

### Concept 1: Why Nuxt (Server-Side Rendering)

#### The Problem: Slow Traditional Apps

```
Old way (Single Page App):
1. User visits /users
2. Browser downloads empty HTML
3. JavaScript loads
4. Makes API request (network round trip)
5. Renders the page
Result: Users see blank screen while waiting ❌
```

#### The Solution: Nuxt (Server Rendering)

```
Nuxt way:
1. User visits /users
2. Server runs your code instantly (same machine!)
3. Fetches data (instant, no network delay)
4. Renders HTML with data already included
5. Sends fully-rendered page to browser
Result: Users see content immediately ✅
```

#### Why It Matters
- Users see content faster (better UX)
- Better for search engines (SEO)
- Works without JavaScript (accessibility)

---

### Concept 2: Files Are Routes

#### The Magic
In Nuxt, files in `pages/` automatically become routes:

```
pages/
├── index.vue          →  /
├── about.vue          →  /about
├── blog/
│   ├── index.vue      →  /blog
│   └── [slug].vue     →  /blog/my-post  (dynamic)
```

No configuration needed!

---

### Task 2.1: Create Pages

**What you'll do**: Create a multi-page blog

**Ask Claude**:
```
I'm building a Nuxt app. Create these pages:
- pages/index.vue (homepage)
- pages/about.vue (about page)
- pages/blog/index.vue (blog list)
- pages/blog/[slug].vue (individual post)

Make them simple for now, just show the page name
```

**Review Claude's output**:
- [ ] Do the files match the URL structure?
- [ ] Does `[slug].vue` use `useRoute().params.slug`?
- [ ] Could you add a new page without changing any config?

---

### Concept 3: Fetching Data Safely

#### The Decision: useFetch vs. $fetch vs. useAsyncData

| When | Use | Why |
|------|-----|-----|
| Loading page data | `useFetch()` | SSR-safe, simple |
| Complex fetching | `useAsyncData()` | More control |
| Form submissions | `$fetch()` | One-time requests |

#### Why This Matters
If you fetch wrong, you might:
- Load data twice (server + browser) 💸
- Show data on server, lose it on browser 🐛

---

### Task 2.2: Fetch Data for a Page

**What you'll do**: Load blog posts when page loads

**Ask Claude**:
```
Create a blog posts page that:
- Uses useFetch() to load posts from /api/posts
- Shows loading state while fetching
- Shows error message if fetch fails
- Displays the posts in a list

Make it SSR-safe (don't fetch twice)
```

**Review**:
- [ ] Does it load on the server (fast)?
- [ ] Are you using `useFetch()` not `fetch()`?
- [ ] Does it handle loading state?
- [ ] Does it handle errors?

---

### Concept 4: Layouts (Shared Structure)

#### The Problem
Every page needs: Header, Sidebar, Footer

```
Page 1: Header + Page 1 Content + Sidebar + Footer
Page 2: Header + Page 2 Content + Sidebar + Footer
Page 3: Header + Page 3 Content + Sidebar + Footer
```

Repeating Header/Sidebar/Footer in every page = bad

#### The Solution: Layouts

```vue
<!-- layouts/default.vue -->
<template>
  <Header />
  <div class="main">
    <Sidebar />
    <main>
      <slot />  <!-- Page content goes here -->
    </main>
  </div>
  <Footer />
</template>
```

Now every page automatically gets Header + Sidebar + Footer ✨

---

### Task 2.3: Create a Layout

**What you'll do**: Build a dashboard layout

**Ask Claude**:
```
Create a dashboard layout with:
- Header (show app name, user name, logout button)
- Sidebar (navigation menu: home, posts, settings, admin)
- Main content area
- Footer

Then create pages:
- pages/dashboard/index.vue
- pages/dashboard/posts.vue
- pages/dashboard/settings.vue

Assign them to use the dashboard layout
```

**Review**:
- [ ] Does the header appear on all dashboard pages?
- [ ] Does the sidebar appear on all dashboard pages?
- [ ] Can you change the layout (add/remove header) easily?

---

## Day 2 Final Exercise: Blog Platform

### Build a Blog Platform with:

**Features**:
- Homepage (list of blogs)
- Blog list page (/blog)
- Single blog post (/blog/[slug])
- Admin area (create/edit posts)
- Dashboard layout (header, sidebar, footer)

**Architecture**:
- [ ] Use file-based routing (no config needed!)
- [ ] Use SSR data fetching (useFetch)
- [ ] Use layouts for shared structure
- [ ] Protect admin routes with guards

**Ask Claude for scaffolding**. Your job is to:
1. Decide what routes you need
2. Ask Claude to generate page files
3. Review: Does the layout make sense?
4. Test: Does SSR work (no blank page)?

---

## Day 3: Forms & Security

### What You'll Learn Today

By end of today, you'll understand:
- How to validate forms safely (client + server)
- Why performance matters (metrics that users care about)
- How to spot security vulnerabilities in code
- How to think like an attacker

### Concept 1: Validation (The Security Foundation)

#### The Problem: Attackers Love Forms

```
Attacker's plan:
1. Find a form
2. Open DevTools
3. Delete validation code
4. Submit bad data
5. App accepts it (no server validation!) 💥
```

#### The Solution: Validate TWICE

```
Client: Fast feedback (good UX)
  ↓
Server: Actual protection (can't be bypassed)
```

---

### Task 3.1: Secure Signup Form

**Ask Claude**:
```
Create a signup form with:

Client side:
- Email validation (Zod schema)
- Password: 8+ chars, 1 uppercase, 1 number
- Form error messages (VeeValidate)

Server side:
- Validate same rules again
- Reject if invalid
- Hash password before storing

Show both client and server code
```

**Review Claude's code**:
- [ ] Does client validate before sending?
- [ ] Does server validate again?
- [ ] Are error messages user-friendly?
- [ ] Is the password hashed before storage?

**Test it**:
- [ ] Try to submit invalid email → blocked by client ✓
- [ ] Open DevTools, bypass client validation → server rejects ✓

---

### Concept 2: Performance Metrics

#### The Metrics That Matter

| Metric | Target | What It Means |
|--------|--------|--------------|
| **LCP** | ≤2.5s | How fast until users see content |
| **INP** | ≤200ms | How responsive to clicks |
| **CLS** | ≤0.1 | Layout doesn't shift around |

#### Why It Matters
- 53% of users leave sites taking >3 seconds
- Slow apps = fewer conversions
- Performance = ranking factor in Google

---

### Task 3.2: Measure Your App

**What you'll do**: Check your app's performance

```bash
# Install Lighthouse CLI
npm install -g lighthouse

# Measure your app
lighthouse http://localhost:3000 --view
```

**What you'll see**:
- Score (0-100)
- LCP, INP, CLS metrics
- Issues to fix

**Your task**:
- [ ] Run Lighthouse on your blog app
- [ ] Find the 3 slowest things
- [ ] Ask Claude: "How do I fix slow LCP?"
- [ ] Implement 1 fix
- [ ] Measure again → Did it improve?

---

### Concept 3: Security Vulnerabilities

#### Vulnerability #1: XSS (Code Injection)

```typescript
// Attacker writes: <img src=x onerror="stealToken()">
// Your code: <div v-html="userComment"></div>
// Result: Code runs! Token stolen! 💥
```

**The Fix**: Never use `v-html` with user input

```vue
<!-- ❌ DANGEROUS -->
<div v-html="userComment"></div>

<!-- ✅ SAFE (Vue escapes it) -->
<div>{{ userComment }}</div>
```

#### Vulnerability #2: Authorization Bypass

```typescript
// User Bob tries to access: /api/account/alice-id
// Your code doesn't check: Is this Bob's account?
// Result: Bob sees Alice's data! 💥
```

**The Fix**: Always check ownership on SERVER

```typescript
const result = await schema.parseAsync(req.body)
if (result.success) {
  // Check: Does current user own this account?
  if (account.userId !== req.user.id) {
    throw createError({ status: 403 })  // Forbidden
  }
}
```

---

### Task 3.3: Find & Fix Vulnerabilities

**Ask Claude**:
```
Review this code for security issues:

[Include the comment system code, todo deletion code, etc.]

What are the vulnerabilities? How do I fix them?
```

**Your job**: Understand each issue, not just fix it

- [ ] Can I explain the attack?
- [ ] Can I explain why it works?
- [ ] Can I explain how the fix prevents it?

---

## Day 3 Final Exercise: Secure Todo App

### Build a Todo App with Proper Security:

**Features**:
- User login (with validation)
- Create/read/update/delete todos
- Each user only sees their todos
- Private todos (only owner can access)

**Security Checklist**:
- [ ] Client-side validation with Zod
- [ ] Server-side validation with Zod
- [ ] Permission checks (user can only edit their todos)
- [ ] No XSS vulnerabilities
- [ ] No authorization bypass

**Ask Claude for scaffolding**. Your job is to:
1. Design the data model (what does a todo need?)
2. Ask Claude for components + API
3. **Review every line** for security issues
4. Test: Can you access other users' todos? (should be no)

---

## Day 4: Your First Real App

### What You'll Do

No more guided exercises. You design, you build, you judge.

### The Assignment

**Build an app of your choice**:
- Todo manager
- Note taker
- Bookmark collector
- Recipe tracker
- Expense tracker
- Whatever interests you!

### What You'll Focus On

#### 1. Architecture
Ask yourself BEFORE coding:
- [ ] What pages do I need?
- [ ] What data needs to be shared?
- [ ] What routes need protection?
- [ ] Where should state live?

#### 2. Security
- [ ] Validate all user input (client + server)
- [ ] Check permissions on server
- [ ] No XSS vulnerabilities
- [ ] No authorization bypass

#### 3. Performance
- [ ] Run Lighthouse
- [ ] Target: 90+ score
- [ ] Optimize images, bundle, etc.

#### 4. Code Quality
Ask yourself after coding:
- [ ] Can a new dev understand this?
- [ ] Are components simple?
- [ ] Do props/events make sense?
- [ ] Are edge cases handled?

### How to Build It

1. **Design Phase** (1 hour)
   - Draw the app on paper
   - List features
   - Sketch pages/components
   - Design data model

2. **Scaffolding Phase** (1 hour)
   - Ask Claude for component structure
   - Ask Claude for page files
   - Set up routing

3. **Feature Building** (2-3 hours)
   - Build one feature at a time
   - Test as you go
   - Ask Claude for help with syntax

4. **Review & Optimize** (1-2 hours)
   - Code review (find issues)
   - Security audit
   - Performance check
   - Fix issues found

### Questions to Ask Claude

```
"Build a [app] with these features: [list]"
Claude: [scaffolds everything]

"Create a component for [specific thing]"
Claude: [component code]

"How do I [specific task]?"
Claude: [solution]

"Review this code for [security/performance/type issues]"
Claude: [detailed review]

"Fix the [specific issue]"
Claude: [fixed code]
```

### Success Criteria

Your app should have:

- [ ] 0 critical security issues
- [ ] 90+ Lighthouse score
- [ ] Clear component structure
- [ ] Working login/auth
- [ ] All user input validated (client + server)
- [ ] Proper error handling
- [ ] You can explain every design decision

---

## Quick Claude Prompts

### Copy-Paste These When You Need Help

#### Component Generation
```
Create a Vue component for [thing] that:
- Shows [what it displays]
- Does [what actions]
- Accepts props: [list]
- Emits events: [list]

Use TypeScript and Composition API
```

#### Page Creation
```
I'm building a Nuxt app. Create a page for [what]:
- URL: [path]
- Shows: [content]
- Can do: [actions]
- Uses SSR fetching

Make it use useFetch() for data
```

#### Form Creation
```
Create a form with:
- Fields: [list with types]
- Validation: [rules]
- Submit: [what happens]

Use Zod for schema and VeeValidate for form handling
```

#### API Route
```
Create a server API route for [what]:
- Accepts: [request body structure]
- Does: [logic]
- Returns: [response structure]
- Security: [checks needed]

Include validation with Zod
```

#### Store Creation
```
Create a Pinia store for [what]:
- State: [what data]
- Actions: [what functions]
- Getters: [what computed values]

Use Composition API style
```

#### Layout Creation
```
Create a layout with:
- Header: [content]
- Sidebar: [content]
- Footer: [content]
- Main content: [area for pages]

Make it work with definePageMeta() for assigning pages
```

#### Security Review
```
Review this code for security issues:
[paste code]

What are the vulnerabilities?
How do I fix them?
Why does each fix work?
```

#### Performance Optimization
```
My app is slow ([metric] is [value]).
How do I improve [metric]?

Context: [describe the issue - large images, heavy components, etc.]
```

---

## Checklists & Verification

### Daily Verification: Can You Explain It?

#### Day 1: Reactivity
- [ ] What does `ref()` do? (no looking at code!)
- [ ] Why use `computed()` instead of a function?
- [ ] How do parent and child components talk?
- [ ] When would you use Pinia?
- [ ] Why do route guards matter?

#### Day 2: Nuxt
- [ ] How are files converted to routes?
- [ ] Why is server rendering faster?
- [ ] What's the difference between `useFetch()` and `$fetch()`?
- [ ] What problem does a layout solve?

#### Day 3: Security
- [ ] How would you attack this form?
- [ ] Why validate client AND server?
- [ ] What's an XSS vulnerability?
- [ ] How do you prevent authorization bypass?
- [ ] What are the Core Web Vitals?

### Code Review Checklist

Before submitting code, ask:

```markdown
## Security
- [ ] All user input validated (Zod)?
- [ ] Permissions checked on server?
- [ ] No v-html with user content?
- [ ] Passwords hashed?

## Performance
- [ ] No huge images without optimization?
- [ ] No N+1 queries?
- [ ] Lightning score checked?

## Architecture
- [ ] Components have clear jobs?
- [ ] Props/events make sense?
- [ ] State in right place (component vs. store)?
- [ ] No prop drilling (5+ levels)?

## Code Quality
- [ ] Any `any` types? (no, use proper types!)
- [ ] Is error handling complete?
- [ ] Can a new dev understand this?
- [ ] Are there edge cases?
```

### Learning Checklist

Before moving to the next topic:

- [ ] Can you explain without looking at code?
- [ ] Can you write a simple example from memory?
- [ ] Can you spot bugs in someone else's code?
- [ ] Did you make intentional mistakes and fix them?

If NO to any: **Go back and re-review** ⚠️

---

## Resources You'll Need

### Official Documentation (Don't Memorize!)
- **Vue 3**: https://vuejs.org/guide
- **Nuxt**: https://nuxt.com/docs
- **Pinia**: https://pinia.vuejs.org
- **Tailwind**: https://tailwindcss.com
- **Zod**: https://zod.dev
- **Shadcn-Vue**: https://www.shadcn-vue.com

### Tools You'll Use
- **VSCode** + Prettier (code formatting)
- **Chrome DevTools** (debugging)
- **Lighthouse** (performance)
- **Claude Code** (your partner!)

---

## Common Questions

### "Won't I forget the API if I don't memorize it?"
No! Real developers don't memorize APIs. You:
1. Know the concept
2. Look it up when needed
3. Ask Claude for syntax
4. Review the generated code

That's the real skill.

### "What if Claude generates wrong code?"
Perfect learning moment! You:
1. Test it (does it work?)
2. Debug it (what's wrong?)
3. Review it (why is it wrong?)
4. Ask Claude to fix it
5. Learn why it failed

### "How do I know if I'm learning?"
You're learning when:
- [ ] You can explain concepts to others
- [ ] You spot bugs without running code
- [ ] You make architectural decisions
- [ ] You ask "why" questions
- [ ] You review code critically

### "What if I get stuck?"
1. Read the concept again (might be missing context)
2. Ask Claude to explain it differently
3. Ask a mentor/teacher
4. Try a different approach
5. Take a break and come back

Don't give up. Confusion = learning happening 🧠

---

## Mindset for Success

### What Changes in AI Era

**Old Way** (Memorize → Apply)
- Learn all Vue APIs
- Learn all Nuxt patterns
- Learn all Tailwind classes
- Build apps
❌ Slower, more to memorize

**New Way** (Understand → Delegate → Judge)
- Understand why Vue uses reactivity
- Understand when to use Nuxt
- Understand design systems
- Ask Claude for syntax/boilerplate
- Review and improve
✅ Faster, more thoughtful

### Your Superpower

Your job isn't to write code. Your job is to:

1. **Understand** the problem
2. **Design** a solution
3. **Ask** Claude to implement
4. **Review** what it generates
5. **Judge** if it's good
6. **Improve** if needed

That's the real skill. Code generation is easy. Judgment is hard.

### The Mindset

Think like this:

> "I don't need to write this code. I need to understand if this code is right."

---

## Wrap-Up: Your Learning Path

### This Week
- [ ] Day 1: Vue 3 Reactivity (understand concepts)
- [ ] Day 2: Nuxt (understand SSR)
- [ ] Day 3: Forms & Security (understand threats)
- [ ] Day 4: Your First App (put it all together)

### Next Steps
- [ ] Build small projects
- [ ] Review others' code
- [ ] Ask Claude for hard parts
- [ ] Teach others what you learned
- [ ] Stay curious

### The Goal

By the end of this program:

You won't memorize APIs.
You won't write boilerplate.
You won't know all syntax.

**But you will**:
- Understand how apps work
- Design good architecture
- Spot security issues
- Optimize for performance
- Review code critically
- Build real apps with AI

---

## Questions? Need Help?

- **If confused about a concept**: Re-read it + ask Claude to explain differently
- **If stuck on a task**: Ask Claude for help with a clear prompt
- **If don't understand generated code**: Read line-by-line + ask why each line exists
- **If unsure about architecture**: Draw it on paper first, then ask Claude

---

**Good luck! You've got this. Ask Claude anything. Review everything. Think deeply.** 🚀

---

**Version**: 1.0 - Intern Friendly Edition
**Date**: January 2026
**Next Steps**: Start with Day 1, take your time, ask questions!
