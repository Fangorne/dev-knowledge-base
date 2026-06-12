# Les Communications Quantiques

Les **communications quantiques** utilisent des états quantiques (photons intriqués, qubits) pour transmettre de l'information avec des garanties de sécurité et des capacités impossibles classiquement — jusqu'à la téléportation d'états quantiques à longue distance.

---

## 1️⃣ Pourquoi un réseau quantique ?

```
Réseau classique           Réseau quantique
────────────────           ────────────────

Copie l'information        NE PEUT PAS copier (théorème de no-cloning)
→ espionnage invisible     → toute interception laisse une trace

Chiffrement = calcul       Chiffrement = lois de la physique
difficile                  → sécurité inconditionnelle

Bits : 0 ou 1              Qubits : superposition, intrication
                           → nouvelles capacités (téléportation...)
```

---

## 2️⃣ Le théorème de no-cloning

Fondement de toute communication quantique sécurisée.

```
Clonage classique (possible) :

   |ψ⟩  ──►  copier  ──►  |ψ⟩  +  |ψ⟩   ✓

Clonage quantique (impossible) :

   |ψ⟩  ──►  copier  ──►  ???            ✗

Preuve : une opération unitaire U telle que
   U|ψ⟩|0⟩ = |ψ⟩|ψ⟩ pour tout |ψ⟩ est impossible
   (violerait la linéarité de la mécanique quantique)
```

→ Un espion ne peut pas copier un photon quantique et renvoyer l'original intact.

---

## 3️⃣ Architecture d'un réseau quantique

Un réseau quantique est organisé en **couches de distance** selon les technologies disponibles.

```
┌─────────────────────────────────────────────────────────────┐
│  Niveau 4 — Réseau mondial (satellites)                     │
│  Distance : >1000 km   Technologie : satellite QKD          │
├─────────────────────────────────────────────────────────────┤
│  Niveau 3 — Réseau métropolitain (répéteurs quantiques)     │
│  Distance : 100-1000 km  Techno : répéteurs + mémoires QM   │
├─────────────────────────────────────────────────────────────┤
│  Niveau 2 — Lien point à point (fibre)                      │
│  Distance : 10-100 km    Techno : QKD sur fibre             │
├─────────────────────────────────────────────────────────────┤
│  Niveau 1 — Lien local (campus, datacenter)                 │
│  Distance : < 10 km      Techno : fibre, espace libre       │
└─────────────────────────────────────────────────────────────┘
```

---

## 4️⃣ La téléportation quantique

Transférer l'état quantique complet d'un qubit à distance — sans transporter la particule.

### Protocole complet

```
Prérequis : Alice et Bob partagent une paire intriquée (e-bit)

   Alice                              Bob
   ─────                              ───
   
   |φ⟩  ← qubit à téléporter       paire intriquée : |Φ⁺⟩AB
   |A⟩  ← sa moitié de la paire    |B⟩ ← moitié de Bob

ÉTAPE 1 — Alice mesure ses deux qubits ensemble
   Mesure de Bell sur (|φ⟩, |A⟩)
   → 4 résultats possibles : Φ⁺, Φ⁻, Ψ⁺, Ψ⁻
   → |φ⟩ est détruit (no-cloning respecté)

ÉTAPE 2 — Alice envoie 2 bits classiques à Bob
   Φ⁺ → 00      Φ⁻ → 01
   Ψ⁺ → 10      Ψ⁻ → 11
   (canal classique : email, téléphone, fibre normale)

ÉTAPE 3 — Bob applique une correction
   00 → rien      01 → porte Z
   10 → porte X   11 → porte X puis Z
   → Bob obtient exactement |φ⟩  ✓

RÉSULTAT : l'état |φ⟩ est chez Bob
           il n'est plus chez Alice
           il n'a jamais traversé l'espace en tant que tel
```

### Ce que c'est / ce que ce n'est pas

```
✓ L'état quantique complet est transféré
✓ Fonctionne à n'importe quelle distance
✓ Aucune information sur |φ⟩ ne transite dans l'espace

✗ Pas de matière téléportée
✗ Pas plus rapide que la lumière
  (les 2 bits classiques limitent la vitesse)
✗ Ne copie pas : le qubit source est détruit
```

---

## 5️⃣ Les répéteurs quantiques

En fibre classique, on amplifie le signal. En quantique, **on ne peut pas amplifier** (no-cloning). On utilise des **répéteurs quantiques**.

