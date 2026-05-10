# Sécurité du dépôt THP-3C

Ce document décrit **ce qui est sur GitHub**, **ce qui peut l’être**, **ce qui est interdit**, et **comment éviter les fuites**. À lire avant tout `git push` significatif.

---

## 1. État actuel : GitHub vs machine locale

| Élément | Sur `origin/main` (GitHub) | Sur votre disque (non poussé ou modifié) |
|---------|----------------------------|----------------------------------------|
| **Commits suivis** | Historique minimal (ex. premier commit, mise à jour `.gitignore`) | Idem + modifications locales non commitées |
| **Fichiers versionnés** | Essentiellement `.gitignore` et un `README.md` très court | `README.md` et `.gitignore` étoffés, plus tout le reste **non suivi** tant que vous ne faites pas `git add` |
| **Vault Obsidian `THP-3C/`** | **Pas** sur le dépôt distant tant qu’il n’est pas ajouté et poussé | Présent en local |
| **Documentation racine** (`ROADMAP.md`, `CHANGELOG.md`, etc.) | **Pas** sur le distant tant que non commitée | Présente en local |
| **`.env`** | Ne doit **jamais** apparaître sur GitHub (voir `.gitignore`) | Fichier local uniquement, créé à partir de `.env.example` |

En résumé : **le dépôt GitHub est encore « squelette »** ; tout le contenu riche est **local** jusqu’à ce que vous décidiez de le committer et de pousser — avec les précautions ci-dessous.

---

## 2. Ce qui est autorisé à être versionné (révision rapide avant push)

- **`.env.example`** — uniquement des **noms** de variables et des placeholders commentés, **aucune** vraie clé ni mot de passe.
- **Documentation** (`README`, `ROADMAP`, `CHANGELOG`, `REGISTRE_*`) — pas de secrets dedans.
- **Notes Markdown du vault** — autorisé si vous acceptez le **niveau de visibilité** du dépôt (public = monde entier ; privé = uniquement les personnes autorisées sur le dépôt).
- **Assets publics** (`ASSETS/`, images de marque) — OK si ce ne sont pas des documents confidentiels.

---

## 3. Ce qui ne doit **jamais** être commité ni poussé

| Type | Exemples |
|------|----------|
| **Secrets d’application** | Fichiers `.env`, `.env.local`, `.env.production`, overrides contenant des clés |
| **Clés API & tokens** | OpenAI, Stripe, Supabase, Vercel, GitHub PAT (`ghp_…`), npm, etc. |
| **Certificats & clés privées** | `.pem`, `.p12`, `id_rsa`, `id_ed25519`, clés de service cloud |
| **Fichiers « credentials »** | `credentials.json`, `service-account*.json`, sauf modèles **sans** valeur sensible |
| **Caches / builds avec données** | Dossiers qui pourraient embarquer des secrets en dur après build |
| **Sauvegardes de bases avec données perso** | Fichiers `.sqlite`, dumps non anonymisés |

**Règle d’or :** si une chaîne permet d’**agir en votre nom** (API, paiement, déploiement), elle reste hors Git — dans `.env` local ou un gestionnaire de secrets (CI, hébergeur).

---

## 4. Données personnelles et vie privée (vault Obsidian)

Les notes (ex. profils, journaling) peuvent contenir des **informations personnelles**. Ce n’est pas toujours un « secret technique », mais :

- Un dépôt **public** expose ce texte à tous.
- Un dépôt **privé** limite l’accès à votre équipe GitHub — restez vigilants sur **qui** a accès et sur les **invitations**.

Recommandation : adapter le niveau de détail selon que le dépôt est public ou privé, ou garder certaines notes **hors dépôt** / dans un autre vault non synchronisé avec Git.

---

## 5. Fichiers Obsidian (`.obsidian/`)

- Les **plugins** versionnés sont du code tiers ; en général pas de secrets, mais le dépôt grossit.
- **`workspace.json`** peut contenir des **chemins locaux** (machine) — bruit en équipe et fuite de structure disque. Beaucoup d’équipes l’**ignorent** dans Git (voir commentaires dans `.gitignore` si activé).

---

## 6. Bonnes pratiques Git & GitHub

1. **Vérifier avant commit :** `git diff --staged` et refuser tout fichier suspect (`.env`, clés).
2. **Dépôt privé** pour un projet d’équipe avec notes internes ; **public** seulement si le contenu est assumé visible.
3. **Ne pas réécrire l’historique sur `main` sans accord** ; en cas de secret déjà poussé : **révoquer la clé** côté fournisseur en premier, puis nettoyer l’historique si nécessaire (`git filter-repo`, support GitHub pour suppression de données sensibles).
4. **Email dans les commits** : l’email configuré dans Git apparaît dans l’historique — utiliser l’email GitHub masqué (`noreply`) si vous ne voulez pas exposer votre adresse personnelle sur un dépôt public.

---

## 7. Signalement d’un problème de sécurité

Pour signaler une vulnérabilité liée à ce dépôt ou à son usage : contactez les **mainteneurs du dépôt** en privé (message direct sécurisé, issue privée si disponible sur votre forge). Ne pas ouvrir une issue publique avec des détails exploitables avant correction.

---

*À jour avec la configuration du dépôt au moment de la rédaction — réviser après changement de stratégie de publication (public/privé) ou d’outils (CI, déploiement).*
