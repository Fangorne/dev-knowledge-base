# Module 2 : Phase 2 — Design (Comment allons-nous le construire?)

## 🎯 Objectifs d'apprentissage

À la fin de ce module, vous pourrez :

- Prendre des décisions architecturales clés
- Utiliser C4 diagram pour visualiser l'architecture
- Concevoir une persistence strategy
- Évaluer résilience et disaster recovery
- Documenter un design complet

**Durée** : 90 min | **Niveau** : Intermédiaire

---

## Qu'est-ce que la Phase 2?

**Phase 2** = Répondre à la question : **"Comment allons-nous construire ce système?"**

**Input** : Requirements (sdd-01-requirements.md)
**Output** : Design (sdd-02-design.md) — 400-600 lignes

### Livrables

Un document `design.md` qui contient :

1. **Décisions architecturales** (D1, D2, D3, D4...)
2. **C4 Diagram** (context, container, component)
3. **Stack technologique** (langage, frameworks, BD)
4. **Interfaces clés** (API REST, Service Bus, DB schema)
5. **Data model**
6. **Résilience & DR** (backup, failover, RPO handling)
7. **Monitoring & Observability**

---

## Étape 1 : Identifier les décisions architecturales clés

### Format : D# = Decision#

```
D1. [Dimension]
    Option A: [Description] (Pros, Cons)
    Option B: [Description] (Pros, Cons)
    Option C: [Description] (Pros, Cons)
    ✓ CHOICE: [Option X] car [raison]
    
D2. [Dimension]
    ...
```

### Dimensions courantes

| Dimension | Exemples |
|-----------|----------|
| **Topologie** | Monolithe, 2 services, Microservices |
| **Persistance** | SQL, NoSQL, Event sourcing |
| **Communication** | REST, gRPC, Message queue, WebSocket |
| **Scalabilité** | Vertical, Horizontal, Serverless |
| **Résilience** | Failover, Replication, Circuit breaker |

### Exemple (DeftHedge)

```
D1. Topologie
    A) Monolithe (1 process, FIX + HTTP)
    B) 2 processus (Console FIX + Api HTTP, via Service Bus) ← CHOIX
    C) Microservices (4+ services)

    CHOIX: B car séparation claire, scalabilité indépendante, découplage

D2. Persistance (Durabilité critique: RPO=0)
    A) Event sourcing (tous les états)
    B) Snapshot per state transition ← CHOIX
    C) Finalized trades only

    CHOIX: B car garantit RPO=0 + simple à implementer

D3. Crash Recovery
    A) Reread all data from DB
    B) FIX sequence number replay ← CHOIX
    C) No recovery (accept loss)

    CHOIX: B car compatible avec FIX protocol, exact semantics
```

### Exercice : Vos décisions architecturales

Pour votre système hypothétique, définir 4-5 décisions clés (D1-D5).

---

## Étape 2 : C4 Diagram (Architecture visualization)

**C4** = Context, Container, Component, Code

### Level 1: Context (Système global)

```
┌─────────────────────────────────────┐
│         Users/External Systems      │
└────────────┬────────────────────────┘
             │
        HTTP/gRPC/FIX
             │
┌────────────▼────────────────────────┐
│     [Your System]                   │
│  (no internal details)              │
└────────────┬────────────────────────┘
             │
        SQL / Message Bus
             │
┌────────────▼────────────────────────┐
│     External Services               │
│  (360T, AWS, etc.)                  │
└─────────────────────────────────────┘
```

### Level 2: Container (Major components)

```
┌─────────────────────────────────────────┐
│          DeftHedge System              │
│ ┌──────────────────────────────────┐  │
│ │ Console (net10.0)                │  │
│ │ - MonitoringService              │  │
│ │ - FIX Service                    │  │
│ │ - Service Bus Publisher          │  │
│ └──────────────────────────────────┘  │
│ ┌──────────────────────────────────┐  │
│ │ Api (ASP.NET Core 10)            │  │
│ │ - REST Controllers               │  │
│ │ - SignalR Hub                    │  │
│ │ - Service Bus Subscriber         │  │
│ └──────────────────────────────────┘  │
│ ┌──────────────────────────────────┐  │
│ │ SQL Database                     │  │
│ │ - fix_monitor_states             │  │
│ │ - fix_trades                     │  │
│ │ - fix_session_state              │  │
│ └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

### Level 3: Component (Classes & responsibility)

Example for Console:

```
┌──────────────────────────────────┐
│     MonitoringService            │
├──────────────────────────────────┤
│ - Register(MonitorCommand)       │
│ - OnQuoteReceived(QuoteData)     │
│ - OnExecutionReport(...)         │
│ - RunPricePolling()              │
│ - 5 Triggers (chain of resp.)    │
└──────────────────────────────────┘
        ↓
