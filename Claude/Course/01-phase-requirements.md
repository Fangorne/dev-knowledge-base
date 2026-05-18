# Module 1 : Phase 1 — Requirements (Qu'est-ce qu'on construit?)

## 🎯 Objectifs d'apprentissage

À la fin de ce module, vous pourrez :

- Identifier les use cases métier
- Valider les non-fonctionnels (SLA, RPO, RTO)
- Clarifier le périmètre (in-scope vs. out-of-scope)
- Écrire un document Requirements complet

**Durée** : 45 min | **Niveau** : Débutant

---

## Qu'est-ce que la Phase 1?

**Phase 1** = Répondre à la question : **"Qu'est-ce qu'on veut construire?"**

### Livrables

Un document `requirements.md` qui contient :

1. **Périmètre** (scope)
2. **Use cases** (6 cas d'utilisation principales)
3. **Contraintes métier**
4. **Non-fonctionnels** (mesurables!)
5. **Risques et hypothèses**

**Aucune décision technique** en Phase 1. (Pas de "on va utiliser Docker" ou "on va faire une API REST".)

---

## Étape 1 : Identifier le périmètre

**Périmètre** = "Qu'est-ce qu'on construit?" et "Qu'est-ce qu'on construit PAS?"

### In-scope vs. Out-of-scope

**Exemple (DeftHedge)** :

| In-scope | Out-of-scope |
|----------|--------------|
| Monitor FX deals | Pricing models |
| Order execution via FIX | Real-time news feed |
| Price surveillance | Risk analytics |
| Stop-loss/take-profit triggers | Portfolio optimization |
| One liquidity provider (360T) | Multiple LPs (phase 2) |

**Pourquoi?** Limiter scope = projet faisable dans le temps.

### Questions clés

1. **Qui utilise le système?** (traders, algorithmes, back-office?)
2. **Quels domaines** (finance, e-commerce, IoT, SaaS)?
3. **Limites** (combien d'utilisateurs? quel volume de data?)
4. **Intégrations** (APIs externes? Bases existantes?)

---

## Étape 2 : Identifier les use cases

**Use case** = "Un truc que le système doit faire" (vu de l'utilisateur)

### Format simple

```
Use Case: [Nom court]
Actor: [Qui demande?]
Flow:
  1. [Étape 1]
  2. [Étape 2]
  3. [Résultat]
Variations:
  - [Edge case 1]
  - [Edge case 2]
```

### Exemple (DeftHedge) : Use Case 1

```
Use Case: Register Monitor
Actor: Trader (via dashboard ou API)
Flow:
  1. Trader envoie MonitorCommand (DealId, Symbol, Amount, Side, Strategy)
  2. Système valide la command
  3. Système enregistre le monitor
  4. Système commence la surveillance des prix
  → Dashboard affiche le monitor en phase "Monitoring"
Variations:
  - Validation fail → reject avec erreur
  - Monitor déjà existe → update au lieu de créer
  - Strategy invalide (StopLoss > TakeProfit) → reject
```

### Exercice : Lister vos use cases

**Instructions** :
1. Écrivez 5-10 use cases pour votre système
2. Format : 1 ligne par use case (nom + acteur)
3. Exemple :
   - UC1: User login
   - UC2: User browse products
   - UC3: User checkout
   - UC4: Admin manage inventory
   - UC5: Admin generate reports

---

## Étape 3 : Valider les contraintes métier

**Contrainte métier** = Règles imposées par le domaine (pas techniques)

### Exemples

| Domaine | Contrainte |
|---------|-----------|
| **Finance** | "Aucune perte de transaction" (RPO=0) |
| **Healthcare** | "HIPAA compliant" (confidentialité) |
| **E-commerce** | "Livraison en 2 jours" (SLA physique) |
| **Aviation** | "Aucune failure sans backup" (résilience) |

### Pour DeftHedge

- **Métier** : Trader veut exécuter 110 trades/jour au meilleur prix
- **Contrainte** : Zéro perte de trade (RPO=0) — trade exécuté = argent reçu
- **Implication** : Persistence avant chaque action FIX

---

## Étape 4 : Définir les non-fonctionnels

**Non-fonctionnels** = Propriétés du système (pas des features)

### Les 4 piliers (RAPS)

| Pilier | Question | Exemple |
|--------|----------|---------|
| **Reliability** | Quel taux de défaillance? | 99.95% uptime |
| **Availability** | Quand accessible? | 24/7 (sauf maintenance) |
| **Performance** | Quelle latence? | < 100ms RFQ → Quote |
| **Scalability** | Quel volume? | 30 deals, 110 trades/jour |

### Non-fonctionnels mesurables

**BON** ❌ :
- "Le système doit être rapide"
- "Haute disponibilité"
- "Scalable"

**EXCELLENT** ✅ :
- "RFQ → Quote < 100ms (p99)"
- "99.95% uptime (4.4 hours/month downtime)"
- "Supporté 30 concurrent deals, ~5 trades/hour peak"

### Pour DeftHedge

| Catégorie | Non-fonctionnel |
|-----------|----------------|
| **Availability (SLA)** | 99.95% uptime |
| **Latency** | RFQ → Quote < 100ms, Quote → Order < 500ms |
| **Throughput** | ~30 deals actifs, 110 trades/jour |
| **Data Loss (RPO)** | 0 (zéro perte) |
| **Recovery (RTO)** | < 5 minutes |
| **Regions** | Single-region EU |
| **Costs** | Azure optimized (no VMs) |

### Exercice : Définir vos non-fonctionnels

Pour votre système hypothétique :
1. SLA? (99%, 99.9%, 99.99%?)
2. Latence cible?
3. Volume (utilisateurs, requêtes/sec, data/jour)?
4. RPO (tolère perte de data?)
5. RTO (récupération acceptable en combien de temps?)

---

## Étape 5 : Documenter les risques & hypothèses

**Risques** = "Quoi pourrait mal tourner?"
**Hypothèses** = "Qu'est-ce qu'on suppose être vrai?"

### Matrice risque

| Risque | Prob | Impact | Mitigation |
|--------|------|--------|-----------|
| 360T down | Moyen | Haut | Failover to another LP (future) |
| Network latency | Haut | Moyen | Local caching, exponential backoff |
| DB corruption | Bas | Très haut | Automated backups, geo-replication |
| Compliance régulation change | Bas | Haut | Monitor legal updates |

### Hypothèses pour DeftHedge

- ✓ 360T API sera stable (no breaking changes)
- ✓ Azure SQL geo-replication fonctionne
- ✓ Traders acceptent <100ms latence
- ✓ Pas d'autre liquidity provider d'ici 6 mois
- ? Le traffic réel sera 110 trades/jour (pas 1000/jour)

---

## La template Requirements

```markdown
# Requirements

## Périmètre

### In-scope
- UC1, UC2, UC3...
- 360T integration

### Out-of-scope
- Multi-LP support (phase 2)
- Risk analytics
- News feed

## Use Cases

### UC1: Register Monitor
...

### UC2: Polling & Quotes
...

### UC3: Order Execution
...

## Contraintes métier

- RPO = 0 (zéro perte)
- Traders expect < 100ms latency
- SLA 99.95%

## Non-fonctionnels

| Aspect | Target |
|--------|--------|
| Availability | 99.95% |
| Latency (RFQ→Quote) | < 100ms |
| Throughput | 30 concurrent, 110 trades/day |
| RPO | 0 |
| RTO | < 5 min |

## Risques

| Risque | Mitigation |
|--------|-----------|
| LP downtime | Cache, future multi-LP |
| Network delay | Exponential backoff |
| DB crash | Geo-replication |

## Hypothèses

- 360T API stable
- Azure infra reliable
- Traffic ~110 trades/day (not 1000/day)
```

---

## Pièges courants

### ❌ Pièges

1. **Mélanger requirements et design**
   - ❌ "Utiliser Docker"
   - ✅ "Zéro downtime deployment"

2. **Non-fonctionnels pas mesurables**
   - ❌ "Rapide"
   - ✅ "< 100ms latency (p99)"

3. **Scope creep**
   - ❌ "Et si on ajoute machine learning?"
   - ✅ "Out-of-scope pour MVP, phase 2"

4. **Oublier les non-fonctionnels**
   - ❌ Coder sans savoir "quel uptime?"
   - ✅ Clarifier SLA, RPO, RTO d'abord

5. **Requirements contradictoires**
   - ❌ "Rapide ET ultra-fiable ET très pas cher"
   - ✅ Trade-offs explicites

---

## Validation : Sign-off des Requirements

**Question** : "Tous les stakeholders d'accord?"

### Checklist

- [ ] Métier (product manager) approuve use cases
- [ ] Ops approuve non-fonctionnels (SLA, monitoring)
- [ ] Legal approuve contraintes (compliance)
- [ ] Architecture approuve scope (faisable?)
- [ ] Finance approuve budget/coûts

**Sans sign-off** → Phase 1 pas terminée → pas de Phase 2!

---

## Questions fréquentes (FAQ)

**Q: Combien de use cases?**
A: 5-10 pour un système moyen. Pas 50.

**Q: Et si les requirements changent?**
A: Documenter, évaluer impact, relancer Phase 1 (ou sauter à Phase 2 si léger).

**Q: Qui écrit les requirements?**
A: Collaboration : métier (quoi), architecture (faisabilité), ops (non-fonctionnels).

**Q: Combien de temps?**
A: 1-2 semaines pour un système moyen.

---

## Exercice pratique

### Scenario : "E-commerce checkout system"

**Votre tâche** :
1. Lister 5 use cases (Register user, Browse products, etc.)
2. Définir 4 non-fonctionnels (SLA, latency, throughput, etc.)
3. Identifier 3 risques + mitigations
4. Définir in-scope / out-of-scope

**Durée** : 30 min | **Format** : Individuel ou groupe

---

## Résumé

**Phase 1 = Clarifier le QUOI**

```
Use Cases    → Quoi fait le système?
Constraints  → Limites métier?
Non-functionals → SLA, latency, volume, RPO/RTO?
Scope        → In-scope vs. out-of-scope?
Risks        → Quoi peut mal tourner?
```

**Livrable** : `requirements.md` (2-5 pages)

**Validation** : Tous les stakeholders disent "oui"

---

## Prochain module

[Module 2 : Phase 2 — Design](02-phase-design.md)

Comment transformer les requirements en architecture.

---

**Fin du Module 1** ✅
