# Module 6 : Modern Workflow — Specify/Plan/Tasks/Implement + Claude

## 🎯 Objectifs d'apprentissage

À la fin de ce module, vous pourrez :

- Comprendre le workflow **Specify → Plan → Tasks → Implement** (modern SDD)
- Intégrer **Claude comme "coding agent"** dans votre processus
- Utiliser **GitHub Spec Kit** pour documenter chaque phase
- Livrer un produit en **2-3 semaines** avec qualité (vs. 2-3 mois)
- Pratiquer le **"reviewable chunks"** workflow (petites PRs, isolées, testables)

**Durée** : 90 min | **Niveau** : Avancé

**Prerequisites** : Modules 0-3

---

## Le Modern Workflow: Specify/Plan/Tasks/Implement

### Vs. Traditional SDD

```
Traditional SDD (academic):
  Phase 1: Requirements (2 weeks)
  Phase 2: Design (3 weeks)
  Phase 3: Tasks (planning, 1 week)
  Code: (8+ weeks)
  
Modern Workflow (practical):
  Specify: User journeys + outcomes (3-5 days, iterative)
  Plan: Technical rulebook for Claude (3-5 days, iterative)
  Tasks: Small chunks Claude can execute (1 day planning)
  Implement: Claude codes, you review (iterative, parallel)
  
Total: 2-3 weeks to MVP (vs. 3+ months)
```

### Key difference: Claude is the "coding agent"

```
Traditional: Human writes spec → Human designs → Human codes
             (3 separate roles)

Modern:      You specify WHAT + HOW → Claude builds
             (Claude understands context, stays aligned)
```

---

## Phase 1: SPECIFY (User journeys, not tech specs)

### What is "Specify"?

**Specify** = Define the user experience you want to create.

**NOT**:
- ❌ "Build an API"
- ❌ "3 tables, REST endpoints, async messaging"

**YES**:
- ✅ "Traders want to set automatic FX trades without monitoring"
- ✅ "They define: 'Buy EUR if rate hits 1.10'"
- ✅ "They get notifications when trades execute"
- ✅ "They can cancel anytime"

### Specify Template (GitHub issue)

```markdown
# Specify: [Feature Name]

## User Journey

**Who**: [User persona]

**Problem**: [What problem do they have?]

**Desired Experience**: [What should happen?]
- Step 1: User does X
- Step 2: System responds with Y
- Step 3: User sees Z

## Success Metrics

- [ ] User can [do thing] in < [time]
- [ ] System responds < [latency]
- [ ] [Outcome] improves by [metric]

## Edge Cases / Variants

- What if [edge case]? → System should [response]
- What if [error]? → System should [recovery]

## Acceptance by users

- [ ] Product manager reviews and agrees
- [ ] Sample users (if available) agree this solves their problem
```

### Example: DeftHedge Specify

```markdown
# Specify: FX Trade Automation

## User Journey

**Who**: FX Traders (institutional)

**Problem**: Manual price monitoring is tedious and error-prone.
Want to execute trades automatically at target prices.

**Desired Experience**:
1. Trader registers a "monitor": "Sell 1M EUR, buy USD, only if EUR/USD stays between 1.05-1.10"
2. System continuously checks prices
3. When conditions met, system executes trade automatically
4. Trader gets notification: "Trade executed: 1M EUR sold @ 1.085"
5. Trade is booked (no risk of loss)

## Success Metrics

- [ ] Trader can register monitor in < 2 minutes
- [ ] System responds to price changes in < 100ms
- [ ] Zero trades lost (RPO=0) even if system crashes
- [ ] 99.95% uptime (traders can trust it)

## Edge Cases

- What if 360T (liquidity provider) is down?
  → System keeps monitoring, trader can manually force order
- What if network latency spikes?
  → System retries, uses exponential backoff
- What if system crashes while trade is in-flight?
  → Restart recovers via FIX sequence numbers, trade completes

## Acceptance

- [ ] Trader interviews confirm this solves their problem
- [ ] CFO approves: RPO=0 requirement (money is at risk)
- [ ] Compliance: FIX + FCA regulations OK
```

### Claude's role in Specify

```
You: "I'm building FX trading automation. Traders want auto-execution."
     "Here's a rough user journey..."

Claude:
- Reads your journey
- Suggests edge cases you might have missed
- Identifies success metrics
- Clarifies assumptions ("Does it handle disconnects?")
- Generates detailed Specify doc

Result: Clear "what" + "why" for Claude to understand
```

