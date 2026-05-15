---
tags: [git, rebase]
aliases: [git rebase, historique]
---

# Rebase Interactif avec Git

Le **rebase interactif** permet de modifier l’historique des commits Git : fusionner, modifier, supprimer ou réorganiser des commits. C’est un outil puissant pour nettoyer ton historique avant de le partager avec ton équipe.

---

## Quand utiliser le rebase interactif ?

- **Avant de merger une branche** : Pour avoir un historique propre.
- **Pour corriger des messages de commit** mal rédigés.
- **Pour fusionner plusieurs commits** en un seul (ex: "WIP" → "Feature complète").
- **Pour supprimer des commits** inutiles ou temporaires.

⚠️ **Attention** : Ne **jamais** faire de rebase sur des commits déjà poussés sur un dépôt partagé (sauf si personne d’autre ne travaille dessus).

---

## Étapes pour un rebase interactif

### 1. Lancer le rebase

Pour modifier les **N derniers commits** :

```bash
git rebase -i HEAD~N
```

Exemple pour les 5 derniers commits :

```bash
git rebase -i HEAD~5
```

Pour modifier tous les commits depuis un commit spécifique (ex: abc123) :

```bash
git rebase -i abc123
```

### 2. Modifier la liste de commits

Une fois la commande lancée, une interface avec la liste des commits va apparaître dans ton éditeur de texte par défaut.

### 3. Choisir les actions à effectuer

Pour chaque commit, tu peux choisir une action parmi celles-ci :

pick : Garder le commit tel quel.
reword : Garder le commit mais changer son message.
edit : Garder le commit mais entrer en mode modification pour ajuster le contenu du commit.
squash : Fusionner ce commit avec le commit précédent.
fixup : Comme squash, mais utiliser seulement le message de commit du commit précédent.
exec : Exécuter une commande shell après ce commit.

### 4. Enregistrer et quitter l’éditeur

Enregistre les modifications dans ton éditeur de texte et quitte-le pour que Git continue avec le rebase.

### 5. Résoudre les conflits (si nécessaire)

Si des conflits apparaissent, Git va te demander de les résoudre avant de continuer le processus. Une fois résolus, utilise :

```bash
git add .
git rebase --continue
```

Répète ce processus jusqu’à ce que tous les commits soient rebasés.

### 6. Finaliser le rebase

Une fois terminé, ton historique sera propre et tu peux pusher les changements sur la branche distante avec :

```bash
git push origin <nom_de_ta_branche> --force
```

⚠️ Attention : Le --force peut réécrire l’historique. Utilise-le uniquement si personne d’autre ne travaille sur cette branche.
