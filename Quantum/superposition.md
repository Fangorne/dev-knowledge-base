# La Superposition Quantique

La **superposition** est le principe selon lequel un système quantique peut exister dans **plusieurs états à la fois** — jusqu'à ce qu'une mesure le force à "choisir" l'un d'eux.

---

## 1️⃣ L'analogie classique (et ses limites)

En physique classique, une pièce de monnaie est soit **face**, soit **pile** — même si on ne la regarde pas.

En physique quantique, avant la mesure, la pièce est **face ET pile simultanément**. Ce n'est pas de l'ignorance — c'est la réalité physique du système.

```
Monde classique                Monde quantique
───────────────                ───────────────

  On ne sait pas →  [?]          Superposition →  [face + pile]
  mais c'est l'un                les DEUX états
  ou l'autre                     coexistent réellement

  Mesure : révèle                Mesure : CRÉE le résultat
  ce qui était déjà là           (le système "choisit" à l'instant)
```

---

## 2️⃣ Formalisme : la fonction d'onde

Un système quantique est décrit par une **fonction d'onde ψ** qui encode tous les états possibles avec leur probabilité.

```
|ψ⟩ = α|0⟩ + β|1⟩
```

| Symbole | Signification |
| --- | --- |
| `\|ψ⟩` | État du système (notation de Dirac) |
| `\|0⟩`, `\|1⟩` | Deux états de base possibles (ex. spin ↑ et ↓) |
| `α`, `β` | Amplitudes complexes (poids de chaque état) |
| `\|α\|²` | Probabilité de mesurer `\|0⟩` |
| `\|β\|²` | Probabilité de mesurer `\|1⟩` |

Contrainte : `|α|² + |β|² = 1` (la somme des probabilités vaut 100 %).

---

## 3️⃣ Ce qui se passe à la mesure

```
                         ┌──────────────┐
                         │  Superposition│
                         │              │
                         │  α|0⟩ + β|1⟩ │
                         └──────┬───────┘
                                │
                           MESURE ←── interaction avec
                                │     l'environnement
                    ┌───────────┴───────────┐
                    ▼                       ▼
              avec prob. |α|²         avec prob. |β|²
                    │                       │
               |0⟩ obtenu              |1⟩ obtenu
          (superposition détruite)  (superposition détruite)
```

Ce collapse de la fonction d'onde est irréversible : après la mesure, le système est dans **un seul état**.

---

## 4️⃣ Exemple concret : le spin d'un électron

L'électron possède un **spin** — une propriété intrinsèque qui peut être mesuré comme "haut" (↑) ou "bas" (↓).

```
Avant mesure                    Après mesure (axe Z)
────────────                    ────────────────────

    ↑                                   ↑
   /                               ───────────
  ●   ← électron en                    ●         prob. 50 %
   \      superposition               OU
    ↓                                  ●         prob. 50 %
                                  ───────────
                                       ↓
```

Si on mesure selon un axe différent (X ou Y), on obtient une nouvelle superposition des résultats ↑/↓ selon cet axe.

---

## 5️⃣ Superposition ≠ mélange classique

C'est la distinction cruciale :

```
Mélange classique              Superposition quantique
─────────────────              ──────────────────────

50% des électrons ont ↑        CHAQUE électron est ↑ ET ↓
50% des électrons ont ↓        en même temps

→ Pas d'interférence           → Interférence possible
  entre les deux états           entre les deux états
```

La preuve expérimentale : seule la superposition produit des **franges d'interférence** dans l'expérience des doubles fentes. Un mélange classique n'en produit pas.

---

## 6️⃣ Le chat de Schrödinger

Erwin Schrödinger (1935) imagine une expérience de pensée pour illustrer l'absurdité apparente de la superposition à l'échelle macroscopique.

```
┌─────────────────────────────────────────┐
│                  Boîte                  │
│                                         │
│   ☢️  Atome radioactif                  │
│    │                                    │
│    ├─ se désintègre  → poison → 🐱💀    │
│    │    (prob. 50%)       chat mort     │
│    │                                    │
│    └─ ne se désintègre pas → 🐱😸      │
│         (prob. 50%)      chat vivant    │
│                                         │
│  Avant ouverture :  🐱💀 + 🐱😸        │
│                      superposition ?    │
└─────────────────────────────────────────┘
```

Schrödinger voulait montrer le **problème de la mesure** : quand le système quantique (atome) est couplé au monde macroscopique (chat), où s'arrête la superposition ? La réponse moderne : la **décohérence** — l'interaction avec l'environnement détruit la superposition avant qu'elle n'atteigne l'échelle du chat.

---

## 7️⃣ Applications

| Domaine | Utilisation de la superposition |
| --- | --- |
| **Ordinateur quantique** | Un qubit est `\|0⟩ + \|1⟩` — calcule les deux valeurs en parallèle |
| **Cryptographie quantique** | Toute mesure détruit la superposition → détecte les espions |
| **Interférométrie** | Mesure ultra-précise via interférence d'états superposés |
| **IRM (futur)** | Contrôle cohérent des spins nucléaires |

---

## Voir aussi

- [[Quantum/quantification]] — les niveaux d'énergie discrets
- [[Quantum/dualite-onde-particule]] — onde ou particule selon l'observation
- [[Quantum/intrication]] — superposition corrélée entre deux particules distantes
