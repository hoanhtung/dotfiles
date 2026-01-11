# Frontend AI-Era: Quick Reference Card

> **Print this page.** Keep it handy while learning.

---

## The 70-30 Rule

| Claude Handles (70%) | You Handle (30%) |
|---------------------|-----------------|
| Syntax knowledge | Why choices matter |
| API lookup | Architecture decisions |
| Boilerplate code | Security review |
| Configuration | Performance optimization |
| Documentation | Code judgment |

**Your job**: Make decisions. Claude executes them.

---

## Decision Tree: Should You Ask Claude?

```
Question: Do I need to write code?

├─ 📋 Is it syntax/boilerplate?
│  └─ YES → Ask Claude "Generate [thing]"
│
├─ 🔌 Is it configuration?
│  └─ YES → Ask Claude "Set up [thing]"
│
├─ 🎨 Is it styling?
│  └─ YES → Ask Claude "Write Tailwind for [design]"
│
├─ 🤔 Do I need to decide something?
│  └─ YES → Think first, then ask Claude to implement
│
└─ 🧠 Is it understanding a concept?
   └─ NO → Read the guide, then ask Claude for an example
```

---

## Vue Concepts at a Glance

### Reactivity (Why?)
```
Data changes → Vue sees it → Page updates automatically
```

### ref() vs. reactive()
| Use Case | Choose |
|----------|--------|
| Single value (`count`, `name`) | `ref()` |
| Object with multiple properties | `reactive()` |

### Component Communication

```
Parent passes → Props → Child reads (read-only)
Child needs to tell parent → Emits event → Parent listens
```

### When to Use Pinia Store

```
✅ Use if: Data in 5+ places, or used across pages
❌ Skip if: Data in 1-2 components
```

### Route Guards

```
Protect route → Check condition → Allow or redirect
```

---

## Nuxt Concepts at a Glance

### Files → Routes (Automatic!)

```
pages/index.vue              →  /
pages/about.vue              →  /about
pages/blog/[id].vue          →  /blog/123
pages/admin/[...all].vue     →  /admin/anything/here
```

### Data Fetching (Choose One)

| Situation | Use | Why |
|-----------|-----|-----|
| Loading page data | `useFetch()` | SSR-safe |
| Complex fetching | `useAsyncData()` | More control |
| Form submission | `$fetch()` | One-time |

### Layouts (Shared Structure)

```
layouts/default.vue
  ├─ Header
  ├─ <slot/> (page content goes here)
  └─ Footer
```

---

## Security Threats & Fixes

### Threat 1: XSS (Code Injection)

❌ **DANGEROUS:**
```vue
<div v-html="userInput"></div>
```

✅ **SAFE:**
```vue
<div>{{ userInput }}</div>  <!-- Vue escapes it -->
```

### Threat 2: Authorization Bypass

❌ **DANGEROUS:**
```ts
const user = await getUser(userId)  // No permission check!
return user
```

✅ **SAFE:**
```ts
const user = await getUser(userId)
if (user.ownerId !== currentUser.id) {
  throw Error('Forbidden')
}
return user
```

### Threat 3: Client-Only Validation

❌ **DANGEROUS:**
```ts
if (password.length < 8) throw Error('Too short')
// Attacker opens DevTools, bypasses this
```

✅ **SAFE:**
```ts
// Client: Fast feedback
const schema = z.string().min(8)
validate(schema)

// Server: Actual protection (can't bypass)
const result = await schema.parseAsync(req.body)
```

---

## Performance Metrics (Remember These)

| Metric | Target | What It Is |
|--------|--------|-----------|
| **LCP** | ≤2.5s | Time until users see content |
| **INP** | ≤200ms | Time to respond to clicks |
| **CLS** | ≤0.1 | Page doesn't jump around |

**Check with**: `lighthouse http://localhost:3000 --view`

---

## Common Claude Prompts (Copy-Paste)

### Basic Component
```
Create a Vue component for [NAME] that:
- Shows [WHAT]
- Does [ACTION]
- Props: [LIST]
- Emits: [EVENTS]
```

### Page with Data Fetching
```
Create a Nuxt page that:
- URL: [PATH]
- Fetches: [FROM API]
- Shows: [DATA]
- Uses useFetch() for SSR
```

### Form with Validation
```
Create a form for [PURPOSE]:
- Fields: [FIELD1: type, FIELD2: type]
- Validation: [RULES]
- Zod schema + VeeValidate
- Show errors clearly
```

### Pinia Store
```
Create a store for [THING]:
- State: [DATA]
- Actions: [FUNCTIONS]
- Getters: [COMPUTED]
- Include async actions
```

### API Route
```
Create API route /api/[PATH]:
- Accepts: [INPUT STRUCTURE]
- Does: [LOGIC]
- Returns: [OUTPUT]
- Validate with Zod
- Check permissions
```

### Security Review
```
Review for vulnerabilities:
[PASTE CODE]

What issues exist?
How do I fix them?
```

### Performance Optimization
```
My [METRIC] is [VALUE].
How do I improve?
Context: [DESCRIBE]
```

---

## Learning Loop (Per Topic)

```
1️⃣ UNDERSTAND (15 min)
   Read concept → Ask yourself why

2️⃣ SEE EXAMPLE (10 min)
   Ask Claude → Read line-by-line → Ask why each line

3️⃣ BUILD SOMETHING (30 min)
   Ask Claude with YOUR requirements → Review → Modify

4️⃣ VERIFY (5 min)
   Can you explain without looking at code?
   If NO → Go back to step 1
```

---

## Before You Move On (Verification)

### Do You Understand?

Ask yourself without looking at code:

- [ ] Can you explain the concept?
- [ ] Can you give an example?
- [ ] Can you spot when to use it?
- [ ] Can you identify mistakes in it?

