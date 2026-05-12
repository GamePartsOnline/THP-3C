# Roadmap THP-3C

Document de pilotage aligné sur le coffre [`THP-3C/`](THP-3C/) et la méthode décrite dans [`THP-3C/THP-3C.md`](0.2%20THP-3C.md). Il complète le [`README.md`](README.md).

**Dernière refonte du fichier :** 2026-05-11 — priorités réordonnées autour de `callistophotographie.com`, `graph2print.com`, `callistoarts.com`, `gposarl.com`, `RéseauDIY`, `Gestion d'events`, `Portfolio Chloé` et `Portfolio Clémentine`.

---

## 1. Objectif commun

L’équipe (Chloé, Callisto, Clémentine) travaille en **Scrum** : chacune peut être **Product Owner** sur ses projets ; le rôle de **Scrum Manager** est à arbitrer. La contrainte assumée : **ne pas tout faire en parallèle** — il faut **un projet pilote** livré par increments, puis enchaîner selon la capacité.

**Définition minimaliste de « prêt à développer » pour un projet**

- Backlog priorisé ([MoSCoW](Moscow.md)) et [user stories](user%20stories.md) avec critères d’acceptation.
- Board ou outil de suivi ([SCRUM](SCRUM.md), [Sprint](Sprint.md)).
- Cadrage visuel/technique : références, charte ou ton graphique, choix de framework, maquette ou wireframes.

---

## 2. Vue synthétique — maturité et prochaine action

Ordre **acté** des sites à produire en priorité.

| # | Projet | Maturité dans le vault | Prochaine action collective |
|---|--------|-------------------------|-----------------------------|
| 0 | **callistophotographie.com** | Faible — [Photographie.md](Photographie.md), thématiques déjà listées | Structurer un portfolio photo simple : galeries, présentation, contact |
| 1 | **Graph2print** | Moyenne — [Graph2print.md](THP-3C/1.1%20Projets%20Callisto/Graph2print.com/Graph2print.md), à réaligner sur du contenu print dédié | Transformer le site en backlog actif et cadrer le premier incrément |
| 2 | **callistoarts.com** | Élevée — specs, archi, design, [roadmap S01](S01_05_Roadmap.md) | Reprioriser le MVP existant après `graph2print.com` et le transformer en backlog utilisable |
| 3 | **Site GPO SARL** | Faible | Atelier métier : audit site actuel + backlog refonte |
| 4 | **RéseauDIY** | Pistes — [fonctionnalités listées](Réseau%20social%20autour%20du%20DIY.md) | Choisir un seul MVP puis cadrer l'architecture minimale |
| 5 | **Gestion d'events** | Faible | Définir un MVP sans 3D, puis cadrer le modèle de réservation ou d'exposants |
| 6 | **Portfolio Chloé** | Faible | Attendre la fiche complète, puis cadrer vision, ton et structure du portfolio |
| 7 | **Portfolio Clémentine** | Faible à moyenne | Compléter vision, audience et ton, puis transformer en site portfolio simple |

---

## 3. Horizons (planning volontairement simple)

### Immédiat — avant ou pendant le premier sprint du projet pilote

- [ ] **Réunion de choix du projet #1** : date fixée, décision et PO par projet notée dans le vault.
- [ ] **Backlog + MoSCoW** de `callistophotographie.com` ([Product Backlog](Product%20Backlog.md)).
- [ ] **Sprint 1** : durée fixe (~2 semaines), objectif unique, daily courte.
- [ ] **Kit design minimal** du projet prioritaire (références, maquette ou équivalent).
- [ ] **Socle documentaire commun** : maintenir `documentations/README.md`, `documentations/process/DECISIONS.md`, `documentations/process/SUIVI_ACTIONS.md` et `documentations/templates/TEMPLATE_PROJET.md`.
- [ ] **Répartition d'équipe validée** : compléter `documentations/process/REPARTITION_EQUIPE.md`, puis confirmer le rôle de Chloé dès réception de sa fiche.

### Ensuite — une fois le premier site en mouvement

- [ ] Livrables de **présentation** : backlog visible, stories qualifiées, board à jour (cf. objectifs dans [`THP-3C.md`](0.2%20THP-3C.md)).
- [ ] Enchaîner sur `graph2print.com`, puis `callistoarts.com`, puis `gposarl.com`, puis `RéseauDIY`, puis `Gestion d'events`, puis `Portfolio Chloé`, puis `Portfolio Clémentine` si la capacité le permet.

