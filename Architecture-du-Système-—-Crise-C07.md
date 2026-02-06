## Objectif

Cette page décrit l’architecture du système **telle qu’elle existait au moment de la crise C07**, afin d’expliquer **où la dérive est apparue**, **comment elle s’est propagée**, et **pourquoi elle n’a pas été détectée immédiatement**.

L’objectif n’est pas de présenter une architecture idéale, mais de documenter **le fonctionnement réel du système lors de l’incident**.

---

## Vue d’ensemble du pipeline

Le système repose sur un pipeline continu :

**Données → Feature Engineering → Modèles → Métriques → Décisions en production**

La crise C07 ne résulte pas d’une panne technique, mais d’une **dérive progressive à travers plusieurs couches de ce pipeline**.

---

## 1. Données (point de départ de la crise)

- Migration d’un dataset legacy vers un nouveau dataset
- Changements de distribution des données d’entrée
- Données manquantes et sous-représentation de certaines variables sensibles
- Validation technique rapide de la migration
- Absence de revalidation globale du comportement des modèles et des métriques fairness

**Impact :**  
La migration a modifié l’environnement statistique du modèle sans déclencher de mécanisme de blocage.

---

## 2. Feature Engineering

- Introduction de nouvelles variables issues du nouveau dataset
- Absence de garde-fous bloquants sur les distributions des features
- Certaines variables sensibles sont devenues indirectement plus influentes

**Impact :**  
Le pipeline produit des données cohérentes techniquement, mais **déséquilibrées d’un point de vue éthique**.

---

## 3. Modèles de Machine Learning

- Modèles stables techniquement (pas de bug, pas d’erreur de calcul)
- Performances globales en apparente amélioration
- Adaptation automatique du modèle à la nouvelle distribution des données

**Impact :**  
Le modèle fonctionne correctement, mais **change de logique décisionnelle**, amplifiant des biais existants.

---

## 4. Métriques et Gouvernance

- Coexistence de métriques techniques, métier et fairness
- Optimisations orientées performance
- Fairness surveillée mais non bloquante
- Gains de performance apparents masquant une dégradation qualitative

**Impact :**  
Le système de métriques n’a pas joué son rôle d’alerte précoce.

---

## 5. Environnements et Monitoring

- Environnement de test non représentatif de la production
- Tests de non-régression et de fairness non bloquants
- Décalage entre validation CI et comportement réel en production

**Impact :**  
Les dérives n’ont été détectées qu’après impact réel sur les utilisateurs.

---

## Synthèse — Origine architecturale de la crise C07

La crise C07 est due à la combinaison des facteurs suivants :

- Migration de données sans revalidation systémique
- Pipeline de features sans garde-fous éthiques forts
- Modèle adaptatif à un environnement biaisé
- Métriques optimisées masquant la dérive
- Tests et environnements insuffisamment représentatifs

---

## Enseignement clé

> Une architecture peut être techniquement correcte tout en produisant des décisions injustes si la gouvernance des données, des métriques et de la fairness n’est pas intégrée comme un composant central du système.

La crise C07 a conduit à considérer la gouvernance éthique et la validation post-migration comme des **éléments structurants de l’architecture**, et non comme des contrôles secondaires.
