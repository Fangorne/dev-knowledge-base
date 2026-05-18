# Module 5 : Bonnes pratiques & Pièges à éviter

## 🎯 Objectifs d'apprentissage

À la fin de ce module, vous pourrez :

- Reconnaître les pièges SDD courants
- Appliquer les bonnes pratiques à votre projet
- Juger quand boucler une phase vs. itérer
- Éviter les erreurs coûteuses

**Durée** : 45 min | **Niveau** : Avancé

---

## Bonnes pratiques Phase 1 (Requirements)

### ✅ DO: Impliquer tous les stakeholders

**Good** :
- Product manager, ops, architecture, legal, finance dans la Phase 1
- Chacun apporte sa perspective (métier, scalabilité, compliance, coûts)

**Bad** :
- Architect writes requirements alone
- → Discovers compliance requirements in Phase 3 (too late, rework)

### ✅ DO: Mesurer les non-fonctionnels

**Good** :
- "SLA 99.95%" (mesurable)
- "RPO < 1 hour" (measurable)
- "Latency p99 < 100ms" (measurable)

**Bad** :
- "High availability" (vague)
- "Fast" (subjective)
- "Scalable" (no target)

### ✅ DO: Documenter les hypothèses

**Good** :
```
Assumption: 360T API won't change format (for 6 months)
If violated: Need to adapt message parsers
Risk: Low (LP rarely changes APIs)
Contingency: Monitor 360T releases
```

**Bad** :
- Assumption not documented
- → API changes, causes surprise rework

### ✅ DO: Know when to stop Phase 1

**Checklist** :
- [ ] All stakeholders agree on use cases?
- [ ] Non-functionals defined & measurable?
- [ ] Risks identified?
- [ ] Assumptions documented?
- [ ] Budget approved?

If YES → Phase 1 done. Move to Phase 2.
If NO → More discussion needed.

### ❌ DON'T: Mélanger requirements et design

**Bad** :
- "We'll use Kubernetes"
- "API will be GraphQL"
- "Database is PostgreSQL"

**Good** :
- (Requirements) "System must scale to 10k users"
- (Design) "We'll use Kubernetes to achieve this"

Why? Requirements are eternal (quoi?). Design is a choice (comment?).

---

## Bonnes pratiques Phase 2 (Design)

### ✅ DO: Evaluate options, don't just pick one

**Good** :
```
D1. Topologie?
  A) Monolithe (simple, hard to scale)
  B) 2 services (balanced) ← CHOICE
  C) Microservices (complex, overkill)

Why B? Meets scalability requirement, lower complexity than C
```

**Bad** :
```
D1. We're using 2 services.
```
(No alternatives considered, no justification)

### ✅ DO: Include all failure modes

**Good design addresses**:
- What if DB goes down? (backup, replication)
- What if network latency spikes? (retry, timeout)
- What if a service crashes? (auto-restart, health checks)

**Bad design ignores** :
- "Assume network is reliable"
- "Assume DB never fails"
- → Real world proves wrong → hot-fix in production

### ✅ DO: Think about operations

**Good design includes**:
- How to monitor (logs, metrics, traces)
- How to debug (request tracing, correlation IDs)
- How to deploy (blue-green, canary)
- How to rollback (versioning, feature flags)

**Bad design ignores ops** :
- "Software engineers ship code, ops runs it"
- → Ops can't debug, can't fix bugs, angry cycle

### ✅ DO: Know when to stop Phase 2

**Checklist** :
- [ ] All D# decisions justified?
- [ ] C4 diagram makes sense?
- [ ] Failure modes addressed?
- [ ] Tech stack justifiable?
- [ ] Stakeholders agree?

If YES → Phase 2 done. Move to Phase 3.
If NO → Design review needed.

### ❌ DON'T: Over-engineer

**Bad** :
- Microservices for 100 users
- Event sourcing for simple CRUD app
- Kubernetes for batch job

**Good** :
- Monolithe for 100 users (scale later if needed)
- Simple SQL for simple app
- Cron job for batch job

Rule of thumb: **YAGNI** = "You Aren't Gonna Need It"

---

## Bonnes pratiques Phase 3 (Tasks)

### ✅ DO: Break down into small tasks

**Good** :
```
S1.1: Create users table (4h)
S1.2: Create users validator (2h)
S1.3: Create users repository (4h)
```

**Bad** :
```
S1: Database & models (40h)
```

Why? Small tasks = easier to parallelize, easier to track progress, easier to debug.

### ✅ DO: Write acceptance criteria

**Good** :
```
AC1: Function returns 200 OK
AC2: Response includes user ID and name
AC3: Duplicate emails rejected with 400
AC4: Error message is helpful
```

**Bad** :
```
AC1: Works correctly
```

Why? AC = shared understanding between dev and QA. Prevents "but I thought it meant..."

### ✅ DO: Estimate pessimistically

**Good** :
- FIX integration: 16h (not 4h)
- Crash recovery: 20h (not 5h)
- Load testing: 16h (not 4h)

