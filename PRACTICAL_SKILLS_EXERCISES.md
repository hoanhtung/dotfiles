# Advanced Practical Skills Exercises (AI-Era Edition)

> **Integration Guide**: These exercises complement the AI-era curriculum by adding hands-on, real-world projects that teach essential frontend skills while maintaining the 3-phase learning cycle philosophy.

> **When to Use**: After completing Day 1-3 theoretical exercises in `front-end-exercises-ai-era.md`, use these practical projects to deepen implementation skills.

---

## Overview

These exercises teach practical skills that are "must-know" for production-ready applications:

1. **Calendar Component** (with Lunar Calendar integration)
2. **Data Visualization Dashboard** (charts from real data)
3. **Book Management App** (complete CRUD)
4. **Weekly Report System** (practical tool you'll use)
5. **Multi-Page App** (routing patterns)

---

## Exercise P.1: Interactive Calendar with Lunar Calendar Integration

### Objective
Build an advanced calendar component that displays both Gregorian and Lunar calendars, with proper event handling and date manipulation.

### Why This Skill Matters
- Date/calendar manipulation is common in real projects
- Lunar calendar is culturally important in Asia
- Teaches how to integrate third-party date libraries
- Shows state management with complex date logic

### Key Learning
Understanding when and how to use date manipulation libraries instead of building date logic from scratch.

---

### Phase 1: Understand (20 min)

**Concept**: Calendar Systems and Date Libraries

Read and answer:
- [ ] What's the difference between Gregorian and Lunar calendars?
- [ ] Why use `date-fns` instead of `moment.js`?
- [ ] When would you need lunar calendar in a real app?
- [ ] How do you calculate which day of week a date falls on?

**Examples of when you'd need this**:
- E-commerce: Show delivery dates, holidays
- HR app: Show cultural holidays (lunar new year)
- Event app: Schedule meetings avoiding conflicts
- Booking app: Availability calendar

---

### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Explain calendar systems:
1. How is lunar calendar different from Gregorian?
2. Show me the date-fns library for date manipulation
3. How do you calculate:
   - First day of month (to align calendar grid)
   - Days in month
   - Which dates to highlight
4. Why is lunar calendar useful?

Show me code examples for:
- Getting all days in a month
- Checking if a date is today
- Adding/subtracting months
- Converting to lunar date
```

Review Claude's response:
- [ ] Do you understand why lunar calendar matters?
- [ ] Can you explain `startOfMonth`, `endOfMonth` functions?
- [ ] Do you know how to use a lunar calendar library?

---

### Phase 3: Hands-On (90 min)

**Build**: A dual-calendar component

Requirements:
- [ ] Display Gregorian calendar (current month)
- [ ] Display Lunar calendar alongside
- [ ] Month navigation (prev/next)
- [ ] Highlight today's date
- [ ] Mark lunar new year
- [ ] Mark cultural holidays (from lunar calendar)
- [ ] Click date to show lunar equivalent
- [ ] Show lunar date in tooltip
- [ ] Responsive design

**Ask Claude**:
```
Create a Nuxt 3 calendar component with both Gregorian and Lunar calendars:

Requirements:
1. Display current month in Gregorian calendar
2. Show lunar calendar for same month
3. Highlight today's date in both calendars
4. Show lunar new year and cultural holidays
5. When clicking a date, show its lunar equivalent
6. Navigation arrows for prev/next month
7. Responsive grid layout
8. Dark mode support

Tech Stack:
- date-fns: Gregorian date manipulation
- lunar-javascript (or similar): Lunar calendar conversion
- Vue 3 Composition API
- TypeScript

Generate:
1. composables/useCalendar.ts - Calendar logic
2. composables/useLunarCalendar.ts - Lunar conversion logic
3. components/Calendar.vue - Main calendar component
4. components/LunarCalendar.vue - Lunar calendar
5. pages/calendar.vue - Page with both calendars

Explain:
- How lunar calendar conversion works
- Why we need separate composables
- How to handle date timezone issues
```

Review Claude's code:
- [ ] Does it show both calendars correctly?
- [ ] Can you navigate between months?
- [ ] Does lunar date calculation work?
- [ ] Are there any bugs with date edge cases?

**Make these intentional mistakes and fix them**:

1. **Mistake 1**: Off-by-one in month calculation
```typescript
// ❌ WRONG: January is month 0, not 1
const date = new Date(year, month, 1)  // This might create wrong month

// ✅ RIGHT: Account for JS month being 0-indexed
const date = new Date(year, month - 1, 1)
```

2. **Mistake 2**: Timezone issues with dates
```typescript
// ❌ WRONG: Doesn't account for user's timezone
const today = new Date()
if (date === today) { /* highlight */ }

// ✅ RIGHT: Compare dates at 00:00 in user's timezone
const startOfToday = new Date()
startOfToday.setHours(0, 0, 0, 0)
if (date.toDateString() === startOfToday.toDateString()) { /* highlight */ }
```

3. **Mistake 3**: Lunar library integration error
```typescript
// ❌ WRONG: Forgetting to convert date format
const lunarDate = convertToLunar(date)  // Might expect string, not Date

// ✅ RIGHT: Check library documentation, convert properly
const lunarDate = convertToLunar(format(date, 'yyyy-MM-dd'))
```

**Test cases**:
- [ ] Navigate to different months
- [ ] Check lunar dates are correct (verify with online tool)
- [ ] Click date to see lunar equivalent
- [ ] Check highlight for today
- [ ] Test mobile responsiveness
- [ ] Check lunar new year highlighting

**Success Criteria**:
- [ ] Both calendars display correctly
- [ ] Lunar dates are accurate
- [ ] User can navigate months
- [ ] Responsive on all devices
- [ ] No timezone bugs
- [ ] Can explain the calendar logic

---

### Advanced: Integrate with Event System

**Ask Claude**:
```
Add event management to the calendar:

1. Click date to add event
2. Show event dots on dates
3. List events for selected date
4. Filter events by type
5. Show lunar calendar events (new year, holidays)

Use:
- Pinia store for events
- Modal for event creation
- Event categories with colors
```

**Challenges**:
- How do you show events that repeat on lunar calendar dates?
- How do you handle timezone-aware event scheduling?
- How do you avoid re-calculating lunar dates on every render?

---

## Exercise P.2: Data Visualization Dashboard with Real Data

### Objective
Build an interactive dashboard that visualizes data with multiple chart types, filtering, and real-time updates.

### Why This Skill Matters
- Data visualization is common in business apps
- Need to understand chart libraries (Chart.js, ECharts, etc.)
- Performance matters with large datasets (lazy load, virtualization)
- Teaches decision-making: which chart type to use when

### Key Learning
How to choose the right visualization for data, handle performance with large datasets, and integrate real data sources.

---

### Phase 1: Understand (20 min)

**Concept**: Data Visualization Principles

Read and answer:
- [ ] When would you use bar chart vs. line chart?
- [ ] When would you use pie chart vs. donut chart?
- [ ] What's the performance issue with 1000+ data points?
- [ ] Why should you aggregate data before charting?
- [ ] How do you filter data without re-fetching from API?

**Real-world examples**:
- Analytics dashboard: Line chart for trends, bar chart for comparison
- E-commerce: Pie chart for sales by category
- Weather app: Line chart for temperature over time
- Finance: Candlestick chart for stock prices
- HR: Bar chart for team headcount by department

---

### Phase 2: Generate & Review (30 min)

Ask Claude:
```
Explain data visualization:
1. What chart types exist and when to use each?
2. Show me Chart.js vs ECharts vs Recharts
3. How do you handle large datasets (1000+ points)?
4. What's the performance impact of chart animations?
5. How do you filter data on client without API call?

Show code for:
- Line chart with Vue 3
- Bar chart with responsive sizing
- Data filtering (client-side)
- Tooltip customization
- Date range picker integration

Explain:
- Why some charts need aggregation
- How to optimize chart re-renders
- When to lazy-load chart component
```

Review Claude's response:
- [ ] Understand when to use each chart type?
- [ ] Know how to filter data without API call?
- [ ] Can you explain performance optimization?

---

### Phase 3: Hands-On (120 min)

**Build**: Analytics Dashboard with multiple charts

Requirements:
- [ ] Date range picker (start/end)
- [ ] Bar chart for dataset 1 (category comparison)
- [ ] Line chart for dataset 2 (trend over time)
- [ ] Pie chart for aggregated data
- [ ] Loading state while filtering
- [ ] Error state for failed data fetch
- [ ] Data refresh button
- [ ] Export data as CSV
- [ ] Responsive charts
- [ ] Dark mode support

**Tech Stack**:
- Nuxt 3 + TypeScript
- Chart.js + vue-chartjs (or ECharts)
- date-fns (for date range)
- Tailwind CSS

**Sample Data** (choose one):
```typescript
// Option A: E-commerce sales
[
  { date: '2024-01-01', category: 'Electronics', sales: 1200 },
  { date: '2024-01-01', category: 'Clothing', sales: 800 },
  // ... 365 days of data
]

// Option B: Website traffic
[
  { date: '2024-01-01', hour: 0, visitors: 120, bounceRate: 0.45 },
  { date: '2024-01-01', hour: 1, visitors: 95, bounceRate: 0.52 },
  // ... 365 days of hourly data
]

// Option C: Project metrics
[
  { date: '2024-01-01', bugs: 12, features: 5, tasks: 30 },
  { date: '2024-01-02', bugs: 8, features: 3, tasks: 28 },
  // ... daily metrics
]
```

**Ask Claude**:
```
Create a Nuxt 3 dashboard with:

1. Date range picker
2. Charts:
   - Bar chart showing data by category
   - Line chart showing trend over time
   - Pie chart for aggregated totals

3. Features:
   - Filters update charts without API call
   - Loading spinner while filtering
   - Error handling for failed fetch
   - Data aggregation (hourly → daily → weekly)
   - Export to CSV

4. Performance:
   - Virtual scrolling for large tables
   - Lazy load chart component
   - Memoize chart calculations

Generate:
1. types/analytics.ts - Data types
2. composables/useChartData.ts - Data filtering logic
3. components/DateRangePicker.vue
4. components/BarChart.vue
5. components/LineChart.vue
6. components/PieChart.vue
7. components/DataTable.vue - Show raw data
8. pages/dashboard.vue - Main page

Explain:
- Why we aggregate data
- How to filter 365 days without API call
- Performance optimizations
- When to use each chart type
```

Review Claude's code:
- [ ] Do charts update when you filter?
- [ ] Does CSV export work?
- [ ] Is the responsive design good?
- [ ] Are there performance issues with large datasets?

**Make these intentional mistakes and fix them**:

1. **Mistake 1**: Inefficient data filtering
```typescript
// ❌ WRONG: Filters on every change, creates new arrays
const filtered = computed(() => {
  return dataset.value.filter(d => isInRange(d.date, startDate.value, endDate.value))
})

// ✅ RIGHT: Use memoization to avoid re-filtering same range
const filteredData = computed(() => {
  const key = `${startDate.value}-${endDate.value}`
  if (filterCache.get(key)) return filterCache.get(key)

  const result = dataset.value.filter(d => isInRange(d.date, startDate.value, endDate.value))
  filterCache.set(key, result)
  return result
})
```

2. **Mistake 2**: Chart re-renders on every data change
```typescript
// ❌ WRONG: Chart re-renders and re-animates
<BarChart :data="filteredData" />

// ✅ RIGHT: Only update chart when data structure changes
<BarChart v-if="key" :key="key" :data="chartData" />
```

3. **Mistake 3**: Handling missing data
```typescript
// ❌ WRONG: Ignores missing dates in range
const dates = filteredData.value.map(d => d.date)

// ✅ RIGHT: Fill in missing dates with zero values
const allDates = eachDayOfInterval({ start: startDate, end: endDate })
const complete = allDates.map(date =>
  filteredData.value.find(d => d.date === date) || { date, value: 0 }
)
```

**Test cases**:
- [ ] Select date range, charts update
- [ ] Export CSV has correct data
- [ ] Charts are responsive on mobile
- [ ] Large dataset (1000+ rows) doesn't lag
- [ ] Switching between chart types works
- [ ] Pie chart shows correct percentages

**Performance test**:
```bash
# Measure before optimization
Lighthouse: ___
FCP: ___ms
LCP: ___ms

# After optimization
# Goal: 90+ Lighthouse, <3s LCP
```

**Success Criteria**:
- [ ] All charts display correctly
- [ ] Data filtering works smoothly
- [ ] CSV export works
- [ ] Lighthouse 85+
- [ ] Can explain chart choice for each type
- [ ] Performance acceptable with large datasets

---

### Advanced: Real-Time Updates

**Ask Claude**:
```
Add real-time data updates:

1. Polling API every 10 seconds
2. WebSocket updates (if available)
3. Optimistic updates (show change before API confirms)
4. Detect data conflicts (if data changed on server)
5. Show "last updated" timestamp

Consider:
- Battery drain from polling
- Network overhead
- User notifications for important changes
```

**Challenges**:
- How do you handle conflicting updates from polling + user edit?
- How do you avoid re-animating charts on every small update?
- How do you gracefully degrade if API is slow?

---

## Exercise P.3: Complete CRUD - Book Management App

### Objective
Build a production-ready CRUD application with validation, error handling, and proper state management.

### Why This Skill Matters
- CRUD operations are the foundation of most web apps
- Teaches proper form validation (client + server)
- Teaches proper error handling and user feedback
- Teaches state management patterns
- Teaches TypeScript for type-safe CRUD

### Phase 1-3: Full Implementation

**Build**: Book Management App with:
- [ ] List books in table/grid
- [ ] Add book form with validation
- [ ] Edit book (modal or inline)
- [ ] Delete with confirmation
- [ ] Search/filter
- [ ] Sort by title/author/year
- [ ] Pagination
- [ ] Dark mode
- [ ] localStorage persistence

**Key Decisions**:
- Form validation library: VeeValidate + Zod vs. standalone Zod?
- State management: Pinia or composable?
- API vs. localStorage persistence?
- Table vs. grid layout?

**Ask Claude** (reference the existing exercise file for format):
```
Create book management CRUD app with production-ready code.

Start with types/validation:
- Zod schema for Book with validation rules
- Error handling and type safety

Then store:
- Pinia store with CRUD actions
- localStorage persistence

Components:
- BookForm.vue (add/edit)
- BookCard.vue (grid display)
- BookTable.vue (table display)
- SearchBar.vue
- ConfirmDialog.vue

Pages:
- books/index.vue (list)
- books/[id]/edit.vue (edit page)

Make it production-ready with:
- Error boundaries
- Proper validation messages
- Loading states
- Optimistic updates
```

---

## Exercise P.4: Weekly Report System (Your Practical Tool)

### Objective
Build a real tool you'll use throughout training to track your progress, then export reports for mentors.

### Why This Skill Matters
- **Practical**: You'll actually use this tool every week
- **Real Data**: Your own learning progress
- **Useful for mentors**: Standard format for feedback
- **Teaches integration**: Multiple features working together

---

### Phase 1: Understand (15 min)

**Concept**: Building Tools for Your Own Workflow

Read and answer:
- [ ] What should you track in a weekly report?
- [ ] Why does export format matter?
- [ ] How does structured data help trainers?
- [ ] What categories of activities matter?

---

### Phase 2: Generate & Review (20 min)

Ask Claude:
```
Design a weekly report tool:

1. What data should we capture?
   - Activities (learning, coding, debugging)
   - Time tracking
   - Blockers faced
   - Key learnings
   - Self-assessment

2. How should we structure it?
3. What export formats are useful?
   - JSON (for trainer systems)
   - Markdown (for sharing)
   - PDF (for portfolio)

4. How do we make it easy to fill out?
```

---

### Phase 3: Hands-On (180 min)

**Build**: Complete Weekly Report system (reference existing exercise for full spec)

Key features:
- [ ] Dashboard with current week
- [ ] Daily activity logger with categories
- [ ] Auto-calculated summary
- [ ] Self-rating (1-5 stars)
- [ ] AI Journal highlights
- [ ] Goals for next week
- [ ] Export to JSON/Markdown
- [ ] View past reports
- [ ] localStorage persistence
- [ ] Responsive design

**Data Models**:
```typescript
interface Activity {
  id: string
  category: 'learning' | 'coding' | 'debugging' | 'review' | 'ai-collab' | 'meeting' | 'other'
  description: string
  hoursSpent: number
  completed: boolean
}

interface DailyLog {
  id: string
  date: string
  activities: Activity[]
  blockers: string[]
  notes: string
}

interface WeeklyReport {
  id: string
  weekNumber: number
  startDate: string
  endDate: string
  dailyLogs: DailyLog[]
  summary: {
    totalHours: number
    completedTasks: number
    plannedTasks: number
    topBlockers: string[]
    keyLearnings: string[]
    aiJournalHighlights: string[]
  }
  selfRating: 1 | 2 | 3 | 4 | 5
  goalsForNextWeek: string[]
}
```

**Use Claude as your pair programmer**:
```
Let's build the weekly report tool together.

I'll request this in phases:

Phase 1: Store setup with persistence
- types/report.ts
- stores/reports.ts with localStorage

Phase 2: Components
- DailyLogForm.vue
- WeeklySummary.vue
- ExportButtons.vue

Phase 3: Pages
- pages/index.vue (dashboard)
- pages/history.vue (past reports)

For each phase, I'll review your code:
- Does it handle errors?
- Is the UX clear?
- Is the data structure logical?
- Does export format work?
```

**Success Criteria**:
- [ ] Can log activities daily
- [ ] Summary auto-calculates
- [ ] Export to JSON works
- [ ] Export to Markdown works
- [ ] Data persists
- [ ] Can view past reports

---

## Exercise P.5: Multi-Page App with Vue Router

### Objective
Build a complete multi-page application demonstrating routing, layouts, and navigation patterns.

### Why This Skill Matters
- Real apps have multiple pages and complex navigation
- Teaches route protection and dynamic routing
- Teaches layout composition
- Teaches navigation patterns (breadcrumbs, active links)

### Build
Multi-page app with:
- [ ] Home, About, Products, Contact pages
- [ ] Nested routes (/products/:id)
- [ ] Active link highlighting
- [ ] Breadcrumb navigation
- [ ] Page transitions
- [ ] 404 catch-all
- [ ] Two layouts (default + auth)
- [ ] Responsive navbar

---

## Integration with AI-Era Curriculum

### How These Fit Together

**AI-Era Exercises** (Theory + Decision-Making):
- Learn WHY to use certain patterns
- Understand security implications
- Reason about performance
- Code review skills
- Threat modeling

**Practical Skills Exercises** (Implementation):
- Apply decisions to real code
- Build production-ready features
- Handle real-world complexity (timezones, large datasets, validation)
- Integrate multiple libraries
- Solve integration problems

### Recommended Timeline

```
Day 1-3: Complete AI-Era exercises (understand concepts)
       ↓
Week 2: Practical skills exercises (apply concepts)
       ├─ P.1: Calendar (practice date handling)
       ├─ P.2: Dashboard (practice data visualization)
       ├─ P.3: CRUD (practice state management)
       ├─ P.4: Report Tool (practice integration)
       └─ P.5: Router (practice navigation)
       ↓
Day 4: Capstone project (combine everything)
```

### Evaluation Rubric (Same as AI-Era)

| Criteria | Weight | Score |
|----------|--------|-------|
| **Code Quality** | 25% | Type-safe, clean, documented |
| **Functionality** | 25% | All features work, handles errors |
| **Security** | 25% | Validates input, proper auth, no vulnerabilities |
| **Performance** | 15% | Lighthouse 85+, optimized |
| **AI Collaboration** | 10% | Effective prompts, reviews code |

---

## Tips for Success

### ✅ Do This
- [ ] Review Claude's code before using it
- [ ] Ask "why" for every implementation choice
- [ ] Test edge cases (empty data, large datasets, errors)
- [ ] Document what you learned
- [ ] Make intentional mistakes and debug
- [ ] Show your code to mentor for feedback

### ❌ Don't Do This
- [ ] Copy-paste Claude code without reading
- [ ] Use first solution without considering trade-offs
- [ ] Test only happy path
- [ ] Ignore performance warnings
- [ ] Skip error handling
- [ ] Use hardcoded values

---

## Common Pitfalls & Solutions

### Calendar Exercise
**Problem**: Timezone bugs with dates
**Solution**: Always work with dates at 00:00 in user's timezone

**Problem**: Lunar calculation off by one
**Solution**: Verify with online lunar calendar, test edge dates (year boundaries)

### Dashboard Exercise
**Problem**: Charts re-render and re-animate on every data change
**Solution**: Use `v-if :key` to prevent unnecessary re-renders

**Problem**: Filtering 1000+ rows is slow
**Solution**: Memoize filtering, use virtual scrolling for tables

### CRUD Exercise
**Problem**: Form validation not working
**Solution**: Check both client (VeeValidate) and server (Zod) validation

**Problem**: Optimistic updates cause conflicts
**Solution**: Always check server response and revert if needed

### Report Tool
**Problem**: localStorage fills up
**Solution**: Implement data cleanup (delete old reports after 6 months)

**Problem**: Export format doesn't match
**Solution**: Validate export JSON against schema before sharing

---

## Getting Help

**When stuck**:
1. Review the AI-era concepts this exercise teaches
2. Ask Claude: "I'm building [feature]. Here's what I tried. Why doesn't it work?"
3. Show your code to mentor
4. Check edge cases

**Claude Prompt Template**:
```
I'm working on [exercise name].

Here's what I'm building:
[Describe feature]

Here's what I tried:
[Paste code]

Problem:
[What doesn't work]

Questions:
1. What's the root cause?
2. How would you solve it?
3. Are there better approaches?
```

---

## Complete Deliverables Checklist

For each practical exercise:
- [ ] GitHub repo with clean history
- [ ] TypeScript (no `any` types)
- [ ] Error handling
- [ ] Responsive design
- [ ] Dark mode support
- [ ] Production-ready code
- [ ] README with setup instructions
- [ ] AI Journal entries
- [ ] Screenshots/demo

---

**Status**: Ready to pair program with Claude 🚀

**Time Commitment**:
- P.1 (Calendar): 90 minutes
- P.2 (Dashboard): 120 minutes
- P.3 (CRUD): 120 minutes
- P.4 (Report): 180 minutes
- P.5 (Router): 120 minutes

**Total**: 630 minutes (~10.5 hours)

**Combined with AI-Era Exercises (23 hours)**: 33.5 hours total = complete frontend training with both theory and practice.
