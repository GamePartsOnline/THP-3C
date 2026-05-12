# Registre des modifications

Tableau de suivi **ligne à ligne** : chaque changement notable du dépôt ou du coffre peut y être consigné en complément du [`CHANGELOG.md`](CHANGELOG.md).

**Convention suggérée**

- **Date et heure** : fuseau local ou `UTC` — rester cohérent (ex. `2026-05-10 23:32:45` ou `2026-05-10 23:32:45 +0200`). Si l’heure est inconnue : date seule ou mention « à préciser » dans la cellule.
- **Zone du changement** : périmètre impacté (fichier, dossier, type de livrable : _Documentation_, _Vault THP-3C_, _CI_, etc.).
- **Qui** : prénom, pseudo Git, ou équipe.
- **Description** : phrase courte, référence de ticket ou de commit si utile.

Les lignes sont ordonnées **du plus récent au plus ancien**.

---

| Date et heure                 | Zone du changement                                                        | Qui      | Description                                                                                                                                                                                                                                                 |
| ----------------------------- | ------------------------------------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-05-12 (heure à préciser) | Documentation — `REGISTRE_MODIFICATIONS.md`                               | Callisto | Mise à jour du registre : attribution Callisto, alignement du tableau, espaces autour des chemins et conventions typographiques.                                                                                                                           |
| 2026-05-11 (heure à préciser) | Notes Obsidian — vault `THP-3C/`                                          | Callisto | Relecture et réalignement des notes centrales : ordre de travail mis à jour dans `THP-3C.md`, fiche Chloé laissée explicitement en attente, enrichissement minimal des notes `gposarl.com` et `gestion_evenements`, harmonisation visible vers `ReseauDIY`. |
| 2026-05-11 (heure à préciser) | Documentation — ordre complet des projets                                 | Callisto | Ajout de `Portfolio Chloé` et `Portfolio Clémentine` en positions 6 et 7, avec synchronisation de la roadmap, des index et des suivis.                                                                                                                      |
| 2026-05-11 (heure à préciser) | Documentation — ordre des sites actifs                                    | Callisto | Inversion demandée entre `callistophotographie.com` et `callistoarts.com` avec retour de `callistoarts.com` dans la séquence active en position 2.                                                                                                          |
| 2026-05-11 (heure à préciser) | Documentation — nommage projet                                            | Callisto | Clarification du nommage : `FilCommunaute` et `RéseauDIY` désignent le même projet ; `RéseauDIY` retenu comme nom principal dans les documents.                                                                                                           |
| 2026-05-11 (heure à préciser) | Documentation — ordre des sites actifs                                    | Callisto | Ajout de `Gestion d'events` en 5e position dans l'ordre de production et synchronisation des documents de suivi.                                                                                                                                            |
| 2026-05-11 (heure à préciser) | Documentation — priorisation des sites                                    | Callisto | Réordonnancement des sites actifs à produire (`graph2print.com`, `callistophotographie.com`, `gposarl.com`, `RéseauDIY`), création d'une fiche pour `callistophotographie.com`, retrait de `Pattern Maker` de la file active.                               |
| 2026-05-11 (heure à préciser) | Documentation — répartition d'équipe                                      | Callisto | Création de `documentations/process/REPARTITION_EQUIPE.md` et synchronisation des documents de suivi associés.                                                                                                                                              |
| 2026-05-11 (heure à préciser) | Documentation — `documentations/`, `ROADMAP.md`, `CHANGELOG.md`, `test.md` | Callisto | Création d'un index de documentation, d'un template projet, d'un journal des décisions et d'un suivi d'actions ; synchronisation des fichiers de pilotage.                                                                                                 |
| 2026-05-10 (heure à préciser) | Documentation — racine du dépôt                                           | Callisto | Création de `REGISTRE_MODIFICATIONS.md` (tableau date/heure, zone, auteur, description).                                                                                                                                                                    |
| 2026-05-10 23:32:45 +0200     | Configuration Git — `.gitignore`                                          | Callisto | Exclusions pour fichiers sensibles ou inutiles au dépôt ; commit `ad6597c`.                                                                                                                                                                                |
| 2026-05-10 23:27:26 +0200     | Dépôt — racine                                                            | Callisto | Premier commit : import du vault `THP-3C/`, archive `THP-3C.zip` ; commit `6d9617f`.                                                                                                                                                                        |

---

Pour ajouter une ligne : copier la première ligne du tableau, remplacer les cellules, et insérer **au-dessus** de la ligne suivante (pour garder l’ordre anti-chronologique).
