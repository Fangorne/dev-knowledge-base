# Les Ordinateurs Quantiques

Un **ordinateur quantique** exploite la superposition, l'intrication et l'interférence pour résoudre certains problèmes exponentiellement plus vite qu'un ordinateur classique.

---

## 1️⃣ Bit classique vs. Qubit

```
Bit classique                  Qubit
─────────────                  ──────

   0  ou  1                    α|0⟩ + β|1⟩
   (toujours l'un              (superposition des deux
    ou l'autre)                 jusqu'à la mesure)

   ■ ou □                        ◑

   2 états possibles            Infinité d'états sur
                                la sphère de Bloch :

                                      |0⟩
                                       │
                                  ─────┼─────
                                 /     │     \
                                │   ───┼───   │
                                │  /   ●   \  │  ← état du qubit
                                │ │    │    │ │
                                 \     │     /
                                  ─────┼─────
                                       │
                                      |1⟩
```

Avec **n qubits** en superposition : représente 2ⁿ états simultanément.
- 3 bits classiques → 1 état parmi 8
- 3 qubits → les 8 états à la fois

---

## 2️⃣ Pourquoi c'est plus puissant

L'ordinateur quantique n'essaie pas toutes les solutions en parallèle au sens classique — il utilise l'**interférence** pour amplifier les bonnes réponses et annuler les mauvaises.

```
Algorithme quantique :

   Initialiser        Appliquer            Mesurer
   tous les qubits    l'interférence  →    la bonne
   en superposition   (portes quantiques)  réponse
        │                   │                 │
   2ⁿ chemins          amplifier les     1 résultat
   explorés            bons chemins       extrait
   simultanément       annuler les
                       mauvais
```

---

## 3️⃣ Les portes quantiques

L'équivalent des portes logiques (AND, OR…), mais réversibles.

```
Porte X (NOT quantique) :    Porte H (Hadamard) :
   |0⟩ → |1⟩                   |0⟩ → (|0⟩ + |1⟩)/√2
   |1⟩ → |0⟩                   |1⟩ → (|0⟩ - |1⟩)/√2
                                Crée la superposition

Porte CNOT (intrication) :
   |00⟩ → |00⟩
   |01⟩ → |01⟩
   |10⟩ → |11⟩   ← si contrôle=1, inverse la cible
   |11⟩ → |10⟩
   Crée l'intrication entre deux qubits
```

---

## 4️⃣ Les technologies de qubits

| Technologie | Entreprise | T cohérence | Avantages | Inconvénients |
| --- | --- | --- | --- | --- |
| **Supraconducteur** | IBM, Google | ~100 µs | Rapide, scalable | Cryogénie à 15 mK |
| **Ion piégé** | IonQ, Quantinuum | >10 min | Très fidèle | Lent, difficile à scaler |
| **Photonique** | PsiQuantum | ∞ (photon) | T° ambiante | Mesure destructive |
| **Atome neutre** | Pasqal, Atom Computing | ~s | Dense, reconfigurable | Contrôle complexe |
| **Point quantique** | Intel, spin-qubit | ~ms | Compatible CMOS | Fabrication délicate |

---

## 5️⃣ Architecture d'un ordinateur supraconducteur

```
                    ┌─────────────────────────────┐
                    │   Dilution Refrigerator      │
                    │   T = 15 mK                  │
                    │                              │
                    │  ┌────────────────────┐      │
                    │  │   Puce quantique   │      │
                    │  │                   │      │
                    │  │  Q1─────Q2─────Q3 │      │
                    │  │  │      │      │  │      │
                    │  │  Q4─────Q5─────Q6 │      │
                    │  │                   │      │
                    │  └────────────────────┘      │
                    │         │ câbles coax         │
                    └─────────┼───────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │  Électronique de  │
                    │  contrôle (300 K) │
                    └─────────┬─────────┘
                              │
                    ┌─────────┴─────────┐
                    │  Ordinateur       │
                    │  classique        │
                    └───────────────────┘
```

- Chaque qubit = jonction Josephson (circuit LC supraconducteur)
- Les câbles coaxiaux transmettent les micro-ondes de contrôle
- Un seul cryostat peut abriter jusqu'à ~1000 qubits physiques (2024)

---

## 6️⃣ Algorithmes quantiques clés

```
Algorithme          Problème résolu          Accélération
────────────────────────────────────────────────────────────
Shor (1994)         Factorisation entiers    Exponentielle
                    → casse RSA              O(n³) vs O(eⁿ)

Grover (1996)       Recherche non-structurée Quadratique
                    dans N entrées           O(√N) vs O(N)

VQE                 Simulation moléculaire   Polynomiale
(variationnel)      chimie quantique         (NISQ)

QAOA                Optimisation             Variable
                    combinatoire             (NISQ)
```

---

## 7️⃣ L'ère NISQ et la correction d'erreurs

Aujourd'hui : machines **NISQ** (*Noisy Intermediate-Scale Quantum*) — bruyantes, sans correction d'erreurs complète.

```
Qubit physique (bruité)  →  Qubit logique (corrigé)

   1 qubit logique ≈ 1000 qubits physiques
   (codes de surface, distance 5-7)

   IBM Condor (2023) : 1121 qubits physiques
   → ~1 qubit logique utile
   Objectif 2030 : 100 000 qubits → ~100 qubits logiques
```

---

## 8️⃣ Suprématie et avantage quantique

```
2019 — Google Sycamore :
   Calcule en 200 secondes
   ce qu'un supercalculateur ferait en ~10 000 ans
   (problème artificiel : échantillonnage de circuits aléatoires)

2023 — IBM :
   Dépasse les simulations classiques
   sur un problème de physique condensée (127 qubits)
```

> L'**avantage quantique pratique** (sur un problème utile réel) n'est pas encore démontré.

---

## Voir aussi

- [[Quantum/superposition]] — principe de base du qubit
- [[Quantum/intrication]] — corrélation entre qubits
- [[Quantum/controle-individuel]] — comment manipuler physiquement les qubits
- [[Quantum/tech-cryptographie]] — les algorithmes quantiques menacent RSA
