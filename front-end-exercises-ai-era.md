# Frontend Exercises (AI-Era Edition)

> **For use with**: `front-end-ai-era.md` curriculum
> **Focus**: Decision-making, code review, security/performance judgment
> **Not focus**: Syntax memorization, API reference

---

## Overview

These exercises are designed for the **3-phase learning cycle**:
1. **Understand** (20 min): Read concept, don't code
2. **Generate & Review** (30 min): Ask Claude, review answer line-by-line
3. **Hands-On** (30+ min): Build with Claude, make improvements

Each exercise includes:
- ✅ Learning objectives
- 📝 Starter code (sometimes)
- 🤖 Claude prompts to use
- 🔍 Code review checklist
- 🎯 Success criteria

---

## Day 1: Vue 3 Core Exercises

### Exercise 1.1: Understanding Reactivity

**Objective**: Understand WHY Vue uses reactivity, not just WHAT `ref()` does

#### Phase 1: Understand (20 min)

Read the concept in `front-end-ai-era.md` → "Composition API: Why Reactivity?"

Then answer these questions WITHOUT looking at code:
- [ ] What problem does reactivity solve?
- [ ] Why can't you just use regular JavaScript variables?
- [ ] What's the difference between `ref()` and `reactive()`?
- [ ] When would you use each one?

Write your answers in a document. Share with a mentor for feedback.

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Create a simple React counter component, then create the same thing in Vue with ref().
Show me the differences in how reactivity works.
Explain each line of the Vue code.
```

Review Claude's response:
- [ ] Do you understand why `.value` is needed?
- [ ] Can you explain what "reactive tracking" means?
- [ ] Why does Vue re-render when `count.value` changes?
- [ ] Where would you use `reactive()` instead of `ref()`?

#### Phase 3: Hands-On (45 min)

**Build**: A todo item component

Requirements:
- [ ] Single todo with title, completed status
- [ ] Toggle button to mark complete/incomplete
- [ ] Delete button
- [ ] Show badge: "Done" if completed

Ask Claude:
```
Create a Vue component for a todo item:
- Props: todo (object with id, title, completed)
- Events: toggle, delete
- Badge showing "Done" if completed
Use ref() if needed for component state.
```

Review Claude's code:
- [ ] Where is state (ref)? Where are props?
- [ ] Why use props for todo data (not ref)?
- [ ] When would you use ref in a todo item?
- [ ] How does reactivity help here?

**Make this intentional mistake and fix it**:
```javascript
// ❌ WRONG: Mutating prop directly
props.todo.completed = true

// ✅ RIGHT: Emit event to parent
emit('toggle', props.todo.id)
```

**Success**: Component works, you can explain why each line exists.

---

### Exercise 1.2: Component API Design

**Objective**: Design component contracts (props, emits, slots) BEFORE coding

#### Phase 1: Understand (20 min)

Scenario: You're building a `Card` component

Sketch your design:
- What props should it accept? (title, description, etc.)
- What events should it emit?
- What slots does it need?
- Can the parent customize it?

Write your design on paper. Discuss with mentor.

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
I'm designing a Card component. Here's what I want:
- Show a title
- Show content
- Optional footer with action buttons
- Can customize the background color

What should my props be?
What events should I emit?
What slots do I need?
```

Review Claude's suggestions:
- [ ] Does the design make sense?
- [ ] Did Claude miss anything?
- [ ] Could the parent use this component?
- [ ] Is the API clear?

#### Phase 3: Hands-On (45 min)

**Build**: A Card component with your design

Ask Claude (with your design):
```
Create a Card component with:
[Paste your design]

Make the component type-safe with TypeScript.
```

Review Claude's code:
- [ ] Are props properly typed?
- [ ] Are emits properly typed?
- [ ] Are slots flexible enough?
- [ ] Could a new dev use this component?

**Test it**: Use your Card component 3 different ways:
```vue
<!-- Card 1: Simple -->
<Card title="Hello">
  <p>World</p>
</Card>

<!-- Card 2: With footer -->
<Card title="Actions">
  <p>Click button</p>
  <template #footer>
    <button>Save</button>
  </template>
</Card>

<!-- Card 3: Custom color -->
<Card title="Special" bg-color="blue">
  <p>Custom background</p>
</Card>
```

**Success**: Component works in 3+ different ways, design is clear.

---

### Exercise 1.3: Composables vs. Props

**Objective**: Decide WHEN to extract logic into composables

