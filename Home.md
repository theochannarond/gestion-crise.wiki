## Objectif du Wiki

Ce Wiki constitue la source de vérité officielle du projet.

Il centralise les décisions techniques, les procédures de crise, l’architecture du système et les responsabilités associées.

Il a été créé dans le cadre d’un audit de conformité, suite à l’identification de risques critiques liés à :

-la migration de données,

-la gouvernance des métriques,

-les biais algorithmiques,

-la perte de connaissances clés,

-et la gestion de crise insuffisamment formalisée.

Toute personne intervenant sur le projet (nouvel arrivant, auditeur, membre technique ou produit) doit pouvoir comprendre le système, agir en cas d’incident et justifier les décisions prises uniquement à partir de ce Wiki.

### Description du système

Le projet repose sur un pipeline de décision automatisée intégrant :

-des données clients issues de fournisseurs externes,

-un pipeline de feature engineering,

-plusieurs modèles de machine learning en production,

-des métriques techniques, métier et éthiques,

-des décisions impactant directement les utilisateurs finaux.



Le système est socio-technique, sa fiabilité dépend autant de la qualité des modèles que de la gouvernance, des processus humains et des contrôles éthiques.



### # Principes directeurs



Les principes suivants guident l’ensemble du projet :

-Fiabilité avant performance

-Équité et non-discrimination comme contraintes fortes

-Traçabilité des décisions techniques

-Prévention plutôt que réaction

-Documentation comme outil de réduction du risque



Toute optimisation ou évolution doit respecter simultanément :

-la performance technique,

-l’impact business,

-et les standards internes de fairness.



### Structure du Wiki

Le Wiki est structuré autour des pages suivantes :

1-Procédures de Crise : Décrit quoi faire, quand et par qui

2-Architecture : Présente l’architecture fonctionnelle du système

3-Décisions Techniques : Centralise les décisions structurantes du projet

4-Rôles & Contacts : éviter toute dépendance à une personne clé.


# Que faire si…

### 1- Vous êtes nouveau sur le projet

-Lire cette page intégralement

-Consulter la page Architecture

-Identifier votre rôle dans Rôles & Contacts

-Lire les Décisions Techniques récentes


### 2- Une anomalie est détectée (métriques, fairness, production)

-Aller immédiatement sur Procédures de Crise

-Suivre la checklist correspondante

-Ne pas improviser

-Documenter toute action entreprise


### 3- Vous êtes auditeur ou relecteur externe

Ce Wiki contient l’ensemble des informations nécessaires pour :

-comprendre le fonctionnement du système,

-retracer les décisions,

-évaluer la conformité technique et éthique.



Toute modification significative du système doit entraîner une mise à jour du Wiki

Le Wiki est considéré comme obsolète par défaut s’il n’est pas explicitement maintenu à jour.