---

## Phase 2: PLAN (Technical rulebook for Claude)

### What is "Plan"?

**Plan** = Technical roadmap + constraints that Claude needs to know.

This is where you tell Claude:
- "Here's our tech stack"
- "Here are our architectural patterns"
- "Here are the constraints (compliance, perf, costs)"

Claude uses this to make good technical decisions.

### Plan Template (GitHub issue)

```markdown
# Plan: [Feature Name]

## Architecture Overview

[C4 diagram or narrative]

## Technology Stack

| Layer | Tech | Why |
|-------|------|-----|
| Language | C# | FIX ecosystem |
| Database | Azure SQL | ACID, geo-replication |
| Messaging | Service Bus | Durable, 99.9% SLA |

## Architectural Patterns

- [Pattern 1]: Used for [problem]. See: [internal doc link]
- [Pattern 2]: Used for [problem]. See: [internal doc link]

## Constraints & Requirements

### Functional
- Must support [feature]
- Must integrate with [legacy system]
- Must not break [existing behavior]

### Non-Functional
- SLA: 99.95% uptime
- Latency: < 100ms for [operation]
- RPO: 0 (zero data loss)
- RTO: < 5 minutes
- Compliance: GDPR, FCA, MiFID II

### Technical Debt / Decisions
- [Decision D1]: Why we chose [option]
- [Decision D2]: Why we chose [option]

## Data Model

[Entity-relationship diagram or schema]

## Integration Points

- [System A]: API, payload format, error handling
- [System B]: Event-driven, topics, retention

## Known Challenges

- [Challenge 1]: Mitigation: [solution]
- [Challenge 2]: Mitigation: [solution]

## For Claude: Critical Context

If you're a coding agent reading this, here's what you need to know:
- [ ] Our RPO=0 requirement means: persist state BEFORE action
- [ ] Our latency target (<100ms) means: cache aggressively
- [ ] Our compliance needs mean: audit every sensitive operation
- [ ] Our multi-tenant architecture means: filter by ClientId everywhere
```

### Example: DeftHedge Plan

```markdown
# Plan: FX Trading System

## Architecture Overview

2 services:
- Console (FIX engine): Stateful, always-on, handles price polling & trade execution
- Api (REST + SignalR): Stateless, scalable, handles traders & dashboard

Communication: Azure Service Bus (durable messaging)
Persistence: Azure SQL (ACID, geo-replication)

## Technology Stack

| Layer | Tech | Why |
|-------|------|-----|
| Language | C# net10.0 | FIX ecosystem, performance |
| FIX | QuickFix/n + stunnel | Industry standard, TLS to 360T |
| API | ASP.NET Core 10 | REST + WebSocket (SignalR) |
| Database | Azure SQL | ACID, geo-redundancy |
| Messaging | Service Bus | Durable, 99.9% SLA |
| Deploy | Azure ACI | No VMs, simple |

## Critical Context for Claude

**If you're the coding agent, remember**:
1. **RPO=0 requirement**: Before sending FIX order, persist state to DB
2. **FIX SeqNum recovery**: On restart, re-subscribe FIX sequence numbers to replay ExecutionReports
3. **Multi-tenant**: Every query filters by ClientId (not optional)
4. **Audit trail**: Trade execution = financial record, log everything
5. **Latency matters**: RFQ → Quote < 100ms is competitive advantage

## Non-Functional

- SLA: 99.95% (4.4 hours downtime/month)
- RPO: 0 (zero trade loss)
- RTO: < 5 minutes
- Latency: RFQ → Quote < 100ms
- Throughput: 30 concurrent deals, 110 trades/day
```

### Claude's role in Plan

```
You: "Here's our Specify doc. Now generate the Plan."
     [Attach internal architecture docs, design standards]

Claude:
- Reads Specify → understands user needs
- Reads internal docs → understands your patterns
- Generates Plan with:
  - C4 diagram
  - Tech stack choices (justified)
  - Data model
  - Constraints for implementation

You review Plan:
- "Does this match our architecture?"
- "Any compliance gaps?"
- "Any performance concerns?"
- Iterate 2-3x until approved

Result: Claude has a "rulebook" for building the feature
```

---

## Phase 3: TASKS (Small, reviewable chunks)

### What is "Tasks"?

**Tasks** = Atomic, independently-testable work items.