#### Phase 1: Understand (20 min)

Scenario: You have form validation logic. You use it in:
- Signup form
- Login form
- Profile form

Question: Should this be a composable or a prop?

Answer:
- [ ] Why would you extract it?
- [ ] What's the benefit?
- [ ] When would you NOT extract it?

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
I have form validation logic used in 3 forms:
- Signup (email, password, confirm password)
- Login (email, password)
- Profile (name, email, bio)

Should this be a composable or prop?
Show me both approaches.
What are the trade-offs?
```

Review Claude's response:
- [ ] Which approach is better? Why?
- [ ] When would you use composable vs. prop?
- [ ] What's the difference in reusability?

#### Phase 3: Hands-On (45 min)

**Extract**: Create a `useForm` composable

Ask Claude:
```
Create a composable for form handling:
- Takes initial values
- Tracks form state (values, errors)
- Has validate() function
- Has reset() function
- Returns { values, errors, validate, reset }

Then use it in 2 different forms.
```

Review Claude's code:
- [ ] Can you use it in both forms?
- [ ] Is the interface clean?
- [ ] Could you use it in a third form?

**Success**: Composable works in multiple forms, reduces code duplication.

---

### Exercise 1.4: Pinia State Management Decision

**Objective**: Decide WHEN to use Pinia (centralize state) vs. keep local

#### Phase 1: Understand (20 min)

Scenario: You're building a todo app. Where should state live?

Analyze each state:
```
- Current user → ?
- Todo list → ?
- Search query → ?
- UI modal open/closed → ?
- Form draft → ?
```

For each: Should it be in Pinia (global) or local (component)?

Answer:
- Current user: Global (needed everywhere)
- Todo list: ? (Where's it used?)
- Search query: ? (How many components?)
- Modal state: ? (Just one component?)
- Form draft: ? (Local to form)

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
I'm building a todo app. Here's my state:
[List all state variables]

Which should be in Pinia? Which should be local?
Explain the trade-offs.
```

Review Claude's suggestions:
- [ ] Does centralization make sense?
- [ ] Would you change anything?
- [ ] What's the pattern?

#### Phase 3: Hands-On (60 min)

**Build**: Todo app with Pinia store

Ask Claude:
```
Create a Pinia store for todos with:
- State: todos (array), loading, error
- Getter: completedCount
- Action: loadTodos, addTodo, completeTodo, deleteTodo

Then use it in 3 components:
- TodoList (displays todos)
- AddTodoForm (adds todo)
- StatsCard (shows completed count)
```

Review Claude's code:
- [ ] Does store make sense?
- [ ] Can components access it easily?
- [ ] Is loading/error handled?
- [ ] Could you test this?

**Test it**:
- [ ] Add a todo in one component
- [ ] See it appear in all components
- [ ] Delete from one component
- [ ] Stats update everywhere

**Success**: State is shared properly, UI stays in sync.

---

### Exercise 1.5: Route Protection

**Objective**: Design security using guards (not client-side checks)

#### Phase 1: Understand (20 min)

Scenario: Your app has:
- Public pages: `/`, `/about`
- Protected pages: `/dashboard`, `/profile`, `/settings`
- Admin pages: `/admin`, `/analytics`

Question: How do you prevent unauthorized access?

Think about:
- [ ] Can you check auth on client only? Why not?
- [ ] Where should the real check happen?
- [ ] What's the guard pattern?

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Design route protection for:
- Public pages (no check)
- Protected pages (must be logged in)
- Admin pages (must be admin)

Show me the guard pattern.
Explain why it's secure.
```

Review Claude's response:
- [ ] Is the pattern clear?
- [ ] How do you mark routes as protected?
- [ ] What happens if someone tries to bypass?

#### Phase 3: Hands-On (45 min)

**Build**: Route guards

Ask Claude:
```
Create route guards that:
1. Redirect unauthenticated users to /login
2. Redirect non-admins away from /admin
3. Allow only the owner to see /profile/:id

