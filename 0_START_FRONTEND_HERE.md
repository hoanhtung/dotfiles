# Frontend Program 2026: Start Here

> **You're an intern learning frontend development with AI.** This page shows you what to read and when.

---

## 📚 What You Have

We've created **3 resources** for you to learn frontend in the AI-era:

| Resource | Size | Best For | When to Use |
|----------|------|----------|------------|
| **Intern Guide** | 25 min read | Learning the concepts | Main curriculum |
| **Quick Reference** | 5 min lookup | Quick answers during coding | While building |
| **Full Documentation** | 45 min read | Deep dive (optional) | After completing guide |

---

## 🚀 Your Learning Path (4 Days)

### Day 1: Vue 3 Fundamentals

**What**: Understand why Vue automatically updates pages

**Read**: [Intern Guide → Day 1](#)
- Reactivity (why it matters)
- Components (how they talk)
- State management (when to use Pinia)
- Route guards (protecting pages)

**Do**:
1. Read concepts (15 min each)
2. Ask Claude for examples
3. Build small exercises
4. Build: Mini Todo App with auth

**Verify**: Can you explain reactivity without looking at code?

---

### Day 2: Building with Nuxt

**What**: Understand why Nuxt apps are faster

**Read**: [Intern Guide → Day 2](#)
- File-based routing (automatic!)
- Server-side rendering (SSR)
- Data fetching safely
- Shared layouts

**Do**:
1. Create pages (each file = route)
2. Fetch data with `useFetch()`
3. Build reusable layouts
4. Build: Blog Platform

**Verify**: Does your app load fast (no blank page)?

---

### Day 3: Security & Performance

**What**: How to spot vulnerabilities and optimize apps

**Read**: [Intern Guide → Day 3](#)
- Form validation (client + server)
- Performance metrics (LCP, INP, CLS)
- Security threats (XSS, auth bypass)
- Code review skills

**Do**:
1. Validate forms properly
2. Check Lighthouse score
3. Find & fix vulnerabilities
4. Build: Secure Todo App

**Verify**: Can you spot security issues in code?

---

### Day 4: Build Something Real

**What**: Put everything together

**Read**: [Intern Guide → Day 4](#)
- No more guided exercises
- Design your own app
- Make architectural decisions
- Review your own code

**Do**:
1. Design the app (on paper)
2. Ask Claude for scaffolding
3. Build features
4. Security audit (find issues)
5. Performance audit (target 90+)

**Verify**: Would you hire someone who built this?

---

## 🎯 How to Use Each Resource

### The Intern Guide (Main Learning Material)

**This is your curriculum.** Read it in order:

```
1. How This Course Works (15 min) ← Start here!
2. Day 1: Vue 3 Reactivity (1 hour)
3. Day 2: Building with Nuxt (1 hour)
4. Day 3: Security & Performance (1 hour)
5. Day 4: Your First Real App (2-3 hours)
```

**For each topic**:
1. Read the concept explanation
2. Ask "Why would I need this?"
3. Ask Claude for an example
4. Do the exercise
5. Verify: Can you explain it?

---

### The Quick Reference Card (Your Cheat Sheet)

**Keep this open while coding.** It has:

- Common Claude prompts (copy-paste)
- Decision trees (when to use what)
- Common mistakes & fixes
- Security threats at a glance
- Performance metrics
- Debugging tips

**Use when**:
- "What prompt should I use?"
- "Should I use Pinia or component state?"
- "How do I debug this?"
- "What's a common mistake here?"

---

### The Full Documentation (Optional Deep Dive)

**Read this after completing the intern guide** if you want to:
- Understand more details
- See more examples
- Learn advanced patterns

It's more comprehensive but longer.

---

## ✅ Pre-Course Checklist

Before you start, make sure:

- [ ] VSCode installed with Prettier
- [ ] Node.js installed (14+ version)
- [ ] npm or pnpm installed
- [ ] Chrome browser (with DevTools)
- [ ] A Nuxt project setup (or ask Claude to create one)
- [ ] Claude Code available

**Not sure about setup?** Ask Claude:
```
I'm starting a frontend course. Set me up with:
- A Nuxt project
- TypeScript
- Tailwind CSS v4
- Pinia
- Shadcn-Vue

Show me how to run it locally
```

---

## 🎓 Daily Schedule (Example)

### Day 1 (Vue 3)
```
09:00 - Read concepts (1 hour)
10:00 - First exercises (1 hour)
11:00 - Break
11:15 - Review & second exercises (1 hour)
12:15 - Lunch
13:00 - Build mini todo app (2 hours)
15:00 - Code review + reflection (1 hour)
```

### Days 2-4
Same structure as Day 1

**Adjust to your pace!** Some days you'll be faster or slower.

---

## 🤔 Common Questions

### "Should I read the Quick Reference first?"
**No.** Read the Intern Guide first to understand concepts. Then use Quick Reference while building.

### "Can I skip sections?"
**No.** Each section builds on the previous. You won't understand "state management" without understanding "components" first.

### "What if a section is too hard?"
1. Re-read it
2. Ask Claude to explain differently
3. Ask mentor/teacher
4. Sleep on it (come back tomorrow)

Don't move forward if you don't understand. You'll need it later.

### "Should I memorize the APIs?"
**No!** That's the whole point of this curriculum. You learn concepts, Claude provides syntax.

### "How much time should I spend per topic?"
Follow the guide's recommendations, but adjust to your pace:
- Struggling? Spend more time
- Got it quickly? Move on
- Target: 4 days to complete, but 5-6 days is fine

---

## 🚀 Success Criteria

By the end of 4 days, you should be able to:

### Architecture
- [ ] Design a component structure from scratch
- [ ] Know when to use Pinia vs. component state
- [ ] Understand data flow (parent → child → parent)
- [ ] Protect routes from unauthorized access

### Security
- [ ] Spot XSS vulnerabilities
- [ ] Prevent authorization bypass
- [ ] Validate on both client & server
- [ ] Think like an attacker

### Performance
- [ ] Run Lighthouse audit
- [ ] Understand Core Web Vitals
- [ ] Optimize images & bundles
- [ ] Target 90+ score

### Code Quality
- [ ] Review code for issues
- [ ] Handle edge cases
- [ ] Write clean, readable code
- [ ] Use proper TypeScript

### Real-World Skills
- [ ] Ask Claude for syntax
- [ ] Review generated code
- [ ] Make architectural decisions
- [ ] Deploy a working app

---

## 📖 Resource Paths

### Path 1: Just the Intern Guide (Recommended)
```
Intern Guide (4 days) ✅
│
└─ Read + Exercises + Build apps
```

**Time**: 4-5 days
**Best for**: Quick learner, gets the concepts
**Outcome**: Solid foundation

---

### Path 2: Intern Guide + Quick Reference (Recommended)
```
Intern Guide (4 days) ✅
│
├─ Read + Exercises
├─ Use Quick Reference while coding ✅
│
└─ Build apps
```

**Time**: 4-6 days (same as Path 1)
**Best for**: Needs handy reference while coding
**Outcome**: Solid foundation + quick lookup skills

---

### Path 3: Deep Dive (Advanced)
```
Intern Guide (4 days) ✅
│
├─ Read + Exercises
├─ Use Quick Reference ✅
├─ Build apps
│
└─ Read Full Documentation (optional) ✅
```

**Time**: 5-7 days
**Best for**: Wants to understand everything deeply
**Outcome**: Comprehensive mastery + reference knowledge

---

## 💡 Pro Tips

### 1. Learn by Doing
Don't just read. **Build as you learn.**
- Read concept (15 min)
- Ask Claude for example (5 min)
- Build exercise (30 min)
- Modify to understand (20 min)

### 2. Ask Questions
When Claude generates code:
- [ ] Why is this line here?
- [ ] What would happen if I remove it?
- [ ] Can I change this part?
- [ ] Is there a simpler way?

### 3. Intentional Mistakes
Make mistakes ON PURPOSE:
- Change a variable name → See what breaks
- Remove validation → See security issue
- Delete an import → See error message

You learn more from fixing than from perfection.

### 4. Teach Others
Explain what you learned:
- Tell a friend
- Write a blog post
- Help someone else
- Record a video

Teaching = deepest learning.

---

## 🆘 If You Get Stuck

### "I don't understand the concept"
1. Reread the section
2. Ask Claude: "Explain [concept] with a simple analogy"
3. Look at the example code again
4. Ask mentor for help

### "The code doesn't work"
1. Read the error message carefully
2. Add `console.log()` to trace execution
3. Ask Claude with error + code
4. Check console in DevTools (F12)

### "I think I understand but not sure"
Take the Verification Quiz:
- Explain concept without looking at code
- Write simple example from memory
- Spot bugs in someone else's code
- Answer quiz questions

If you can do all 4 → You understand!

### "This is taking too long"
That's OK! Learning takes time:
- Day 1 might take 1.5 days (OK!)
- Day 2 might take 4-5 hours (OK!)
- Day 3 might take 2 hours (you're getting it!)
- Day 4 takes as long as needed

Don't rush. Understanding matters more than speed.

---

## 🎯 Next Steps

### Right Now
1. [ ] Read "How This Course Works" in Intern Guide
2. [ ] Open Quick Reference in another tab
3. [ ] Setup your Nuxt project (ask Claude)

### Today
1. [ ] Read Day 1 Concepts (Vue 3)
2. [ ] Do Task 1.1 (Counter)
3. [ ] Do Task 1.2 (Task Card)
4. [ ] Do Task 1.3 (Store)
5. [ ] Do Task 1.4 (Guards)
6. [ ] Build Mini Todo App

### This Week
1. [ ] Day 1 (Vue 3) ← Today
2. [ ] Day 2 (Nuxt) ← Tomorrow
3. [ ] Day 3 (Security) ← Day 3
4. [ ] Day 4 (Your App) ← Day 4
5. [ ] Share what you built!

---

## 📚 File Locations

All files are in:
```
/Docus/my-docs/content/training/

├── START_FRONTEND_HERE.md          ← You are here
├── front-end-ai-era-intern-guide.md ← Main curriculum
├── front-end-ai-era-quick-ref.md     ← Cheat sheet
├── front-end-ai-era.md               ← Full docs (optional)
└── ...
```

---

## 🎊 You're Ready!

You have everything you need:
- ✅ Clear curriculum (Intern Guide)
- ✅ Quick reference (Cheat Sheet)
- ✅ Optional deep dive (Full Docs)
- ✅ Claude as your partner
- ✅ Real projects to build

**No excuses. No memorization. No boring lectures.**

Just:
1. Understand concepts
2. Ask Claude for syntax
3. Review generated code
4. Make good decisions
5. Build cool apps

---

## Final Words

**In the AI Era:**

You don't memorize syntax (Claude knows it)
You understand concepts (Claude can't teach this)
You make decisions (Claude generates options)
You review code (Claude misses edge cases)
You test everything (Claude is fallible)

**Your job**: Think critically. Make good decisions. Build secure, performant apps.

That's the skill no one can automate.

---

## Ready? Let's Go!

**Start here**: [Front-end-ai-era-intern-guide.md → How This Course Works](#)

**Keep handy**: [front-end-ai-era-quick-ref.md](#)

**Ask Claude**: "I'm starting frontend training. Help me with [anything]"

---

**Good luck! Ask questions. Review code. Think deeply. You've got this! 🚀**

---

**Version**: 1.0
**Last Updated**: January 2026
**Next Update**: Will add student feedback & improvements
