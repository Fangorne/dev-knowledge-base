# Sécurité avec Claude Code

Bonnes pratiques de sécurité pour utiliser Claude Code en toute confiance, protéger les données sensibles et écrire du code sécurisé.

---

## 1️⃣ Gestion des Secrets et Données Sensibles

| Pratique | Description |
| --- | --- |
| **Pas de secrets en dur** | Ne jamais commiter d'API keys, tokens, ou credentials dans le code ou messages |
| **Variables d'environnement** | Utiliser `.env` et `process.env` pour les données sensibles (ne pas commiter `.env`) |
| **Fichiers `.gitignore`** | Ajouter `*.env`, `*.key`, `secrets/` au `.gitignore` |
| **Claude ne retient rien** | Les données partagées avec Claude dans le chat ne sont pas stockées (sauf utilisation API directe) |
| **Vérifier avant de copier** | Avant de partager du code, s'assurer qu'aucun secret n'est visible |
| **Credential managers** | Utiliser des services comme 1Password, AWS Secrets Manager, Vault pour les credentials |

---

## 2️⃣ Sécurité du Code Source

| Pratique | Description |
| --- | --- |
| **OWASP Top 10** | Prévenir les vulnérabilités classiques : injection SQL, XSS, CSRF, etc. |
| **Validation d'entrée** | Valider TOUS les inputs utilisateur (pas de confiance aveugle) |
| **Échappement des données** | Échapper les données avant de les inclure en HTML, SQL, ou shell |
| **Pas de `eval()` ou `exec()`** | Éviter d'exécuter du code dynamique provenant d'inputs utilisateur |
| **Dépendances à jour** | Maintenir les packages à jour avec `npm audit`, `pip audit`, etc. |
| **Scanning de dépendances** | Utiliser Snyk, Dependabot pour détecter les vulnérabilités |
| **Authentification forte** | OAuth2, JWT, session tokens avec expiration appropriée |
| **HTTPS partout** | Toujours utiliser HTTPS, jamais HTTP pour les données sensibles |

---

## 3️⃣ Permissions et Accès avec Claude Code

| Pratique | Description |
| --- | --- |
| **Permissions minimales** | Accorder les droits minimum nécessaires (principe du moindre privilège) |
| **Revoir `/permissions`** | Vérifier régulièrement les permissions actives dans la session |
| **`/allowed-tools`** | Limiter les outils disponibles pour réduire la surface d'attaque |
| **Audit des commandes sensibles** | Activer le logging pour les opérations critiques (suppression, modifications) |
| **Pas de `--force` aveugle** | Éviter `git push --force`, `rm -rf` sans vérification préalable |
| **Hooks de validation** | Utiliser `/update-config` pour ajouter des hooks avant opérations dangereuses |

---

## 4️⃣ Communication avec l'API Claude

| Pratique | Description |
| --- | --- |
| **Prompt caching sécurisé** | Les données cachées restent privées et chiffrées en transit |
| **Pas de PII en cache** | Éviter de cacher des données personnelles (emails, numéros, noms) |
| **Tokens API protégés** | Stocker les clés API dans un secret manager, jamais en clair |
| **Rate limiting** | Implémenter des limites de requêtes pour éviter les abus |
| **Audit trail** | Logger les interactions pour traçabilité et conformité |
| **GDPR compliance** | Respecter les droits à la portabilité et à l'oubli si utilisation d'API |

---

## 5️⃣ Sécurité des Fichiers et Accès

| Pratique | Description |
| --- | --- |
| **Permissions fichiers Unix** | `chmod 600` pour `.env`, `chmod 700` pour dossiers de secrets |
| **Pas de fichiers world-readable** | Éviter `chmod 644` sur fichiers sensibles |
| **Isolation des worktrees** | Utiliser `git worktree` pour isoler les changements en cours (voir [[../Git/Rebase]]) |
| **Quarantaine des branches** | Vérifier les changements avant merge (voir [[#2️⃣-revue-de-code]]) |
| **Cleanup après travail** | Supprimer les fichiers temporaires contenant du code ou données |
| **Chiffrement au repos** | Pour données sensibles persistantes, utiliser le chiffrement du disque |

---

## 6️⃣ Revue de Code et Validation

| Pratique | Description |
| --- | --- |
| **`/review` systématique** | Toujours faire une revue avant merge en production |
| **`/security-review`** | Utiliser la revue de sécurité pour détecter les vulnérabilités |
| **Peer review obligatoire** | Ne jamais faire un auto-merge sans revue d'une autre personne |
| **Tests de sécurité** | Ajouter des tests pour les cas de sécurité (injection, XSS, CSRF) |
| **Code review checklist** | Documenter les points clés à vérifier (voir CLAUDE.md) |
| **Historique git clair** | Commits atomiques et messages explicites pour traçabilité |

---

## 7️⃣ Infrastructure et Déploiement

| Pratique | Description |
| --- | --- |
| **Infrastructure as Code sécurisée** | Utiliser Terraform avec audit des changements (voir [[#terraform_builder]]) |
| **Secrets en CI/CD** | Utiliser les secret managers des plateformes (GitHub Secrets, GitLab CI/CD) |
| **Staging avant prod** | Tester en environment de staging avant production |
| **Blue-green deployments** | Déployer en parallèle et basculer progressivement |
| **Rollback plan** | Avoir un plan pour revenir en arrière en cas de problème |
| **Monitoring et alertes** | Détecter rapidement les anomalies en production |

---

## 8️⃣ Conformité et Légalité

| Pratique | Description |
| --- | --- |
| **GDPR / CCPA** | Respecter les lois de protection des données (si applicable) |
| **Licences open-source** | Vérifier les licenses des dépendances (MIT, GPL, etc.) |
| **Documentation légale** | Avoir une politique de confidentialité et conditions d'utilisation claires |
| **Audit trail** | Conserver les logs pour conformité (6-12 mois minimum) |
| **Consentement utilisateur** | Demander consentement avant collecter/traiter données personnelles |
| **Transparence** | Expliquer comment les données sont utilisées (notamment avec IA) |

---

## 9️⃣ Bonnes Pratiques Générales

| Pratique | Description |
| --- | --- |
| **Mise à jour régulière** | Maintenir Claude Code, dépendances, et OS à jour |
| **Authentification forte** | Activer 2FA/MFA partout (GitHub, cloud providers, etc.) |
| **Pas de default passwords** | Changer tous les mots de passe par défaut |
| **Isolation réseau** | Si possible, limiter l'accès réseau aux services nécessaires |
| **Sauvegarde régulière** | Avoir des backups en cas de perte de données |
| **Formation équipe** | Sensibiliser l'équipe aux bonnes pratiques de sécurité |

---

## 🔟 Ressources Complémentaires

- **OWASP Top 10**: [owasp.org/www-project-top-ten](https://owasp.org/www-project-top-ten/)
- **Claude Code Security Review**: Utiliser `/security-review` pour scanner les changements
- **GitHub Security**: [github.com/features/security](https://github.com/features/security)
- **Git Signing**: Signer les commits avec GPG pour authentication

---

## Notes

✅ La sécurité est un processus continu, pas une destination
✅ Impliquer toute l'équipe dans la culture de sécurité
✅ Documenter les incidents pour amélioration continue
✅ Tester régulièrement avec des audits ou pentests (si nécessaire)