```
Alice ──── 100 km ──── Répéteur ──── 100 km ──── Bob

Répéteur quantique :
   1. Reçoit les qubits
   2. Les stocke dans une mémoire quantique
   3. Effectue une mesure de Bell (connexion d'intrication)
   4. Transmet le résultat classiquement
   5. L'intrication est "étendue" au segment suivant

   Protocole : DLCZ (Duan, Lukin, Cirac, Zoller - 2001)
```

### Mémoires quantiques

```
Technologie          Matériau              Durée stockage
──────────────────────────────────────────────────────────
Atomes froids        Rb, Cs               ~ms - s
Cristaux dopés       Pr:Y₂SiO₅, Er:fiber  µs - ms
Centres NV           Diamant              ~ms (T ambiante)
Ions piégés          Ca⁺, Ba⁺             >10 min
```

---

## 6️⃣ L'Internet Quantique — couches fonctionnelles

```
Niveau 6  ─ Applications distribuées quantiques
            (calcul quantique en réseau, capteurs distribués)

Niveau 5  ─ Génération d'intrication longue distance
            (répéteurs + connexion de segments)

Niveau 4  ─ Distribution de clés quantiques (QKD)
            (sécurité de la couche transport)

Niveau 3  ─ Correction d'erreurs quantiques sur réseau
            (stabilité des états transmis)

Niveau 2  ─ Lien quantique point à point fiable
            (fibre ou satellite, photons uniques)

Niveau 1  ─ Transport de photons
            (fibre télécom 1550 nm, espace libre)
```

---

## 7️⃣ Déploiements réels (2024)

### Réseau de Toshiba (Tokyo, 2010)

```
   Banque A ──── QKD ──── Datacenter ──── QKD ──── Banque B
                  │                         │
             ~50 km fibre              ~50 km fibre
   Transferts interbancaires chiffrés quantiquement
```

### Réseau chinois Shanghai–Pékin (2017)

```
Shanghai ──►──►──►──►──►──►──► Pékin
           2000 km, 32 nœuds relais (trusted nodes)
           Débit : ~Mbps de clés quantiques/jour
           Usage : communications gouvernementales
```

### Satellite Micius (Chine, 2016–présent)

```
                    ┌──────────────┐
                    │    Micius    │  orbite 500 km
                    │  (satellite) │
                    └──────┬───────┘
                    QKD   │  QKD
              ┌───────────┘└───────────┐
         Station               Station
         Nashan (CN)           Graz (AT)
         
   → Premier lien QKD intercontinental (7600 km)
   → Vidéoconférence chiffrée quantiquement
     Académie des Sciences CN ↔ Académie autrichienne
```

### EuroQCI (Europe, 2023–2027)

```
Infrastructure Quantique Européenne :
   → Réseau fibre dans chaque État membre
   → Constellation de satellites (EuroQSAT)
   → Budget : >1 milliard €
   → Objectif : communications gouvernementales UE sécurisées
```

---

## 8️⃣ Capteurs distribués quantiquement

Un réseau d'horloges atomiques intriquées est plus précis que des horloges indépendantes.

```
Réseau classique d'horloges :
   Précision combinée ~ 1/√N   (N = nombre d'horloges)

Réseau quantique intriqué :
   Précision combinée ~ 1/N    (avantage de Heisenberg)

→ GPS quantique : précision ~mm au lieu de ~cm
→ Télescope à base interférométrique quantique :
   résolution = diamètre de la Terre
```

---

## 9️⃣ Feuille de route

```
2020s   Liens point-à-point QKD déployés (fibre + satellite)
        Téléportation quantique en laboratoire (>100 km)

2030s   Répéteurs quantiques de 1ère génération
        Réseau métropolitain quantique (quelques villes)
        Internet quantique scientifique

2040s   Répéteurs quantiques matures
        Internet quantique national
        Calcul quantique distribué

2050+   Internet quantique mondial
        Capteurs distribués globaux
        Réseau d'ordinateurs quantiques interconnectés
```

---

## Voir aussi

- [[Quantum/intrication]] — le canal physique des communications quantiques
- [[Quantum/tech-cryptographie]] — QKD et sécurité inconditionnelle
- [[Quantum/controle-individuel]] — les photons et mémoires quantiques au cœur du réseau
- [[Quantum/tech-capteurs]] — les horloges atomiques pour la synchronisation
