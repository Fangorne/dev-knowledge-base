# Le Qubit — Nombres Complexes, Amplitude et Phase

Un **qubit** est l'unité d'information quantique. Contrairement au bit classique (0 ou 1), son état est décrit par des **nombres complexes** — ce qui lui confère deux ressources sans équivalent classique : l'**amplitude** et la **phase**.

---

## 1️⃣ Rappel — Les nombres complexes

Un nombre complexe combine une partie réelle et une partie imaginaire.

```
z = a + ib

   Partie réelle : a
   Partie imaginaire : b   (i² = -1)

Représentation géométrique (plan complexe) :

   Im
    ↑
    │        • z = a + ib
  b │       /|
    │      / |
    │     /  |
    │    / θ |
    └───/────┴────→ Re
        a

   Module :   |z| = √(a² + b²)     (longueur du vecteur)
   Argument : θ = arctan(b/a)       (angle avec l'axe réel)
```

**Forme polaire** — la plus utile en quantique :

```
z = r · e^(iθ) = r(cos θ + i sin θ)

   r = |z|  (amplitude)
   θ        (phase)
```

---

## 2️⃣ L'état d'un qubit

L'état général d'un qubit s'écrit :

```
|ψ⟩ = α|0⟩ + β|1⟩
```

où **α et β sont des nombres complexes**.

```
α = r_α · e^(iφ_α)     β = r_β · e^(iφ_β)

Contrainte de normalisation :   |α|² + |β|² = 1
```

| Symbole | Nom | Signification physique |
| --- | --- | --- |
| `α` | Amplitude de `\|0⟩` | Nombre complexe |
| `β` | Amplitude de `\|1⟩` | Nombre complexe |
| `\|α\|²` | Probabilité de mesurer 0 | Nombre réel ∈ [0,1] |
| `\|β\|²` | Probabilité de mesurer 1 | Nombre réel ∈ [0,1] |

---

## 3️⃣ Amplitude vs. Probabilité

L'**amplitude** est un nombre complexe. La **probabilité** est son carré (réel, positif).

```
Amplitude α = 0.6 + 0.8i

   |α|² = 0.6² + 0.8² = 0.36 + 0.64 = 1.00  → prob. 100 %

Amplitude α = (1/√2) · e^(iπ/4)

   |α|² = (1/√2)² = 1/2  → prob. 50 %
```

**Deux amplitudes différentes peuvent donner la même probabilité :**

```
α₁ = 1/√2            →  |α₁|² = 1/2   ✓
α₂ = -1/√2           →  |α₂|² = 1/2   ✓
α₃ = i/√2            →  |α₃|² = 1/2   ✓
α₄ = e^(iπ/3)/√2     →  |α₄|² = 1/2   ✓

→ Même proba de mesure, mais ÉTATS DIFFÉRENTS
  (la phase distingue ces états)
```

---

## 4️⃣ La phase globale vs. la phase relative

### Phase globale (sans effet physique)

```
|ψ⟩ = α|0⟩ + β|1⟩
e^(iθ)|ψ⟩ = e^(iθ)α|0⟩ + e^(iθ)β|1⟩

→ Toutes les probabilités restent identiques
→ La phase globale est indétectable, sans effet
```

### Phase relative (effet physique réel)

```
|ψ₁⟩ = (1/√2)|0⟩ + (1/√2)|1⟩       phase relative = 0
|ψ₂⟩ = (1/√2)|0⟩ - (1/√2)|1⟩       phase relative = π
|ψ₃⟩ = (1/√2)|0⟩ + (i/√2)|1⟩       phase relative = π/2

→ Probabilités de mesure en base {|0⟩,|1⟩} : identiques (50/50)
→ Mais comportement DIFFÉRENT face aux portes quantiques
→ La phase relative est physiquement mesurable par interférence
```

---

## 5️⃣ La sphère de Bloch

Tout état d'un qubit peut être paramétré par **deux angles** θ et φ :