### Plus tard — hors priorité immédiate

- Les extensions larges de `RéseauDIY` : uniquement après la séquence des 8 projets actifs.
- `Pattern Maker` sort de la file à produire dans ce dépôt : le site existe déjà.

---

## 4. Détail par produit

### 4.1 callistophotographie.com — `THP-3C/Callisto_photographie/`

Source : [`Photographie.md`](Photographie.md).

| Phase | Contenu |
|-------|---------|
| **MVP** | Accueil visuel · galeries thématiques · présentation courte · contact |
| **Itération 2** | Navigation plus immersive · sélection éditoriale des séries · optimisation image |
| **Itération 3** | Enrichissements de présentation ou prestations selon besoin réel |

À décliner en **user stories** : accueil, galeries, thèmes, présentation, contact.

---

### 4.2 Graph2print — `THP-3C/Graph2print.com/`

Source : [`Graph2print.md`](THP-3C/1.1%20Projets%20Callisto/Graph2print.com/Graph2print.md).

- Vision + specs + UX spécifiques print.
- Backlog : offres, preuves, contact, processus de demande ou de commande si pertinent.
- Premier incrément : landing crédible + contact.

---

### 4.3 callistoarts.com — `THP-3C/callistoarts.com/`

Sources : [`S01_05_Roadmap.md`](S01_05_Roadmap.md), [`S01_02_Specifications_Fonctionnelles.md`](S01_02_Specifications_Fonctionnelles.md).

- Reprendre la documentation déjà mûre du projet.
- Réordonner les livrables pour qu'ils s'insèrent après `graph2print.com`.
- Transformer la feuille de route existante en backlog plus directement exploitable.

---

### 4.4 Site GPO SARL

- Audit du site existant + liste des écarts (refonte / compléments).
- Backlog priorisé avec le métier → mises en ligne **par incréments**.

---

### 4.5 RéseauDIY (`FilCommunaute/`)

Blocs possibles : réseau, ressources, apprentissage, marketplace, événements IRL — **ne pas tout lancer**. Choisir **un** périmètre MVP puis backlog et architecture. Voir aussi [`FilCommunaute/README.md`](THP-3C/1.3%20Projets%20Clémentine/FilCommunaute/README.md).

---

### 4.6 Gestion d'events

- **MVP** : gestion et réservation sans 3D si nécessaire pour livrer tôt.
- Spécifier réservation, inscription ou emplacements exposants selon le cas d'usage retenu.
- Garder le plan 3D en phase 2 après validation du socle métier.

---

### 4.7 Portfolio Chloé — `THP-3C/portfolio_chloe/`

- Attendre la fiche complète pour éviter d'inventer un positionnement ou un rôle.
- Dès réception de la fiche : cadrer audience, ton, contenus et structure minimale du site.

---

### 4.8 Portfolio Clémentine — `THP-3C/portfolio_clementine/`

- Reprendre la fiche existante et la transformer en cadrage produit plus concret.
- Démarrer par une structure simple : présentation, compétences, projets, contact.

---

## 5. Risques et mitigations

| Risque | Mitigation |
|--------|------------|
| Trop de projets ouverts | Tenir **un** pilote jusqu’à une démo ou mise en ligne ; reporter le reste explicitement |
| Vault vs archive **désynchronisés** (`THP-3C/` vs `THP-3C.zip`) | Une source de vérité : mettre à jour le dossier ; régénérer la zip si vous en avez besoin |
| Secrets dans Git | Suivre [`SECURITY.md`](SECURITY.md) ; utiliser [`.env.example`](.env.example) ; jamais committer `.env` ni clés |
| Conflits Obsidian (`.obsidian/workspace.json`) | Convention d’équipe : ignorer certains fichiers workspace ou ne pas les versionner |

---

## 6. Suivi de ce document

Après chaque **sprint review** ou **arbitrage produit** : mettre à jour le tableau de la section 2, cocher les horizons section 3, ajuster les phases section 4.

Convention de suivi du dépôt : lors de toute mise à jour structurante, vérifier aussi `CHANGELOG.md`, `test.md` et le dossier `documentations/` afin de garder la documentation produit et les traces de vérification synchronisées.

*Références méthode : [`SCRUM.md`](SCRUM.md), [`Moscow.md`](Moscow.md), [`Bienvenue.md`](0.1%20Bienvenue.md).*
