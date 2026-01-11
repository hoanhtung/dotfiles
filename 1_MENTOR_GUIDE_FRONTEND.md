# Mentor Guide: Frontend AI-Era Training (2026)

> **For mentors/teachers guiding interns through the new frontend curriculum**

---

## Quick Overview

You're guiding interns through a **4-day intensive frontend program** designed for the AI era.

### What's Different from Traditional Training?

| Traditional | AI-Era |
|-----------|--------|
| Teach syntax (APIs, methods) | Teach concepts (why things work) |
| Interns memorize | Interns understand |
| Interns write all code | Interns design, Claude codes |
| Focus on "how to" | Focus on "why" and "when" |

---

## How the Program Works

### The Philosophy

```
        Claude (AI)                    Intern
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ API knowledge (70%)              ✗ No memorization
✓ Boilerplate code                 ✓ Architecture decisions
✓ Syntax knowledge                 ✓ Security thinking
✓ Configuration                    ✓ Performance reasoning
                                   ✓ Code review skills
```

### The 70-30 Rule

**Claude handles 70%**:
- All syntax (vue, nuxt, zod, etc.)
- All boilerplate code
- Configuration setup
- Documentation lookup

**Intern handles 30%** (but most important):
- Understands why things exist
- Makes architectural decisions
- Reviews code for security/performance
- Judges if Claude's code is good
- Tests edge cases

---

## Your Role as Mentor

