# L'Intrication Quantique

L'**intrication quantique** est un phénomène par lequel deux particules deviennent **corrélées de façon indissociable** : mesurer l'une révèle instantanément l'état de l'autre, quelle que soit la distance qui les sépare.

Einstein l'appelait *"spukhafte Fernwirkung"* — **l'action fantôme à distance** — convaincu que c'était une erreur de la théorie. Les expériences lui ont donné tort.

---

## 1️⃣ Comment naît l'intrication

Deux particules s'intriquent quand elles **interagissent** de sorte que leur état global ne peut plus s'écrire comme deux états indépendants.

```
                  Interaction
   Particule A ───────────────── Particule B
       │                               │
       └───────────────────────────────┘
              État intriqué |ψ⟩AB

        ≠  état_A  ⊗  état_B   (non séparable)
```

Exemple : deux photons émis par un même atome lors d'une désexcitation — leurs polarisations sont intriquées dès la création.

---

## 2️⃣ L'état de Bell — le cas le plus simple

L'état intriqué le plus courant pour deux qubits (spin ↑ ou ↓) :

```
        1
|ψ⟩ = ─── ( |↑↓⟩  +  |↓↑⟩ )
       √2
```

À lire : le système est en superposition de deux scénarios :
- A est ↑ et B est ↓
- A est ↓ et B est ↑

**Avant toute mesure**, ni A ni B n'a de spin défini. Mais leurs spins sont **garantis opposés**.

---

## 3️⃣ Ce qui se passe à la mesure

```
   Alice                                     Bob
   (Paris)                                (Tokyo)

   Mesure A                              Mesure B
      │                                     │
      ▼                                     │
   Résultat : ↑                             │
      │                                     │
      │   ──────── corrélation ────────►    ▼
      │                              Résultat : ↓
      │                              (forcément)
      │
      └── La superposition s'est effondrée
          pour les DEUX particules simultanément
```

> Peu importe la distance — un mètre ou un milliard de kilomètres — la corrélation est **instantanée**.

---

## 4️⃣ Pourquoi ce n'est pas de la télépathie

On pourrait croire qu'Alice "envoie" l'information à Bob. Ce n'est pas le cas.

```
Alice mesure ↑          Bob mesure ↓
─────────────────────────────────────────────────────────
Alice voit : ↑           Bob voit : ↓
             │                      │
             └── mais le résultat   └── est ALÉATOIRE
                 d'Alice est aussi       jusqu'à ce qu'il
                 aléatoire (50/50)       compare avec Alice

→ Bob ne peut PAS deviner que Alice a mesuré ↑
  sans recevoir un message classique de sa part
```

L'intrication **ne permet pas de transmettre de l'information** plus vite que la lumière. Les résultats individuels sont aléatoires ; la corrélation n'apparaît que **après comparaison** par un canal classique.

---

## 5️⃣ Intrication vs. corrélation classique

La distinction est subtile mais fondamentale.

```
Corrélation classique          Intrication quantique
─────────────────────          ────────────────────────

Ex : deux gants d'une paire    Ex : deux électrons intriqués
séparés sans les regarder.     en superposition de ↑↓ + ↓↑.

→ Si j'ouvre ma boîte          → Avant mesure, AUCUN électron
  et je vois "gauche",           n'a de spin défini.
  l'autre est "droite"           La mesure le crée.

→ L'information existait       → L'information n'existait pas
  déjà, cachée                   avant la mesure

Peut s'expliquer par des       NE PEUT PAS s'expliquer par des
"variables cachées"            variables cachées (théorème de Bell)
```

---

## 6️⃣ Le théorème de Bell (1964)

John Bell démontre mathématiquement qu'**aucune théorie à variables cachées locales** ne peut reproduire toutes les prédictions de la mécanique quantique.

Il définit une inégalité que toute corrélation classique doit respecter :

```
Inégalité de Bell :   |E(a,b) - E(a,c)| ≤ 1 + E(b,c)

Mécanique quantique : VIOLE cette inégalité (jusqu'à 2√2 ≈ 2,83)
```

Les expériences d'Aspect (1982), puis de nombreuses autres, ont confirmé la **violation des inégalités de Bell** — la nature est bien non-locale.

```
Résultat expérimental :

  Inégalité classique      Valeur QM mesurée
  ─────────────────────    ─────────────────
       ≤ 2                     ~2,7  ✗ violation

→ La corrélation quantique est plus forte que
  tout ce que la physique classique permet.
```

---

## 7️⃣ Applications

| Domaine | Comment l'intrication est utilisée |
| --- | --- |
| **Cryptographie quantique (QKD)** | Toute espionnage détruit l'intrication → sécurité garantie par la physique |
| **Téléportation quantique** | Transférer un état quantique (pas de la matière) via l'intrication + canal classique |
| **Ordinateur quantique** | Les qubits intriqués permettent des calculs massivement parallèles |
| **Métrologie quantique** | Mesures ultra-précises dépassant la limite classique |

---

## 8️⃣ La téléportation quantique (bonus)

```
Alice veut envoyer l'état |φ⟩ à Bob.
Ils partagent au préalable une paire intriquée.

    Alice                           Bob
      │                              │
   |φ⟩ inconnu                  paire intriquée
      │                              │
      ├── mesure conjointe           │
      │   |φ⟩ + sa moitié           │
      │   de la paire               │
      │                             │
      │── résultat classique (2 bits)──►
      │                             │
      │                        applique
      │                        correction
      │                             │
      │                          reçoit |φ⟩ ✓

→ L'état est téléporté, pas la particule.
→ Nécessite toujours un canal classique (pas supraluminique).
```

