# Module 3 : Phase 3 — Tasks (Qui? Quand?)

## 🎯 Objectifs d'apprentissage

À la fin de ce module, vous pourrez :

- Décomposer le Design en sprints
- Écrire des tasks avec acceptance criteria
- Estimer effort et identifier risques
- Planifier l'exécution en ordre de dépendances

**Durée** : 60 min | **Niveau** : Intermédiaire

---

## Qu'est-ce que la Phase 3?

**Phase 3** = Répondre à la question : **"Qui construit quoi, quand?"**

**Input** : Design (sdd-02-design.md)
**Output** : Tasks (sdd-03-tasks.md) + Code executed

### Livrables

Un document `tasks.md` qui contient :

1. **Sprint breakdown** (4-8 sprints)
2. **Task list détaillée** avec acceptance criteria
3. **Dépendances et ordre d'exécution**
4. **Estimation effort & risque**
5. **Implementation log** (au fil de l'avancement)

---

## Étape 1 : Identifier les épiques (high-level groupings)

**Épique** = Grosse feature pouvant prendre 2-4 sprints

### Pour DeftHedge

```
Epic 1: Foundation
  - SQL schema
  - Domain models
  - Validators

Epic 2: Console (FIX Engine)
  - FIX service
  - MonitoringService
  - Triggers
  - Price polling
  - Startup recovery

Epic 3: Api (REST + Real-time)
  - Controllers
  - SignalR hub
  - Event broadcaster

Epic 4: Testing & Deploy
  - Unit tests
  - Integration tests
  - Crash/recovery tests
  - ACI deployment
```

### Exercice : Vos épiques

Pour votre système hypothétique, identifier 3-4 épiques de haut niveau.

---

## Étape 2 : Décomposer en sprints

**Sprint** = 1-2 semaines, implémente 1-2 épiques partiellement

### Sprint 1: Foundation (1-2 weeks)

```
S1.1: Create SQL schema
  Task: Create fix_monitor_states table with indexes
  AC1: Table exists with all columns
  AC2: Indexes IX_Phase, IX_UpdatedAtUtc exist
  Effort: 4h | Risk: Low

S1.2: Domain models
  Task: Create MonitorCommand, MonitorState, TradeRecord
  AC1: All classes compile
  AC2: Serializable to JSON
  Effort: 6h | Risk: Low

S1.3: Validators
  Task: Validate all inputs
  AC1: 100% happy path passes
  AC2: Edge cases handled
  Effort: 4h | Risk: Low

Total Sprint 1: 14h (2 days for 1 dev)
```

### Sprint 2: Console FIX Engine (3-4 weeks)

```
S2.1: FIX Service
  Task: QuickFix/n integration + stunnel
  AC1: Can logon to 360T
  AC2: Can send/receive FIX messages
  Effort: 16h | Risk: Medium (FIX complexity)

S2.2: MonitoringService refactor
  Task: Persist every state transition to DB
  AC1: Every phase change persisted
  AC2: DB failures don't crash console
  Effort: 12h | Risk: Medium (state machine)

S2.3-S2.5: Triggers, Polling, Recovery
  ... (40h total for Epic 2)
```

### Structure

```
Sprint 1 → Sprint 2 → Sprint 3 → Sprint 4
(Foundation) (Console) (Api)  (Testing)

Dependency: S1 MUST finish before S2 starts
            S2 & S3 can overlap (some parallelization)
            S4 depends on S2 & S3 finishing
```

---

## Étape 3 : Écrire des tasks avec acceptance criteria

### Format

```
Task: [What to build]

Description: [Why + context]

Acceptance Criteria:
  [ ] AC1: [Testable requirement]
  [ ] AC2: [Testable requirement]
  [ ] AC3: ...

Dependencies: [Other tasks that must finish first]

Effort: [hours or story points]
Risk: [Low/Medium/High] + why
```

### Exemple : S1.1

```
Task: Create SQL schema (fix_monitor_states table)

Description:
Persistence layer foundation. Monitors need to be persisted
every state transition (Monitoring → QuoteRequested → ... → OrderFilled)
to guarantee RPO=0.

Acceptance Criteria:
  [ ] SQL table fix_monitor_states created with:
      - DealId (PK), Phase, Symbol, Amount, FilledQty, FilledPx, UpdatedAtUtc
  [ ] Indexes created:
      - IX_Phase (for querying by phase)
      - IX_UpdatedAtUtc (for ordering)
  [ ] Column constraints applied (NOT NULL, types)
  [ ] Geo-replication enabled (Azure SQL)
  [ ] Seed data loaded (test clients)

Dependencies: None (first task)

Effort: 4h
Risk: Low (straightforward SQL)
```

### Exercice : Écrire vos tasks

Pour Epic 1 (Foundation) de votre système, écrire 3 tasks avec AC.

---

## Étape 4 : Identifier dépendances

### Graph

```
S1.1 (SQL schema)
  ↓
S1.2 (Domain models)
  ↓
S1.3 (Validators)
  ↓
S2.1 (FIX Service) ——→ S2.2 (MonitoringService) ——→ S2.3-S2.5 (Triggers...)
                            ↓
S3.1 (REST Controllers) ←— S3.2 (SignalR Hub)
  ↓
S4.1-S4.4 (Tests & Deploy)
```

### Règles

- **Hard dependency** (→): Task B can't start until A finishes
- **Soft dependency** (- -): B would be better after A, but could start earlier

### Exemple

```
Dependency: FIX Service (S2.1) must finish before MonitoringService (S2.2)
Reason: MonitoringService calls FIX service, needs it working first

Dependency: Domain Models (S1.2) must finish before Validators (S1.3)
Reason: Validators validate these models
```

---

## Étape 5 : Estimation

### Method 1: Hours

```
Task                Effort    Reason
─────────────────────────────────────
S1.1 SQL schema     4h        Straightforward SQL
S1.2 Models         6h        3 classes, JSON serde
S1.3 Validators     4h        Fluent validation rules
S2.1 FIX service    16h       QuickFix/n learning curve
S2.2 Persistence    12h       Careful async/db handling
...
Total: 14+ weeks for 1 dev (roughly)
```

### Method 2: Story points (Fibonacci)

```
Task                Points    Why
─────────────────────────────────
Simple SQL          1         Straightforward
Add validator       2         Some logic
FIX service         5         Complex, learning curve
Crash recovery      8         Very tricky, risky
```

### Points ↔ Hours mapping

```
1 point = 2-4 hours
2 points = 4-8 hours
3 points = 8-13 hours
5 points = 13-21 hours
8 points = 21-34 hours (risky, consider splitting)
```

### Risk estimation

| Task | Risk | Why | Mitigation |
|------|------|-----|-----------|
| SQL schema | Low | Routine | none |
| FIX service | Medium | New library (QuickFix/n) | PoC early |
| Crash recovery | High | Timing-sensitive, hard to test | Extensive tests |
| Load testing | Medium | Assumptions about traffic | Monitor metrics |

---

## Étape 6 : Acceptance criteria checklist

### Good AC

✅ Testable:
- "Table has 3 columns with NOT NULL"
- "Can logon to 360T and send RFQ"
- "Latency < 100ms (p99)"

### Bad AC

❌ Vague:
- "Looks good"
- "Works properly"
- "No bugs"

### Template per task

```
Acceptance Criteria:
  [ ] Feature works in happy path
  [ ] Edge cases handled (null, negative, empty)
  [ ] Errors logged (not silently ignored)
  [ ] Performance acceptable (< target latency)
  [ ] Code reviewed & merged
  [ ] Tests written (unit or integration)
  [ ] Documentation updated
```

---

## Implementation Log (update as you go)

```markdown
| Sprint | Task | Status | Notes |
|--------|------|--------|-------|
| 1 | SQL schema | ✅ Done | Azure SQL created, geo-replication on |
| 1 | Domain models | 🔄 In-progress | 60% done, TradeRecord remains |
| 1 | Validators | 🔴 Blocked | Waiting on TradeRecord class |
| 2 | FIX service | 🔴 Not started | Depends on S1 |
| ... | ... | ... | ... |
```

---

## Pièges courants

### ❌ Pièges

1. **Tasks trop grosses**
   - ❌ "Build entire FIX service"
   - ✅ "S2.1: FIX logon", "S2.2: Send RFQ", "S2.3: Receive Quote"

2. **Pas d'AC (acceptance criteria)**
   - ❌ "Implement monitoring"
   - ✅ "AC1: State persisted, AC2: Errors logged, AC3: Tested"

3. **Oublier dépendances**
   - ❌ Planning parallèle de tâches dépendantes
   - ✅ Draw dependency graph

4. **Sous-estimer risque**
   - ❌ FIX service = 4h
   - ✅ FIX service = 16h (QuickFix/n learning curve)

5. **Pas de testing tasks**
   - ❌ "Testing happens at the end"
   - ✅ Dédier Sprint 4 entier à tests

---

## Exemple : DeftHedge sprints

### Sprint 1: Foundation (1-2 weeks)
- S1.1: SQL schema (4h)
- S1.2: Domain models (6h)
- S1.3: Validators (4h)
Total: 14h

### Sprint 2: Console FIX Engine (3-4 weeks)
- S2.1: FIX Service (16h)
- S2.2: MonitoringService refactor (12h)
- S2.3: Triggers (12h)
- S2.4: Polling (8h)
- S2.5: Recovery (8h)
Total: 56h

### Sprint 3: Api & Real-time (2-3 weeks)
- S3.1: REST controllers (12h)
- S3.2: SignalR hub (12h)
- S3.3: Event broadcaster (8h)
Total: 32h

### Sprint 4: Testing & Deploy (2-3 weeks)
- S4.1: Unit tests (20h)
- S4.2: Integration tests (16h)
- S4.3: Load test (8h)
- S4.4: ACI deploy (12h)
Total: 56h

**Grand total**: 158 hours = 4 weeks for 1 dev (8h/day, 5 days/week)

---

## Résumé

**Phase 3 = Organiser l'EXÉCUTION**

```
Épiques                → Groupements logiques
Sprints                → 1-2 week cycles
Tasks + AC             → Quoi faire, comment vérifier?
Dépendances            → Ordre d'exécution
Estimation             → Hours ou story points + risk
Implementation Log     → Track progress
```

**Livrable** : `tasks.md` (200-400 lignes) + Code executed

**Validation** : Toutes les ACs cochées avant merging

---

## Prochain module

[Module 4 : Cas d'étude — DeftHedge](04-case-study-defthedge.md)

Walk-through complet (Requirements → Design → Tasks).

---

**Fin du Module 3** ✅