Show me:
- Guard code
- How to use it (meta: { requiresAuth })
- How to handle redirect
```

Review Claude's code:
- [ ] Does it protect the routes?
- [ ] Could someone bypass it?
- [ ] Is the redirect smooth?

**Test it**: Try to access protected route without login. Does it redirect?

**Success**: Routes are protected, security is server-side aware.

---

## Day 2: Nuxt 3 + Architecture Exercises

### Exercise 2.1: SSR Implications

**Objective**: Understand why SSR matters and when to use `useFetch` vs. `$fetch`

#### Phase 1: Understand (20 min)

Read: "SSR: Server vs. Client" in `front-end-ai-era.md`

Questions:
- [ ] What's the difference between SSR and CSR?
- [ ] Why is SSR faster?
- [ ] When would server and browser BOTH fetch data?
- [ ] How do you prevent double-fetching?

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Explain the SSR problem:
- Without SSR safe fetching
- With useFetch() solution

Show me:
1. What happens on server (first paint)
2. What happens on browser (hydration)
3. Why double-fetching is bad
```

Review:
- [ ] Do you understand the race condition?
- [ ] Why is `useFetch()` different from `$fetch()`?
- [ ] When do you use each?

#### Phase 3: Hands-On (45 min)

**Build**: A page that fetches data

Requirements:
- Page `/users` that displays user list
- Data loaded on server (not in browser)
- Use `useFetch()` (SSR-safe)
- Handle loading state
- Handle error state

Ask Claude:
```
Create a /users page in Nuxt:
- Use useFetch() to load from /api/users
- Display in a table
- Show loading state while fetching
- Show error if it fails

Explain why useFetch() is better than $fetch() here.
```

Review Claude's code:
- [ ] Is it SSR-safe?
- [ ] Does loading state work?
- [ ] Can you see the problem with $fetch()?

**Hands-on**: Change to `$fetch()` and observe:
- [ ] What happens on server?
- [ ] What happens on browser?
- [ ] Do you see hydration mismatch?

**Success**: Understand WHY `useFetch()` is needed.

---

### Exercise 2.2: Layouts & Middleware Architecture

**Objective**: Design app structure (layouts, middleware, pages)

#### Phase 1: Understand (20 min)

Scenario: Building an app with:
- Public pages (homepage, about)
- Auth pages (login, signup)
- Protected pages (dashboard, profile, settings)
- Admin pages (users, reports)

Question: What layouts and middleware do you need?

Sketch:
- [ ] How many layouts? What goes in each?
- [ ] What middleware do you need?
- [ ] How do pages use them?

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Design the structure for my app:
- Public pages (no navbar)
- Auth pages (centered login form)
- User pages (navbar + sidebar + content)
- Admin pages (admin navbar + sidebar)

Show me:
- Layouts (what goes where)
- Middleware (auth checks)
- How pages reference them
```

Review:
- [ ] Does this structure make sense?
- [ ] Could you add a new page easily?
- [ ] What's the pattern?

#### Phase 3: Hands-On (60 min)

**Build**: Multi-layout app structure

Ask Claude:
```
Create directory structure with:
1. layouts/default.vue (navbar + content)
2. layouts/auth.vue (centered form)
3. middleware/auth.ts (check if logged in)
4. pages/
   - index.vue (public)
   - login.vue (auth layout)
   - dashboard.vue (protected)
   - admin/users.vue (admin protected)

Show how each page uses its layout and middleware.
```

Review:
- [ ] Do layouts wrap pages correctly?
- [ ] Do guards protect routes?
- [ ] Could you add a new page?

**Success**: Structure is clear, easy to extend.

---

### Exercise 2.3: Component Composition with Shadcn

**Objective**: Build UI using Shadcn components and Tailwind

#### Phase 1: Understand (20 min)

Understand:
- [ ] What is Shadcn?
- [ ] Why copy-paste instead of npm install?
- [ ] When do you customize components?
- [ ] How does Tailwind styling work?

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
I want to build a form with:
- Email input (validation)
- Password input (strength indicator)
- Submit button
- Error messages

Using Shadcn and Tailwind:
1. What Shadcn components do I need?
2. How do I customize them?
3. Where does Tailwind come in?
```

Review:
- [ ] Do you understand the component structure?
- [ ] How would you add more fields?
- [ ] Where's the validation logic?

#### Phase 3: Hands-On (60 min)

**Build**: A dashboard with Shadcn

Ask Claude:
```
Create a dashboard page with:
1. Header (title, user menu)
2. Sidebar (navigation)
3. Main content area with:
   - Cards showing stats
   - A table of data
   - Modal for actions

Use Shadcn components for:
- Card
- Button
- Input
- Table
- Dialog/Modal
- DropdownMenu

Style with Tailwind.
```

Review Claude's code:
- [ ] Does it look professional?
- [ ] Could you customize colors?
- [ ] Is it responsive?