**If NO to any**: Review again!

---

## Code Review Checklist

### Security
- [ ] User input validated (client + server)?
- [ ] Permissions checked on SERVER?
- [ ] No `v-html` with user content?
- [ ] No authorization bypass?

### Performance
- [ ] Images optimized (WebP, sizes)?
- [ ] Heavy components lazy-loaded?
- [ ] No N+1 queries?
- [ ] Lighthouse 90+?

### Architecture
- [ ] Components have one job?
- [ ] Props/events make sense?
- [ ] State in right place?
- [ ] No prop drilling (5+ levels)?

### Code Quality
- [ ] No `any` types?
- [ ] Error handling complete?
- [ ] Edge cases handled?
- [ ] New dev can understand?

---

## Common Mistakes & Fixes

| Mistake | What Happens | Fix |
|---------|-------------|-----|
| Mutating props | App breaks | Use emits to ask parent to change |
| Using `fetch()` not `useFetch()` | Hydration mismatch | Use `useFetch()` always in Nuxt |
| Client-only validation | Security breach | Validate on server too |
| Prop drilling 5+ levels | Hard to maintain | Use Pinia store |
| Storing token in localStorage | Easy to steal via XSS | Use httpOnly cookie |
| Not checking permissions | Authorization bypass | Always check on server |
| `v-html` with user input | XSS attack | Use {{ }} instead |
| Forgetting error handling | Users see crashes | Handle API errors always |

---

## Debugging Tips

### "It doesn't work"

1. **Check console** (F12 → Console tab)
   - Red errors? Read them carefully
   - Fix the first error, others might disappear

2. **Check Vue DevTools** (F12 → Vue tab)
   - Look at component state
   - Is data what you expect?
   - Try changing values manually

3. **Add console.log()**
   ```ts
   console.log('Component loaded')
   console.log('User:', user.value)
   console.log('About to fetch')
   ```

4. **Ask Claude**
   ```
   This code doesn't work: [paste code]
   Error: [paste error]
   What's wrong?
   ```

### "It's slow"

1. **Run Lighthouse** `lighthouse http://localhost:3000`
2. **Find the metric**: LCP? INP? CLS?
3. **Ask Claude**: "My [metric] is [value]. How do I fix?"

### "It might be insecure"

1. **Think like attacker**: "How would I break this?"
2. **Ask Claude**: "Review for security: [paste code]"
3. **Common issues**: No validation, no permission checks, XSS

---

## File Structure (Template)

```
project/
├── pages/              # Routes (auto generated)
│   ├── index.vue
│   ├── blog/
│   │   └── [slug].vue
│   └── dashboard.vue
├── components/         # Reusable components
│   ├── Header.vue
│   ├── Card.vue
│   └── Form.vue
├── stores/             # Pinia stores
│   └── user.ts
├── middleware/         # Route guards
│   └── auth.ts
├── server/             # API routes
│   └── api/
│       ├── users.get.ts
│       └── users.post.ts
├── layouts/            # Shared layouts
│   └── default.vue
├── composables/        # Reusable logic
│   └── useUser.ts
└── nuxt.config.ts      # Configuration
```

---

## The Questions You Should Ask

### About Architecture
- "Where should this state live?"
- "Should I use Pinia or component state?"
- "Do I need a layout?"
- "What components do I need?"

### About Security
- "How would an attacker break this?"
- "Is this validated on the server?"
- "Are permissions checked?"
- "Could someone access other users' data?"

### About Performance
- "Is my Lighthouse score 90+?"
- "What's the biggest bottleneck?"
- "Do I need to optimize this?"
- "What's the impact of this change?"

### About Code Quality
- "Can a new person understand this?"
- "Is this component too complex?"
- "Do I have too many props (prop drilling)?"
- "Are there edge cases I missed?"

---

## Success = Asking Good Questions

**Bad question**: "Why doesn't this work?"
**Good question**: "I'm trying to [goal]. I expect [behavior]. Instead [actual behavior]. Here's the code: [code]"

**Bad**: "Explain Pinia"
**Good**: "When should I use Pinia vs. a composable?"

**Bad**: "Make this faster"
**Good**: "My Lighthouse LCP is 5s. Here's what's slow: [details]. How do I fix?"

---

## Mindset Reminders

### You Don't Need To:
- ❌ Memorize Vue APIs
- ❌ Know all Tailwind classes
- ❌ Remember all Zod validators
- ❌ Know all Nuxt features
- ❌ Write boilerplate code

### You DO Need To:
- ✅ Understand why things work
- ✅ Know when to use each tool
- ✅ Review code critically
- ✅ Spot security issues
- ✅ Make architectural decisions

### Remember:
**"I don't need to write this code. I need to understand if this code is right."**

---

## Emergency Numbers (Ask For Help)

**Can't understand a concept?**
- Reread the guide
- Ask Claude to explain differently
- Ask mentor/teacher
- Try example code

**Code doesn't work?**
- Check the error message carefully
- Add console.log to trace execution
- Ask Claude with error + code
- Check if it's a typo

**Feels too hard?**
- That's normal! You're learning.
- Break it into smaller pieces
- Ask for help
- Take a break and come back

---

## Quick Links

| Need | Link | Why |
|------|------|-----|
| Vue help | https://vuejs.org/guide | Official docs |
| Nuxt help | https://nuxt.com/docs | Official docs |
| Zod help | https://zod.dev | Schema validation |
| Tailwind | https://tailwindcss.com | Styling |
| Pinia | https://pinia.vuejs.org | State management |
| Claude | Ask Claude Code! | Your partner |

---

**Print this. Keep it handy. Reference constantly. You've got this!** 🚀
