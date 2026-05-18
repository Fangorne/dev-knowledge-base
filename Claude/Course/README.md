# 📚 Specification Driven Development (SDD) — Cours Complet

Bienvenue dans le cours **SDD** ! Ce cours enseigne une approche rigoureuse et éprouvée pour construire des systèmes logiciels complexes.

---

## 🚀 Quick Start

**Nouveau participant?**
1. Commencez par [INDEX.md](INDEX.md)
2. Lisez les 6 modules dans l'ordre (environ 6 heures total)
3. Faites les exercices (2-3 heures supplémentaires)
4. Appliquez SDD à votre propre projet!

**Formateur?**
1. Lisez [INDEX.md](INDEX.md) pour la structure du cours
2. Chaque module a une durée recommandée et des exercices
3. Adaptez les exemples à votre audience

---

## 📖 Structure du cours

### 6 modules progressifs

| Module | Titre | Durée | Niveau |
|--------|-------|-------|--------|
| [0](00-introduction.md) | Introduction au SDD | 30 min | Débutant |
| [1](01-phase-requirements.md) | Phase 1 — Requirements | 45 min | Débutant |
| [2](02-phase-design.md) | Phase 2 — Design | 90 min | Intermédiaire |
| [3](03-phase-tasks.md) | Phase 3 — Tasks | 60 min | Intermédiaire |
| [4](04-case-study-defthedge.md) | Cas d'étude — DeftHedge | 120 min | Avancé |
| [5](05-best-practices.md) | Bonnes pratiques & Pièges | 45 min | Avancé |

**Total**: 390 minutes ≈ **6.5 heures** (lectures) + **2-3 heures** (exercices)

---

## 🎯 Chemins d'apprentissage

### Pour débutants (2-3 heures)
1. Module 0 : Introduction (30 min)
2. Module 1 : Requirements (45 min)
3. Module 4 : Cas DeftHedge (60 min)
4. Quiz: Comprenez-vous les 3 phases?

**Objectif** : Comprendre pourquoi SDD + comment ça marche

---

### Pour praticiens (4-5 heures)
1. Modules 0-3 : Toutes les phases (225 min)
2. Module 4 : Cas DeftHedge (120 min)
3. Exercices: Écrire Phase 1 + 2 pour votre système (2-3 hours)

**Objectif** : Maîtrise — appliquer SDD dans le monde réel

---

