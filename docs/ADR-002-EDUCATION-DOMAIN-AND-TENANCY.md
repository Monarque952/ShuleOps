> **STATUT HISTORIQUE — SUPERSEDED.** L'orientation du 19/11/2026 décrivait Monarque Connect comme Core souverain pour l'identité, la tenancy, les entitlements et la finance. Elle est remplacée par ADR-003 adopté le 23/12/2026 et ADR-004 à ADR-011. Les éléments métier encore valides sont repris dans le catalogue des modules et les spécifications actuelles. Les références au Core comme autorité runtime ne sont plus applicables.

# ADR-002 — Topologie scolaire, multi-tenancy et frontières du Core

**Date d'origine :** 2026-11-19  
**Statut d'origine :** ADOPTÉ COMME ORIENTATION PRODUIT — décision historique supersédée.

## Décision actuelle

ShuleOps est un produit autonome. Il possède ses propres comptes et sessions, organisations et établissements, rôles et permissions, données scolaires, finance scolaire et facturation SaaS. Il ne dépend pas du dépôt, de la base ou des API de Monarque Connect pour fonctionner.

La hiérarchie multi-tenant actuelle est définie dans [ADR-005](ADR-005-MULTITENANCY-AND-DATA-ISOLATION.md). Les règles d'identité et d'accès sont définies dans [ADR-006](ADR-006-IDENTITY-AND-AUTHORIZATION.md). Les frontières de modules sont définies dans [ADR-004](ADR-004-MODULE-BOUNDARIES-AND-CONTRACTS.md).

## Éléments métier conservés

- Une organisation peut gérer plusieurs établissements.
- Un établissement peut contenir plusieurs unités scolaires et cycles.
- Les groupes, classes, sections, facultés et départements ne deviennent pas des tenants par défaut.
- Les données académiques sont isolées par organisation, établissement, unité et période.
- Un même individu peut avoir plusieurs rôles et affiliations simultanés.
- Un élève peut exister sans compte de connexion.
- Le partage d'un dossier entre écoles nécessite autorisation et traçabilité.
- Les profils de programmes RDC et internationaux sont versionnés et ne sont pas convertis automatiquement.

Les anciennes propositions d'intégration au Core restent archivées pour référence et ne constituent ni une dépendance ni une autorisation de modification d'un autre dépôt.
