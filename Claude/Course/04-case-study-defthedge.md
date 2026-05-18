# Module 4 : Cas d'étude — DeftHedge FX Trading System

## 🎯 Objectifs d'apprentissage

À la fin de ce module, vous pourrez :

- Analyser un système réel à travers les 3 phases
- Critiquer les décisions architecturales
- Identifier les risques et trade-offs
- Appliquer SDD à votre propre projet

**Durée** : 120 min | **Niveau** : Avancé

---

## Contexte métier

### Qu'est-ce que le FX trading?

**FX** = Foreign Exchange (trading de devises)

```
Trader wants:
"Sell 1M EUR, buy USD, settle in 2 days, but only if EUR/USD stays between 1.05-1.10"

System must:
1. Monitor the EUR/USD rate continuously
2. Wait for the rate to hit the target range
3. Execute the trade automatically (or alert trader)
4. Persist the trade (for settlement & audit)
```

### Key constraints

- **Latency matters** : Best price is micro-second away
- **Correctness matters** : Trade = money changing hands (zero loss)
- **Compliance matters** : FCA, MiFID II regulations

---

## Phase 1 : Requirements (Actual)

### Use Cases

1. **Register Monitor**
   - Trader sends MonitorCommand (DealId, Symbol, Amount, Side, Strategy)
   - System validates and stores

2. **Continuous Price Monitoring**
   - System polls 360T every 30 seconds for quotes
   - Accumulates best bid/offer

3. **Quote Collection**
   - Receive Quote (35=S) from 360T
   - Collect multiple quotes, select best

4. **Trigger Evaluation**
   - Check if any of 5 triggers fired:
     - Deadline (time expired?)
     - MaxAmount (accumulated too much?)
     - StopLoss (loss too high?)
     - TakeProfit (profit enough?)
     - Force (trader override?)

5. **Order Execution**
   - Send OrderSingle (35=D) to 360T
   - Receive ExecutionReport (35=8)
   - Mark trade as filled

6. **Stop/Cancel/Update**
   - Trader can stop monitoring
   - Trader can update the strategy
   - Trader can cancel the deal

### Non-fonctionnels

| Aspect | Target | Why |
|--------|--------|-----|
| **Availability** | 99.95% | Trading hours + SLA contract |
| **RPO** | 0 (zero loss) | Money is moving, must not lose trades |
| **Latency** | RFQ→Quote <100ms | Competitive advantage |
| **Throughput** | 30 deals, 110/day | Not high volume, but critical |
| **Regions** | EU single-region | GDPR, data residency |

### Constraints

- **FIX protocol** : 360T uses FIX; can't change
- **One LP initially** : Only 360T for now
- **No system unavailable** : 99.95% means < 4.4 hours downtime/month

---

## Phase 2 : Design (Actual)

### Décision D1: Topologie

**Candidates**:
```
A) Monolithe
  - 1 process: FIX + HTTP in same JVM
  - Pros: Simple
  - Cons: Hard to scale FIX and HTTP independently

B) 2 Services (CHOSEN)
  - Console (FIX): QuickFix/n, stateful, always-on
  - Api (HTTP): REST controllers, stateless, scalable
  - Communication: Azure Service Bus

C) Microservices
  - FIX, Monitoring, Execution, Persistence, Notification separate
  - Pros: Scalable
  - Cons: Overkill for 30 deals/day
```

**Choice: B** (2 Services)

Why? Clear separation of concerns, independent scaling, and messaging decoupling. Console is stateful (must be single instance), Api is stateless (can scale).

---

### Décision D2: Persistence (RPO=0)

**Candidates**:
```
A) Finalized trades only
  - Persist only after ExecutionReport received
  - Pros: Simpler
  - Cons: If crash before ExecutionReport, lose trade info

B) Every state transition (CHOSEN)
  - Persist: Monitoring → QuoteRequested → QuoteReceived → OrderSent → OrderFilled
  - Pros: RPO=0 guarantee
  - Cons: More database writes

C) Event sourcing
  - Store all events, replay to get state
  - Pros: Audit trail
  - Cons: Complex, overkill
```

**Choice: B** (Every state transition)

Why? RPO=0 is non-negotiable. Every state change (e.g., "OrderSent") is persisted BEFORE the action (before sending FIX order). If crash occurs, restart can recover by reading DB + FIX SeqNum.

---

### Décision D3: Crash Recovery

