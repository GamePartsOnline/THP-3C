# Graph2print

## 1. Présentation
Le besoin de ce projet est de moderniser la présence en ligne de Graph2print pour mieux présenter ses prestations professionnelles et rendre l'offre plus lisible pour ses prospects. Aujourd'hui, il faut une vitrine qui clarifie ce qui est proposé, qui met en avant le sérieux de l'activité et qui facilite la prise de contact.

Concrètement, Graph2print peut être pensé comme un site professionnel orienté services, probablement centré sur des prestations graphiques, print ou de production visuelle. Le site devra avant tout expliquer l'offre, montrer des exemples ou références, rassurer sur la méthode de travail et permettre une conversion simple via un formulaire ou un contact direct.

## 2. Parcours utilisateur
L'utilisateur arrive sur une page d'accueil qui présente immédiatement la promesse de Graph2print. Il doit comprendre rapidement le type de prestations proposées, à qui elles s'adressent et pourquoi cette offre est pertinente.

Ensuite, il peut découvrir les services, voir des exemples de réalisations ou cas d'usage, comprendre les étapes de collaboration, puis prendre contact. Si l'activité le justifie, un second niveau pourra plus tard détailler les offres, les livrables, les délais ou un processus de commande.

## 3. Concrètement et techniquement

### 3.1. Base de données
Pour un MVP, la base de données peut être très légère voire inutile si le site est essentiellement statique. Si besoin, elle servira surtout à stocker les demandes de contact, quelques contenus administrables et éventuellement un catalogue d'offres ou de réalisations.

Une base PostgreSQL reste une option robuste si le projet évolue. Mais pour démarrer, un site statique avec un backend minimal peut suffire largement.

### 3.2. Front
Le front aura besoin d'une landing page, d'une présentation des services, d'une section réalisations ou références, d'un bloc méthodologie, d'un formulaire de contact et d'une navigation simple.

Le JavaScript nécessaire peut rester limité au départ : gestion du formulaire, interactions mineures et éventuellement filtrage ou affichage dynamique des réalisations si cette partie devient plus riche.

### 3.3. Backend
Le backend doit au minimum gérer l'envoi et la réception des demandes de contact. Plus tard, il peut supporter une gestion de contenus, des formulaires plus avancés ou un tunnel de demande de devis.

Les APIs exactes ne sont pas encore définies dans la documentation existante. À ce stade, il est plus réaliste de prévoir seulement les briques essentielles : service mail, hébergement et éventuellement une API de formulaire ou de CRM si le besoin apparaît.

### 3.4. Mes besoins techniques
La documentation actuelle montre surtout un cadrage de haut niveau et signale qu'il faut sortir de la confusion avec les documents partagés avec Callisto.

Les besoins pour les autres membres peuvent être :
- une personne pour clarifier le positionnement métier et les contenus
- une personne pour intégrer le front et rendre l'offre lisible
- une personne pour mettre en place le contact, le déploiement et les aspects techniques de base
- une personne pour structurer les références, exemples ou cas clients si cette matière existe

## 4. La version minimaliste mais fonctionnelle qu'il faut avoir livré la première semaine
Le MVP le plus pertinent semble être une landing page crédible avec la présentation de l'activité, quelques prestations clairement listées, un bloc de réassurance et un formulaire de contact fonctionnel.

Cette version est minimale, mais elle permet déjà d'exister en ligne, de présenter l'offre et de générer des prises de contact sans attendre un site complet plus complexe.

## 5. La version que l'on présentera aux jury
Pour la version jury, on peut ajouter une vraie page réalisations, un parcours de demande de devis plus clair, une meilleure hiérarchisation des offres, un design plus affirmé et éventuellement une logique de catalogue ou de configuration de prestation si le métier le justifie.

L'idée est de passer d'une simple présence en ligne à un site qui démontre une vraie compréhension produit et un vrai travail d'UX.

## 6. Notre mentor
Mentor à confirmer par l'équipe.