┌──────────────────────────────────┐
│     FIX Service                  │
├──────────────────────────────────┤
│ - SendRFQ()                      │
│ - SendOrder()                    │
│ - SessionStatus()                │
└──────────────────────────────────┘
        ↓
┌──────────────────────────────────┐
│   Service Bus Publisher          │
├──────────────────────────────────┤
│ - Publish(OrderFilledEvent)      │
│ - Publish(MonitorFailedEvent)    │
└──────────────────────────────────┘
```

---

## Étape 3 : Stack technologique

**Choix clés** :

| Couche | Technologie | Justification |
|--------|-------------|---------------|
| **Language** | C#, Python, Go, Rust? | Type de système, team expertise |
| **Framework** | ASP.NET, FastAPI, Spring? | Web requirement, performance |
| **Database** | SQL, NoSQL, Graph? | Data structure, queries |
| **Messaging** | RabbitMQ, Kafka, Service Bus? | Reliability, scale |
| **Deployment** | Docker, K8s, Serverless? | Operations, cost |

### Pour DeftHedge

| Couche | Choix | Raison |
|--------|-------|--------|
| **Language** | C# net10.0 | FIX ecosystem, performance, team |
| **Framework** | ASP.NET Core 10 | REST + WebSocket (SignalR) |
| **Database** | Azure SQL | ACID, geo-replication |
| **Messaging** | Azure Service Bus | Durable, 99.9% SLA |
| **Real-time** | SignalR | WebSocket, auto-reconnect |
| **Deploy** | Azure ACI | No VMs, simple, cost-efficient |

### Exercice : Justifier votre stack

Pour votre système, justifier chaque choix (pourquoi SQL et pas NoSQL? pourquoi Kafka et pas RabbitMQ?).

---

## Étape 4 : Data Model Design

**Data model** = Entities + relationships + constraints

### Entity-Relationship Diagram (simple)

```
┌─────────────────────┐
│ MonitorState        │
├─────────────────────┤
│ DealId (PK)         │
│ Phase               │
│ Symbol              │
│ Amount              │
│ FilledQty           │
│ FilledPx            │
└─────────────────────┘
        │
        │ (has many)
        │
┌─────────────────────┐
│ TradeRecord         │
├─────────────────────┤
│ TradeId (PK)        │
│ DealId (FK)         │
│ FilledQty           │
│ FilledPx            │
│ ExecutedAtUtc       │
└─────────────────────┘
```

### Database Schema (SQL)

```sql
CREATE TABLE fix_monitor_states (
    DealId NVARCHAR(50) PRIMARY KEY,
    Phase NVARCHAR(20) NOT NULL,
    Symbol NVARCHAR(10) NOT NULL,
    Amount DECIMAL(18,6),
    FilledQty DECIMAL(18,6),
    FilledPx DECIMAL(18,10),
    UpdatedAtUtc DATETIME2,
    -- indices for performance
    INDEX IX_Phase (Phase),
    INDEX IX_UpdatedAtUtc (UpdatedAtUtc)
);

