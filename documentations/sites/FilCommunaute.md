# RéseauDIY

## 1. Présentation
`FilCommunaute` est ici utilisé comme nom de dossier ou alias technique du projet `RéseauDIY`.

Le besoin de RéseauDIY est de rassembler dans un même espace des personnes intéressées par le DIY autour du fil, comme le tricot, le crochet, la broderie et d'autres activités manuelles. Le projet répond à un besoin de communauté, de partage de ressources, d'apprentissage et de mise en relation entre personnes qui pratiquent des loisirs créatifs souvent dispersés entre plusieurs plateformes.

Concrètement, l'application serait une plateforme communautaire qui pourrait réunir plusieurs briques : un réseau social, un centre de ressources, un centre d'apprentissage, une marketplace et des événements IRL. La vraie difficulté du projet est justement de ne pas tout lancer en même temps et de choisir un premier périmètre simple et cohérent.

## 2. Parcours utilisateur
Un utilisateur découvre la plateforme, crée un compte ou consulte le contenu public, puis rejoint l'espace qui l'intéresse le plus : échanges communautaires, tutoriels, ressources pratiques, événements ou vente et achat autour du DIY.

Dans une version bien cadrée, le parcours doit rester lisible. L'utilisateur doit comprendre très vite s'il vient pour apprendre, partager, trouver des ressources ou rencontrer d'autres personnes. Le produit devra donc choisir un coeur d'usage prioritaire avant d'empiler les modules.

## 3. Concrètement et techniquement

### 3.1. Base de données
La base de données devra gérer les utilisateurs, les profils, les publications, les ressources, les commentaires et éventuellement les événements ou annonces selon le périmètre retenu.

Comme le projet peut évoluer vers plusieurs modules, il faudra penser une structure extensible, mais sans surcomplexifier le MVP. Une base relationnelle type PostgreSQL semble adaptée.

### 3.2. Front
Le front peut inclure une page d'accueil, un espace communauté, des fiches ressource, des pages d'apprentissage, un agenda d'événements et éventuellement des composants marketplace.

Oui, ce projet aura besoin de front dynamique avec JavaScript. Dès qu'il y a comptes utilisateurs, interactions sociales, filtres, commentaires ou publication de contenus, l'interface devient forcément plus interactive.

### 3.3. Backend
Le backend devra gérer l'authentification, les profils, les publications, les commentaires, les ressources et la modération de base.

Les APIs dépendront du MVP choisi. Si l'équipe démarre avec un forum léger ou un centre de ressources, le backend pourra rester ciblé. Si la marketplace ou les événements entrent vite dans le périmètre, il faudra prévoir des APIs supplémentaires pour les annonces, réservations ou inscriptions.

### 3.4. Mes besoins techniques
Le projet bénéficie déjà d'une vision riche côté usage, mais a surtout besoin de priorisation produit.

Les besoins pour les autres membres peuvent être :
- une personne pour trancher le périmètre MVP et éviter la dispersion
- une personne backend pour les comptes, contenus et interactions sociales
- une personne front pour l'expérience communautaire
- une personne pour la rédaction, la modération ou la structuration des contenus et ressources

## 4. La version minimaliste mais fonctionnelle qu'il faut avoir livré la première semaine
Le MVP doit être resserré sur un seul usage principal. Le plus réaliste serait soit un mini forum communautaire, soit un centre de ressources avec comptes utilisateurs très simples.

Avec le moins de code possible, une version fonctionnelle pourrait permettre à un utilisateur de créer un compte, publier un message ou une ressource, et consulter ce que les autres ont partagé. Cela suffit à valider la proposition de valeur sans construire toute la plateforme.

## 5. La version que l'on présentera aux jury
Pour la version jury, on pourrait ajouter des catégories plus riches, des profils utilisateurs, des ressources mieux organisées, une dimension événementielle ou une première logique de marketplace.

L'important sera de montrer une progression cohérente, avec une communauté qui commence à prendre forme autour d'un usage principal bien choisi.

## 6. Notre mentor
Mentor à confirmer par l'équipe.
