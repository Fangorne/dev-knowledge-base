# Modèle Mathématique des Qubits

Un qubit est un vecteur dans un **espace de Hilbert** de dimension 2. Toute la mécanique quantique repose sur l'algèbre linéaire complexe.

---

## 1️⃣ L'espace de Hilbert ℂ²

L'état d'un qubit est un vecteur unitaire dans ℂ² — l'espace vectoriel des paires de nombres complexes.

```
Base canonique computationnelle :

   |0⟩ = [1]     |1⟩ = [0]
          [0]            [1]

État général :

   |ψ⟩ = α|0⟩ + β|1⟩ = [α]     α, β ∈ ℂ
                        [β]

Contrainte :   ⟨ψ|ψ⟩ = |α|² + |β|² = 1
```

---

## 2️⃣ Notation de Dirac (bra-ket)

```
Ket  |ψ⟩  =  vecteur colonne  =  état du système
             [α]
             [β]

Bra  ⟨ψ|  =  vecteur ligne conjugué  =  (|ψ⟩)†
           = [α*  β*]

Produit scalaire :

   ⟨φ|ψ⟩ = [a*  b*] · [α] = a*α + b*β  ∈ ℂ
                       [β]

Norme :   ⟨ψ|ψ⟩ = |α|² + |β|² = 1

Projecteur :   |ψ⟩⟨ψ| = [α] · [α*  β*] = [αα*  αβ*]
                         [β]              [βα*  ββ*]
```

---

## 3️⃣ Les états de base importants

### Base computationnelle Z

```
|0⟩ = [1]    |1⟩ = [0]
       [0]           [1]
```

### Base X (superpositions équilibrées)

```
|+⟩ = (|0⟩ + |1⟩)/√2 = 1/√2 [1]
                               [1]

|-⟩ = (|0⟩ - |1⟩)/√2 = 1/√2 [1]
                               [-1]
```

### Base Y

```
|i⟩  = (|0⟩ + i|1⟩)/√2 = 1/√2 [1]
                                 [i]

|-i⟩ = (|0⟩ - i|1⟩)/√2 = 1/√2 [1]
                                 [-i]
```

Ces trois bases sont **mutuellement non-biaisées** : mesurer un état d'une base dans une autre donne 50/50.

---

## 4️⃣ Les opérateurs — matrices 2×2

Toute opération physique sur un qubit est une **matrice unitaire** U telle que U†U = I.

### Matrices de Pauli

Les matrices de Pauli σₓ, σᵧ, σᵤ sont la base de tous les opérateurs 1-qubit.

```
        [0  1]          [0  -i]          [1   0]
σₓ =    [1  0]   σᵧ =   [i   0]   σᵤ =  [0  -1]

Identité :   I = [1  0]
                 [0  1]
```

**Propriétés fondamentales :**

```
σₓ² = σᵧ² = σᵤ² = I

σₓσᵧ = iσᵤ       σᵧσᵤ = iσₓ       σᵤσₓ = iσᵧ
σᵧσₓ = -iσᵤ      σᵤσᵧ = -iσₓ      σₓσᵤ = -iσᵧ

[σᵢ, σⱼ] = σᵢσⱼ - σⱼσᵢ = 2i εᵢⱼₖ σₖ   (commutateur)
```

**Action sur les états de base :**

```
σₓ|0⟩ = |1⟩      σₓ|1⟩ = |0⟩       (NOT)
σᵧ|0⟩ = i|1⟩     σᵧ|1⟩ = -i|0⟩
σᵤ|0⟩ = |0⟩      σᵤ|1⟩ = -|1⟩      (phase flip)
```

---

## 5️⃣ Les portes quantiques universelles

### Porte Hadamard H

```
H = 1/√2 [1   1]
          [1  -1]

H|0⟩ = |+⟩ = (|0⟩ + |1⟩)/√2
H|1⟩ = |-⟩ = (|0⟩ - |1⟩)/√2
H|+⟩ = |0⟩
H|-⟩ = |1⟩

Propriété : H† = H  et  H² = I  (hermitienne et unitaire)
```

### Portes de phase

```
S = [1  0]    T = [1       0    ]
    [0  i]        [0  e^(iπ/4)  ]

S|0⟩ = |0⟩   S|1⟩ = i|1⟩     (rotation π/2 autour de Z)
T|0⟩ = |0⟩   T|1⟩ = e^(iπ/4)|1⟩  (rotation π/4)

Note : S = T²   et   Z = S² = T⁴
```

### Rotation générale autour d'un axe

```
Rₙ(θ) = e^(-iθ n̂·σ/2) = I cos(θ/2) - i(n̂·σ) sin(θ/2)

   n̂ = (nₓ, nᵧ, nᵤ) : axe de rotation (vecteur unitaire)
   θ : angle de rotation

Cas particuliers :
   Rₓ(θ) = [cos(θ/2)   -i sin(θ/2)]
            [-i sin(θ/2)  cos(θ/2) ]

   Rᵧ(θ) = [cos(θ/2)   -sin(θ/2)]
            [sin(θ/2)    cos(θ/2) ]

   Rᵤ(θ) = [e^(-iθ/2)    0      ]
            [0          e^(iθ/2) ]
```

---

## 6️⃣ Les systèmes multi-qubits — Produit tensoriel

Pour **n qubits**, l'espace d'état est le produit tensoriel ℂ² ⊗ ℂ² ⊗ … ⊗ ℂ² = ℂ^(2ⁿ).

### 2 qubits — espace ℂ⁴