CREATE TABLE fix_trades (
    TradeId UNIQUEIDENTIFIER PRIMARY KEY,
    DealId NVARCHAR(50) NOT NULL,
    FilledQty DECIMAL(18,6),
    FilledPx DECIMAL(18,10),
    ExecutedAtUtc DATETIME2,
    -- append-only, no updates
);
```

### Exercice : Data model pour e-commerce

Dessiner un ER diagram pour un système e-commerce (Users, Products, Orders, Items, Payments).

---

## Étape 5 : Résilience & Disaster Recovery

### RPO/RTO Strategy

| Aspect | Strategy |
|--------|----------|
| **RPO (Recovery Point Objective)** | How much data can we lose? |
| **RTO (Recovery Time Objective)** | How fast must we recover? |

### Pour DeftHedge : RPO = 0

**How?** Persist every MonitorState transition BEFORE action:

```csharp
async Task SendOrder(...)
{
    // 1. Persist transition to DB
    await db.UpdateMonitorState(dealId, phase: OrderSent);
    
    // 2. Send FIX order
    fixService.SendMarketOrder(...);
    
    // 3. If crash here, restart loads dealId as OrderSent
    //    and waits for ExecutionReport via FIX SeqNum replay
}
```

### Backup Strategy

- **SQL**: Geo-redundant backups (Azure automatic)
- **Service Bus**: Built-in replication
- **No manual backups needed**

### Failover Strategy

- **FIX SeqNum recovery** (automatic on reconnect)
- **ACI auto-restart** on health check failure
- **No manual failover** needed (Azure manages)

---

## Étape 6 : Monitoring & Observability

### 4 Pillars

| Pillar | Examples |
|--------|----------|
| **Logs** | Register, Quote, Order, Error |
| **Metrics** | monitors_active, trades_completed, latency |
| **Traces** | Distributed tracing (Command → Order → Fill) |
| **Alerts** | High error rate, FIX down, SLA breach |

### Concrete examples

```
Metric: order_latency_ms (time from quote to fill)
Alert: IF p99(order_latency) > 500ms THEN page on-call

Metric: trades_completed_total
Alert: IF trades < 10/day THEN investigate

Log: ERROR "MonitorState update failed: DealId=XYZ"
Action: Manual investigation
```

---

## Template Design Document

```markdown
# Design

## Décisions architecturales

### D1. Topologie
✓ Option B: 2 processus (Console + Api)

Raison: Séparation, découplage, scalabilité

### D2. Persistance
✓ Option B: Chaque state transition

Raison: RPO=0 requirement

### D3. Crash Recovery
✓ Option B: FIX SeqNum replay

Raison: Exact semantics, FIX compatible

## C4 Diagram

[Context, Container, Component levels]

## Stack

| Layer | Tech | Why |
|-------|------|-----|
| Language | C# | FIX ecosystem |
| DB | SQL | ACID |
| ...

## Data Model

[ER diagram, schema]

## Résilience

RPO = 0 via db.persist-before-action
RTO = <5min via auto-restart

## Monitoring

- Logs: INFO/WARNING/ERROR
- Metrics: order_latency, trades_completed
- Traces: Command → Order → Fill
- Alerts: ...
```

---

## Pièges courants

### ❌ Pièges

1. **Design sans Requirements**
   - ❌ Commencer à dessiner des diagrammes sans savoir "quoi"
   - ✅ Lire requirements d'abord

2. **Decisions sans justification**
   - ❌ "On va utiliser Kubernetes"
   - ✅ "Kubernetes car haute scalabilité (100k users)"

3. **Oublier la résilience**
   - ❌ Design sans RPO/RTO strategy
   - ✅ Adresser failure modes early

4. **Over-engineering**
   - ❌ Microservices 4+ pour 30 deals/day
   - ✅ Monolithe ou 2 services suffisent

---

## Validation : Critique d'architecture

**Questions** :
- [ ] Décisions justifiées par requirements?
- [ ] Résilience adresse RPO/RTO?
- [ ] Monitoring suffisant?
- [ ] Tech stack réaliste (team peut?)

**Sans validation** → Phase 2 pas terminée → pas de Phase 3!

---

## Résumé

**Phase 2 = Concevoir le COMMENT**

```
Décisions (D1-D5)      → Options + justification
C4 Diagram             → Contexte, containers, composants
Stack Technologique    → Justifié par requirements
Data Model             → ER, schema
Résilience & Monitoring → RPO/RTO, logs, metrics, traces
```

**Livrable** : `design.md` (400-600 lignes)

**Validation** : Architecture peers + stakeholders disent "solide"

---

## Prochain module

[Module 3 : Phase 3 — Tasks](03-phase-tasks.md)

Comment organiser l'implémentation en sprints.

---

**Fin du Module 2** ✅