Each task should be:
- **Small** : 1-2 days of work (max)
- **Focused** : Solves one specific problem
- **Reviewable** : Results in 1 PR < 500 LOC
- **Testable** : Can test in isolation
- **Valuable** : User can see progress

### NOT "Build authentication" (too big)
### YES "Create user registration endpoint that validates email format" (small)

### Task Template (GitHub issue)

```markdown
# Task: [Specific work item]

## Description

What needs to be built? Why? (Reference Specify + Plan)

Example:
"Create user registration endpoint (Phase: Specify says traders register monitors,
Plan says REST endpoint + validation, this task implements the endpoint)"

## Acceptance Criteria

- [ ] POST /api/monitors/register accepts MonitorCommand JSON
- [ ] Validates all fields (DealId, Symbol, Amount, SettlementDate, StrategyContext)
- [ ] Returns 200 + dealId on success
- [ ] Returns 400 with error list on validation failure
- [ ] Errors are helpful (e.g., "StopLoss must be < TakeProfit")
- [ ] Tests written (happy path + 5 edge cases)
- [ ] Logs registration attempt (INFO)
- [ ] Logs validation errors (WARNING)
- [ ] Code reviewed & merged

## Implementation Notes

- Use existing MonitorCommandValidator (don't rewrite)
- Call IMonitoringService.Register() (in Console)
- Publish MonitorCommand to Service Bus (for Console to receive)
- Don't persist to DB here (Console does that)

## Testing

```csharp
[Fact]
public async Task Register_ValidCommand_Returns200WithDealId()
{
    var cmd = new MonitorCommand { DealId = "DEAL123", ... };
    var result = await controller.Register(cmd);
    Assert.Equal(200, result.StatusCode);
}

[Fact]
public async Task Register_InvalidStopLoss_Returns400()
{
    var cmd = new MonitorCommand { 
        StopLoss = 100, 
        TakeProfit = 50  // Invalid: StopLoss > TakeProfit
    };
    var result = await controller.Register(cmd);
    Assert.Equal(400, result.StatusCode);
}
```

## Effort & Risk

- Effort: 4 hours
- Risk: Low (straightforward endpoint)
- Blockers: MonitorCommandValidator must be done first

## Related Tasks

- Depends on: Task S1.3 (Validators)
- Blocks: Task S3.2 (SignalR broadcast)
```

### Example: DeftHedge Tasks (abbreviated)

```
S1.1: Create SQL schema (fix_monitor_states, fix_trades)
      AC: Tables exist, indexes exist, geo-replication on
      Effort: 4h, Risk: Low

S1.2: Create domain models (MonitorCommand, MonitorState, TradeRecord)
      AC: Classes compile, serializable to JSON
      Effort: 6h, Risk: Low

S2.1: Integrate FIX service (QuickFix/n + stunnel)
      AC: Can logon to 360T, send RFQ, receive Quote
      Effort: 16h, Risk: Medium

S3.1: Create REST endpoint POST /api/monitors/register
      AC: Validates input, publishes to Service Bus, returns dealId
      Effort: 4h, Risk: Low

S4.1: Unit test MonitoringService state machine
      AC: 80%+ coverage, tests for Register/Stop/Cancel/Update
      Effort: 8h, Risk: Medium (state machine complexity)
```

### Claude's role in Tasks

```
You: "Break down the Plan into tasks. Each task < 2 days."

Claude:
- Reads Spec → understands "why"
- Reads Plan → understands "how"
- Generates task list with:
  - Clear description
  - Acceptance criteria
  - Effort & risk
  - Dependencies
  - Testing approach

You review:
- "Are these chunks small enough?"
- "Are dependencies clear?"
- Iterate 1-2x

Result: Claude has a "todo list" for building
```

---

## Phase 4: IMPLEMENT (Claude codes, you review)

### What is "Implement"?

**Implement** = Claude builds the code. You review focused changes.

Key difference from traditional:
- **Traditional** : Dev builds entire feature, PR is 2000 LOC monster
- **Modern** : Claude builds 1 task at a time, PR is 100-500 LOC, you review

### Workflow

```
1. You: "Claude, implement Task S1.1: Create SQL schema"
   
2. Claude:
   - Reads Spec (why traders need this)
   - Reads Plan (how to design the schema)
   - Reads Task S1.1 (what exactly to create)
   - Generates: init.sql with tables, indexes, comments
   
3. You review:
   - "Does this match the Plan?"
   - "Any missing indexes?"
   - Suggest: "Add comment about geo-replication"
   
4. Claude updates based on feedback
   
5. You: "Looks good, commit!"
   
6. Repeat for S1.2, S1.3, ... S4.4
```

