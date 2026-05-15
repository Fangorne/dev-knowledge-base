# Maîtriser l'Historique Git

Ce document répertorie les commandes essentielles pour explorer l'historique d'un projet, du plus simple au plus avancé.

## Les Commandes de Base

La commande git log est le point de départ. Elle affiche les commits dans l'ordre chronologique inverse.

Standard :

```bash
git log
```

Version compacte : Affiche uniquement le hash court et le titre du commit.

```bash
git log --oneline
```

## Visualisation Graphique

Pour visualiser les branches et les fusions directement dans le terminal.

La commande "Incontournable"

```bash
git log --graph --oneline --all --decorate
```

Explication des options :

* --graph : Dessine une arborescence avec des caractères ASCII.
* --oneline : Gain de place (une ligne par commit).
* --all : Affiche toutes les branches (locales et distantes).
* --decorate : Affiche les étiquettes (branches, tags, HEAD).

## Filtrer l'historique

Parfois, vous ne voulez voir qu'une partie spécifique des changements.

### Par Auteur ou Message

```bash
# Par nom d'auteur
git log --author="Nom de l'utilisateur"

# Par mot-clé dans le message de commit
git log --grep="correction bug"
```

### Par Date

Commande,Description

* "git log --since=""2 weeks ago""",Commits des 2 dernières semaines.
* "git log --after=""2023-12-01""",Commits après une date précise.
* "git log --before=""yesterday""",Commits avant hier.

### Par Fichier

Pour voir uniquement l'historique d'un fichier spécifique :

```bash
git log -- path/to/file.txt
```

## Analyse du Contenu (Le "Diff")

Pour voir ce qui a réellement changé dans le code.

### Statistiques globales

```bash
git log --stat
```

(Affiche la liste des fichiers modifiés et le nombre de lignes impactées).

### Modifications détaillées

```bash
git log -p
```

(Affiche le code ajouté en vert et supprimé en rouge).

## Le "Reflog" : L'historique de secours

Le reflog est différent du log. Il enregistre chaque mouvement du pointeur HEAD (changements de branche, resets, commits annulés).

```bash
git reflog
```

Utilité : Très pratique pour récupérer un commit que vous auriez accidentellement supprimé après un git reset --hard.

---

💡 Astuces de navigation
Lorsque vous êtes dans l'interface de lecture (le "pager") :

* Espace : Descendre d'une page.
* k / j : Monter / Descendre d'une ligne.
* / : Rechercher un texte précis.
* q : Quitter et revenir au terminal.
