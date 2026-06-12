# La Cryptographie Quantique

La **cryptographie quantique** regroupe deux révolutions opposées : les ordinateurs quantiques **cassent** la cryptographie classique, tandis que la physique quantique permet de construire des communications **inconditionnellement sûres**.

---

## 1️⃣ La menace : Shor casse RSA

### Comment fonctionne RSA (très simplifié)

```
Clé publique : N = p × q   (produit de deux grands nombres premiers)
Chiffrement  : c = mᵉ mod N
Déchiffrement: m = cᵈ mod N  (nécessite connaître p et q)

Sécurité classique :
   Factoriser N=2048 bits → ~10⁵⁰⁰ opérations → impossible
   (l'âge de l'univers en secondes ≈ 10¹⁷)
```

### L'algorithme de Shor (1994)

```
Ordinateur classique    Ordinateur quantique (Shor)
────────────────────    ───────────────────────────

Factoriser N bits :     Factoriser N bits :
O(e^(N^(1/3)))          O(N³)
exponentiel             POLYNOMIAL

RSA-2048 classique :    RSA-2048 quantique :
~10⁵⁰⁰ opérations      ~10⁹ opérations
→ impossible            → faisable (avec ~4000 qubits logiques)
```

### Chronologie de la menace

```
Aujourd'hui (2024)
   Qubits physiques : ~1000-2000 (IBM, Google)
   Qubits logiques  : ~1-10
   → RSA encore sûr

~2030
   Objectif industrie : 10 000 qubits logiques
   → RSA-2048 potentiellement vulnérable

Menace HNDL (Harvest Now, Decrypt Later)
   → Des acteurs stockent des données chiffrées aujourd'hui
     pour les déchiffrer quand un QC suffisant existera
   → Les communications classifiées de 2024 peuvent être
     compromises dans 10 ans
```

---

## 2️⃣ La réponse classique : Post-Quantum Cryptography (PQC)

Le **NIST** a standardisé en 2024 des algorithmes résistants aux ordinateurs quantiques, basés sur des problèmes mathématiques que Shor ne résout pas.

```
Algorithme        Base mathématique           Standardisé
────────────────────────────────────────────────────────────
CRYSTALS-Kyber    Réseaux euclidiens (LWE)    FIPS 203 (chiffrement)
CRYSTALS-Dilithium Réseaux euclidiens         FIPS 204 (signature)
FALCON            Réseaux NTRU               FIPS 206 (signature)
SPHINCS+          Fonctions de hachage        FIPS 205 (signature)
```

Ces algorithmes sont **logiciels** — déployables aujourd'hui sans matériel spécial.

---

## 3️⃣ La solution quantique : QKD (Quantum Key Distribution)

La **distribution quantique de clés** utilise les lois de la physique pour garantir qu'une clé est secrète — non par difficulté calculatoire, mais par **impossibilité physique** d'espionner sans laisser de trace.

### Protocole BB84 (Bennett & Brassard, 1984)

Alice encode des bits dans la **polarisation de photons** selon deux bases au choix.

```
Base rectiligne (+) :    →  = 0       ↑  = 1
Base diagonale   (×) :   ↗  = 0       ↘  = 1
```

**Étape 1 — Envoi des photons**

```
Bit    Base choisie    Photon envoyé
─────────────────────────────────────
  0        +               →
  1        +               ↑
  0        ×               ↗
  1        ×               ↘
```

**Étape 2 — Mesure par Bob**

Bob choisit sa base de mesure aléatoirement.

```
Photon reçu   Base Bob   Résultat   Correct ?
──────────────────────────────────────────────
→             +          0          ✓  (même base)
→             ×          0 ou 1     ?  (base différente → aléatoire)
↑             +          1          ✓
↗             ×          0          ✓
```

**Étape 3 — Réconciliation publique**

```
Alice annonce ses bases (pas ses bits) :  + × + × + + × …
Bob annonce ses bases               :  × × + + + × × …
                                         ─ ✓ ✓ ─ ✓ ─ ✓
→ On garde les bits où les bases coïncident → CLÉ SECRÈTE
```

