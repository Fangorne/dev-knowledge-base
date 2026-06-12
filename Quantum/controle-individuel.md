# Le Contrôle Individuel d'Objets Quantiques

Le **contrôle individuel d'objets quantiques** désigne la capacité à isoler, observer et manipuler un seul atome, ion, photon ou électron — sans détruire son état quantique. C'est le fondement expérimental de toute technologie quantique moderne.

Prix Nobel de Physique 2012 : **Serge Haroche** (photons en cavité) et **David Wineland** (ions piégés).

---

## 1️⃣ Le défi fondamental

```
Problème central :

   Observer  ──►  interagir  ──►  perturber  ──►  détruire l'état
   un objet        avec lui        son état         quantique
   quantique

→ En classique : regarder un objet ne le change pas.
→ En quantique : toute mesure perturbe le système (cf. [[Quantum/superposition]]).

But : mesurer SANS détruire, ou contrôler SANS décohérer.
```

---

## 2️⃣ Technique 1 — Le Piège à Ions (Wineland)

### Principe

Un **ion** (atome chargé) est piégé dans le vide par des champs électromagnétiques oscillants.

```
         Électrode +
              │
    ──────────┼──────────
    │    ╔════╧════╗    │
    │    ║         ║    │
────┼────╢   ion   ╟────┼────   Champ RF oscillant
    │    ║    ●    ║    │       crée un puits de potentiel
    │    ╚════╤════╝    │
    ──────────┼──────────
              │
         Électrode -

   Type : Piège de Paul (quadrupolaire)
          ou Piège de Penning (B + E statique)
```

### Refroidissement laser (Laser Cooling)

L'ion est trop agité thermiquement pour être contrôlé. On le **refroidit par laser** jusqu'à quelques microkelvins.

```
Ion se déplace vers le laser :

   ●──►     ◄── laser légèrement désaccordé (rouge)
   ion      photon

→ L'ion absorbe le photon (freiné)
→ Il réémet dans une direction aléatoire
→ En moyenne : perd de l'impulsion à chaque cycle

   Après ~10 000 cycles : ion quasi immobile
   Température atteinte : ~1 µK (près du zéro absolu)
```

### Manipulation de l'état interne

Une fois refroidi, un **laser pulse** (impulsion laser précise) fait basculer le spin de l'ion entre deux niveaux d'énergie.

```
Impulsion π  (retournement complet) :

   |↓⟩  ──► laser ──►  |↑⟩

Impulsion π/2  (superposition) :

   |↓⟩  ──► laser ──►  (|↓⟩ + |↑⟩) / √2
```

C'est la base d'un **qubit ionique** — le plus stable à ce jour (temps de cohérence >10 minutes).

---

## 3️⃣ Technique 2 — La Cavité Quantique (Haroche)

### Principe

Un **photon** est piégé entre deux miroirs ultra-réfléchissants et des atomes le traversent un par un.

```
              Miroir 1              Miroir 2
                 │                     │
   Atome ──►  ──────── cavité ────────  ──►  Détecteur
              │                     │
              │  ~~~~photon~~~~     │
              │  rebondit 10⁹ fois  │
              │  avant de s'échapper│
              └─────────────────────┘
                  ~2,7 cm de long
                  Supraconducteur à 0,8 K
                  Réflectivité : 99,9999 %
```

### Mesure sans destruction (QND)

Haroche réalise une **mesure non-destructive** (Quantum Non-Demolition) : l'atome traversant la cavité est affecté par le photon (sa phase change), mais le photon lui-même n'est pas absorbé.

```
Atome entre dans la cavité :

   État atome avant : |g⟩ + |e⟩  (superposition)
   Photon dans cavité : |n⟩ (n photons)

   Interaction :
   ┌────────────────────────────────────────┐
   │  Si n=0 : atome ressort sans déphasage  │
   │  Si n=1 : atome ressort avec déphasage  │
   └────────────────────────────────────────┘

   Mesure de la phase de l'atome
   → révèle si photon présent ou non
   → sans absorber le photon  ✓
```

En envoyant plusieurs atomes successifs, on peut **compter les photons** dans la cavité et suivre leur déclin un par un.

```
Nombre de photons dans la cavité au cours du temps :

n │
5 │  ████
4 │       ████
3 │            ████████
2 │                    ████
1 │                        ████████
0 │                                ████████████────
  └────────────────────────────────────────────── t
         Sauts quantiques discrets observés en direct
```

