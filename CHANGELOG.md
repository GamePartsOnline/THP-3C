# Journal des modifications

Toutes les modifications notables de ce dépôt sont consignées ici.

Le format s’inspire de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), et le versioning suit une logique de type [Semantic Versioning](https://semver.org/lang/fr/) (MAJEUR.MINEUR.CORRECTIF).

## [Non publié]

### Ajouté

- `CHANGELOG.md` (ce fichier).
- `README.md` à la racine : description du coffre THP-3C, équipe, Scrum, structure du vault Obsidian.
- `ROADMAP.md` : analyse des livrables et jalons par projet à partir des notes `THP-3C/`.
- `REGISTRE_MODIFICATIONS.md` : tableau date / heure, zone, auteur, description des changements.
- `SECURITY.md` : alignement GitHub / local, règles de secrets et vie privée du vault.
- `documentations/sites/` : fiches de cadrage par projet pour `callistoarts.com`, `Graph2print`, `Pattern Maker`, `Portfolio Clémentine`, `GPO SARL`, `Gestion d'événements` et `FilCommunaute`.
- `test.md` : journal simple de vérification et de points de contrôle à maintenir pendant les mises à jour du dépôt.
- `documentations/README.md` : index central de la documentation projet.
- `documentations/process/DECISIONS.md` : journal des décisions produit, organisation et technique.
- `documentations/process/SUIVI_ACTIONS.md` : liste des prochaines actions concrètes par projet.
- `documentations/process/REPARTITION_EQUIPE.md` : première répartition des responsabilités et tâches par personne.
- `documentations/sites/callistophotographie.com.md` : fiche de cadrage initiale pour le site photo de Callisto.
- `documentations/templates/TEMPLATE_PROJET.md` : modèle de fiche projet réutilisable.

### Modifié

- `.gitignore` : renforcement (certificats, credentials JSON typiques, `THP-3C.zip`, `.envrc`).
- Arborescence du vault `THP-3C/` : un dossier par projet (`callistoarts.com`, `Graph2print.com`, `gposarl.com`, `Callisto_photographie`, `portfolio_clementine`, `portfolio_chloe`, `FilCommunaute`, etc.) ; mise à jour des liens dans `README`, `ROADMAP`, `Graph2print.md`, `workspace.json` Obsidian.
- `ROADMAP.md` : ajout d'une consigne de synchronisation documentaire entre roadmap, changelog, tests et dossier `documentations`.
- `documentations/` : structuration en sous-dossiers `sites/`, `process/` et `templates/`.
- `ROADMAP.md`, `THP-3C/README.md`, `documentations/README.md`, `SUIVI_ACTIONS.md`, `REPARTITION_EQUIPE.md` : réordonnés autour de la séquence active `callistophotographie.com` → `graph2print.com` → `callistoarts.com` → `gposarl.com` → `RéseauDIY` → `Gestion d'events` → `Portfolio Chloé` → `Portfolio Clémentine` ; retrait de `Pattern Maker` de la file à produire.
- `documentations/` et `ROADMAP.md` : clarification de nommage, `FilCommunaute` étant l'alias ou nom de dossier du projet `RéseauDIY`.
- `THP-3C/THP-3C.md` : mise à jour de l'ordre de travail actif dans les notes Obsidian.
- `THP-3C/portfolio_chloe/Chloé Delagneau.md` : neutralisation de la référence active à `Pattern Maker` et signalement explicite d'une fiche en attente.
- `THP-3C/gposarl.com/Site de GPO SARL.md` et `THP-3C/gestion_evenements/Site de gestion d'events.md` : enrichissement minimal à partir de la documentation validée.
- `THP-3C/FilCommunaute/README.md` et `THP-3C/FilCommunaute/Réseau social autour du DIY.md` : usage visible harmonisé autour du nom `ReseauDIY`.

---

## [0.1.0] — 2026-05-10

Version correspondant aux deux premiers commits Git du dépôt (`first commit`, ajout du `.gitignore`).

### Ajouté

- Premier import du dépôt avec le vault **`THP-3C/`** (notes Markdown, configuration Obsidian, projets et méthodologie agile).
- Archive **`THP-3C.zip`** à la racine (copie empaquetée du vault, selon l’historique du dépôt).

### Modifié

- `.gitignore` : exclusions pour fichiers sensibles ou non nécessaires au suivi Git.

---

## Légende des types de changements

- **Ajouté** — nouvelles fonctionnalités ou nouveaux fichiers documentés.
- **Modifié** — changement de comportement ou de contenu existant.
- **Déprécié** — fonctionnalités toujours présentes mais appelées à disparaître.
- **Supprimé** — suppressions.
- **Corrigé** — corrections de bogues.
- **Sécurité** — correctifs liés à la sécurité.

Pour comparer deux versions après coup : `git log` ou les tags / releases sur votre forge Git (GitHub, GitLab, etc.).
