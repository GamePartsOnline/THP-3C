# callistoarts.com

## 1. Présentation
Le besoin principal de ce projet est de donner à Callisto une vitrine professionnelle claire, crédible et attractive pour présenter son univers, ses services et sa capacité à mêler création artistique, développement web et outils d'IA. L'objectif est de transformer un portfolio personnel en véritable outil de prospection, capable d'expliquer rapidement sa valeur et de donner envie de la contacter.

Concrètement, l'application prendra la forme d'un site portfolio orienté business avec une landing page forte, des études de cas détaillées, une présentation des services, un espace de contenu type blog ou notes, et une section de contact ou de réservation. Le site doit à la fois inspirer confiance, montrer un style visuel distinctif et permettre à un prospect de comprendre très vite ce que Callisto peut faire pour lui.

## 2. Parcours utilisateur
L'utilisateur arrive sur une page d'accueil avec une promesse claire autour du croisement entre IA, code et art. Il comprend en quelques secondes qui est Callisto, ce qu'elle propose et à qui s'adressent ses services.

Il peut ensuite parcourir les études de cas pour voir des projets concrets, consulter la page de services pour identifier une offre qui lui correspond, lire quelques contenus pour mieux cerner l'expertise, puis finir sur une prise de contact via formulaire ou réservation. Une version plus avancée peut inclure un chatbot IA capable de répondre aux questions fréquentes avant le passage à l'action.

## 3. Concrètement et techniquement

### 3.1. Base de données
La base de données peut rester légère au départ. Elle devra au minimum stocker les messages de contact, les contenus du blog si ceux-ci ne sont pas gérés en fichiers statiques, et éventuellement les données nécessaires au chatbot ou aux réservations.

À moyen terme, une base PostgreSQL semble adaptée, par exemple via Supabase ou Vercel Postgres. Si le chatbot mémorise du contexte ou s'appuie sur une base documentaire, une couche complémentaire de recherche vectorielle pourra être ajoutée plus tard.

### 3.2. Front
Le front aura besoin des composants suivants : hero section, navigation, cartes de projets, pages d'études de cas, sections services, zone blog, formulaire de contact, pied de page et potentiellement composant de chatbot.

Oui, un peu de front dynamique sera utile. Il faudra au minimum du JavaScript pour le formulaire, les interactions de navigation, les micro-animations et éventuellement l'intégration d'un chatbot ou d'un module de réservation.

### 3.3. Backend
Le backend doit gérer les soumissions du formulaire de contact, la récupération ou publication de contenus si le blog est dynamique, et plus tard les intégrations avec un agenda ou un outil de paiement.

Les APIs ou services envisagés sont notamment OpenAI pour le chatbot, Calendly pour la réservation, Stripe pour une prise de rendez-vous payante, ainsi qu'une solution d'hébergement moderne type Vercel.

### 3.4. Mes besoins techniques
Les compétences déjà visibles sur ce projet couvrent le cadrage produit, l'identité visuelle, la rédaction des contenus stratégiques et une première vision de la stack.

Les besoins pour les autres membres de l'équipe peuvent être répartis ainsi :
- une personne orientée front pour l'intégration du site et des animations
- une personne orientée backend ou fullstack pour le formulaire, les intégrations et la structure de données
- une personne orientée contenu ou SEO pour les études de cas, le blog et l'optimisation de la visibilité
- une personne orientée IA si le chatbot fait partie du périmètre de présentation

## 4. La version minimaliste mais fonctionnelle qu'il faut avoir livré la première semaine
Le MVP de la première semaine peut être très simple mais déjà utile : une landing page claire, trois études de cas principales, une page ou section services, un formulaire de contact simple et un déploiement en ligne.

Avec ce périmètre, le site est déjà fonctionnel car il peut présenter l'activité, rassurer un prospect et générer une prise de contact. Le chatbot, le blog avancé, la réservation intégrée et les effets visuels plus ambitieux peuvent attendre la suite.

## 5. La version que l'on présentera aux jury
Pour la version jury, il serait intéressant d'ajouter un chatbot IA "Callisto-Bot", une vraie section blog ou build in public, une optimisation SEO plus poussée, une prise de rendez-vous plus fluide et éventuellement une galerie d'art numérique interactive ou quelques effets visuels plus marquants.

L'objectif serait d'avoir une version plus différenciante, plus démonstrative techniquement et plus cohérente avec l'identité créative du projet.

## 6. Notre mentor
Mentor à confirmer par l'équipe.