**Candidates**:
```
A) Re-read all data from DB
  - Load all orders on restart, re-send failed ones
  - Cons: May re-send executed orders (duplicate risk)

B) FIX Sequence Number Replay (CHOSEN)
  - FIX sessions track sequence numbers
  - On reconnect, server resends any missed ExecutionReports
  - Pros: Atomic, no duplicates
  - Cons: Requires FIX protocol knowledge

C) No recovery
  - Accept loss
  - Cons: Unacceptable for finance
```

**Choice: B** (FIX SeqNum)

Why? FIX protocol handles this elegantly. Session state persists (last SeqNum), reconnect requests resend. No manual recovery logic needed.

---

### Décision D4: API Scope

**Candidates**:
```
A) Rich API (Stats, Analytics, Audit logs)
  - Pros: Feature-complete
  - Cons: Adds complexity

B) Basique (CHOSEN)
  - Register, Stop, Cancel, Update, List, GetPrice, ForceOrder
  - Pros: Small surface, less bugs
  - Cons: May add analytics later

C) GraphQL + Subscriptions
  - Pros: Modern, flexible
  - Cons: Overkill for 6 endpoints
```

**Choice: B** (Basique)

Why? Keep it simple. Traders need to register, manage, check price. Analytics is a phase-2 feature.

---

### Architecture C4 Diagram

**Level 1: Context**
```
┌──────────────────┐
│  Trader Browser  │
└────────┬─────────┘
         │ HTTP + WebSocket (SignalR)
         ▼
┌──────────────────────┐
│   DeftHedge System   │
└────────┬─────────────┘
         │ FIX (TCP/TLS)
         ▼
┌──────────────────┐
│  360T (LP)       │
└──────────────────┘
```

**Level 2: Containers**
```
┌─────────────────────────────────────────────┐
│         Console (net10.0, net10.0)         │
│  - MonitoringService (state machine)       │
│  - FIX Service (QuickFix/n)                │
│  - Service Bus Publisher                   │
└────────────────┬──────────────────────────┘
                 │
            Service Bus
            (messaging)
                 │
┌────────────────▼──────────────────────────┐
│    Api (ASP.NET Core 10)                  │
│  - REST Controllers                       │
│  - SignalR Hub                            │
│  - Service Bus Subscriber                 │
└────────────────┬──────────────────────────┘
                 │
          SQL Database
        (persistence)
```

### Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Language | C# net10.0 | FIX ecosystem, performance |
| Web | ASP.NET Core 10 | REST + WebSocket (SignalR) |
| DB | Azure SQL | ACID, geo-replication |
| Messaging | Service Bus | Durable, 99.9% SLA |
| Real-time | SignalR | WebSocket, auto-reconnect |
| Deploy | Azure ACI | No VMs, simple |

### Data Model

```
MonitorState (current state of a monitor)
├─ DealId (PK)
├─ Phase (Monitoring → QuoteRequested → ... → OrderFilled)
├─ Symbol, Amount, Currency
├─ LastBid, LastOffer
├─ FilledQty, FilledPx
└─ UpdatedAtUtc (for recovery ordering)

TradeRecord (finalized trades)
├─ TradeId (GUID)
├─ DealId (FK)
├─ FilledQty, FilledPx
├─ TradeSummary ("Sell 1M EUR vs USD @ 1.085")
└─ ExecutedAtUtc
```

### Resilience (RPO=0)

**Mechanism**:
```
1. Register monitor (in-memory state machine + DB)
2. Poll for quotes every 30s
3. On trigger: persist phase transition to DB → send FIX order
4. On ExecutionReport: persist filled state → publish event

If crash between step 3 & 4:
  - Restart loads DB: dealId is in phase=OrderSent
  - Reconnect FIX session with last SeqNum
  - 360T resends ExecutionReport
  - System receives it, completes the trade
  → No lost trades!
```

---

## Phase 3 : Tasks (Actual)

### Sprint Breakdown

**Sprint 1** (Foundation): SQL + Models + Validators (1 week)
**Sprint 2** (Console): FIX + Monitoring + Triggers (3 weeks)
**Sprint 3** (Api): REST + SignalR (2 weeks)
**Sprint 4** (Testing): Unit + Integration + Load + Deploy (2 weeks)

### Example Task (S2.1)