---

## 4️⃣ Technique 3 — Les Pinces Optiques (Optical Tweezers)

Prix Nobel 2018 : **Arthur Ashkin**.

### Principe

Un faisceau laser focalisé crée un **gradient d'intensité** qui attire les objets diélectriques vers le foyer.

```
         Faisceau laser
              │
         ─────▼─────
        /     │     \     ← gradient d'intensité
       /   ───┼───   \
      │    │  ●  │    │   ← particule piégée au foyer
       \   ───┼───   /
        \     │     /
         ─────────

   Force de gradient : F ∝ ∇(E²)
   Attire vers le maximum d'intensité
```

### Applications

- Manipuler des **atomes neutres** un par un dans des réseaux optiques
- Tirer et positionner des **molécules biologiques** (ADN, protéines)
- Construire des **registres quantiques** : rangées d'atomes individuels

```
Réseau d'atomes neutres (pince optique 2D) :

  ●   ●   ●   ●   ●
  ●   ●   ●   ●   ●    ← chaque ● = 1 atome de Rubidium
  ●   ●   ●   ●   ●       piégé au nœud d'un réseau laser

  Espacement : ~5 µm
  Nombre d'atomes : jusqu'à ~1000 (2024)
```

---

## 5️⃣ Technique 4 — Le Microscope à Effet Tunnel (STM)

Inventé par **Binnig & Rohrer** (Nobel 1986).

```
         Pointe métallique
              ▼
         ─────────
         │       │  ← quelques angströms au-dessus
         └──●────┘     de la surface
              │  courant tunnel
         ─────────────────────────
         │  atome  │  surface    │
         ─────────────────────────

   Courant tunnel I ∝ e^(-2κd)
   d = distance pointe/surface (ultra-sensible)
```

En 1989, IBM déplace **35 atomes de xénon** sur une surface de nickel pour écrire "IBM" — première manipulation d'atomes individuels.

```
  X  X  X
 X       X
 X   X   X   ← atomes de Xe repositionnés un par un
 X       X      sur une surface de Ni(110)
  X  X  X
```

---

## 6️⃣ Comparaison des techniques

| Technique | Objet contrôlé | Température | Temps cohérence | Application |
| --- | --- | --- | --- | --- |
| Piège à ions | Ions (Ca⁺, Be⁺…) | ~1 µK | >10 min | Ordinateur quantique |
| Cavité QED | Photons | ~0,8 K | ~ms | Mesure QND, métrologie |
| Pinces optiques | Atomes neutres, molécules | ~µK | ~s | Registres quantiques |
| STM | Atomes sur surface | ~4 K | — | Nanostructures, images |
| Boîtes quantiques | Électrons (semi-cond.) | ~mK | ~µs | Qubits sur puce |

---

## 7️⃣ Le cycle de contrôle complet

Toute expérience de contrôle individuel suit le même schéma :

```
┌─────────────┐
│  1. PRÉPARER │  Isoler l'objet, le refroidir,
│             │  l'initialiser dans un état connu
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  2. MANIPULER│  Appliquer des pulses laser ou RF
│             │  pour faire évoluer l'état quantique
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  3. MESURER  │  Lire l'état (photon de fluorescence,
│             │  courant, déphasage…)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  4. CORRIGER │  Rétroaction en temps réel si nécessaire
│  (feedback)  │  (correction d'erreurs quantiques)
└─────────────┘
```

---

## 8️⃣ Pourquoi c'est difficile

```
Sources de décohérence à combattre :

   Vibrations mécaniques  ──►  perturbent le piège
   Photons thermiques     ──►  excitent l'objet
   Collisions résiduelles ──►  gaz résiduel dans le vide
   Fluctuations des champs──►  déplacent les niveaux d'énergie
   Rayonnement cosmique   ──►  perturbations rares mais réelles

Solutions :
   • Ultra-vide (10⁻¹¹ mbar)
   • Isolation vibratoire (tables optiques)
   • Blindage magnétique (µ-métal)
   • Cryogénie (dilution à ~10 mK pour les qubits SC)
```

---

## Voir aussi

- [[Quantum/superposition]] — l'état que l'on cherche à préserver
- [[Quantum/intrication]] — corrélation entre objets contrôlés individuellement
- [[Quantum/quantification]] — les niveaux discrets que l'on manipule