**Customize**: Change the color scheme using Tailwind

**Success**: Dashboard is built with composable components.

---

## Day 3: Security & Performance Exercises

### Exercise 3.1: Security Threat Modeling

**Objective**: Think like an attacker, find vulnerabilities

#### Phase 1: Understand (20 min)

Read: "Security: Thinking Like an Attacker" in `front-end-ai-era.md`

Understand:
- [ ] What's an XSS attack?
- [ ] How does authorization bypass work?
- [ ] Why validate on client AND server?

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
For each attack, explain:
1. XSS (Cross-Site Scripting)
   - How does the attack work?
   - What's the impact?
   - How do you prevent it?

2. Authorization Bypass
   - How would you delete another user's data?
   - How do you prevent it?

3. Weak Validation
   - How do you bypass client-side validation?
   - Why does server validation matter?
```

Review Claude's response:
- [ ] Can you explain each attack in your own words?
- [ ] Do you understand the impact?

#### Phase 3: Hands-On (60 min)

**Code Review**: Find vulnerabilities in given code

Given:
```vue
<!-- Component: CommentDisplay.vue -->
<script setup>
const comment = ref('')
const comments = ref([])

const addComment = () => {
  comments.value.push(comment.value)
  comment.value = ''
}
</script>

<template>
  <input v-model="comment" placeholder="Add comment..." />
  <button @click="addComment">Submit</button>

  <div v-for="c in comments" :key="c">
    <p v-html="c"></p>  <!-- Vulnerability! -->
  </div>
</template>
```

**Your task**:
- [ ] Find the vulnerability
- [ ] Explain the attack
- [ ] Propose the fix
- [ ] Why does it work?

Ask Claude:
```
This component has a security vulnerability.
1. Find it
2. Explain how to exploit it
3. Show me the fix
```

Review Claude's analysis:
- [ ] Did you find it?
- [ ] Do you understand the attack?
- [ ] Does the fix work?

**Build**: Secure version with validation

Ask Claude:
```
Rewrite the component to be secure:
1. Use Zod validation (no HTML/script tags)
2. Never use v-html
3. Add server-side validation

Show me both versions side-by-side.
```

**Success**: You can spot XSS, know how to fix it.

---

### Exercise 3.2: Form Validation (Client + Server)

**Objective**: Understand why validate BOTH sides, not just one

#### Phase 1: Understand (20 min)

Questions:
- [ ] Why is client validation not enough?
- [ ] How would you bypass client validation?
- [ ] Why validate on server?
- [ ] What about performance?

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Show me why client-only validation is insecure:
1. How does an attacker bypass client validation?
2. Show DevTools trick to submit bad data
3. Why server validation prevents this

Then show:
- Client validation (Zod + VeeValidate)
- Server validation (same Zod schema)
- How they work together
```

Review:
- [ ] Understand the attack?
- [ ] See why both are needed?

#### Phase 3: Hands-On (60 min)

**Build**: Secure form with validation both sides

Requirements:
- Email must be valid email
- Password must be: 8+ chars, uppercase, number, special char
- Confirm password must match
- Client validation (fast feedback)
- Server validation (actual protection)

Ask Claude:
```
Create a secure signup form:
1. Zod schema for validation
2. Client: VeeValidate + Zod
3. Server: API route validates with Zod

Show me:
- How to validate on both sides
- Error handling
- What happens if validation fails

Then explain why this is secure.
```

Review Claude's code:
- [ ] Is validation strong?
- [ ] Can you bypass it in DevTools?
- [ ] Does server check work?

**Test it**: Try to bypass validation in DevTools console. What happens?

**Success**: Understand why BOTH validations matter.

---

### Exercise 3.3: Performance Trade-off Analysis

**Objective**: Decide performance optimization trade-offs

#### Phase 1: Understand (20 min)

Read: "Performance: Understanding Trade-Offs" in `front-end-ai-era.md`

Questions:
- [ ] What's eager loading vs. lazy loading?
- [ ] What's the trade-off?
- [ ] When do you use each?
- [ ] How do you measure impact?

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Show me performance trade-offs:

1. Hero image:
   - Eager load: Fast LCP, large bundle
   - Lazy load: Small bundle, slower first paint
   When would you choose each?

2. Heavy component (chart library):
   - Eager: Available immediately
   - Lazy: Faster initial load
   When would you choose each?

