# Module 0 : Introduction au Specification Driven Development

## 🎯 Objectifs d'apprentissage

À la fin de ce module, vous pourrez :

- Définir SDD et expliquer les 3 phases
- Comparer SDD avec d'autres approches (Waterfall, Agile, etc.)
- Identifier quand utiliser SDD
- Reconnaître les bénéfices et limitations de SDD

**Durée** : 30 min | **Niveau** : Débutant

---

## Qu'est-ce que le Specification Driven Development?

**SDD** est une méthode de construction logicielle en **3 phases rigides** :

```
Phase 1: REQUIREMENTS    Phase 2: DESIGN    Phase 3: TASKS & CODE
(Quoi?)                  (Comment?)        (Qui? Quand?)
```

### Principe clé

> **Ne pas écrire une ligne de code tant que les Requirements et le Design ne sont pas validés.**

Contrairement à l'Agile qui itère rapidement, SDD investit du temps dans la clarté avant de coder.

---

## Les 3 phases

### Phase 1 : Requirements (Spécifications)

**Question clé** : "Qu'est-ce qu'on veut construire?"

**Livrables** :
- Use cases métier (qu'est-ce que le système doit faire?)
- Contraintes métier (latence, volume, coûts)
- Non-fonctionnels (SLA, RPO, RTO, régions)
- Acceptation des risques

**Durée typique** : 1-2 semaines pour un système moyen

**Exemple (DeftHedge)** :
- Use case 1 : Trader envoie un monitor command
- Use case 2 : Système récupère des quotes périodiquement
- Use case 3 : Système exécute un ordre via FIX

**Checklist fin de phase** :
- [ ] Tous les stakeholders d'accord sur le "quoi"
- [ ] Non-fonctionnels mesurables (99.95% SLA, 110 trades/jour)
- [ ] Risques documentés et acceptés

---

### Phase 2 : Design (Architecture)

**Question clé** : "Comment allons-nous construire ce système?"

**Livrables** :
- Décisions architecturales (ex: monolithe vs. microservices)
- C4 diagram (context, container, component)
- Stack technologique (langages, frameworks, BD)
- Interfaces clés (API, databases, messaging)
- Data model
- Résilience et disaster recovery
- Monitoring & observability

**Durée typique** : 1-3 semaines

**Exemple (DeftHedge)** :
- D1 : 2 processus (Console FIX + Api HTTP)
- D2 : Persister chaque transition d'état de monitor
- D3 : Recover crashes via FIX sequence numbers
- D4 : API basique (Register, Stop, Cancel, List)

**Checklist fin de phase** :
- [ ] Tous les risques architecturaux identifiés
- [ ] Trade-offs documentés (pourquoi microservices? pourquoi pas?)
- [ ] Tech stack justifié
- [ ] Résilience adressée (comment gérer les pannes?)
- [ ] Estimé de charge (scalabilité pour 30 deals + 110 trades/jour)

---

### Phase 3 : Tasks & Code (Implémentation)

**Question clé** : "Qui construit quoi, quand?"

**Livrables** :
- Sprint breakdown (4-8 sprints)
- Task list détaillée (avec dépendances)
- Acceptance criteria pour chaque task
- Estimation effort & risque

**Durée typique** : Après Phase 1 & 2 (exécution dépend de la taille)

**Exemple (DeftHedge)** :
- Sprint 1 : SQL schema, domain models, validators
- Sprint 2 : Console FIX engine
- Sprint 3 : Api & SignalR
- Sprint 4 : Tests & deployment

**Checklist fin de phase** :
- [ ] Code réécrit et testé
- [ ] Design validé par implémentation
- [ ] Tous les risques adressés
- [ ] Prêt pour production

---

## SDD vs. Autres approches

### Waterfall (traditionnel)

```
Requirements → Design → Implementation → Testing → Deployment
    (months)   (months)    (months)      (months)
```

**Pros** :
- Structure claire
- Documentation complète

**Cons** :
- Inflexible (changement tard = cher)
- Risque haut (découvertes tard)

**SDD améliore Waterfall** :
- ✅ Phase 1 & 2 sont plus rigoureuses et impliquent le métier
- ✅ Risques identifiés tôt
- ✅ Design validé avant code

---

### Agile / Scrum (itératif)

```
Sprint 1    Sprint 2    Sprint 3    Sprint 4
(2 weeks)   (2 weeks)   (2 weeks)   (2 weeks)
Requirements-in-progress, Design-in-progress, Code-in-progress
```

**Pros** :
- Feedback rapide
- Flexible aux changements

**Cons** :
- Risque de faux départs (mauvais design découvert tard)
- Rework fréquent
- Tech debt s'accumule

**SDD améliore Agile** :
- ✅ Avant Sprint 1, valider Requirements et Design
- ✅ Sprints deviennent "exécution" (moins d'incertitude)
- ✅ Moins de rework

---

### SDD Pur

```
Phase 1         Phase 2         Phase 3
Requirements    Design          Tasks & Code
  (2 weeks)     (3 weeks)       (12+ weeks)

Clear → Validated → Aligned → Execute
```

**Pros** :
- Architecture solide avant code
- Peu de surprises
- Bon pour systèmes critiques (finance, healthcare, aviation)

**Cons** :
- Long à démarrer (5 semaines avant première ligne de code)
- Inflexible aux changements majeurs (faut relancer Phase 1/2)
- Nécessite discipline de documentation

---

## Quand utiliser SDD?

### ✅ SDD est bon pour...

1. **Systèmes critiques** (finance, healthcare, aviation)
   - Erreurs coûtent cher → faut bien planifier

2. **Systèmes distribués complexes** (ex: 2+ services)
   - Interactions complexes → design d'abord

3. **Systèmes avec RPO/RTO strict** (ex: zéro perte de data)
   - Résilience doit être conçue, pas ajoutée après

4. **Équipes multi-disciplinaires** (dev + ops + métier)
   - Communication avant code réduit conflits

5. **Domaines nouveaux** (ex: IA, blockchain)
   - Pas d'expérience → investir dans design

---

### ❌ SDD n'est pas bon pour...

1. **Prototypes / POCs** (proof of concept)
   - Jeter après → pas besoin de design complet

2. **Équipes seules (1-2 devs)**
   - Overhead documentation / coordination

3. **Produits Lean/MVP** (sortir vite)
   - Faut valider l'idée avant investir 5 semaines

4. **Changements métier rapides**
   - Requirements deviennent obsolètes rapidement

---

## Hybrid : SDD + Agile

**Meilleur de deux mondes** :

```
Phase 1: Requirements (1-2 weeks, no code)
         ↓ (GATE: All stakeholders agree)
Phase 2: Design (1-3 weeks, no code)
         ↓ (GATE: Architecture validated)
Phase 3: Agile Sprints (design-first, but iterate on implementation)
         • Each sprint executes part of the design
         • Tests reveal implementation issues (not architecture issues)
         • Feedback loop: Sprint results → Design adjustment (rare)
```

**Exemple** : Netflix, Uber (big systems started with SDD, maintained with Agile)

---

## Bénéfices clés de SDD

| Bénéfice | Impact |
|----------|--------|
| **Alignement** | Tous les stakeholders parlent la même langue avant code |
| **Risques identifiés tôt** | 80% du risque emerge dans Phase 1/2 |
| **Moins de rework** | Design validé = moins de surprises |
| **Documentation durable** | Requirements/Design restent vrais après code |
| **Scalabilité architecturale** | Design pour 100 vs. 100k utilisateurs dès le départ |
| **Oncall/ops préparés** | Monitoring et DR pensés d'avance |

---

## Limitations de SDD

| Limitation | Mitigation |
|------------|-----------|
| **Long avant code** (5+ weeks) | Combine avec Agile après Phase 2 |
| **Inflexible aux gros changements** | Document les assumptions; review périodique |
| **Peut sur-engineer** | Requirements doit inclure "not in scope" |
| **Demande discipline** | Pas de "shortcuts" (Phase 1 demi-faite = problèmes) |

---

## Cas d'étude : Pourquoi DeftHedge a choisi SDD

**Contexte** :
- Système trading FX (argent réel)
- 30 deals actifs simultanément
- RPO = 0 (zéro perte de trade permise)
- Crash = liability légale

**Décision** :
→ SDD obligatoire

**Bénéfice** :
- Phase 1 & 2 ont clarifié "RPO=0 means DB persist before every action"
- Phase 2 design a proposé "FIX SeqNum recovery" (pas évident)
- Phase 3 tasks a estimé "crash recovery tests critical" (1 week seule pour ça)
- → Produit résilient et prêt pour production

---

## Exercice : Situations réelles

**Pour chaque situation, SDD oui ou non?**

1. **Startup de e-commerce** : Beta launch en 3 mois
   → **Non** (MVP, pas de traffic critique)

2. **Banque : système paiements internationaux**
   → **Oui** (critique, distribué, RPO strict)

3. **Équipe de 1 dev** : Refacto d'une application
   → **Partiellement** (Phase 1 rapide, Phase 2 design sur papier)

4. **Google Maps : ajouter traffic temps réel**
   → **Oui** (scale énorme, pas de downtime acceptable)

5. **Prototype ML** : Tester nouvelle algo
   → **Non** (POC, vite jetée)

---

## Questions fréquentes (FAQ)

**Q: SDD = Waterfall = mauvais?**
A: Non. Waterfall est une exécution; SDD est une planification rigoureuse. On peut faire SDD + Agile.

**Q: Combien de temps Phase 1 & 2 doivent prendre?**
A: 5-8 semaines pour un système moyen. Peut être réduit (3-4 semaines) ou étendu (10+ semaines) selon complexité.

**Q: Et si les requirements changent?**
A: Documenter le changement, évaluer impact sur Design/Tasks, décider d'itérer ou continuer. Changements mineurs = Phase 3. Changements majeurs = relancer Phase 1.

**Q: On a peu de temps. SDD vaut le coup?**
A: Oui, si le système est critique. Non, si c'est un prototype. Hybrid (Phase 1 rapide + design croquis) peut fonctionner.

---

## Résumé

**SDD = Planification rigoureuse avant code**

```
✓ Clarifie "quoi" (requirements)
✓ Conçoit "comment" (design)
✓ Organise "qui/quand" (tasks)
✓ Identifie risques tôt
✓ Bon pour systèmes critiques

⚠ Lent au démarrage
⚠ Inflexible aux gros changements
⚠ Demande discipline
```

---

## Prochain module

[Module 1 : Phase 1 — Requirements](01-phase-requirements.md)

Comment définir précisément ce qu'on veut construire.

---

**Fin du Module 0** ✅