---

## 9️⃣ Une expérience réelle : QKD par fibre optique (BB84 / Ekert91)

### Le matériel

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│   Source SPDC          Fibre optique           Détecteurs        │
│                                                                  │
│  ┌──────────┐    photon A         photon B   ┌──────────────┐   │
│  │ Laser    │──► ──────────────────────────► │ APD Alice    │   │
│  │ 405 nm   │         cristal BBO            └──────────────┘   │
│  │ (UV)     │◄── ──────────────────────────► ┌──────────────┐   │
│  └──────────┘    photon A'        photon B'  │ APD Bob      │   │
│                                              └──────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

### Étape 1 — Créer les paires intriquées (SPDC)

La méthode la plus courante est la **Conversion Paramétrique Spontanée Descendante** (SPDC — *Spontaneous Parametric Down-Conversion*).

```
   Laser UV (1 photon, 405 nm)
           │
           ▼
   ┌───────────────┐
   │  Cristal BBO  │  (Bêta-Borate de Baryum, non-linéaire)
   │  (quelques mm)│
   └───────┬───────┘
           │
           ▼ avec une très faible probabilité (~10⁻¹⁰ par photon)

   1 photon UV  ──►  2 photons infrarouges intriqués (810 nm)

         Conservation :
         • énergie :   f_UV = f_A + f_B
         • impulsion : k_UV = k_A + k_B
         • les polarisations sont intriquées : |HV⟩ + |VH⟩
```

Les deux photons sortent dans des **cônes opposés** — on les sépare physiquement avec des miroirs et on les envoie chacun dans une fibre optique différente vers Alice et Bob.

### Étape 2 — Transport par fibre optique

```
        Cristal
        (source)
           │
     ──────┴──────
     │            │
  fibre A       fibre B
  (vers Alice)  (vers Bob)
     │            │
     │  ~10 km    │  ~10 km  (record : >1000 km en satellite)
     ▼            ▼
  Alice          Bob
```

- Les fibres optiques standard atténuent les photons (~0,2 dB/km à 1550 nm).
- Pour de longues distances, on utilise des **satellites** (expérience Micius, Chine, 2017 : 1200 km).
- Chaque photon conserve son état quantique tant qu'il n'interagit pas avec l'environnement (**décohérence**).

### Étape 3 — Mesure chez Alice et Bob

Chaque côté dispose d'un **polariseur rotatif** et d'un **détecteur de photon unique** (APD — Avalanche PhotoDiode).

```
Alice                                Bob
─────                                ───

Reçoit photon A                      Reçoit photon B
       │                                    │
  Choisit un angle                     Choisit un angle
  de mesure aléatoire                  de mesure aléatoire
  (ex. 0°, 45°, 90°)                   (ex. 0°, 45°, 90°)
       │                                    │
  Mesure : H ou V                      Mesure : H ou V
       │                                    │
  Note : (angle, résultat)             Note : (angle, résultat)
  dans un fichier horodaté             dans un fichier horodaté
```

Chaque mesure dure ~1 nanoseconde. Un laser produit ~10⁸ paires/seconde.

### Étape 4 — Réconciliation classique (canal public)

**Aucune information utile ne transite pendant les mesures quantiques.** C'est après, via un canal classique (internet, téléphone), qu'Alice et Bob comparent leurs **angles de mesure** (pas leurs résultats).

```
Alice envoie à Bob (canal classique) :
   "Mesure 1 : angle 0°
    Mesure 2 : angle 45°
    Mesure 3 : angle 0°
    ..."

Bob répond :
   "Mesure 1 : angle 45°  ← angles différents → on jette
    Mesure 2 : angle 45°  ← angles identiques  → on garde
    Mesure 3 : angle 0°   ← angles identiques  → on garde
    ..."
```

Les mesures avec **angles identiques** sont corrélées (résultats opposés ou identiques selon le protocole). Elles forment la **clé secrète**.

```
Résultats conservés (angles identiques) :

   Alice :  H  V  H  H  V  H  V  V  ...
   Bob   :  V  H  V  V  H  V  H  H  ...  (opposés)

   Clé   :  0  1  0  0  1  0  1  1  ...  (encodage binaire)
```

### Étape 5 — Détection d'espionnage

Si un espion (Eve) intercepte les photons pour les mesurer, il **détruit la superposition** et réinjecte des photons — mais avec des erreurs aléatoires.

```
Sans espion :   taux d'erreur ~1-3%  (bruit normal de la fibre)
Avec espion :   taux d'erreur ~25%   (perturbation quantique)
```

Alice et Bob comparent un sous-ensemble de leur clé sur le canal public. Si le taux d'erreur dépasse le seuil → présence d'un espion détectée → clé abandonnée.

### Résumé du flux complet

```
   1. Laser UV        →  cristal BBO  →  paire intriquée
   2. Fibre optique   →  séparation physique A / B
   3. Alice mesure A  (angle aléatoire, résultat H/V)
   4. Bob mesure B    (angle aléatoire, résultat H/V)
   5. Canal classique →  comparaison des angles
   6. Angles identiques → bits de clé retenus
   7. Vérification du taux d'erreur → détection d'espion
   8. Clé secrète partagée, jamais transmise explicitement
```

> La clé n'a **jamais voyagé** sur aucun fil. Elle est **née** de la corrélation entre deux mesures locales.

---

## Voir aussi

- [[Quantum/superposition]] — un système dans plusieurs états simultanés
- [[Quantum/dualite-onde-particule]] — comportement ondulatoire ou particulaire selon l'observation
- [[Quantum/quantification]] — les valeurs discrètes de l'énergie
