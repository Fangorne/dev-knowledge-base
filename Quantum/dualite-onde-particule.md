# La Dualité Onde-Particule

La **dualité onde-particule** est l'un des concepts les plus déroutants de la mécanique quantique : tout objet quantique (photon, électron, atome…) se comporte **tantôt comme une onde, tantôt comme une particule**, selon la façon dont on l'observe.

---

## 1️⃣ Deux comportements opposés

```
        PARTICULE                        ONDE
        ─────────                        ────

   • Position localisée             • Étalée dans l'espace
   • Trajectoire définie            • Pas de trajectoire
   • Choc, rebond                   • Diffraction, interférence
   • Tout ou rien                   • Superposition

        ●  →  ●                      ≋≋≋≋≋≋≋≋≋≋≋≋≋
```

Un électron n'est ni l'un ni l'autre en permanence — c'est la **mesure** qui "choisit" lequel des deux aspects se manifeste.

---

## 2️⃣ L'expérience des doubles fentes (Young)

C'est l'expérience clé qui démontre la dualité.

```
                        ┌─────────────────────────┐
                        │        ÉCRAN FINAL       │
                        │                          │
            ┌──┐        │   █                      │
            │  │  fente1 │   █  █                   │
Source  ──► │  │        │      █  █  █              │
(électrons) │  │  fente2 │   █  █                   │
            └──┘        │   █                      │
           Obstacle      │  ↑ franges d'interférence│
                        └─────────────────────────┘

→ Les électrons arrivent UN PAR UN, mais forment quand même
  des franges d'interférence (comportement ONDULATOIRE).
```

**Maintenant, on observe quelle fente l'électron traverse :**

```
                        ┌─────────────────────────┐
                        │        ÉCRAN FINAL       │
            ┌──┐  🔍    │                          │
            │  │  fente1 │      ████████            │
Source  ──► │  │        │                          │
            │  │  fente2 │             ████████     │
            └──┘        │  ↑ deux bandes (PARTICULE)│
         Détecteur      └─────────────────────────┘

→ Dès qu'on "regarde", les franges disparaissent.
  L'électron se comporte comme une PARTICULE.
```

> L'acte de mesure détruit l'interférence — la réalité quantique dépend de l'observation.

---

## 3️⃣ La relation de De Broglie (1924)

Louis de Broglie postule que toute particule possède une **longueur d'onde associée** :

```
        h
λ = ─────────
        p
```

| Symbole | Signification |
| --- | --- |
| `λ` | Longueur d'onde de De Broglie (en mètres) |
| `h` | Constante de Planck ≈ 6,626 × 10⁻³⁴ J·s |
| `p` | Quantité de mouvement `p = m × v` (kg·m/s) |

**Qu'est-ce que l'interférence ?**

L'interférence est un phénomène purement ondulatoire : quand deux ondes se rencontrent, elles se **somment**.

```
Interférence CONSTRUCTIVE        Interférence DESTRUCTIVE
(crêtes alignées → amplifié)     (crête + creux → annulé)

  ∿∿∿∿                              ∿∿∿∿
+                                 +
  ∿∿∿∿                              ∿∿∿∿  (décalée d'une demi-période)
═════════                         ═════════
  ∿∿∿∿∿∿∿∿  (amplitude double)       ────  (amplitude nulle)
```

Sur un écran, cela produit des **zones brillantes** (constructif) et des **zones sombres** (destructif) alternées : les **franges d'interférence**.

Une particule classique, elle, ne peut pas interférer avec elle-même — elle passe par une fente ou l'autre, point final.

---

**Conséquence** : plus un objet est lourd et rapide, plus `λ` est minuscule — c'est pourquoi une balle de tennis n'interfère pas avec elle-même.

```
Objet              Masse        Vitesse      λ (ordre de grandeur)
────────────────────────────────────────────────────────────────────
Électron           9×10⁻³¹ kg   10⁶ m/s      ~1 nm  (visible en labo)
Atome d'hydrogène  1,7×10⁻²⁷kg  1000 m/s     ~0,1 pm
Balle de tennis    0,057 kg     50 m/s        ~10⁻³⁴ m  (imperceptible)
```

---

## 4️⃣ Historique : la lumière d'abord

```
1801  Young          → La lumière interfère  ∴ c'est une ONDE
1905  Einstein       → Effet photoélectrique ∴ la lumière est faite
                       (Prix Nobel 1921)       de PHOTONS (particules)
1924  De Broglie     → Les particules aussi  ∴ tout est dual
                       ont une longueur d'onde
1927  Davisson & Germer → Diffraction d'électrons confirmée expérimentalement
```

---

## 5️⃣ Interprétation : qu'est-ce qui "ondule" ?

Ce n'est pas l'électron lui-même qui ondule dans l'espace — c'est sa **fonction d'onde ψ** (psi).

```
|ψ(x)|²  =  probabilité de trouver la particule en x
```

```
   |ψ|²
    ↑
    │      ╭───╮
    │    ╭─╯   ╰─╮
    │  ╭─╯       ╰─╮
    │──╯             ╰──────────────→  x
         Zone où la particule
         a le plus de chances
         d'être détectée
```

L'onde n'est pas physique — c'est une **onde de probabilité**.

---

## 6️⃣ Résumé visuel

```
┌──────────────────────────────────────────────────────┐
│               OBJET QUANTIQUE                        │
│                                                      │
│   Pas mesuré          │   Mesuré / Observé           │
│   ───────────         │   ─────────────────          │
│   Se propage          │   Se localise                │
│   comme une onde  ←───┼───→  comme une particule     │
│   (interférence)      │   (détection ponctuelle)     │
│                       │                              │
│        ψ(x,t)         │          x₀ précis           │
└──────────────────────────────────────────────────────┘
```

---

## Voir aussi

- [[Quantum/quantification]] — les valeurs discrètes de l'énergie
- [[Quantum/superposition]] — un système dans plusieurs états simultanés
- [[Quantum/principe-incertitude]] — position et vitesse ne peuvent être connues ensemble
