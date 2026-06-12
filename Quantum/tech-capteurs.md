# Les Capteurs Quantiques

Les **capteurs quantiques** exploitent la sensibilité extrême des états quantiques aux perturbations extérieures — ce qui est un défaut pour les ordinateurs quantiques devient ici une qualité. Ils atteignent des précisions impossibles avec la physique classique.

---

## 1️⃣ Principe général

```
Perturbation externe          État quantique          Signal mesuré
(champ, force, temps…)  ──►   (superposition)   ──►  (phase, fréquence)

  ΔB, Δg, Δt, Δφ              accumule une             converti en
                               phase précise            valeur physique

Précision limitée par :   Δx · Δp ≥ ℏ/2   (Heisenberg)
Mais on peut tricher avec l'intrication → dépasser la limite standard quantique
```

---

## 2️⃣ Les horloges atomiques

La mesure du temps la plus précise jamais réalisée.

### Principe

Un atome possède une **transition hyperfine** — un saut entre deux niveaux d'énergie à une fréquence parfaitement constante, indépendante de l'environnement.

```
Atome de Césium-133 :

   Niveau F=4  ──────────────
                     ↕  ΔE = h × 9 192 631 770 Hz
   Niveau F=3  ──────────────

   → 1 seconde = exactement 9 192 631 770 oscillations
     (définition SI depuis 1967)
```

### Architecture d'une horloge atomique

```
   Oscillateur         Atomes de           Détecteur
   micro-ondes  ──►    Cs en jet    ──►    de fluorescence
   (9,19 GHz)          ou fontaine           │
        ▲                                    │
        └────── rétroaction ─────────────────┘
                (verrouillage de fréquence)
```

### Fontaine atomique (SYRTE, Paris)

```
   1. Laser refroidit les atomes (~µK)
   2. Lancement vers le haut (~1 m de hauteur)
   3. Interaction avec micro-ondes (aller et retour)
   4. Mesure en chute libre (gravité = horloge naturelle)

   Précision : 1 seconde perdue en 300 millions d'années
```

### Horloge optique (état de l'art 2024)

Utilise des transitions optiques (lumière visible) à ~10¹⁵ Hz au lieu de micro-ondes (~10¹⁰ Hz).

```
   Précision horloge Cs    : 10⁻¹⁶
   Précision horloge Sr opt: 10⁻¹⁹
   → 1 seconde perdue en 30 milliards d'années
     (plus vieux que l'univers ×2)
```

---

## 3️⃣ Les magnétomètres quantiques (SQUID)

### SQUID — Superconducting QUantum Interference Device

```
                    Jonction Josephson 1
                          ┌──┐
   Boucle            ─────┘  └─────
   supra-              ↑ courant ↑
   conductrice       ─────┐  ┌─────
                          └──┘
                    Jonction Josephson 2

   Flux magnétique Φ traversant la boucle
   → modifie la phase quantique
   → modifie le courant mesurable
   → sensibilité : 10⁻¹⁵ Tesla  (femtotesla)
```

### Applications

```
Champ magnétique    Amplitude     Détecteur requis
──────────────────────────────────────────────────
Champ terrestre     50 µT         Boussole
IRM médical         1-3 T         Bobine classique
Cœur humain         10 pT         SQUID
Cerveau humain      100 fT        SQUID haute perf.
Neurone seul        1 fT          SQUID de pointe
```

- **MEG** (magnétoencéphalographie) : cartographie l'activité cérébrale à la milliseconde
- **Détection de sous-marins** : anomalie magnétique dans l'eau
- **Contrôle non-destructif** : fissures dans les matériaux

---

## 4️⃣ Les gravimètres et accéléromètres atomiques

### Interférométrie atomique

Un atome froid est mis en superposition de deux chemins spatiaux par des impulsions laser. La gravité affecte différemment chaque chemin.