3. Large list (1000 items):
   - Render all: Simple code
   - Virtual scroll: Smaller DOM
   What are the trade-offs?
```

Review:
- [ ] Understand each trade-off?
- [ ] Can you make decisions?

#### Phase 3: Hands-On (60 min)

**Audit**: Slow app (45 Lighthouse score)

Given: A slow Nuxt app

Your task:
1. Run Lighthouse (measure baseline)
2. Identify 3 bottlenecks
3. Choose 1-2 to fix
4. Measure improvement
5. Document what you learned

Ask Claude:
```
My app has these Lighthouse scores:
- Performance: 45
- LCP: 5.0s
- INP: 300ms
- CLS: 0.2

[Paste component code]

1. What's the biggest issue?
2. How would you fix it?
3. What's the trade-off?
4. Estimate the impact
```

Review Claude's suggestions:
- [ ] Do they make sense?
- [ ] What's the trade-off?
- [ ] Is it worth implementing?

**Implement**: Apply 1-2 fixes

Ask Claude:
```
Optimize:
1. Hero image (5MB PNG)
2. Heavy chart library
3. Large list of items

Show me the code changes.
```

Review:
- [ ] Does it work?
- [ ] What changed?
- [ ] Why does it work?

**Measure**: Run Lighthouse again

Document:
- [ ] Time savings
- [ ] Trade-offs made
- [ ] What you learned

**Success**: Can reason about performance optimizations.

---

### Exercise 3.4: Code Review Workshop

**Objective**: Review AI-generated code for bugs and issues

#### Phase 1: Understand (15 min)

Understand code review checklist:
- [ ] Security (validation, authorization)
- [ ] Performance (N+1 queries, re-renders)
- [ ] Type safety (proper interfaces)
- [ ] Edge cases (empty list, timeout)

#### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Generate a user list component:
- Fetch users from API
- Display in table
- Search filter
- Delete action

Then show me:
1. What could go wrong?
2. Edge cases to handle
3. Security issues
4. Performance issues
```

Review Claude's response:
- [ ] Do you agree with the issues?
- [ ] Did Claude miss anything?

#### Phase 3: Hands-On (60 min)

**Review**: Claude-generated code

Ask Claude:
```
Create a user profile component:
- Fetch user from /api/users/:id
- Display profile
- Edit form
- Delete account

I'll review your code.
```

Your code review checklist:
- [ ] **Security**: Can I access other users' profiles?
- [ ] **Validation**: Is API response validated?
- [ ] **Errors**: What if API fails?
- [ ] **Loading**: Is loading state shown?
- [ ] **Types**: Are types correct?
- [ ] **Edge cases**: Empty fields? Null values?

Create GitHub-style code comments:

```typescript
// ❌ Security Issue: No authorization check
// User Bob can view Alice's profile by changing URL
// Fix: Check on server that user owns profile

// ❌ Edge case: What if user doesn't exist?
// API returns 404, but component crashes
// Fix: Handle error state, show "User not found"

// ✅ Good: API response validated with Zod
// Data is type-safe
```

Ask Claude:
```
I found these issues in your code:
[List issues]

Fix them, please. Explain why each fix matters.
```

Review fixes:
- [ ] Do they address the issues?
- [ ] Are there new issues?
- [ ] Is the code better?

**Success**: Can review code like a senior developer.

---

## Day 4: Capstone Project

### Exercise 4: Design & Build Your App

**Objective**: Apply everything you learned to build a real app

#### Phase 1: Design (1 hour)

Design YOUR app idea:

Propose:
- [ ] App name
- [ ] What problem does it solve?
- [ ] Key features (3-5)
- [ ] Users

Document:
```markdown
## App: [Name]

### Problem
[What problem does it solve?]

### Features
- Feature 1
- Feature 2
- Feature 3

### Architecture
- Components (rough sketch)
- Stores (what state is needed?)
- Routes (what pages?)
- Security (what do we protect?)
- Performance (what optimizations?)
```

Ask mentor for feedback. Refine design.

#### Phase 2: Build (4 hours)

Ask Claude for scaffolding:
```
Build a [app name] app with:
- Tech stack: Nuxt 3, Pinia, Tailwind, Shadcn
- Features: [your features]
- Structure: [your architecture]

Generate:
1. Directory structure
2. 3 key components
3. Pinia store
4. 2 pages
```