### Reviewable chunks (Key principle)

Each task = 1 focused change you can understand in < 10 minutes

```
Good PR:
  S1.1: Add fix_monitor_states table + indexes
  - 50 lines SQL
  - 5 minutes to review
  - Clear: "Does table match Plan schema?"

Bad PR:
  "Build entire database + models + validators + API + tests"
  - 5000 lines
  - 3 hours to review
  - Unclear: "Wait, why did you change that?"
```

### Claude as coding agent

```
Spec tells Claude: "Why are we building this?"
                   → Trader wants automated FX execution

Plan tells Claude: "What's our architecture?"
                   → 2 services, FIX protocol, Service Bus, RPO=0

Task tells Claude: "What do I build right now?"
                   → POST /api/monitors/register endpoint

Result: Claude understands context, makes good decisions
        PR is small, focused, easy to review
        Feedback loop is tight (not waiting 3 days for review)
```

---

## Integration: GitHub Spec Kit + Claude + Workflow

### GitHub structure

```
Repository:
├── docs/
│   └── specs/
│       ├── 01-specify.md (GitHub issue converted to doc)
│       ├── 02-plan.md (GitHub issue converted to doc)
│       └── 03-tasks.md (Master list of tasks)
├── src/
│   └── (code here)
└── .github/
    └── issues/ (Specify, Plan, Task issues)
```

### Workflow timeline

```
Day 1-2:  Specify phase (GitHub Discussion)
          You describe idea
          Claude generates Specify doc
          Team reviews & approves

Day 3-4:  Plan phase (GitHub Issue)
          Claude generates Plan
          Architects review for technical soundness
          Iterate

Day 5:    Tasks phase (GitHub Project)
          Claude breaks Plan into tasks
          You refine, approve

Day 6-15: Implement phase (PRs)
          Claude implements Task S1.1
            → You review PR (5 min)
            → Merge
          Claude implements Task S1.2
            → You review PR (5 min)
            → Merge
          ...repeats...

Result: Feature complete in 2-3 weeks (vs. 2-3 months)
```

---

## Real example: 2-week FX Trading build

### Day 1: Specify

```
You: "I'm building FX trading automation"
Claude: "Got it. User journeys?"
You: "Traders register monitors, system auto-executes when price hits target"
Claude: "Generated Specify doc (user journeys, metrics, edge cases)"
You: "Looks good, traders approve"
```

### Day 2: Plan

```
Claude: "Read Specify. Generating Plan..."
Claude: "Need 2 services (Console FIX + Api), FIX protocol, Service Bus, SQL"
You: "Looks good, matches our architecture. Add: RPO=0 critical, FIX SeqNum recovery"
Claude: "Updated Plan with critical context"
```

### Day 3: Tasks

```
Claude: "Breaking Plan into 16 tasks across 4 sprints"
You: "S2.1 (FIX integration) seems big, split it into S2.1a/b/c"
Claude: "Split into 3 tasks: Logon, SendRFQ, ReceiveQuote"
```

### Day 4-15: Implement (12 days)

```
Day 4-5:   Claude codes S1.1-S1.3 (SQL + models)
           You review 3 small PRs (15 min total)

Day 6-8:   Claude codes S2.1a/b/c (FIX service)
           You review 3 PRs
           Small feedback: "Add timeout handling for RFQ"
           Claude updates

Day 9-12:  Claude codes S3.1-S3.3 (API + SignalR)
           You review 3 PRs
           Quick turnarounds

Day 13-15: Claude codes S4.1-S4.4 (tests + deploy)
           You review
           Deploy to staging!
```

**Result**: FX trading system live in 2 weeks

---

## Best practices: Specify/Plan/Tasks/Implement + Claude

### ✅ DO

1. **Start with Specify, not Plan**
   - Understand the user problem first
   - Technical decisions come after

2. **Make Plan readable for Claude**
   - Include: "For Claude: here's what you need to know"
   - Link to internal docs (architectural patterns, code standards)
   - Be explicit about constraints

3. **Keep tasks small**
   - Max 2 days work
   - Max 500 LOC per PR
   - One feature per task

4. **Review fast**
   - Task = small PR = 5 min review
   - Give feedback same day (keep Claude feedback loop tight)
   - Iterate 1-2x max