```
Task: S2.1 - FIX Service Integration

Description:
Connect to 360T via FIX protocol (QuickFix/n library).
Must support: logon, send RFQ (35=AE), receive Quote (35=S/Z),
send Order (35=D), receive ExecutionReport (35=8).

Acceptance Criteria:
  [ ] Can establish FIX session with 360T (logon handshake)
  [ ] Can send QuoteRequest (RFQ)
  [ ] Can receive Quote and parse bid/offer
  [ ] Can send OrderSingle
  [ ] Can receive ExecutionReport and extract fill details
  [ ] Session state (SeqNum) persisted to DB
  [ ] Disconnect handling doesn't crash console
  [ ] Tests written (unit + FIX mock)

Dependencies: S1.3 (validators done)

Effort: 16 hours
Risk: Medium (QuickFix/n learning curve, FIX protocol)

Mitigation:
  - PoC QuickFix/n in week 1
  - Read FIX spec early
  - Use 360T test environment
```

---

## 🎯 Critical Success Factors

1. **FIX SeqNum recovery** works reliably
2. **Every state transition persisted** (no shortcuts!)
3. **Startup restore** loads all non-filled monitors
4. **SignalR broadcast** latency < 100ms to traders
5. **Tests for crash scenarios** (kill console, restart, verify no loss)

---

## Lessons Learned

### What went well

✅ Phase 1 clarified RPO=0 requirement early (shaped entire design)
✅ Phase 2 identified FIX SeqNum recovery (clever, simple)
✅ Phase 3 tasks were realistic (no huge surprises during code)
✅ Architecture stayed simple (2 services, not 4+)

### What was tricky

⚠️ FIX protocol learning curve (16h estimate was right)
⚠️ Crash recovery tests are complex (timing-sensitive)
⚠️ SignalR broadcast latency harder than expected (network overhead)
⚠️ Multi-tenant isolation (ClientId filtering on every query)

---

## Comparison: If we had used Agile instead

**Without SDD** (pure Agile):

```
Sprint 1: Register monitor (without persistence)
Sprint 2: Get quotes working
Sprint 3: Oops, discovered RPO=0 requirement → rework entire persistence layer
Sprint 4: Oops, FIX SeqNum recovery not designed in
...
Result: 3-4 sprints of rework, way over budget
```

**With SDD** (Phase 1 + 2 first):

```
Phase 1 (2 weeks): Clarify RPO=0 early → design accounts for it
Phase 2 (3 weeks): Design FIX SeqNum recovery upfront
Phase 3 (8 weeks): Agile sprints → all decisions validated upfront
Result: Fewer surprises, on time, cleaner code
```

---

## Exercises

### Exercise 1: Critique the decisions

**Question**: Why not use Microservices (separate Quote collector, Executor, Monitor Engine)?

**Answer**: 
- Requirements: 30 deals, 110 trades/day (not high volume)
- Trade-off: Microservices add complexity (networking, consistency, ops)
- Conclusion: 2 services + monolith in Console is simpler, sufficient for scale

### Exercise 2: Identify risks

**Question**: What if 360T goes down?

**Answer**:
- Short-term: RFQ polling fails, monitors stay in Monitoring phase, no harm
- Long-term: No new quotes, triggers can't fire, traders can manually force order (via ForceOrder command)
- Future: Phase 2 add multi-LP support (fallback to another provider)
- Design already accounts for this (monitoring continues, traders can intervene)

### Exercise 3: Cost optimization

**Question**: How to reduce Azure costs?

**Answer**:
- Current: Console ACI (always-on) + Api ACI (auto-scale) + SQL (geo-redundant)
- Optimization 1: Single ACI instance (if high availability not needed)
- Optimization 2: Remove geo-replication, use regular backups (lower RPO)
- Optimization 3: Serverless (Azure Functions) for Api (but limits real-time)
- Trade-off: Each reduces cost but increases risk or latency

---

## Résumé

**DeftHedge is a textbook SDD example**:

- **Phase 1** : Clarified the hardest part (RPO=0)
- **Phase 2** : Designed for failure (FIX SeqNum recovery, state persistence)
- **Phase 3** : Executed on plan (4 sprints, minimal surprises)

**Key takeaway**: 5 weeks of planning (Phase 1 + 2) saved 10+ weeks of rework (avoiding Agile rework spiral).

---

## Prochain module

[Module 5 : Bonnes pratiques & Pièges à éviter](05-best-practices.md)

Leçons universelles applicables à n'importe quel projet.

---

**Fin du Module 4** ✅
