## Objectif

Cette page documente les **décisions techniques structurantes** ayant conduit à la crise C07, ainsi que les **arbitrages correctifs** pris suite à l’incident.

L’objectif est de rendre ces décisions **traçables, compréhensibles et auditables**, afin d’éviter toute dépendance à une connaissance orale ou implicite.

---

## Principe de documentation

Chaque décision est documentée selon le format suivant :
- Contexte
- Décision prise
- Alternatives considérées
- Risques identifiés
- Mesures de contrôle

---

## Décision 1 — Migration du dataset legacy vers un nouveau dataset

**Contexte**  
Le dataset legacy présentait des limites connues (qualité, couverture). Un nouveau fournisseur a été intégré pour améliorer la richesse des données.

**Décision prise**  
Migration complète vers le nouveau dataset, avec validation technique rapide.

**Alternatives considérées**
- Migration progressive
- Double run legacy / nouveau dataset
- Report de la migration

**Risques identifiés**
- Changement de distribution des données
- Sous-représentation de certaines variables sensibles
- Dérive du comportement des modèles

**Mesures de contrôle (initiales)**
- Tests techniques standards  
**Limite identifiée** : absence de tests fairness bloquants et de revalidation globale.

---

## Décision 2 — Maintien du modèle après migration des données

**Contexte**  
Les modèles existants présentaient de bonnes performances globales après migration.

**Décision prise**  
Maintien du modèle sans réentraînement immédiat.

**Alternatives considérées**
- Réentraînement systématique
- Recalibrage des seuils
- Suspension temporaire des décisions automatisées

**Risques identifiés**
- Adaptation du modèle à des biais de données
- Dégradation de la généralisation
- Décisions injustes pour certains groupes

**Mesures de contrôle**
- Monitoring des métriques globales  
**Limite identifiée** : surveillance fairness non bloquante.

---

## Décision 3 — Optimisation et ajustement des métriques

**Contexte**  
Un besoin d’amélioration des performances et de la lisibilité business des métriques a été identifié.

**Décision prise**  
Introduction d’optimisations et d’ajustements métriques orientés performance.

**Alternatives considérées**
- Maintien de métriques strictement techniques
- Séparation stricte technique / business / éthique
- Gel des métriques pendant la période de migration

**Risques identifiés**
- Masquage de dérives qualitatives
- Faux gains de performance
- Retard de détection des biais

**Mesures de contrôle**
- Surveillance post-déploiement  
**Limite identifiée** : métriques fairness non prioritaires.

---

## Décision 4 — Validation des modèles et déploiement

**Contexte**  
Les environnements de test existants permettaient une validation rapide avant mise en production.

**Décision prise**  
Déploiement basé sur des tests de non-régression techniques.

**Alternatives considérées**
- Environnement de staging représentatif
- Tests fairness bloquants
- Validation croisée sur sous-ensembles sensibles

**Risques identifiés**
- Décalage entre validation et comportement réel en production
- Détection tardive des incidents

**Mesures de contrôle**
- Monitoring en production  
**Limite identifiée** : tests insuffisants avant impact utilisateur.

---

## Décisions correctives suite à la crise C07

Suite à l’incident, les décisions suivantes ont été actées :

- Gel des déploiements automatiques
- Rollback vers le dernier modèle fair et stable
- Désactivation des optimisations masquant les dérives
- Séparation stricte des métriques (technique / business / éthique)
- Mise en place de tests fairness bloquants
- Revalidation systémique après toute migration de données

---

## Enseignement clé

> La crise C07 montre que des décisions techniques raisonnables prises isolément peuvent devenir critiques lorsqu’elles ne sont pas gouvernées de manière systémique.

Cette page constitue une référence pour éviter la répétition de ces arbitrages sans garde-fous explicites.
