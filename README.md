# ShuleOps O.R.I.E.N.T.

> **Statut : cadrage architectural — aucun module scolaire fonctionnel n'est encore déclaré implémenté.**

ShuleOps est une plateforme propriétaire autonome de gestion scolaire et universitaire, de la maternelle à l'enseignement supérieur, pour établissements publics, privés et internationaux selon des profils de cursus vérifiés.

## Architecture retenue

ShuleOps est un **monolithe modulaire autonome**. Il possède son backend, sa base PostgreSQL, ses comptes et sessions, ses organisations, établissements, permissions, domaines scolaires, School Finance et SaaS Billing. Aucune dépendance fonctionnelle ou runtime à Monarque Connect n'est requise.

Les modules sont séparés par ownership des données, contrats publics, migrations et tests. Ils ne sont pas indépendamment déployables dans la topologie initiale. Les microservices et bases dédiées nécessitent un ADR et des preuves opérationnelles.

## API-first et méthode de développement

Toute capacité métier est accessible par API et documentée par OpenAPI. Chaque module est livré entièrement — backend, frontend, tests, documentation et recette — avant le démarrage du module suivant.

- [Playbook universel de développement](docs/DEVELOPMENT-PLAYBOOK.md)
- [Feuille de route séquentielle des modules](docs/IMPLEMENTATION-ROADMAP.md)
- [Catalogue des modules](docs/MODULE-CATALOG.md)
- [Plan d'exécution et quality gates](docs/EXECUTION-PLAN-AND-QUALITY-GATES.md)
- [Spécification du socle S0](docs/S0-FOUNDATION-SPEC.md)

## Documents d'architecture

- [Index des ADR](docs/ADR-INDEX.md)
- [Architecture complète](docs/ARCHITECTURE.md)
- [ADR-003 — autonomie et stratégie de données](docs/ADR-003-AUTONOMOUS-MODULAR-ARCHITECTURE.md)
- [ADR-004 — frontières et contrats](docs/ADR-004-MODULE-BOUNDARIES-AND-CONTRACTS.md)
- [ADR-005 — multi-tenancy et isolation](docs/ADR-005-MULTITENANCY-AND-DATA-ISOLATION.md)
- [ADR-006 — identité et autorisation](docs/ADR-006-IDENTITY-AND-AUTHORIZATION.md)
- [ADR-007 — événements et outbox](docs/ADR-007-DOMAIN-EVENTS-OUTBOX-AND-JOBS.md)
- [ADR-008 — finance et idempotence](docs/ADR-008-FINANCE-AND-IDEMPOTENCY.md)
- [ADR-009 — synchronisation offline](docs/ADR-009-OFFLINE-SYNCHRONIZATION.md)
- [ADR-010 — sécurité, confidentialité et audit](docs/ADR-010-SECURITY-PRIVACY-AND-AUDIT.md)
- [ADR-011 — opérations et résilience](docs/ADR-011-OPERATIONS-AND-RELIABILITY.md)
- [Exigences métier V1](docs/PRODUCT_REQUIREMENTS_V1.md)
- [Gates de release](docs/RELEASE-GATES.md)

## Règle de disponibilité

Une fonction n'est déclarée disponible qu'après code, migration, permissions, tests, audit, documentation, recette métier et preuve de déploiement lorsque cela est requis. Le statut documentaire ne vaut pas implémentation.
