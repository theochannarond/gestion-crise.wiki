# Contexte de la crise C07

La crise C07 a été déclenchée suite à la migration d’un dataset legacy vers un nouveau fournisseur, combinée à des optimisations des métriques orientées performance et à une pression organisationnelle accrue.
Bien que la migration ait été techniquement validée, elle a entraîné :

-des changements de distribution des données,

-une sous-représentation de certaines variables sensibles,

-une amplification de biais existants,

-et une violation explicite des standards internes de fairness.

L’incident du 15 janvier 2024 marque le moment où ces dérives ont eu un impact réel en production, rendant la situation visible dans les métriques, les décisions utilisateurs et l’historique Git.

Cette page documente comment la crise a été gérée, quelles décisions ont été prises, et le cadre à appliquer si une situation similaire se reproduit.

## Déclenchement officiel de la crise

La crise C07 a été déclarée lorsque les signaux suivants ont été observés simultanément :

-Écart persistant entre métriques de validation et métriques production

-Augmentation mesurée du disparate impact et du false negative rate pour certains groupes

-Dépassement des seuils internes de fairness

-Changement du comportement du modèle sans modification fonctionnelle explicite

-Réactions correctives visibles dans les commits Git (post-incident)

Décision clé :

-La situation a été qualifiée de crise systémique, et non de bug ponctuel.

## Gestion de la crise — Phase 1 : Contention immédiate (0–6h)
### Objectif

-Empêcher toute nouvelle décision injuste et stopper l’aggravation de l’impact.

### Actions appliquées

-Gel immédiat des déploiements automatiques

-Suspension des optimisations orientées uniquement performance

-Rollback vers le dernier modèle identifié comme fair et stable

-Désactivation temporaire des mécanismes contribuant à l’amplification des biais


### Arbitrage assumé

La stabilité et l’équité ont été priorisées sur la performance business à court terme.

Cette décision a été prise en pleine connaissance du coût opérationnel, considéré comme acceptable au regard du risque éthique et réglementaire.

## Gestion de la crise — Phase 2 : Analyse ciblée (6–24h)

### Objectif

Comprendre précisément pourquoi un modèle techniquement fonctionnel est devenu injuste.

### Axes d’investigation appliqués
**Données**

-Audit du dataset post-migration

-Identification des changements de distribution

-Analyse de la représentation des variables sensibles

-Vérification de l’absence de nouvelles fuites temporelles

**Modèle**

-Comparaison du comportement avant / après migration

-Analyse des erreurs par groupe

-Identification des mécanismes de compensation du modèle

**Métriques**
Séparation explicite :

-métriques techniques,

-métriques métier,

-métriques éthiques

Vérification que les gains observés n’étaient pas des faux gains

### Conclusion intermédiaire

Le modèle fonctionnait correctement d’un point de vue technique, mais sa généralisation et son équité étaient dégradées.


## Gestion de la crise — Phase 3 : Correction systémique (24–48h)
### Objectif
Corriger durablement le système, pas uniquement le modèle.

### Actions mises en œuvre

**Assainissement technique**

-Audit complet des datasets

-Rééquilibrage des populations sensibles

-Versioning strict des données

-Suppression des optimisations masquant les dérives


**Gouvernance des métriques**

Séparation stricte entre :

-performance technique,

-performance business,

-performance éthique


Règle formelle :

aucune PR ne peut améliorer une métrique en dégradant les autres


### Validation

Tests de non-régression obligatoires

Tests fairness bloquants

Comparaisons sur sous-ensembles contrôlés

Validation sur environnement représentatif


## Rôle de l’organisation dans la crise


La crise C07 a mis en évidence que le problème n’était pas uniquement technique.


Facteurs organisationnels identifiés :

-perte de connaissance clé,

-pression business supérieure à la qualité,

-revues expéditives,

-documentation insuffisante.

### Décision structurante

La crise a été traitée comme un échec de gouvernance, pas comme une erreur individuelle.