### What You DO
✅ **Teach concepts** (reactivity, SSR, security)
✅ **Facilitate learning** (ask questions, guide thinking)
✅ **Review architecture** (is their design good?)
✅ **Model code review** (here's how to spot bugs)
✅ **Ask probing questions** (why that design choice?)

### What You DON'T
❌ Teach API syntax (Claude knows it)
❌ Explain every library (documentation exists)
❌ Show how to write boilerplate (Claude generates it)
❌ Solve problems directly (guide them to solve)
❌ Accept copy-paste without understanding

---

## Day-by-Day Mentor Actions

### Day 1: Vue 3 Reactivity (2-3 hours)

**Your preparation** (30 min):
- [ ] Read intern guide Day 1
- [ ] Review the tasks/exercises
- [ ] Think of examples from your experience

**During the day**:
- **First 30 min**: Intern reads concepts
  - Your role: Casually chat about reactivity
  - Ask: "Why would Vue need to auto-update?"
  - Let them think, don't explain yet

- **Next 30 min**: Intern asks Claude for example
  - Your role: Observe their prompting
  - If prompt is vague: "Your prompt is unclear. What do you want?"
  - If prompt is good: "Good prompt! Notice you were specific."

- **Next hour**: Intern does Task 1.1 (Counter)
  - Your role: Ask verification questions
  - Don't help code. Ask: "Why does count need ref()?"
  - Let them read Claude's code and figure it out

- **Lunch break** (1 hour)

- **Afternoon 2 hours**: Tasks 1.2 - 1.4
  - Same pattern: Let them work, ask questions, don't code for them

- **Last 30 min**: Build mini todo app
  - Your role: Code review only
  - Ask: "Why did you use Pinia here?"
  - Ask: "Can you explain this component's props?"

**Success criteria for Day 1**:
- [ ] Intern can explain reactivity without looking at code
- [ ] Intern understands props/emits
- [ ] Intern's todo app works
- [ ] Intern can tell you why they used Pinia

---

### Day 2: Nuxt (2 hours)

**Your preparation** (20 min):
- [ ] Read intern guide Day 2
- [ ] Review pages directory concept
- [ ] Review useFetch vs. $fetch

**During the day**:
- Same pattern as Day 1
- **Key teaching moments**:
  - Why files become routes (automation benefit)
  - Why SSR makes apps faster (show before/after)
  - Why useFetch is better than fetch (hydration issue)

**Success criteria for Day 2**:
- [ ] Intern can explain SSR
- [ ] Intern's blog loads data correctly
- [ ] Intern understands layouts
- [ ] Intern can tell you when to use which fetching method

---

### Day 3: Security & Performance (2 hours)

**Your preparation** (30 min):
- [ ] Read intern guide Day 3
- [ ] Review the vulnerabilities section
- [ ] Think of real-world examples you've seen

**During the day**:
- **First hour**: Security vulnerabilities
  - **Key moment 1**: Explain XSS
    - Don't just say "bad code"
    - Ask: "How would an attacker break this?"
    - Make them think like an attacker

  - **Key moment 2**: Authorization bypass
    - Ask: "What if user Bob tries to see Alice's data?"
    - Guide them to think server-side validation

  - **Key moment 3**: Validation
    - Show: Client validation = UX, Server validation = Security
    - Ask: "Can client validation be bypassed?"

- **Second hour**: Performance
  - Run Lighthouse together
  - Ask: "What's the biggest bottleneck?"
  - Let them decide what to optimize

**Success criteria for Day 3**:
- [ ] Intern can spot XSS in code
- [ ] Intern can spot authorization bypass
- [ ] Intern understands client + server validation
- [ ] Intern can read Lighthouse results and prioritize fixes

---

### Day 4: Their Own App (3-4 hours)

**Your preparation** (30 min):
- [ ] Read intern guide Day 4
- [ ] Be ready for anything they might build

**During the day**:
- **Don't build it for them**
- Your role: Ask questions
  - "What components do you need?"
  - "Where should this state live?"
  - "What if the API fails?"
  - "Is this secure?"
  - "Can a new dev understand this?"

- **Let them fail** (constructively)
  - They make a poor architecture choice → Don't stop them
  - They build it → Review it with them
  - They see the problems → They learn why it matters

- **Code review** (most important)
  - Go line by line
  - Ask: "Why this way?"
  - Suggest improvements
  - Make them explain each decision

**Success criteria for Day 4**:
- [ ] App works end-to-end
- [ ] Architecture makes sense
- [ ] No critical security issues
- [ ] Lighthouse 90+
- [ ] Intern can explain design choices

---

## Teaching Tips

### Asking Good Questions

Instead of explaining, ask questions:

❌ **Bad**: "You need to use useFetch, not fetch"
✅ **Good**: "What's the difference between useFetch and fetch? When would you use each?"

❌ **Bad**: "That's an XSS vulnerability"
✅ **Good**: "How would an attacker break this code? What could they do?"

❌ **Bad**: "Your component has too many props"
✅ **Good**: "This component needs 8 props. Is that too many? What would you do?"

### When They Get Stuck

**Step 1**: Don't give the answer
- Ask: "What are you trying to do?"
- Ask: "What have you tried?"
- Ask: "What's the error saying?"

**Step 2**: Guide thinking
- "What does the error message mean?"
- "Have you looked at the documentation?"
- "What would Claude say if you asked?"

**Step 3**: Help debug
- "Let's add console.log here to see what's happening"
- "What would you expect to see?"
- "What are you actually seeing?"

**Step 4**: Last resort
- "Ask Claude: [specific prompt]"
- "Let Claude handle the syntax, you focus on the design"

### Celebrating Understanding

When intern gets it, celebrate:

✅ "You just explained reactivity better than most senior devs!"
✅ "Great question about security!"
✅ "I like how you thought about this design choice"
✅ "You spotted a real vulnerability!"

Learning is hard. Encouragement matters.

---

## Red Flags

### 🚩 They're Copy-Pasting Without Understanding
- **Sign**: They can't explain Claude's code
- **Fix**: Stop them. Ask: "Explain each line."
- **Prevent**: Always ask verification questions

### 🚩 They're Memorizing Instead of Understanding
- **Sign**: They ask "What's the Vue API for X?"
- **Fix**: "Ask Claude. Your job is to understand concepts."
- **Prevent**: Emphasize the 70-30 rule constantly

### 🚩 They're Not Testing Security
- **Sign**: They submit code with obvious XSS
- **Fix**: "How would you attack this? What would you try?"
- **Prevent**: Make security review a daily habit

### 🚩 They're Rushing
- **Sign**: Trying to finish all 4 days in 1 day
- **Fix**: "Understanding matters. Take your time."
- **Prevent**: Be clear: 4-5 days is normal, not slow

### 🚩 They're Frustrated
- **Sign**: "This is too hard" or "I'll never get it"
- **Fix**: "That's normal. Confusion = learning."
- **Prevent**: Point out their progress daily

---

## Common Mentor Mistakes

### ❌ Teaching Syntax
You: "So `defineProps` takes an array of strings..."
Better: Ask Claude for syntax, focus on why props exist

### ❌ Writing Code for Them
You: "Let me show you how to write this component"
Better: "Ask Claude to generate it, then review together"

### ❌ Accepting "I Don't Know"
Intern: "I don't know how to validate forms"
Better: "Let's learn together. Ask Claude, then explain it back to me"

### ❌ Skipping Verification
You: "Good enough, move on"
Better: "Can you explain this without looking at code? Not yet? Let's review"

### ❌ Being Too Hands-Off
You: (silent while they work)
Better: Check in every 20 min, ask questions, guide thinking

---

## Success Stories & Examples

### Example 1: Good Mentoring (Security)

❌ **Bad**:
- Mentor: "Never use v-html with user input"
- Intern: Nods, moves on, still doesn't understand

✅ **Good**:
- Mentor: "How would you steal someone's password from this app?"
- Intern: "Use JavaScript in a comment?"
- Mentor: "Exactly. How do you prevent it?"
- Intern: Thinks... "Don't let JavaScript run?"
- Mentor: "Right. So what's wrong with v-html?"
- Intern: "Oh! It runs the JavaScript!"

### Example 2: Good Architecture Discussion

❌ **Bad**:
- Intern builds app with 100 prop drilling levels
- Mentor: "Use Pinia"
- Intern: Creates store but doesn't understand why

✅ **Good**:
- Intern builds app with props at 3 levels
- Mentor: "What if this data was needed in 10 places?"
- Intern: "That would be a lot of props..."
- Mentor: "Right. What would be better?"
- Intern: "A store?"
- Mentor: "Why would that be better?"
- Intern: "Because any component could use it directly"
- Mentor: "Exactly. That's when you use Pinia"

### Example 3: Good Code Review

❌ **Bad**:
- Mentor: "This API route needs permission check"
- Intern: Adds permission check but doesn't understand why
- Intern might remove it later thinking it's not needed

✅ **Good**:
- Mentor: "What if user Bob visits `/api/users/alice-id`?"
- Intern: "He'd see Alice's data?"
- Mentor: "Right. Should he?"
- Intern: "No! That's private."
- Mentor: "How do you prevent it?"
- Intern: "Check that the user requesting owns the data"
- Mentor: "Perfect. Show me where in your code"
- Intern: Sees there's no check, understands why it matters

---

## Weekly Check-In

### Questions to Ask Each Intern

**Monday (Day 1 end)**:
- "What's reactivity and why does Vue use it?"
- "When would you use Pinia?"
- "Show me your todo app. Explain each component."

**Tuesday (Day 2 end)**:
- "Why is SSR faster?"
- "What's the difference between useFetch and fetch?"
- "Walk me through your blog architecture"

**Wednesday (Day 3 end)**:
- "Show me an XSS vulnerability. How would you fix it?"
- "What's your Lighthouse score? What's the biggest issue?"
- "What security checks did you add?"

**Thursday (Day 4 end)**:
- "Explain your app architecture"
- "Why did you make those design choices?"
- "What was the hardest part?"
- "What would you do differently?"

---

## Resources for Mentors

### Understanding Claude Better
- Read: generated-claude/QUICK_REFERENCE_AI_DELEGATION.md
- Key: Know what to teach (30%) vs. delegate (70%)

### Teaching Complex Concepts
- Use analogies ("Reactivity is like Excel formulas")
- Use examples ("Here's how apps worked before SSR")
- Ask questions (don't explain)

### Spotting Learning Issues
- Can't explain concept? They didn't learn it
- Copy-pasting code? They're not thinking
- Rushing through? Slow them down
- Frustrated? Encourage + help

### Keeping Interns Motivated
- Celebrate wins ("You found a real security issue!")
- Show progress ("Look what you've built in 4 days")
- Remind purpose ("This is how real devs work")
- Be patient (learning takes time)

---

## FAQ for Mentors

### Q: What if they ask for API syntax?
**A**: "Ask Claude. Your job is to understand concepts, not memorize APIs."

### Q: What if their architecture is bad?
**A**: Let them build it. Review it. Ask why. They'll see the problems.

### Q: What if they're way behind schedule?
**A**: 4-5 days per curriculum is normal. Don't rush understanding.

### Q: What if they get stuck for hours?
**A**: Check in more frequently. Ask better questions. Maybe pair for 15 min.

### Q: What if they don't want to think about security?
**A**: "This is how you get hacked. Here's a real example..."

### Q: What if they're bored?
**A**: Make Day 4 harder. Let them build something they care about.

### Q: What if they disagree with a design choice?
**A**: Great! Ask them to explain their thinking. Let them defend it.

### Q: What if Claude's code has a bug?
**A**: Perfect teaching moment! How do you debug it?

---

## Wrapping Up

### Final Intern Check-In (Day 4 Afternoon)

Ask each intern:

1. **Understanding**
   - [ ] Can you explain reactivity?
   - [ ] Can you spot security issues?
   - [ ] Can you optimize performance?

2. **Judgment**
   - [ ] Can you design an app?
   - [ ] Can you make architectural choices?
   - [ ] Can you review code?

3. **Confidence**
   - [ ] Do you feel ready to build apps?
   - [ ] Would you ask Claude for syntax? (yes!)
   - [ ] Would you ask a mentor for design help? (yes!)

4. **Feedback**
   - What was hardest?
   - What was easiest?
   - What would help you learn better?

---

## Your Most Important Job

**You're not teaching them to be AI assistants.**
**You're teaching them to be software engineers who use AI.**

That means:
- They understand concepts (not memorize)
- They make good decisions (not follow recipes)
- They review code critically (not trust blindly)
- They think about security (not ignore it)
- They optimize for users (not just make it work)

**That's the real skill. That's what you're teaching.**

---

## One Final Thing

### The Internship Paradox

Many interns say: "Without Claude, I'd be lost!"

But actually, you've taught them something harder:
- They learned **concepts** (harder than syntax)
- They learned **thinking** (harder than coding)
- They learned **judgment** (harder than following steps)
- They learned **security** (harder than features)

**That's worth more than syntax memorization.**

When they graduate, they won't forget these principles.
But syntax? They'll look it up anyway.

You've done your job if they can think, decide, and review.
Not if they memorized APIs.

---

**Good luck mentoring. Your guidance matters more than you know.** 🚀