### Pour architectes (6+ heures)
1. Tous les modules (390 min)
2. Exercices avancés (cas d'étude personnalisé, comparaisons)
3. Adapter SDD à votre culture organisationnelle

**Objectif** : Expertise — enseigner SDD à d'autres

---

## 📚 Qu'est-ce qu'on va apprendre?

### Après le cours, vous pourrez...

- ✅ Définir précisément ce qu'on veut construire (Phase 1)
- ✅ Concevoir l'architecture avant de coder (Phase 2)
- ✅ Décomposer en sprints et tasks (Phase 3)
- ✅ Prendre des décisions architecturales justifiées
- ✅ Identifier les risques tôt
- ✅ Minimiser la rework
- ✅ Évaluer quand utiliser SDD (vs. Agile, vs. Waterfall)

---

## 🎓 Format des modules

Chaque module suit la même structure :

### 1. **Objectifs d'apprentissage**
   Ce que vous saurez faire après le module

### 2. **Concepts clés**
   Définitions, exemples, visualisations

### 3. **Étapes pratiques**
   Comment appliquer (format templates, checklists)

### 4. **Cas d'étude: DeftHedge**
   Système réel (trading FX) montrant les concepts

### 5. **Pièges & bonnes pratiques**
   Erreurs courantes et comment les éviter

### 6. **Exercices**
   Travail pratique pour ancrer l'apprentissage

### 7. **FAQ**
   Questions fréquentes

---

## 📊 Vue d'ensemble: Les 3 phases

```
┌────────────────────────────────────────────────────┐
│ Phase 1: REQUIREMENTS (Semaine 1-2)               │
│ Question: "Qu'est-ce qu'on veut construire?"      │
├────────────────────────────────────────────────────┤
│ Use cases → Non-fonctionnels → Risques & hypothèses
│ Livrable: requirements.md (2-5 pages)             │
│ Validation: Tous les stakeholders d'accord        │
└────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────┐
│ Phase 2: DESIGN (Semaine 3-5)                     │
│ Question: "Comment allons-nous le construire?"    │
├────────────────────────────────────────────────────┤
│ Décisions (D1-D5) → C4 → Stack → Data model       │
│ Livrable: design.md (400-600 lignes)              │
│ Validation: Architecture peers + stakeholders ok   │
└────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────┐
│ Phase 3: TASKS & CODE (Semaine 6+)                │
│ Question: "Qui construit quoi, quand?"            │
├────────────────────────────────────────────────────┤
│ Sprints → Tasks → AC → Estimation → Code!         │
│ Livrable: tasks.md (200-400 lignes) + Code        │
│ Validation: All ACs checked                       │
└────────────────────────────────────────────────────┘
```

---

## 💡 Key Insight

> **Ne pas écrire une ligne de code tant que Phase 1 & 2 ne sont pas validés.**

Cela semble lent (5 semaines planning), mais :
- **Gagne** 10+ semaines de rework
- **Net gain** : 1+ mois plus rapide au marché
- **Bonus** : Code plus propre, architecture plus solide

---

## 🛠️ Comment utiliser ce cours

### **Option A: Self-paced (apprendre seul)**

1. Lire les 6 modules (6 heures)
2. Faire les exercices (2-3 heures)
3. Appliquer SDD à votre projet

### **Option B: Facilitated (avec un formateur)**

1. Formateur prépare chaque module
2. 1 heure de présentation + discussion
3. 30 min d'exercices pratiques
4. Total: 6 sessions d'1.5h

### **Option C: Self-directed (équipe)**

1. Toute l'équipe lit le cours
2. Atelier d'une journée: appliquer SDD à un projet réel
3. Livraison: Phase 1 + 2 documents

---

## 📝 Ressources complémentaires

### Dans ce répertoire

- `../sdd-01-requirements.md` — Document Requirements réel (DeftHedge)
- `../sdd-02-design.md` — Document Design réel (DeftHedge)
- `../sdd-03-tasks.md` — Document Tasks réel (DeftHedge)
- `../SDD-SUMMARY.md` — Résumé exécutif du projet

### En ligne

- "Designing Data-Intensive Applications" (Kleppmann)
- "Building Microservices" (Newman)
- "Release It!" (Nygard) — resilience patterns

---

## ✅ Checklist : Avant de démarrer

- [ ] Bloc de temps réservé (6+ heures)
- [ ] Café ☕ à proximité
- [ ] Pas de distractions
- [ ] Carnet/stylo pour noter
- [ ] Projet réel en tête (appliquez le cours à celui-ci!)

---

## 🤔 FAQ Global

**Q: Combien de temps le cours?**
A: 6.5 heures modules + 2-3 heures exercices = ~9 heures total (peut être fait en 1-2 jours)

**Q: Je dois tout lire?**
A: Débutants: Modules 0-4. Praticiens: 0-5. Peux ignorer exercices (mais pas recommandé).

**Q: Et si je n'ai que 2 heures?**
A: Lire Module 0 + 4 (Introduction + Cas). Puis revenir plus tard pour les autres.

**Q: Peux-je sauter Phase 1 ou Phase 2?**
A: Non. Sauter = risque haut. Minimum: Phase 1 (1-2 semaines) + Phase 2 (rough, 1 semaine).

**Q: SDD c'est Waterfall?**
A: Non. Waterfall = exécution séquentielle. SDD = planning rigoureux + exec flexible. Hybrid (SDD planning + Agile exec) est souvent best.

---

## 📞 Questions?

Chaque module a sa propre FAQ. Si la question n'est pas couverte, créez une issue ou posez à un formateur.

---

## 🚀 Après le cours

**Next steps** :
1. Appliquez SDD à un vrai projet (Phase 1 + 2)
2. Suivez Phase 3 (code)
3. Mesurez les résultats (effort, bugs, delivery time)
4. Iterate: Améliorer votre processus SDD

---

## 📋 Navigation

- **Démarrer**: [INDEX.md](INDEX.md)
- **Module 0**: [Introduction](00-introduction.md)
- **Module 1**: [Requirements](01-phase-requirements.md)
- **Module 2**: [Design](02-phase-design.md)
- **Module 3**: [Tasks](03-phase-tasks.md)
- **Module 4**: [Cas d'étude DeftHedge](04-case-study-defthedge.md)
- **Module 5**: [Bonnes pratiques](05-best-practices.md)

---

## 📄 License & Attribution

Ce cours est basé sur le cas réel **DeftHedge** (FX trading system, Azure, C#).

Libre d'usage pour l'enseignement et la formation interne.

---

**Bonne lecture! 📖**

Commencez par [INDEX.md](INDEX.md) →

---

*Dernière mise à jour : 2026-05-17*