**Bad** :
- "It's just one API call, 2h"
- → Discovers complexity, takes 16h

Rule of thumb: Multiply initial estimate by 1.5-2x for unknowns.

### ✅ DO: Parallel work where possible

**Good dependencies** :
```
S1: Foundation (no dependencies) ← 1 dev
    ↓
S2 & S3 overlap: Console dev on S2, Api dev on S3 ← 2 devs
    ↓
S4: Testing (depends on S2 & S3) ← 1-2 devs
```

**Bad**: Sequential sprints, 1 dev, total time = sum

### ❌ DON'T: Start coding without Phase 1 & 2

**Bad scenario** :
```
Day 1: Start coding
Day 5: Discover major requirement (RPO=0, zerodowntime)
Day 10: Rework entire persistence layer
Day 30: Finally have working product
Cost: 3x wasted time
```

**Good scenario** (SDD) :
```
Week 1-2: Phase 1 (clarify RPO=0)
Week 3-5: Phase 2 (design for RPO=0)
Week 6-13: Phase 3 (code, minimal rework)
Cost: On time
```

---

## Signes d'alerte (Red flags)

### 🚩 Red flag 1: Phase 2 completely changes Phase 1

**Symptom** :
- Phase 1: "10 users"
- Phase 2: "Oh wait, actually 10k users simultaneously"

**Action** :
- Stop. Go back to Phase 1.
- Clarify with stakeholders.
- Update requirements & design.

**Prevention** :
- Phase 1 should be thorough (loops with stakeholders, not just one meeting)

### 🚩 Red flag 2: Fundamental disagreement on design

**Symptom** :
- Architect: "We need microservices"
- Ops: "We can't support that complexity"

