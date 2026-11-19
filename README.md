# ShuleOps O.R.I.E.N.T.

> **Statut : cadrage initial — aucun module scolaire n'est encore implémenté.**

ShuleOps O.R.I.E.N.T. est une plateforme **propriétaire de gestion scolaire** en construction. Son domaine académique (élèves, classes, inscriptions, enseignements, évaluations, présences, bulletins, relations avec les responsables) sera développé spécifiquement pour ShuleOps, sans ERPNext ni Frappe Education.

## Architecture prévue

- **ShuleOps** : règles et modèles pédagogiques, services et interfaces scolaires, tests et contrats d'intégration.
- **Monarque Connect** : Core transactionnel partagé, actuellement source de vérité pour les organisations, établissements, identités internes, autorisations communes, finance canonique, documents financiers et événements.
- **Frontière** : API et contrats versionnés. Aucun fork du Core, aucun accès direct à sa base, aucun second ledger financier.
- **Produit SHULEOPS** : **non enregistré** dans le catalogue du Core à la date de référence; son intégration et ses droits restent à développer et valider.
- **Parents et élèves** : accès futur sous réserve d'un mécanisme d'identité et de relations vérifiées, non présumé livré.

Le mode d'hébergement du service académique est une **décision proposée, non encore validée** : voir [ADR-001](docs/ADR-001-ARCHITECTURE.md).

## Démarrer

1. **Lire d'abord le [cadrage métier V1 consolidé](docs/PRODUCT_REQUIREMENTS_V1.md), [sa traçabilité Q01–44](docs/TRACEABILITY-ANSWERS-01-44.md) et l'[ADR-002](docs/ADR-002-EDUCATION-DOMAIN-AND-TENANCY.md).** L'ancienne [note de cadrage MVP](docs/SCOPE-MVP.md) demeure historique.
2. Lire le [plan d'exécution et ses gates](docs/EXECUTION-PLAN-AND-QUALITY-GATES.md) et les [demandes au Core (lecture seule)](docs/CORE-CHANGE-REQUESTS-READ-ONLY.md).
3. Respecter les [contrats Core](docs/INTEGRATION-CORE.md), les [règles de confidentialité](docs/SECURITY-PRIVACY.md) et le [registre des sources](docs/RESEARCH-AND-VALIDATION-REGISTER.md).
4. Suivre [AGENTS.md](AGENTS.md) pour toute tâche confiée à Codex et [CONTRIBUTING.md](CONTRIBUTING.md) pour les changements.
5. Les jalons de la [recette](docs/RELEASE-GATES.md) conditionnent les déclarations de disponibilité.

**Ce dépôt n'est pas une application exécutable à ce stade.** Il ne contient ni serveur scolaire déployé, ni migration de base académique, ni intégration runtime validée.

## Références du Core auditées (lecture seule)

- [Monarque Connect](https://github.com/jupi-z/Monarque-Connect), branche `main`, référence examinée `9572010106f365e4a821808657e8263a5441b2aa` au 19 novembre 2026.
- [Architecture de partage du Core, ADR-039](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/104_ADR_039_SHARED_COMMERCE_CORE_ZAMUREK.md).
- [Entitlements par produit](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/116_C1_PRODUCT_CATALOG_AND_ENTITLEMENTS_CONTRACT.md).
- [Contrats API pour un frontend pilote](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/150_C8_BACKEND_TO_FRONTEND_PILOT_HANDOFF.md).

> **Restriction actuelle :** ne faire **aucun changement** dans le dépôt Monarque Connect. Toute extension future du Core sera spécifiée ici et soumise séparément à autorisation explicite.

## Propriété et licences

Projet privé et propriétaire. Voir [LICENSE](LICENSE), [NOTICE](NOTICE) et son dossier [IP-006 dans Ameno-IP-Vault](https://github.com/jupi-z/Ameno-IP-Vault/tree/main/ownership/shuleops). Les notices concernent les créations originales et n'affectent pas les droits préexistants des tiers. Aucun contrat d'exploitation n'est présumé signé. L'ancien dépôt `jupi-z/orient` reste distinct.

## Spécifications complémentaires

- [Dossier académique et compte unique](docs/IDENTITY-ROLE-LEARNER-RECORD.md)
- [Domaines et politiques pédagogiques](docs/ACADEMIC-DOMAIN-AND-POLICIES.md)
- [Permissions et approbations](docs/PERMISSIONS-AND-WORKFLOWS.md)
- [Admissions, transferts et documents](docs/ADMISSIONS-TRANSFERS-DOCUMENTS.md)
- [Finances, abonnements et conformité](docs/FINANCE-BILLING-AND-COMPLIANCE.md)
- [Import, hors ligne et exploitation](docs/MIGRATION-OFFLINE-OPERATIONS.md)

**Règle durable :** les documents décrivent une **cible** ; la réalité du code et les preuves de tests font autorité pour la disponibilité.