```
   Impulsion laser (π/2)   Impulsion (π)    Impulsion (π/2)   Mesure
         │                      │                 │              │
   |g⟩──┼──────────────────────┼─────────────────┼──────────────┼─►
         │  chemin haut         │                 │
         ├──────────────────────┤                 │
         │  chemin bas          │                 │
         └──────────────────────┘

   Δφ = k·g·T²   (déphasage proportionnel à g et T²)
   k = vecteur d'onde laser, T = temps entre impulsions
```

### Précision

```
Gravimètre classique (ressort)  :  Δg/g ~ 10⁻⁸
Gravimètre atomique             :  Δg/g ~ 10⁻¹¹

→ Détecte une marche de 1 cm
  sous 1 km de roche
```

### Applications concrètes

```
Navigation inertielle
   → Sous-marin ou avion sans GPS
   → Dérive : <1 cm/h (vs GPS : dépendance réseau)

Géophysique
   → Cartographie des ressources souterraines (pétrole, eau)
   → Détection de cavités (karsts, tunnels)
   → Suivi des glaciers (variation de masse)

Métrologie fondamentale
   → Mesure de G (constante gravitationnelle)
   → Test de la relativité générale
   → Redéfinition du kg via la constante de Planck
```

---

## 5️⃣ Les magnétomètres NV (centres azote-lacune)

### Le centre NV dans le diamant

Un **défaut atomique** dans le diamant (un atome d'azote + une lacune voisine) se comporte comme un qubit stable à température ambiante.

```
   Réseau de diamant :

   C─C─C─C─C
   │ │ │ │ │
   C─C─N─□─C   ← N = azote, □ = lacune (vacancy)
   │ │ │ │ │
   C─C─C─C─C

   Le spin de l'électron autour du défaut NV
   est sensible aux champs magnétiques locaux.
```

### Avantage clé : fonctionne à température ambiante

```
Comparaison :

   SQUID        → 4 K, ultra-vide, fragile
   Centre NV    → 300 K, air ambiant, robuste

→ Capteur miniaturisable, implantable, portable
```

### Applications émergentes

```
Biologie   → Mesure du champ magnétique d'une seule cellule
             Suivi du transport d'électrons dans les enzymes
Médecine   → Imagerie magnétique à l'échelle moléculaire
Industrie  → Contrôle de matériaux, détection de défauts
Géologie   → Magnétomètre portable de terrain
```

---

## 6️⃣ Les gyroscopes quantiques

Exploitent l'**effet Sagnac quantique** : une rotation modifie la phase d'une onde atomique en interféromètre.

```
   Boucle atomique :

        ────►────
       /          \
   ──►             ──►   Atomes circulent en sens opposés
       \          /
        ────◄────

   Rotation Ω de la boucle
   → différence de phase Δφ = 4πΩA / λv
   (A = aire, λ = longueur d'onde de De Broglie)

   Sensibilité : 10⁻¹⁰ rad/s
   (vs gyroscope laser : 10⁻⁸ rad/s)
```

---

## 7️⃣ Tableau récapitulatif

| Capteur | Grandeur mesurée | Principe | Précision | Application phare |
| --- | --- | --- | --- | --- |
| Horloge atomique Cs | Temps / fréquence | Transition hyperfine | 10⁻¹⁶ | GPS, synchronisation réseau |
| Horloge optique Sr | Temps | Transition optique | 10⁻¹⁹ | Relativité, redéfinition SI |
| SQUID | Champ magnétique | Interférence Josephson | 1 fT | MEG, détection sous-marine |
| Gravimètre atomique | Gravité | Interférométrie atomique | 10⁻¹¹ g | Navigation, géophysique |
| Centre NV | Champ magnétique | Spin d'un défaut | nT à T ambiante | Biologie, médecine |
| Gyroscope atomique | Rotation | Effet Sagnac | 10⁻¹⁰ rad/s | Navigation inertielle |

---

## Voir aussi

- [[Quantum/controle-individuel]] — les techniques qui rendent ces capteurs possibles
- [[Quantum/quantification]] — les niveaux d'énergie discrets exploités
- [[Quantum/tech-communications]] — les réseaux quantiques qui s'appuient sur ces horloges
