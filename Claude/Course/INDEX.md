# 📚 Specification Driven Development (SDD) — Cours Complet

## Bienvenue !

Ce cours enseigne l'approche **Specification Driven Development** — une méthode rigoureuse pour construire des systèmes logiciels complexes en partant des **besoins métier** jusqu'à la **production**.

Le cours est structuré en **6 modules progressifs** et s'appuie sur un **cas d'étude réel** : un système de trading FX (DeftHedge).

---

## 📖 Structure du Cours

### Module 0 : Introduction au SDD
**Fichier**: [`00-introduction.md`](00-introduction.md)

- Qu'est-ce que SDD?
- Pourquoi SDD? (vs. approches traditionnelles)
- Les 3 phases (Requirements → Design → Tasks)
- Avantages et limitations
- Quand utiliser SDD?

**Durée** : 30 min | **Niveau** : Débutant

---

### Module 1 : Phase 1 — Requirements (Quoi?)
**Fichier**: [`01-phase-requirements.md`](01-phase-requirements.md)

- Objectif : **Définir précisément ce qu'on veut construire**
- Comment identifier les use cases?
- Comment valider les non-fonctionnels?
- Comment documenter les requirements?
- Pièges courants (scope creep, ambiguïté)
- **Cas d'étude** : DeftHedge requirements (30 deals, 110 trades/jour)

**Durée** : 45 min | **Niveau** : Débutant

**Exercices** :
- Écrire les requirements d'un système hypothétique
- Identifier les use cases manquants
- Clarifier les non-fonctionnels

---

### Module 2 : Phase 2 — Design (Comment?)
**Fichier**: [`02-phase-design.md`](02-phase-design.md)

- Objectif : **Transformer les requirements en architecture**
- Prendre des décisions architecturales clés (D1-D4)
- C4 diagram (Context → Container → Component)
- Stack technologique : comment choisir?
- Interfaces clés (API, messaging, persistence)
- Data model design
- Résilience et disaster recovery
- Monitoring & observability
- **Cas d'étude** : DeftHedge design (2 processus, RPO=0)

**Durée** : 90 min | **Niveau** : Intermédiaire

**Exercices** :
- Critiquer une architecture (tradeoffs)
- Proposer une DB schema pour un use case
- Dessiner un C4 diagram
- Identifier les points de défaillance

---

### Module 3 : Phase 3 — Tasks (Qui? Quand?)
**Fichier**: [`03-phase-tasks.md`](03-phase-tasks.md)

- Objectif : **Décomposer le design en tâches implémentables**
- Planning par sprints
- Dépendances et ordre d'exécution
- Estimation (effort, risque, complexité)
- Acceptance criteria (comment valider?)
- **Cas d'étude** : DeftHedge sprint breakdown (4 sprints)

**Durée** : 60 min | **Niveau** : Intermédiaire

**Exercices** :
- Créer une task list pour une feature
- Identifier les dépendances
- Estimer effort & risque
- Écrire acceptance criteria

---

### Module 4 : Cas d'Étude — DeftHedge FX Trading System
**Fichier**: [`04-case-study-defthedge.md`](04-case-study-defthedge.md)

- **Contexte métier** : Trading de devises (FX)
- **Requirements** : 6 use cases, 30 deals actifs, 110 trades/jour
- **Décisions architecturales** : Pourquoi 2 processus? Pourquoi RPO=0?
- **Design détaillé** : FIX protocol, Azure Service Bus, SQL, SignalR
- **Implémentation** : 4 sprints (Foundation → Console → Api → Testing)
- **Leçons apprises** : Erreurs courantes et comment les éviter

**Durée** : 120 min | **Niveau** : Avancé

**Exercices** :
- Critiquer les décisions D1-D4
- Proposer des améliorations au design
- Identifier les risques cachés
- Évaluer si le planning est réaliste

---

### Module 5 : Bonnes Pratiques & Pièges à Éviter
**Fichier**: [`05-best-practices.md`](05-best-practices.md)

- **Bonnes pratiques SDD** :
  - Quand arrêter les Requirements?
  - Comment valider le Design avant de coder?
  - Comment éviter le scope creep?
  - Comment documenter pour que ça reste à jour?

- **Pièges courants** :
  - Oublier les non-fonctionnels
  - Négliger la résilience/DR
  - Ignorer les contraintes opérationnelles
  - Sautar trop vite au code
  - Pas assez de collaboration entre phases

- **Signes d'alerte** :
  - Si la Phase 2 change complètement la Phase 1
  - Si la Phase 3 découvre des problèmes d'architecture
  - Si les tests intégration révèlent des suppositions fausses

**Durée** : 45 min | **Niveau** : Avancé

---

### Module 6 : SDD Appliqué — GitHub Spec Kit + Claude + Vibe Coding
**Fichier**: [`06-github-spec-kit-claude.md`](06-github-spec-kit-claude.md)