Build incrementally:
- [ ] Get scaffolding working
- [ ] Add components one by one
- [ ] Test each feature
- [ ] Ask Claude for help when needed

**Review as you go**:
- [ ] Does the code make sense?
- [ ] Could you refactor it?
- [ ] Are there security issues?
- [ ] Is it performant?

#### Phase 3: Security Audit (45 min)

Check:
- [ ] User inputs validated (Zod)
- [ ] Permissions checked on server
- [ ] No XSS vulnerabilities
- [ ] No authorization bypass
- [ ] Proper error handling

Ask Claude:
```
Security audit my app:
[Paste key files]

Check for:
1. Input validation
2. Authorization checks
3. XSS vulnerabilities
4. Error exposure
```

Fix any issues found.

#### Phase 4: Performance Optimization (45 min)

Measure:
```bash
npm run build
lighthouse http://localhost:3000 --view
```

Baseline Lighthouse scores:
- [ ] Performance: ____
- [ ] Accessibility: ____
- [ ] Best Practices: ____
- [ ] SEO: ____

Optimize:
- [ ] Identify issues
- [ ] Fix top 3 issues
- [ ] Measure again

Ask Claude:
```
My Lighthouse shows:
[Paste scores]

Top issues:
[List issues]

How would you fix them?
```

Fix and re-measure. Target: 90+ Performance.

#### Phase 5: Code Quality Review (30 min)

Final checklist:
- [ ] Types correct (no `any`)
- [ ] Components clean
- [ ] Stores well-organized
- [ ] No console errors
- [ ] Responsive (test on phone)
- [ ] Accessible (keyboard nav)
- [ ] Can explain every part

Ask mentor to review:
- [ ] Design makes sense?
- [ ] Code is clean?
- [ ] Features work?
- [ ] Ready to show?

---

## Evaluation Rubric

### Code Quality (25 points)
- [ ] Types correct, no `any` (5 points)
- [ ] Components clean and reusable (5 points)
- [ ] No console errors (5 points)
- [ ] Well-organized file structure (5 points)
- [ ] Uses best practices (5 points)

### Security (25 points)
- [ ] Input validation with Zod (5 points)
- [ ] Authorization checks on server (5 points)
- [ ] No XSS vulnerabilities (5 points)
- [ ] Error handling proper (5 points)
- [ ] No data exposure (5 points)

### Performance (25 points)
- [ ] Lighthouse Performance: 90+ (10 points)
- [ ] Images optimized (5 points)
- [ ] Components lazy-loaded (5 points)
- [ ] No N+1 queries (5 points)

### Functionality (25 points)
- [ ] All features work (10 points)
- [ ] Responsive design (5 points)
- [ ] Accessible (keyboard nav) (5 points)
- [ ] Can explain architecture (5 points)

### Total: 100 points

**Passing**: 70+ points
**Good**: 80+ points
**Excellent**: 90+ points

---

## Tips for Success

### ✅ Do This
- [ ] Follow 3-phase cycle (Understand → Generate → Hands-On)
- [ ] Review Claude's code before using it
- [ ] Ask "why" for every line
- [ ] Make intentional mistakes and debug
- [ ] Document what you learned
- [ ] Show mentor your progress

### ❌ Don't Do This
- [ ] Copy-paste Claude code without reading
- [ ] Move to next exercise without understanding
- [ ] Skip error handling
- [ ] Ignore security warnings
- [ ] Test only happy path (test failures too)

---

## Getting Help

**When you're stuck**:
1. Read the concept section again
2. Ask Claude with more context
3. Show mentor the code
4. Explain what you tried
5. Ask "why didn't this work?"

**Claude prompt template**:
```
I'm working on [exercise name].

Here's what I tried:
[Paste code]

Problem: [What doesn't work?]

Questions:
1. [What are you confused about?]
2. [What did you expect to happen?]
3. [What actually happened?]

Can you help?
```

---

## Document Your Learning

For each exercise, write:

```markdown
## Exercise: [Name]

### What I Learned
- [Key insight 1]
- [Key insight 2]
- [Key insight 3]

### Challenges
- [Challenge 1 and how I solved it]
- [Challenge 2 and how I solved it]

### Questions for Mentor
- [Question 1]
- [Question 2]

### Time Spent
- Phase 1 (Understand): ___ min
- Phase 2 (Generate & Review): ___ min
- Phase 3 (Hands-On): ___ min
- Total: ___ min
```

---

**Good luck! You've got this!** 🚀
