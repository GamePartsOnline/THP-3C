# Gestion d'événements

## 1. Présentation
Le besoin de ce projet est d'aider à organiser des événements de manière plus fluide, notamment en facilitant la gestion des réservations, des exposants ou des espaces. L'idée est de répondre à un besoin opérationnel concret : centraliser des informations qui sont souvent dispersées et rendre la gestion plus simple pour l'équipe organisatrice comme pour les participants.

Concrètement, l'application peut prendre la forme d'une plateforme de gestion d'événements avec consultation des événements, réservation ou inscription, et administration des emplacements ou exposants. Une vision plus ambitieuse existe autour d'un plan 3D, mais cette partie doit être considérée comme une évolution et non comme le point de départ obligatoire.

## 2. Parcours utilisateur
Un utilisateur consulte la liste des événements ou un événement en particulier, visualise les informations utiles et peut s'inscrire, réserver ou demander un emplacement selon son profil.

Du côté organisateur, une interface permet de créer ou modifier un événement, de gérer les inscriptions, de suivre les disponibilités et, dans une version plus avancée, d'associer les réservations à un plan visuel ou 3D.

## 3. Concrètement et techniquement

### 3.1. Base de données
La base de données est importante sur ce projet. Elle devra au minimum gérer les événements, les utilisateurs, les inscriptions ou réservations, les exposants et les emplacements disponibles.

Si un plan 3D ou une cartographie est ajouté plus tard, il faudra aussi prévoir une structure capable de relier les entités métier à une représentation visuelle de l'espace.

### 3.2. Front
Le front aura besoin d'une page liste des événements, d'une page détail d'événement, d'un formulaire d'inscription ou réservation, et d'un espace d'administration pour gérer les données.

Oui, ce projet demandera du front dynamique avec JavaScript, au moins pour les formulaires, les mises à jour d'état, l'affichage conditionnel des disponibilités et, à terme, la gestion d'un plan interactif.

### 3.3. Backend
Le backend doit gérer les événements, les disponibilités, les inscriptions, les réservations, les profils utilisateurs et les règles métier associées.

Les APIs à prévoir dépendront du niveau d'automatisation retenu, mais il faudra sans doute une API applicative propre pour le CRUD des événements et réservations, ainsi qu'une logique de validation des places ou emplacements.

### 3.4. Mes besoins techniques
Le projet semble ambitieux, donc le premier besoin est de bien couper le périmètre.

Les besoins pour le reste de l'équipe peuvent être :
- une personne pour cadrer le besoin métier exact
- une personne backend pour le modèle de données et les règles de réservation
- une personne front pour les parcours utilisateur et l'interface de gestion
- une personne qui pourra explorer plus tard la partie plan interactif ou 3D si le MVP est déjà stable

## 4. La version minimaliste mais fonctionnelle qu'il faut avoir livré la première semaine
Le MVP doit éviter la 3D. Une version minimaliste mais fonctionnelle serait une application qui permet de créer un événement, afficher ses informations et enregistrer une réservation ou une inscription.

Avec ce périmètre, on valide déjà le coeur du produit. La gestion visuelle avancée des espaces pourra être traitée ensuite, une fois les bases métier bien en place.

## 5. La version que l'on présentera aux jury
Pour la version jury, on peut ajouter une meilleure interface d'administration, un suivi des disponibilités plus visuel, des profils utilisateurs plus complets et une première représentation graphique ou interactive des espaces.

Si la 3D est montrée, elle devra rester démonstrative et bien reliée à un usage concret pour ne pas devenir une simple feature gadget.

## 6. Notre mentor
Mentor à confirmer par l'équipe.