```
Base computationnelle :

|00⟩ = |0⟩ ⊗ |0⟩ = [1]⊗[1] = [1]
                    [0] [0]   [0]
                              [0]
                              [0]

|01⟩ = [0]    |10⟩ = [0]    |11⟩ = [0]
       [1]           [0]           [0]
       [0]           [1]           [0]
       [0]           [0]           [1]

État général 2 qubits :

|ψ⟩ = α₀₀|00⟩ + α₀₁|01⟩ + α₁₀|10⟩ + α₁₁|11⟩

    = [α₀₀]     avec Σ|αᵢⱼ|² = 1
      [α₀₁]
      [α₁₀]
      [α₁₁]
```

### Porte CNOT (2 qubits)

```
CNOT = [1 0 0 0]
       [0 1 0 0]
       [0 0 0 1]
       [0 0 1 0]

CNOT|00⟩ = |00⟩    (contrôle=0 : cible inchangée)
CNOT|01⟩ = |01⟩
CNOT|10⟩ = |11⟩    (contrôle=1 : cible flippée)
CNOT|11⟩ = |10⟩
```

### Création d'intrication par CNOT

```
Étape 1 :  H ⊗ I sur |00⟩

   H|0⟩ ⊗ |0⟩ = (|0⟩ + |1⟩)/√2 ⊗ |0⟩
              = (|00⟩ + |10⟩)/√2

Étape 2 :  CNOT

   CNOT · (|00⟩ + |10⟩)/√2
   = (|00⟩ + |11⟩)/√2

   → État de Bell |Φ⁺⟩ : état intriqué, non séparable
```

**Test de séparabilité :**

```
État séparable :   |ψ⟩AB = |ψ⟩A ⊗ |ψ⟩B
                   ∃ αA, βA, αB, βB tels que |ψ⟩ = (αA|0⟩+βA|1⟩)(αB|0⟩+βB|1⟩)

(|00⟩ + |11⟩)/√2 → α₀₀=1/√2, α₀₁=0, α₁₀=0, α₁₁=1/√2
   Suppose séparable : αAαB = 1/√2   αAβB = 0   βAαB = 0   βAβB = 1/√2
   αAβB = 0 → αA=0 ou βB=0
   Mais αAαB = 1/√2 ≠ 0 → αA ≠ 0 → βB = 0
   Mais βAβB = 1/√2 ≠ 0 → contradiction  ✗ non séparable
```

---

## 7️⃣ La matrice densité

Quand l'état quantique n'est pas parfaitement connu (système ouvert, bruit), on utilise la **matrice densité** ρ.

```
État pur   |ψ⟩ = α|0⟩ + β|1⟩ :

   ρ = |ψ⟩⟨ψ| = [α] [α* β*] = [|α|²   αβ*]
                [β]             [βα*   |β|²]

         diagonale = probabilités
         hors-diagonale = cohérences (termes d'interférence)
```

### Mélange statistique (état mixte)

```
Préparation inconnue : |0⟩ avec prob. p, |1⟩ avec prob. (1-p)

   ρ_mixte = p|0⟩⟨0| + (1-p)|1⟩⟨1| = [p    0  ]
                                        [0   1-p ]

→ Pas de cohérences hors-diagonale → pas d'interférence possible
```

### Critères sur ρ

```
Toujours : Tr(ρ) = 1    (normalisation)
           ρ = ρ†        (hermitienne)
           ρ ≥ 0         (semi-définie positive)

État pur   : Tr(ρ²) = 1
État mixte : Tr(ρ²) < 1

Décohérence : les termes hors-diagonale (cohérences) tendent vers 0
              ρ_pur → ρ_mixte  au fil du temps
```

---

## 8️⃣ La mesure — formalisme des projecteurs

Mesurer un observable **M** (matrice hermitienne) :

```
M = Σ mᵢ |mᵢ⟩⟨mᵢ|    décomposition spectrale

Probabilité de résultat mᵢ :   P(mᵢ) = ⟨ψ|mᵢ⟩⟨mᵢ|ψ⟩ = |⟨mᵢ|ψ⟩|²

État après mesure (si résultat mᵢ) :
   |ψ'⟩ = |mᵢ⟩⟨mᵢ|ψ⟩ / √P(mᵢ)  (projection + renormalisation)

Valeur moyenne :   ⟨M⟩ = ⟨ψ|M|ψ⟩ = Σ mᵢ P(mᵢ)
```

**Exemple — mesure en base Z sur |+⟩ :**

```
|+⟩ = (|0⟩ + |1⟩)/√2

P(0) = |⟨0|+⟩|² = |1/√2|² = 1/2
P(1) = |⟨1|+⟩|² = |1/√2|² = 1/2

⟨σᵤ⟩ = ⟨+|σᵤ|+⟩ = [1/√2  1/√2] [1  0 ] [1/√2] = 0
                                   [0 -1 ] [1/√2]
```

---

## 9️⃣ Récapitulatif : les objets mathématiques

```
Concept physique        Objet mathématique         Espace
───────────────────────────────────────────────────────────────
État d'un qubit         Vecteur unitaire |ψ⟩        ℂ²
Évolution               Matrice unitaire U          U(2)
Observable              Matrice hermitienne M        M† = M
Mesure                  Projecteur Pᵢ = |mᵢ⟩⟨mᵢ|   Pᵢ² = Pᵢ
État mixte              Matrice densité ρ            ρ≥0, Tr=1
Système n qubits        Vecteur dans ℂ^(2ⁿ)         ⊗ⁿ ℂ²
Porte n qubits          Matrice 2ⁿ×2ⁿ unitaire      U(2ⁿ)
Intrication             État non séparable           ℂ²⊗ℂ² ≠ ℂ²⊗ℂ²
```

---

## Voir aussi

- [[Quantum/computer/qubit]] — nombres complexes, amplitude et phase
- [[Quantum/superposition]] — interprétation physique
- [[Quantum/intrication]] — états non séparables
- [[Quantum/tech-ordinateurs]] — implémentations physiques
