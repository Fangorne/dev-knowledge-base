# La Quantification

La **quantification** est le principe fondamental de la mécanique quantique selon lequel certaines grandeurs physiques — énergie, moment angulaire, charge — ne peuvent prendre que des **valeurs discrètes** (quantifiées), contrairement à la physique classique où ces grandeurs varient de façon continue.

---

## 1️⃣ L'idée centrale

En physique classique, un objet peut avoir n'importe quelle énergie (comme un curseur continu).  
En physique quantique, l'énergie d'un système est **contrainte à des niveaux précis** — les **niveaux d'énergie**. Passer d'un niveau à un autre se fait par un saut discret, jamais progressivement.

---

## 2️⃣ Schéma : Niveaux d'énergie d'un atome

```
Énergie
  ↑
  |
E₄ ──────────────  n = 4   (niveau excité, très instable)
  |
E₃ ──────────────  n = 3   (niveau excité)
  |       ↑
  |    photon émis
  |  (saut quantique)
  |       ↓
E₂ ──────────────  n = 2   (niveau excité)
  |
  |
E₁ ──────────────  n = 1   (état fondamental, énergie minimale)
  |
 ─┴──────────────────────────────→
```

- L'électron **ne peut exister qu'aux niveaux E₁, E₂, E₃…** — jamais entre deux niveaux.
- Quand il descend d'un niveau (ex. E₃ → E₂), il émet un **photon** dont l'énergie est exactement `ΔE = E₃ − E₂`.
- Quand il monte (ex. E₁ → E₃), il **absorbe** un photon de cette même énergie précise.

---

## 3️⃣ Schéma : Continu vs. Discret

```
Physique CLASSIQUE          Physique QUANTIQUE
(énergie continue)          (énergie quantifiée)

E ↑                         E ↑
  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓           │
  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓           │  ─────────  E₃
  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓           │
  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓           │  ─────────  E₂
  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓           │
  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓           │  ─────────  E₁
  └──────────────→           └──────────────→

Toute valeur possible       Seules quelques valeurs
                            précises sont autorisées
```

---

## 4️⃣ La formule de Planck

À l'origine de la quantification, Max Planck (1900) postule que l'énergie d'un rayonnement est émise par **paquets discrets** appelés **quanta** :

```
E = h × f
```

| Symbole | Signification |
| --- | --- |
| `E` | Énergie du quantum (en joules) |
| `h` | Constante de Planck ≈ 6,626 × 10⁻³⁴ J·s |
| `f` | Fréquence du rayonnement (en Hz) |

Un **quantum** est la plus petite unité d'énergie échangeable pour une fréquence donnée.

---

## 5️⃣ Exemples concrets

| Phénomène | Ce qui est quantifié |
| --- | --- |
| Atome d'hydrogène | Niveaux d'énergie de l'électron |
| Photon (lumière) | Énergie = `h × f` |
| Spin d'un électron | ±½ (seulement deux valeurs) |
| Conducteur quantique | Conductance en multiples de `e²/h` |

---

## 6️⃣ Pourquoi c'est important

La quantification explique pourquoi :
- Les atomes sont **stables** (l'électron ne peut pas perdre d'énergie en continu et spiraler vers le noyau).
- Les spectres atomiques montrent des **raies de couleur précises** (et non un arc-en-ciel continu).
- Les **lasers** fonctionnent (émission stimulée entre deux niveaux discrets).
- Les **semi-conducteurs** ont une bande interdite bien définie.

---

## Voir aussi

- [[Quantum/superposition]] — un système peut être dans plusieurs états à la fois
- [[Quantum/intrication]] — corrélation non-classique entre particules