```
|ψ⟩ = cos(θ/2)|0⟩ + e^(iφ) sin(θ/2)|1⟩
```

```
                    |0⟩  (pôle nord)
                     │
                ─────┼─────
               /     │     \
              │    θ ╲      │
              │       ╲     │
         ─────┤────────●────┼─────  plan équatorial
              │       /│    │
              │      / │    │
               \    /  │   /
                ───/───┼──/──
                  /   φ│ /
                       │/
                    |1⟩  (pôle sud)

   θ = 0       → |0⟩
   θ = π       → |1⟩
   θ = π/2     → équateur = superpositions

   φ = 0       → (|0⟩ + |1⟩)/√2   état |+⟩
   φ = π       → (|0⟩ - |1⟩)/√2   état |-⟩
   φ = π/2     → (|0⟩ + i|1⟩)/√2  état |i⟩
   φ = 3π/2    → (|0⟩ - i|1⟩)/√2  état |-i⟩
```

- **θ** contrôle le **rapport d'amplitude** (combien de 0 vs 1)
- **φ** contrôle la **phase relative** (angle dans le plan équatorial)

---

## 6️⃣ Ce que font les portes quantiques géométriquement

Les portes quantiques sont des **rotations sur la sphère de Bloch**.

```
Porte X  →  rotation de π autour de l'axe X
            |0⟩ ↔ |1⟩   (NOT quantique)

Porte Z  →  rotation de π autour de l'axe Z
            |+⟩ ↔ |-⟩   (retourne la phase)
            α|0⟩ + β|1⟩  →  α|0⟩ - β|1⟩

Porte H  →  rotation de π autour de l'axe (X+Z)/√2
            |0⟩ → |+⟩ = (|0⟩ + |1⟩)/√2
            |1⟩ → |-⟩ = (|0⟩ - |1⟩)/√2

Porte S  →  rotation de π/2 autour de l'axe Z
            β  →  iβ   (ajoute π/2 à la phase relative)

Porte T  →  rotation de π/4 autour de l'axe Z
            β  →  e^(iπ/4)β
```

---

## 7️⃣ La phase comme porteur d'information

La phase est invisible à la mesure directe, mais **exploitable par interférence**.

```
Algorithme de Deutsch (exemple minimal) :

   But : déterminer si f(x) est constante ou équilibrée
         avec 1 seul appel à f (classiquement : 2 appels)

   |0⟩ ─── H ─── Uf ─── H ─── Mesure
   |1⟩ ─── H ───────────────

   L'oracle Uf encode la réponse dans la PHASE de |0⟩ :
   → f constante   : phase 0  → mesure |0⟩
   → f équilibrée  : phase π  → mesure |1⟩

→ La phase a "transporté" l'information à travers le calcul
  sans jamais être directement observable
```

---

## 8️⃣ Résumé visuel

```
┌──────────────────────────────────────────────────────────────┐
│                     État d'un qubit                          │
│                                                              │
│   |ψ⟩ = α|0⟩ + β|1⟩                                        │
│                                                              │
│         α = r_α e^(iφ_α)         β = r_β e^(iφ_β)          │
│              │                         │                    │
│         amplitude                  amplitude                 │
│         complexe                   complexe                  │
│              │                         │                    │
│         |α|² = prob(0)            |β|² = prob(1)            │
│         (mesurable)               (mesurable)               │
│                                                              │
│   Phase globale e^(iθ) → sans effet physique                │
│   Phase relative φ_β - φ_α → physiquement réelle            │
│                               visible par interférence       │
│                                                              │
│   Degrés de liberté utiles : 2 angles (θ, φ) sur la         │
│   sphère de Bloch                                            │
└──────────────────────────────────────────────────────────────┘
```

---

## Voir aussi

- [[Quantum/superposition]] — superposition d'états
- [[Quantum/dualite-onde-particule]] — l'interférence qui rend la phase observable
- [[Quantum/computer/portes-quantiques]] — rotations sur la sphère de Bloch
- [[Quantum/tech-ordinateurs]] — les technologies physiques de qubits
