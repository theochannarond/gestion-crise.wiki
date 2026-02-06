## Objectif de cette page

Cette page définit clairement les rôles, responsabilités et relais au sein de l’équipe projet.

Elle vise à :
- supprimer toute dépendance implicite à une personne clé,
- garantir une continuité opérationnelle en cas d’absence ou de crise,
- permettre à un nouveau membre ou à un auditeur d’identifier rapidement qui fait quoi.

La crise C07 a mis en évidence que l’ambiguïté des responsabilités et la perte de connaissances critiques constituent un risque majeur pour un système d’IA en production.

---

## Principe de gouvernance

- Chaque rôle correspond à une responsabilité explicite
- Chaque domaine critique a au moins un référent identifié
- Les décisions et procédures ne doivent jamais dépendre d’une seule personne
- Les responsabilités sont documentées et vérifiables

---

## Répartition des rôles

### Responsable Données — Mathis

**Responsabilités**
- Qualité et intégrité des datasets  
- Analyse des distributions et dérives de données  
- Gestion des migrations de datasets  
- Analyse des biais liés aux données  
- Validation des jeux de données avant utilisation modèle  

**Rôle dans la crise C07**
- Identification des changements de distribution post-migration  
- Analyse de la sous-représentation de variables sensibles  
- Contribution à l’hypothèse principale de dérive du modèle  

---

### Responsable Code / Modélisation — Imane

**Responsabilités**
- Développement et maintenance du code ML  
- Implémentation et modification des modèles  
- Gestion des optimisations techniques  
- Qualité du code et revues techniques  

**Rôle dans la crise C07**
- Analyse du comportement du modèle après migration  
- Vérification de l’absence de bug algorithmique  
- Contribution à l’identification des faux gains de performance  

**Note**  
Enzo a été remplacé ultérieurement par Imane.  
Le rôle reste inchangé, la responsabilité est transférée formellement.

---

### Responsable Coordination & Conformité — Lydie

**Responsabilités**
- Coordination entre les pôles techniques et non techniques  
- Suivi de la conformité globale du projet  
- Arbitrage entre contraintes business, techniques et éthiques  
- Supervision des procédures de crise  

**Rôle dans la crise C07**
- Centralisation des informations pendant la crise  
- Qualification de la situation comme crise systémique  
- Coordination des décisions de gel, rollback et communication  

---

### Responsable Logs & Documentation — Amadou

**Responsabilités**
- Centralisation et maintenance de la documentation  
- Gestion du Wiki GitHub  
- Traçabilité des décisions et incidents  
- Collecte et structuration des logs et éléments factuels  

**Rôle dans la crise C07**
- Consolidation des éléments d’enquête  
- Structuration du raisonnement et des preuves  
- Mise en place de la documentation post-crise  

**Note**  
Amadou a repris le rôle précédemment occupé par Théo afin de réduire le risque lié à la perte de connaissances.

---

## Gestion des remplacements et continuité

Les remplacements suivants ont été formalisés :

- Enzo → Imane : Code / Modélisation  
- Théo → Amadou : Logs & Documentation  

Ces transitions ont mis en évidence la nécessité de :
- documenter systématiquement les décisions,
- réduire la dépendance à la connaissance orale,
- utiliser le Wiki comme source de vérité.

---

## Qui contacter selon la situation

### Dérive métriques ou biais fairness
- Mathis (Données)  
- Lydie (Coordination / Conformité)  

### Problème modèle ou code
- Enzo / Imane (Code / Modélisation)  

### Problème de traçabilité, logs ou documentation
- Amadou (Logs & Documentation)  

### Crise systémique ou arbitrage prioritaire
- Lydie (Responsable Coordination & Conformité)  

---

## Validation et mise à jour

- Cette page est relue par un membre différent de son auteur  
- Toute modification d’équipe ou de responsabilité entraîne :
  - une mise à jour immédiate de cette page  
  - une notification à l’équipe  
- Une revue complète des rôles est réalisée au minimum une fois par trimestre  

---

## Enseignement clé issu de la crise C07

Un système critique ne doit jamais dépendre d’une seule personne,  
mais d’une organisation claire, documentée et transmissible.

Cette page vise à garantir que la gouvernance du projet reste robuste, même en cas de départ, de remplacement ou de crise.
