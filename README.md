# THP-3C

Dépôt du **coffre partagé THP-3C** (notes Obsidian, pilotage agile). La description complète du vault, de l'équipe et des projets se trouve ici :

**[`THP-3C/README.md`](THP-3C/README.md)**

## Documentation à la racine

| Fichier | Rôle |
|---------|------|
| [`ROADMAP.md`](ROADMAP.md) | Analyse des livrables, jalons et priorités |
| [`CHANGELOG.md`](CHANGELOG.md) | Journal des versions (style Keep a Changelog) |
| [`REGISTRE_MODIFICATIONS.md`](REGISTRE_MODIFICATIONS.md) | Tableau date / zone / auteur / description |
| [`SECURITY.md`](SECURITY.md) | Politique de sécurité : GitHub, secrets, vie privée du vault |
| [`.env.example`](.env.example) | Modèle de variables d'environnement ; copier vers `.env` (ignoré par Git) |

## Dossiers utiles

- **`THP-3C/`** — vault Obsidian (ouvrir ce dossier comme vault dans l'application).
- **`ASSETS/`** — logos et fichiers graphiques (ex. identité 3C).
- **`RESSOURCES/`** — ressources additionnelles (à structurer selon vos besoins).
- **`THP-3C.zip`** — copie locale éventuelle du vault ; **non versionnée** (voir `.gitignore`) pour éviter doublon avec `THP-3C/` et de gros blobs sur GitHub.

## À faire côté dépôt Git

Beaucoup de contenu est encore **uniquement local**. Avant un `git push` important, lire [`SECURITY.md`](SECURITY.md). Ne jamais committer `.env`, clés API ni fichiers couverts par `.gitignore`.
