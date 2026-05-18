# Claude et Git

Guide complet des interactions entre Claude Code et Git, ainsi que les bonnes pratiques pour commits, PRs, branches et workflows.

---

## 1️⃣ Interactions Claude ↔ Git

### Commandes Git Natives

Claude Code peut exécuter toutes les commandes Git standard via le terminal:

| Commande | Usage | Notes |
| --- | --- | --- |
| `git status` | Voir l'état du repo | Vérifier fichiers modifiés/staged |
| `git add <fichier>` | Stagier les changements | Préférer les fichiers spécifiques à `.` |
| `git commit -m "message"` | Créer un commit | Suivre les conventions (voir [[#3️⃣-conventions-commits]]) |
| `git log` | Voir l'historique | `git log --oneline` pour un aperçu rapide |
| `git diff` | Voir les changements | `git diff --staged` pour les fichiers stagés |
| `git branch` | Gérer les branches | Brancher avant chaque nouvelle tâche |
| `git checkout -b <branche>` | Créer et basculer | Utiliser des noms explicites (feature/*, bugfix/*) |
| `git rebase -i HEAD~N` | Rebase interactif | Voir [[../Git/Rebase]] pour des exemples |
| `git push origin <branche>` | Pousser vers distant | Avec `-u` pour la première fois |
| `git pull --rebase` | Récupérer et rebaser | Préférer au merge pour éviter les conflits |

### Skills et Agents Disponibles

| Outil | Fonction | Invocation |
| --- | --- | --- |
| **`/review`** | Revue de Pull Request | `/review` sur une branche avec changements |
| **`/security-review`** | Audit de sécurité | `/security-review` pour détecter les vulnérabilités |
| **`/ultrareview`** | Revue multi-agents cloud | `/ultrareview <PR#>` ou `/ultrareview` sur branche |
| **Bash Tool** | Exécution git directe | Bash commandes standard git |
| **GitHub CLI (`gh`)** | Interactions GitHub | `gh pr create`, `gh issue list`, `gh api` |

### MCP Integrations (optionnel)

Si configuré dans `settings.json`:

| MCP | Fonction |
| --- | --- |
| **GitHub MCP** | Accès API GitHub avancé (issues, PRs, reviews programmatiquement) |
| **Git MCP** | Opérations git sécurisées (optionnel selon config) |

---

## 2️⃣ Bonnes Pratiques par Commande

### Avant de Commencer

```bash
# Vérifier la branche actuelle et l'état
git status
git log --oneline -5  # Voir les 5 derniers commits

# Créer une branche de feature
git checkout -b feature/nom-descriptif
```

### Pendant le Développement

| Pratique | ✅ À faire | ❌ À éviter |
| --- | --- | --- |
| **Staging** | `git add src/module.js` (fichiers spécifiques) | `git add .` ou `git add -A` (ajoute tout) |
| **Commits fréquents** | Petit commits atomiques (une feature = 1-3 commits) | Gros commits avec plusieurs changements |
| **Messages clairs** | `git commit -m "fix: handle null values in parser"` | `git commit -m "stuff"` ou `git commit -m "fix bug"` |
| **Vérification avant commit** | `git diff --staged` pour revoir | Commiter sans vérifier |
| **Branche dédiée** | Une branche = une feature/bugfix | Modifier main directement |
| **Pas de secrets** | Utiliser `.env` et `.gitignore` | Commiter `.env` ou clés API |

### Créer un Bon Commit

**Avant le commit:**
```bash
# Vérifier les changements
git diff --staged

# Revoir ligne par ligne (optional)
git diff -w  # Ignorer les whitespaces
```

**Message de commit structuré:**

```text
type(scope): description courte

Description détaillée (optionnel)
- Pourquoi ce changement
- Quels impacts
- Liens vers issues si applicable

Closes #123
Co-Authored-By: Collaborateur <email>
```

**Types courants:**

- `feat:` nouvelle feature
- `fix:` correction de bug
- `docs:` documentation
- `refactor:` refactorisation du code
- `test:` ajout de tests
- `chore:` maintenance, dépendances

---

## 3️⃣ Conventions Commits

### Format Standard (Conventional Commits)

```text
<type>(<scope>): <subject>

<body>

<footer>
```

### Exemples Réels

✅ **Bon commit:**

```text
feat(auth): implement JWT token refresh

- Add refresh token endpoint
- Update token expiration logic
- Add tests for token renewal

Closes #456
```

✅ **Autre exemple:**

```text
fix(api): handle timeout errors in payment gateway

Previously, timeout errors were not caught, causing
500 errors instead of 503. Now we retry with exponential
backoff up to 3 times.

Closes #789
```

❌ **Mauvais commit:**

```text
Fixed stuff and updated code
```

### Bonnes Pratiques Commits

| Règle | Raison |
| --- | --- |
| **1 commit = 1 changement logique** | Facilite les revues et les reverts |
| **Commits avant merge** | Historique clair et traçable |
| **Messages en anglais** (recommandé) | Cohérence équipe multi-lingual |
| **Référencer les issues** | Lier code à tâches (`Closes #123`) |
| **Signer les commits** | Authentification (voir [[#-signing-commits]]) |

---

## 4️⃣ Pull Requests - Guide Complet

### Avant de Créer une PR

1. **Vérifier les changements:**
   ```bash
   git log main..HEAD --oneline  # Commits sur votre branche
   git diff main..HEAD           # Changements complets
   ```

2. **Rebase avant PR** (pour historique propre):
   ```bash
   git pull --rebase origin main
   git rebase -i main            # Squash commits si nécessaire (voir [[../Git/Rebase]])
   ```

3. **Lancer une revue locale:**
   ```bash
   /review  # Claude revue les changements
   ```

4. **Pousser la branche:**
   ```bash
   git push origin feature/nom-descriptif -u
   ```

### Créer une Bonne PR

**Titre PR:**

```text
[type] courte description (50 chars max)

✅ Bon:    "feat: add dark mode toggle to settings"
❌ Mauvais: "update stuff"
```

**Description PR (template):**

```markdown
## Descripción
Brève description du changement

## Motivation
Pourquoi ce changement est nécessaire

## Changes
- Change 1
- Change 2
- Change 3

## Testing
Comment tester ces changements (steps ou commandes)

## Checklist
- [ ] Tests passent
- [ ] Code reviewed
- [ ] Documentation updated
- [ ] No breaking changes

Closes #issue-number
```

### Workflow PR

| Étape | Action | Commande |
| --- | --- | --- |
| 1. Créer PR | Pousser branche et créer PR | `git push origin branche` → GitHub UI |
| 2. Description | Remplir template détaillé | — |
| 3. Revue propre | Utiliser `/ultrareview` | `/ultrareview #PR_NUMBER` |
| 4. Corrections | Adresser les retours | `git add ...` → `git commit` → `git push` |
| 5. Approval | Attendre approbation équipe | — |
| 6. Merge | Merge avec stratégie appropriée | Voir [[#6️⃣-merging]] |

### Revues PR avec Claude

**`/review` (rapide):**

```bash
/review
```

Claude revue les changements sur la branche courante (pas de contexte GitHub)

**`/ultrareview` (complet, cloud):**

```bash
/ultrareview #123          # PR spécifique
/ultrareview              # PR branche courante
```

Multi-agents, plus approfondi, cloud-based

---

## 5️⃣ Gestion des Branches

### Stratégie de Branching

**Git Flow (recommandé pour projets stables):**

```text
main          ← Production (releases uniquement)
  ├─ release/1.0
  └─ hotfix/critical-bug
develop       ← Integration (releases préparées ici)
  ├─ feature/user-auth
  ├─ feature/payment-gateway
  └─ bugfix/login-crash
```

**GitHub Flow (simple, pour équipes rapides):**

```text
main          ← Production (stable)
  ├─ feature/dark-mode
  ├─ feature/api-v2
  └─ bugfix/crash-on-startup
```

### Nommage des Branches

| Pattern | Usage |
| --- | --- |
| `feature/user-authentication` | Nouvelle feature |
| `bugfix/payment-timeout` | Correction de bug |
| `hotfix/security-patch` | Urgent production fix |
| `docs/api-reference` | Documentation |
| `refactor/auth-module` | Refactorisation |
| `test/integration-tests` | Ajout de tests |

**À éviter:**

```text
❌ feature1, fix-stuff, test, tmp, wip
```

### Garder Branches à Jour

```bash
# Rebase local sur main
git rebase origin/main

# Si conflits
git rebase --continue  # Après résolution manuelle

# Force push (uniquement si branche perso)
git push origin branche -f
```

---

## 6️⃣ Rebasing et Historique Propre

### Rebase Interactif (avant PR)

```bash
# Rebase les 3 derniers commits
git rebase -i HEAD~3
```

Voir [[../Git/Rebase]] pour guide détaillé avec exemples.

**Cas d'usage courants:**

- Squash commits (fusionner plusieurs commits)
- Reorder commits (réorganiser l'ordre)
- Edit commits (modifier messages)
- Drop commits (supprimer commits)

### Exemple: Nettoyer avant PR

```bash
# Votre branche a 5 commits, rebasez pour en avoir 2
git rebase -i main

# Pick le premier commit, squash les autres
# Puis force-push
git push origin feature/my-feature -f
```

---

## 7️⃣ Merging Strategy

### Avant Merge

**Checklist:**

- [ ] PR approuvée par au moins 1 reviewer
- [ ] Tous les tests passent (CI/CD green)
- [ ] Pas de conflits non résolus
- [ ] Branch est à jour avec `main` (rebase ou pull)
- [ ] Messages commits sont clairs

### Stratégies de Merge

| Stratégie | Quand | Résultat |
| --- | --- | --- |
| **Merge commit** | Feat/bugfix importants | Historique avec merge commits (lisible) |
| **Squash** | PR avec 5+ commits | 1 commit final (historique compact) |
| **Rebase** | Petit PR, historique linéaire | Commits appliqués directement (propre) |

```bash
# Merge commit (par défaut GitHub)
git merge feature/auth

# Squash (comprime tous les commits)
git merge --squash feature/auth

# Rebase (applique commits)
git rebase main feature/auth
```

### Après Merge

```bash
# Supprimer branche locale
git branch -d feature/auth

# Supprimer branche distant
git push origin --delete feature/auth

# Nettoyer branches supprimées
git fetch --prune
```

---

## 8️⃣ Conflits et Résolution

### Détecter les Conflits

```bash
git rebase main
# OU
git merge main
```

Si conflits: `CONFLICT (content conflict) in file.js`

### Résoudre Manuellement

1. **Identifier fichiers en conflit:**

   ```bash
   git status
   ```

2. **Éditer fichiers** - chercher markers:

   ```text
   <<<<<<< HEAD
   Votre code
   =======
   Code distant
   >>>>>>> main
   ```

3. **Garder le bon code, supprimer markers**

4. **Continuer rebase:**

   ```bash
   git add fichier-résolu.js
   git rebase --continue
   ```

### Outils Visuels

```bash
# Utiliser outil de merge graphique
git config merge.tool vscode
git mergetool
```

---

## 9️⃣ Signing Commits (Sécurité)

### Configuration GPG

```bash
# Générer clé GPG
gpg --gen-key

# Lister clés
gpg --list-secret-keys

# Configurer Git
git config --global user.signingkey <KEY_ID>
git config --global commit.gpgsign true
```

### Signer Commits

```bash
# Signer ce commit
git commit -S -m "message"

# Ou automatiquement (si configuré)
git commit -m "message"

# Vérifier signatures
git log --show-signature
```

### Vérifier Signatures PR

GitHub affiche badge "Verified" si commit signé avec clé reconnue.

---

## 🔟 Workflows et Plans

### Claude Workflow Recommandé

1. **Exploration** (`/review`)
   - Analyser changements actuels
   - Identifier issues avant PR

2. **Planning** (Plan mode)
   - Pour tâches complexes
   - Décomposer en étapes
   - Valider avec utilisateur

3. **Implémentation**
   - Commits atomiques
   - Messages clairs
   - Tests au fur et à mesure

4. **Revue finale** (`/ultrareview`)
   - Multi-agents cloud review
   - Détection vulnérabilités
   - Quality gates

5. **PR & Merge**
   - Description complète
   - Rebase/squash si nécessaire
   - Merge avec stratégie appropriée

### Commandes Essentielles par Phase

| Phase | Commandes |
| --- | --- |
| **Démarrer** | `git checkout -b feature/...`, `/review` |
| **Développer** | `git add`, `git commit`, `git diff --staged` |
| **Avant PR** | `git rebase -i main`, `git log main..HEAD` |
| **PR & Revue** | `git push`, `/ultrareview`, `gh pr create` |
| **Merge** | `git rebase main`, `git merge`, `git push` |

---

## Notes

✅ **Atomicité**: 1 commit = 1 changement logique
✅ **Clarté**: Messages clairs = historique traçable
✅ **Sécurité**: Signer commits (GPG), audit trail
✅ **Collaboration**: Rebase > merge pour historique propre
✅ **Revue**: Toujours passer par `/review` ou `/ultrareview`

---

## Ressources Complémentaires

- [[../Git/Rebase]] — Guide complet du rebase interactif
- [[Security]] — Bonnes pratiques de sécurité Git
- [[Commands]] — Commandes Claude Code complètes