**Étape 4 — Détection d'espion**

```
Si Eve mesure un photon :
   → Elle doit deviner la base
   → 50% du temps : mauvaise base → photon perturbé
   → Alice et Bob voient ~25% d'erreurs sur leurs bits de test

Sans espion  : QBER ~ 1-3%   (Quantum Bit Error Rate)
Avec espion  : QBER ~ 25%    → ALERTE, clé abandonnée
```

---

## 4️⃣ Protocole E91 (Ekert, 1991)

Basé sur l'**intrication** plutôt que sur l'envoi de photons préparés.

```
       Source de paires intriquées
              │         │
         photon A    photon B
              │         │
           Alice        Bob
              │         │
         mesure en   mesure en
         base aléat. base aléat.
              │         │
              └────┬────┘
               comparaison
               (canal classique)
               + test Bell

→ Violation des inégalités de Bell = pas d'espion
```

---

## 5️⃣ Déploiements réels

### Fibre optique

```
Distance        Méthode                 Déploiement réel
──────────────────────────────────────────────────────────
< 100 km        QKD direct par fibre    Réseau bancaire Tokyo (2010)
                                        Réseau gouvernemental Vienne
100-400 km      Répéteurs classiques    Shanghai-Pékin 2000 km (2017)
                (trusted nodes)         32 nœuds relais sécurisés
> 400 km        Satellite               Micius (Chine, 2017)
                                        1200 km, Vienne ↔ Pékin
```

### Satellite Micius (2017)

```
           Satellite Micius (500 km)
                /        \
               /          \
   Station A              Station B
   (Nashan)               (Délengha)
   1200 km de distance

   → QKD à 1200 km
   → Téléportation quantique sol-satellite
   → Test des inégalités de Bell à grande échelle
```

---

## 6️⃣ Limites actuelles du QKD

```
Problème             Cause                    Solution en cours
──────────────────────────────────────────────────────────────────
Distance limitée     Pertes en fibre          Répéteurs quantiques
                     (≈0,2 dB/km)             (non disponibles)
Débit faible         ~10 kb/s à 100 km        Multiplexage, sources
                                              meilleures
Nœuds de confiance   Points de vulnérabilité  Répéteurs quantiques
                     dans les relais
Attaques côté mat.   Failles du détecteur     QKD indépendant du
                     (pas du protocole)       dispositif (MDI-QKD)
```

---

## 7️⃣ Comparaison des approches

```
┌─────────────────┬──────────────────┬──────────────────┐
│                 │   PQC (logiciel) │   QKD (quantique) │
├─────────────────┼──────────────────┼──────────────────┤
│ Sécurité        │ Calculatoire     │ Physique (incondit│
│                 │ (résiste à Shor) │  ionnelle)        │
│ Déploiement     │ Logiciel, immédiat│ Matériel spécial  │
│ Distance        │ Illimitée        │ ~400 km (fibre)   │
│ Débit           │ Gbps             │ ~kbps             │
│ Coût            │ Faible           │ Très élevé        │
│ Maturité        │ Standardisé 2024 │ Déployé en labo   │
└─────────────────┴──────────────────┴──────────────────┘
```

> En pratique : **PQC pour la majorité des usages**, QKD pour les communications gouvernementales et militaires critiques.

---

## 8️⃣ Feuille de route de migration

```
2024  → Standards NIST PQC publiés (FIPS 203/204/205/206)
2025  → Obligation de migrer pour systèmes US gouvernementaux
2026  → Migration des infrastructures critiques
2030  → Fin de vie RSA/ECC pour les données longue durée
2030+ → QKD sur réseau satellite mondial (projet EuroQCI)
```

---

## Voir aussi

- [[Quantum/intrication]] — base du protocole E91
- [[Quantum/dualite-onde-particule]] — pourquoi mesurer détruit l'espionnage
- [[Quantum/tech-ordinateurs]] — l'algorithme de Shor en détail
- [[Quantum/tech-communications]] — le réseau quantique global