- **GitHub Spec Kit** : Standard du marché pour documenter specs
- **Claude integration** : Lire, analyser, générer, itérer specs avec Claude Code/API
- **Vibe Coding** : Itération fluide et conversationnelle avec l'IA
- **Workflow concret** : SDD complète en 2 semaines (vs. 5-8 semaines)
- **Cas d'étude** : DeftHedge refait avec GitHub + Claude
- **Best practices** : Do/Don't, FAQ, exercices pratiques

**Durée** : 90 min | **Niveau** : Avancé

**Why this module?**
- ✅ GitHub Spec Kit = le plus adopté en industrie
- ✅ Claude = accessible, accélère la rédaction
- ✅ Vibe Coding = nouveau paradigme (AI-assisted development)
- ✅ Rend SDD accessible aux petites équipes (2 semaines au lieu de 2 mois!)

---

## 🎯 Chemin d'apprentissage suggéré

### Pour **débutants** (2-3 heures)
1. Module 0 : Introduction (30 min)
2. Module 1 : Requirements (45 min)
3. Module 4 : Cas DeftHedge (60 min)
→ **Compréhension** : Comment passer du problème métier au design

### Pour **praticiens** (4-5 heures)
1. Modules 0-3 : Toutes les phases (225 min)
2. Module 4 : Cas complet (120 min)
3. Module 5 : Bonnes pratiques (45 min)
→ **Maîtrise** : Comment appliquer SDD dans le monde réel

### Pour **architectes** (6+ heures)
1. Tous les modules (6+ heures)
2. Créer votre propre cas d'étude
3. Comparer SDD avec d'autres approches (Agile, SAFe, etc.)

---

## 📊 Vue d'ensemble des 3 phases

```
┌─────────────────────────────────────────────────────────────┐
│ Phase 1: REQUIREMENTS (Définir le QUOI)                    │
│ ✓ Use cases métier                                          │
│ ✓ Contraintes (latence, volume, coûts)                      │
│ ✓ Non-fonctionnels (SLA, RPO, RTO)                          │
│ → Document : requirements.md                                │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ Phase 2: DESIGN (Définir le COMMENT)                        │
│ ✓ Décisions architecturales (D1, D2, D3, D4...)            │
│ ✓ Stack technologique                                       │
│ ✓ C4 diagram + interfaces                                   │
│ ✓ Data model + persistence                                  │
│ ✓ Résilience & monitoring                                   │
│ → Document : design.md                                      │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ Phase 3: TASKS (Définir le QUI / QUAND)                    │
│ ✓ Sprint breakdown                                          │
│ ✓ Task list détaillée avec acceptance criteria              │
│ ✓ Dépendances et ordre d'exécution                          │
│ ✓ Estimation (effort, risque)                               │
│ → Document : tasks.md                                       │
│ → Code!                                                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎓 Ressources

- **Fichiers SDD** : Voir `../sdd-*.md` pour les documents de référence
- **Diagrammes** : Voir `../architecture-diagrams.md`
- **Code exemple** : Voir `../../src/` pour l'implémentation réelle

---

## ❓ Comment utiliser ce cours?

### **Pour enseigner** (formateur)
- Lire les modules 1 par 1 avant chaque session
- Utiliser les exercices pour engager les étudiants
- Adapter les exemples à votre domaine (pas obligé FX)
- Encourager la critique des décisions (pas de "right answer")

### **Pour apprendre** (étudiant)
- Lire les modules dans l'ordre
- Faire les exercices (pas passer les exercices!)
- Écrire vos propres requirements / design pour un projet
- Comparer votre approche avec DeftHedge

### **Pour référence** (praticien)
- Garder ce cours comme checklist avant de coder
- Relire le module 5 (bonnes pratiques) régulièrement
- Adapter le format SDD à votre processus (Agile, Waterfall, etc.)

---

## 📝 Notes pour le formateur

- **Timing** : Les durées sont des estimations; adapter selon votre audience
- **Exercices** : Peuvent être faits en solo, pair, ou groupe
- **Cas d'étude** : Adapter DeftHedge à votre industrie (fintech → web app → IoT, etc.)
- **Débat** : Les "décisions" D1-D4 ne sont pas sacrées; encourager les étudiants à les remettre en question

---

## 🚀 Prochaines étapes après le cours

1. **Appliquer SDD** à un vrai projet dans votre org
2. **Adapter** le processus SDD à votre culture (Agile + SDD = meilleur des deux)
3. **Mesurer** : Comparer avant/après SDD (defect rate, rework, delivery time)
4. **Itérer** : Améliorer votre processus SDD basé sur le feedback

---

## 📞 Questions?

Chaque module a une section "Questions fréquentes" (FAQ). Si vous avez une question non couverte, créez une issue ou envoyez un message.

---

**Bonne lecture! 📖**

Dernière mise à jour : 2026-05-17
