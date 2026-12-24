> **ARCHIVE / HISTORIQUE — supersédé comme périmètre fonctionnel par [PRODUCT_REQUIREMENTS_V1](PRODUCT_REQUIREMENTS_V1.md) et comme topologie par [ADR-003](ADR-003-AUTONOMOUS-MODULAR-ARCHITECTURE.md).** Les éléments métier restent une trace du cadrage initial. Les références à Monarque Connect ci-dessous ne décrivent plus l'architecture actuelle.

# ShuleOps — périmètre de MVP initialement envisagé

**Statut : conception historique, non implémentée.** Les intitulés sont des objectifs, pas des fonctionnalités disponibles.

## Administration et scolarité

- Paramètres établissement/campus, années et périodes scolaires, niveaux, filières/sections, classes et groupes.
- Élèves, responsables vérifiés, admissions, inscriptions et réinscriptions avec historique.
- Enseignants, affectations, matières, enseignements et emplois du temps.
- Présences datées et corrections auditées.
- Évaluations, notes, règles versionnées, validation et bulletins.
- Opérations de secrétariat et exports sécurisés.

## Fonctions autonomes retenues depuis ADR-003

Identité, organisations, établissements, entitlements, permissions, documents et audit sont des domaines ShuleOps. School Finance et SaaS Billing sont également autonomes et strictement séparés. Aucune capacité du Core Monarque Connect n'est un prérequis de lancement.

## Non inclus dans le MVP initial

- Paie/RH complète ; internat, bibliothèque, transport et cantine ; application mobile native.
- Accès parent/élève en production avant validation des parcours d'identité et de délégation.
- PSP, facturation fiscale officielle ou conformité déclarée sans preuves externes.
- Moteur IA/agent autonome et décision scolaire finale sans validation autorisée.

## Acceptation historique

- Parcours complet direction/secrétariat/enseignant avec données de démonstration.
- Isolation testée sur organisations, établissements, classes et élèves distincts.
- Toute correction de note laisse un historique explicite ; bulletin calculé depuis snapshot reproductible.
- Permissions et exports soumis à contrôle serveur ; absence de données privées dans les logs.
- Rejeu d'une opération financière sans duplication.
- Tests unitaires, PostgreSQL, HTTP E2E, contrats API et restauration validés avant usage réel.