5. **Use GitHub as source of truth**
   - Specify issue → commit to docs/specs/01-specify.md
   - Plan issue → commit to docs/specs/02-plan.md
   - Tasks issue → linked to GitHub Project
   - PRs → reference tasks + Specify/Plan

### ❌ DON'T

1. **Skip Specify**
   - Going straight to Plan = Claude doesn't understand "why"
   - Result: Tech-first design, user needs missed

2. **Make Plan too abstract**
   - ❌ "High performance database"
   - ✅ "Azure SQL with geo-replication, < 100ms query latency"

3. **Make tasks too big**
   - ❌ "Build authentication system"
   - ✅ "Create user registration endpoint with email validation"

4. **Let PRs pile up**
   - Don't wait a week to review Claude's work
   - Tight feedback loop = better results
   - Review same day, merge fast

5. **Forget to document decisions**
   - Specify + Plan docs are "why we built it this way"
   - Future you (or new team member) will thank you

---

## FAQ: Specify/Plan/Tasks/Implement + Claude

**Q: How is this different from traditional agile?**
A: Agile = iterative & responsive. This = structured planning + AI-assisted execution. Best of both: plan once (right), execute iteratively (fast).

**Q: Do we really need Specify if we have Plan?**
A: Yes. Specify = user perspective. Plan = technical perspective. Both matter. Specify prevents building the wrong thing technically.

**Q: What if Specify/Plan change during Implement?**
A: Minor changes (1-2 tasks adjusted) = fine, normal. Major changes (add new feature, change architecture) = stop, loop back to Specify/Plan, update docs.

**Q: How long should Specify/Plan take?**
A: 5-10 days for medium feature. DeftHedge (complex system) = 10 days. Simple CRUD = 3 days.

**Q: Can Claude really understand all this context?**
A: Yes. Claude reads Spec + Plan + Task → understands scope, constraints, why. Results are aligned with your vision.

---

## Résumé: Modern Workflow

```
Specify   → Understand USER needs (user journeys, outcomes)
Plan      → Understand TECHNICAL solution (stack, constraints)
Tasks     → Break into SMALL work items (reviewable, testable)
Implement → Claude codes, you review FOCUSED changes

Result:
  ✓ Feature complete in 2-3 weeks (vs. 2-3 months)
  ✓ High quality (Claude understands full context)
  ✓ Easy to review (small PRs, focused feedback)
  ✓ Aligned with vision (Spec/Plan are source of truth)
```

---

## Exercice: 2-week build with Claude

### Scenario

You're building a **real-time notification system** for traders.

### Your task (4 hours total)

**Hour 1: Specify**
- Describe user journey (trader gets notification when trade executes)
- Success metrics (delivery < 1 second, 99.99% uptime)
- Edge cases (what if system down? what if user offline?)

**Hour 1: Plan**
- Suggest tech stack (messaging, persistence, real-time)
- Data model (users, notifications, subscriptions)
- Constraints (GDPR, latency, scale for 100k users)

**Hour 1: Tasks**
- Break into 10-15 tasks
- S1: Foundation (DB, models, validators)
- S2: Backend (notification service, persistence)
- S3: Real-time (WebSocket/SignalR)
- S4: Testing & deploy

**Hour 1: Iterate with Claude**
- Ask Claude to review your Specify
- Ask Claude to generate Plan
- Ask Claude to break into tasks
- Refine each

### Deliverables

- Specify doc (markdown)
- Plan doc (markdown)
- Task list (15+ tasks with AC)

---

## Conclusion

**Specify/Plan/Tasks/Implement = SDD evolved for the AI era**

- **Specify** = Don't build wrong thing (user-centric)
- **Plan** = Don't build it wrong (technical soundness)
- **Tasks** = Don't get overwhelmed (small chunks)
- **Implement** = Claude builds, you guide (AI-assisted development)

**With Claude as your coding agent**:
- You describe what to build
- Claude understands the full context (Spec + Plan)
- Claude builds small, reviewable chunks
- You review fast, iterate tight
- Feature ships in 2-3 weeks

Welcome to modern software development. 🚀

---

## Ressources

- **GitHub Spec Kit**: https://github.com/github/spec-kit
- **Claude Code**: https://claude.com/claude-code
- **Modern Workflow**: This paradigm (Specify/Plan/Tasks/Implement)

---

**Fin du Module 6** ✅

Retour à [INDEX](INDEX.md)
