# Commandes Claude Code

Liste complète des commandes disponibles dans Claude Code CLI, l'assistant IA pour développeurs.

---

## 1️⃣ Commandes intégrées

Commandes natives du CLI Claude Code pour contrôler la session, la configuration et les paramètres.

| Commande | Description |
| --- | --- |
| `/help` | Affiche l'aide sur Claude Code et ses fonctionnalités |
| `/clear` | Efface l'historique de la conversation courante |
| `/config` | Configure les paramètres rapides (thème, modèle, etc.) |
| `/model [nom]` | Change le modèle Claude : `haiku`, `sonnet`, `opus` |
| `/fast` | Active/désactive le mode rapide (Opus avec réponses plus rapides) |
| `/compact` | Compacte et résume la conversation courante |
| `/cost` | Affiche le coût estimé de la session en cours |
| `/bug` | Signale un bug à Anthropic |
| `/doctor` | Vérifie la configuration et la santé de Claude Code |
| `/vim` | Active/désactive le mode Vim pour l'édition de texte |
| `/terminal-setup` | Configure les paramètres du terminal (italiques, couleurs, etc.) |
| `/exit` ou `/quit` | Quitte Claude Code |
| `/status` | Affiche l'état de la session et des ressources |
| `/resume` | Reprend une conversation précédente |
| `/init` | Initialise un fichier `CLAUDE.md` de documentation du projet |
| `/review` | Lance une revue de Pull Request (GitHub) |
| `/ultrareview [PR#]` | Revue multi-agents cloud (branche locale ou PR GitHub) |
| `/permissions` | Gère les permissions d'accès aux outils et ressources |
| `/allowed-tools` | Liste ou modifie les outils autorisés pour la session |

---

## 2️⃣ Skills (Compétences spécialisées)

Commandes avancées invocables via `/` pour des tâches spécialisées de développement.

| Commande | Description |
| --- | --- |
| `/update-config` | Configure `settings.json` : hooks, permissions, variables d'environnement |
| `/keybindings-help` | Personnalise les raccourcis clavier (`~/.claude/keybindings.json`) |
| `/simplify` | Revue du code modifié pour détecter la duplication et optimiser |
| `/fewer-permission-prompts` | Réduit les demandes de permissions en créant une allowlist des outils courants |
| `/loop [interval]` | Exécute une commande en boucle (ex: `/loop 5m /review` toutes les 5 min) |
| `/schedule` | Planifie des agents récurrents via cron (gestion des routines) |
| `/claude-api` | Développe des applications utilisant l'API Claude ou SDK Anthropic |
| `/security-review` | Revue de sécurité des changements en cours sur la branche |

---

## 3️⃣ Raccourcis clavier utiles

Comportements interactifs et raccourcis pour naviguer dans Claude Code.

| Raccourci | Action |
| --- | --- |
| `Ctrl+C` | Interrompt la réponse en cours |
| `Ctrl+L` | Efface l'écran terminal |
| `↑ / ↓` | Navigue dans l'historique des prompts précédents |
| `Tab` | Auto-complète les commandes slash et suggestions |
| `Shift+Enter` | Insère une nouvelle ligne sans soumettre le prompt |
| `Ctrl+R` | Recherche dans l'historique des commandes |
| `Ctrl+U` | Efface la ligne actuelle |
| `Ctrl+W` | Efface le mot précédent |

---

## 4️⃣ Environnement et modes

| Mode | Description |
| --- | --- |
| Mode Vim | Édition vi/vim native pour les prompts (activé via `/vim`) |
| Mode rapide | Réponses plus rapides avec Opus (activé via `/fast`) |
| Mode plan | Planification structurée avant exécution (demandé automatiquement pour tâches complexes) |
| Worktree | Isolation git pour travailler en parallèle sans affecter main |

---

## 5️⃣ Gestion de projet

| Commande | Description |
| --- | --- |
| `/init` | Crée `CLAUDE.md` : documentation du projet pour futures sessions |
| `/review` | Revue de PR : analyse les changements avant merge |
| `/ultrareview` | Revue cloud multi-agents : évaluation approfondie distribuée |
| `/security-review` | Analyse de sécurité : détecte vulnérabilités OWASP Top 10 |
| `/loop` | Automatisation : boucles pour monitoring/ci continu |
| `/schedule` | Routines : exécution planifiée d'agents via cron |

---

## Notes

- **Modèles disponibles** : `haiku` (4.5), `sonnet` (4.6), `opus` (4.7)
- **Mode rapide** : Ne disponible que sur Opus — utilise un variant plus rapide
- **Skills** : S'invoquent comme des slash commands (ex: `/terraform_builder`)
- **Permissions** : Certains outils requièrent approbation avant première utilisation
- **CLAUDE.md** : Fichier de documentation persistant pour le projet (créé avec `/init`)
