# ADR-003 — Architecture autonome et stratégie de bases de données

**Date :** 2026-12-23  
**Statut : ADOPTÉ**

## Décision

ShuleOps est un système entièrement autonome, sans dépendance fonctionnelle à Monarque Connect.

Le déploiement initial est un **monolithe modulaire** :

- une application backend ;
- une base PostgreSQL ShuleOps ;
- une identité et une authentification propres ;
- des rôles et permissions propres ;
- une finance scolaire et une facturation SaaS propres ;
- des modules métier séparés par frontières de code ;
- des événements internes et une outbox ;
- une activation module par module et établissement par établissement.

## Stratégie de données

Chaque module n'a pas sa propre base physique au départ. Tous les modules utilisent une base PostgreSQL commune, avec séparation logique stricte :

- tables et migrations organisées par module ;
- domaine propriétaire clairement défini ;
- accès aux données uniquement par les services publics du module ;
- aucun accès direct aux repositories privés d'un autre module ;
- isolation par organisation, établissement, unité scolaire et contexte académique ;
- transactions locales contrôlées ;
- audit des mutations sensibles.

Le stockage des documents et fichiers est séparé de PostgreSQL dans un stockage objet compatible S3.

## Activation progressive

Un établissement peut utiliser ShuleOps avant la fin du produit complet. Chaque module livré doit inclure règles métier, API, interface, permissions, migrations, audit, tests, documentation, critères de recette et activation/désactivation par établissement.

Un module désactivé ne doit exposer ni ses écrans ni ses routes métier. Les jobs et événements doivent également respecter son état.

## Raisons

Cette décision permet un déploiement simple, des transactions locales fiables, une maintenance adaptée à la phase initiale, une commercialisation progressive, des retours d'établissements réels, une réduction de la complexité opérationnelle et une extraction future fondée sur des mesures réelles.

Créer une base physique par module maintenant introduirait trop tôt la complexité des transactions distribuées, de la synchronisation, des sauvegardes multiples et de la réconciliation.

## Évolution future

Une extraction vers une base dédiée et éventuellement un microservice pourra être décidée uniquement après preuves concernant la charge réelle, les besoins de disponibilité, les limites de montée en charge, l'indépendance du module, le coût opérationnel et la capacité à maintenir des contrats versionnés.

## Conséquences obligatoires

- Ne pas créer une base par module dans la première version.
- Ne pas mélanger finance scolaire et facturation SaaS dans les mêmes agrégats métier.
- Ne pas créer de service d'authentification externe dépendant d'un autre produit.
- Ne pas créer de microservice avant un ADR spécifique fondé sur des mesures.
- Préserver les frontières de modules dès la première ligne de code.
- Les modules sont fonctionnellement exploitables séparément, mais ne sont pas indépendamment déployables dans la topologie initiale.

## Décisions complémentaires

Les ADR-004 à ADR-011 détaillent les contraintes nécessaires à l'application de cette décision : frontières et contrats, tenancy, identité, événements, finance, offline, sécurité et exploitation. Leur ordre de lecture et leur statut sont maintenus dans [ADR-INDEX.md](ADR-INDEX.md).
