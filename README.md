# ShuleOps O.R.I.E.N.T.

> **Statut : cadrage architectural — aucun module scolaire fonctionnel n'est encore implémenté.**

ShuleOps est une plateforme propriétaire autonome de gestion scolaire et universitaire, couvrant progressivement tous les niveaux d'enseignement.

## Architecture retenue

ShuleOps est un **monolithe modulaire autonome**, sans dépendance fonctionnelle à Monarque Connect : backend, base PostgreSQL, identité, permissions, finance et facturation lui appartiennent.

Le système est conçu pour être utilisable progressivement : chaque module livré doit être complet et exploitable sans attendre la fin des autres modules.

L'architecture complète et ses graphiques sont dans [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Priorité de développement

Le premier développement sera le **socle de fondations**, puis la **Scolarité essentielle** : identité, établissements, permissions, activation, audit, années, programmes, classes, élèves, responsables, inscriptions, personnel, présences, évaluations et premiers bulletins.

Cette première tranche doit déjà être utilisable par une école pilote.

## Documentation

- [Architecture complète et graphiques](docs/ARCHITECTURE.md)
- [Exigences métier V1](docs/PRODUCT_REQUIREMENTS_V1.md)
- [Identité, rôles et dossier apprenant](docs/IDENTITY-ROLE-LEARNER-RECORD.md)
- [Domaines et politiques pédagogiques](docs/ACADEMIC-DOMAIN-AND-POLICIES.md)
- [Admissions, transferts et documents](docs/ADMISSIONS-TRANSFERS-DOCUMENTS.md)
- [Finances et conformité](docs/FINANCE-BILLING-AND-COMPLIANCE.md)
- [Plan d'exécution et gates](docs/EXECUTION-PLAN-AND-QUALITY-GATES.md)
- [Sécurité et confidentialité](docs/SECURITY-PRIVACY.md)

## Règle de disponibilité

Une fonction n'est déclarée disponible qu'après code, migrations, permissions, tests, audit, documentation et recette métier.