**Action** :
- Stop. Have design review.
- Agree on decision (D#) with all stakeholders.
- Document tradeoffs.

**Prevention** :
- Include all stakeholders in Phase 2 (not just architects)

### 🚩 Red flag 3: Tasks reveal design flaws

**Symptom** :
- During Sprint 2, discover "RPO=0 doesn't work with our design"

**Action** :
- Stop. Fix design.
- Update Phase 2 doc.
- Adjust Phase 3 tasks.

**Prevention** :
- Deep design review before Phase 3 (test assumptions)
- PoC critical paths (e.g., FIX integration)

### 🚩 Red flag 4: Over-engineering in Phase 3

**Symptom** :
- Task S1.1: "Create 10 tables"
- Task S1.2: "Write 1000 lines of ORM code"

**Action** :
- Split into smaller tasks (S1.1, S1.1a, S1.1b, etc.)
- Estimate each < 8h

**Prevention** :
- Task breakdown should be detailed (5-20 lines per task)

---

## Hybrid: SDD + Agile

**Best practice** : Phase 1 & 2 rigorous, then Agile Phase 3

```
Phase 1 (1-2 weeks)
  ↓
Phase 2 (1-3 weeks)
  ↓
Phase 3: Agile Sprints (2-week cycles)
  Each sprint executes part of design
  Design may need minor tweaks (not rework)
  If major issues found → stop sprint, fix design
```

### Metrics

| Stage | Rework expectation |
|-------|-------------------|
| Phase 1 → Phase 2 | 10-20% (normal) |
| Phase 2 → Phase 3 | 5-10% (good design) |
| Phase 3 within sprint | < 5% (well-designed task) |

If Phase 3 has >30% rework, design was bad.

---

## Quand SDD n'est pas approprié

### Prototypes / POCs

**Don't do** :
- Full Phase 1 + 2 for a throw-away prototype

**Do instead** :
- Phase 1 rapid (1-2 days, validate concept)
- Skip Phase 2 (rough design ok)
- Phase 3: quick implementation

### Startup MVP / Lean

**Don't do** :
- 5 weeks planning before any code

**Do instead** :
- Hybrid: Phase 1 (1 week), Phase 2 (rough), Phase 3 Agile (fast iteration)
- Once product-market fit, redo Phase 2 (proper design)

### Teams < 2 devs

**Overhead** of SDD documentation not worth it for solo dev

**Do instead** :
- Light Phase 1 (checklist, not document)
- Design on whiteboard (not formal doc)
- Phase 3: Agile

---

## Lessons from real projects

### Case 1: JPMorgan FX Trading (hypothetical, but realistic)

**Used SDD correctly** :
- Phase 1: 4 weeks (multiple stakeholder loops)
- Phase 2: 6 weeks (architecture review by 3 teams)
- Phase 3: 12 weeks (Agile sprints, on time)

**Result** : Reliable, scalable, passed regulatory audit

### Case 2: Startup (identity verification)

**Skipped SDD** :
- Day 1: Start coding (MVP mindset)
- Week 4: Discover GDPR compliance requirements → rework
- Week 12: Still not compliant, team burnt out

**Lesson** : Even startups need Phase 1 for legal/compliance

### Case 3: Microservices over-engineering

**Used SDD wrong** :
- Phase 1: Good
- Phase 2: Chose microservices (overkill)
- Phase 3: Took 3x longer to implement + ops nightmare

**Lesson** : Trade-offs matter. Simpler is often better.

---

## Checklist: Before you start your project

### Phase 0: Am I ready for SDD?

- [ ] Do I have buy-in from stakeholders for 5-week planning?
- [ ] Is the system complex enough to warrant SDD (>2 services)? 
- [ ] Is the system critical (finance, healthcare, safety)?
- [ ] Is my team >2 people?
- [ ] Do I have time for planning (deadline not in 2 weeks)?

If **all YES** → SDD is good fit
If **some NO** → Consider hybrid (light Phase 1 + 2, Agile Phase 3)
If **all NO** → Maybe just do Agile without SDD (accept rework risk)

### Phase 1: Requirements review

- [ ] Use cases clear? (5-10 UC, not 50)
- [ ] Non-functionals measurable? (SLA, latency, RPO, RTO)
- [ ] Risks identified & mitigated?
- [ ] Assumptions documented?
- [ ] All stakeholders signed off?

### Phase 2: Design review

- [ ] D# decisions justified with trade-offs?
- [ ] C4 diagram makes sense to everyone?
- [ ] Failure modes addressed?
- [ ] Tech stack defensible?
- [ ] Ops reviewed (monitoring, alerting, deployment)?

### Phase 3: Task review

- [ ] Tasks <= 8h each (can split larger)?
- [ ] Acceptance criteria testable?
- [ ] Dependencies clear?
- [ ] Risk high items have contingency?
- [ ] Team capacity matches sprint plan?

---

## Résumé

**SDD best practices**:

```
✓ Phase 1: Involve all stakeholders, measure NFRs, document assumptions
✓ Phase 2: Evaluate options, address failure modes, think ops
✓ Phase 3: Small tasks, clear AC, realistic estimates
✓ Red flags: Monitor for scope changes, disagreements, design flaws
✓ Hybrid: Light SDD + Agile often better than pure SDD or pure Agile
✓ Know when to use: Critical systems, complex systems, larger teams
```

---

## Dernier exercice : Votre projet

### Reflexion

1. **Quel type de système allez-vous construire?** (startup, enterprise, hardware, other)
2. **Criticité?** (prototype, MVP, production)
3. **Complexité?** (simple CRUD, distributed system, real-time)
4. **Équipe?** (solo, 2-3 devs, 10+ devs)

### Décision

- **SDD pure** : Si complexe + critique + équipe > 2
- **Hybrid** : Si startup MVP ou équipe solo
- **Agile pur** : Si prototype / POC

### Application

Appliquer le template SDD à votre projet :
1. Écrire requirements (2-3 pages)
2. Esquisser design (2-3 décisions clés)
3. Identifier 5 tâches clés

Durée : 2 heures.

---

## Conclusion

**SDD n'est pas overhead — c'est un investissement**.

```
5 weeks planning (Phase 1 & 2)
↓
Saves 10+ weeks of rework (Phase 3)
↓
Net gain: 5+ weeks = 1 month faster to market
```

**Et le code est meilleur** (fewer bugs, better architecture, easier to maintain).

---

## Lectures supplémentaires

- "Designing Data-Intensive Applications" (Kleppmann)
- "Building Microservices" (Newman) — for decision D1
- "Release It!" (Nygard) — for resilience (Phase 2)
- "Clean Architecture" (Martin) — for design principles

---

## FAQ Final

**Q: Can I skip Phase 1?**
A: No. Skipping Phase 1 = starting without knowing what you're building. High risk.

**Q: Can I skip Phase 2?**
A: Not recommended. Phase 2 prevents big rework later. Can do "light" Phase 2 (design on whiteboard, not formal doc) but not skip entirely.

**Q: Can I mix SDD + Agile?**
A: Yes! Phase 1 + 2 rigorous, then Agile Phase 3 is the sweet spot.

**Q: How to convince management of SDD?**
A: Show data (case studies, metrics). E.g., "SDD takes 5 extra weeks upfront, saves 3 months of rework."

---

**Fin du Module 5** ✅

## Fin du cours ! 🎓

Vous avez maintenant compris le **Specification Driven Development** :

- **Phase 1** : Clarifier le QUOI (requirements)
- **Phase 2** : Concevoir le COMMENT (design)
- **Phase 3** : Organiser le QUI/QUAND (tasks)

**Next steps** :
1. Relire les 5 modules (2-3 heures)
2. Appliquer SDD à votre projet (2-4 semaines planning)
3. Exécuter Phase 3 (code!)
4. Iterate & improve

Bonne chance! 🚀

---

**Tous les modules** :
- [Module 0 : Introduction](00-introduction.md)
- [Module 1 : Requirements](01-phase-requirements.md)
- [Module 2 : Design](02-phase-design.md)
- [Module 3 : Tasks](03-phase-tasks.md)
- [Module 4 : Cas d'étude DeftHedge](04-case-study-defthedge.md)
- [Module 5 : Bonnes pratiques](05-best-practices.md) ← You are here

---

Retour à [INDEX](INDEX.md)
