# Architecture complète — ShuleOps O.R.I.E.N.

**Architecture retenue : monolithe modulaire autonome.**  
**État au 24/12/2026 : cadrage documentaire ; aucun backend scolaire fonctionnel n'est déclaré livré.**

## 1. Décision et périmètre

ShuleOps est autonome : une application backend, une base PostgreSQL initiale, ses comptes/sessions, son contrôle d'accès, ses données métier, sa finance scolaire et son SaaS Billing. Monarque Connect n'est ni une dépendance runtime ni une autorité nécessaire au fonctionnement du produit. Une fédération ou intégration future est optionnelle et ne peut remplacer les capacités locales obligatoires.

Le mode de déploiement initial est un monolithe modulaire. Les modules sont fonctionnellement séparés, testables et activables par établissement, mais ne sont pas présentés comme indépendamment déployables.

Décisions détaillées : ADR-003 à ADR-011.

## 2. Vue logique

- Clients : web responsive, applications mobiles futures, site public d'établissement et API.
- Edge : CDN/WAF si disponible, reverse proxy, TLS, limitation de débit.
- Application : API NestJS organisée par modules métier.
- Processus : serveur HTTP, workers et tâches planifiées issus du même code et des mêmes contrats.
- Données : PostgreSQL partagé, Redis/cache facultatif, outbox, stockage objet privé, index de recherche éventuel.
- Externes : email, SMS, WhatsApp, OCR, banques et PSP via adaptateurs optionnels.

Une panne d'un fournisseur optionnel ne doit pas rendre indisponible un parcours métier qui ne dépend pas de lui. Aucun paiement n'est confirmé par une réponse client.

## 3. Frontières des modules

Chaque module possède son domaine, cas d'usage, interfaces publiques, persistence, migrations, permissions, événements, tests et documentation. Les autres modules ne consultent ni ses repositories privés ni ses tables directement. Les dépendances sont déclarées et vérifiées par tests d'architecture.

Voir [MODULE-CATALOG.md](MODULE-CATALOG.md) et [ADR-004](ADR-004-MODULE-BOUNDARIES-AND-CONTRACTS.md).

### Organisation interne

Chaque module adopte une séparation pragmatique :
- domain : invariants, entités et règles métier ;
- application : cas d'usage, orchestration et ports ;
- infrastructure : Prisma, PostgreSQL, fournisseurs et adaptateurs ;
- presentation : contrôleurs, DTO, validation et contrats API ;
- tests : unitaires, intégration, contrat et end-to-end.

Ne pas imposer une couche vide lorsqu'elle n'apporte aucune valeur. Les modèles Prisma ne sont pas des contrats publics.

## 4. Tenancy et sécurité des données

Hiérarchie : Organization → Establishment → SchoolUnit → AcademicPeriod → ressource. Chaque table est classée selon son périmètre. Le serveur résout le contexte et vérifie tenant, établissement, unité, affiliation, permission et relation à la ressource.

PostgreSQL RLS est une défense supplémentaire envisagée pour les tables tenant-scoped, à condition de prouver son intégration avec Prisma et le pool de connexions. Le rôle runtime ne doit pas être superuser, propriétaire des tables ni BYPASSRLS. Le contexte tenant doit être transactionnel et fail-closed.

Voir [ADR-005](ADR-005-MULTITENANCY-AND-DATA-ISOLATION.md).

## 5. Identité et autorisation

UserAccount, Person et AcademicAffiliation sont des concepts distincts. Un élève ou responsable peut exister sans compte. Le contrôle d'accès est RBAC + ABAC, vérifié côté serveur sur chaque opération. La fédération OIDC est une option, jamais une condition de fonctionnement.

Voir [ADR-006](ADR-006-IDENTITY-AND-AUTHORIZATION.md) et [PERMISSIONS-AND-WORKFLOWS.md](PERMISSIONS-AND-WORKFLOWS.md).

## 6. Données et intégrité

- Une base PostgreSQL au départ, séparation logique par module.
- Contraintes relationnelles et index adaptés au tenant.
- Migrations détenues par le module propriétaire.
- Transactions locales pour invariants cohérents.
- Outbox transactionnelle pour les événements durables.
- Documents binaires en stockage objet privé, jamais dans les tables métier.
- Audit append-only pour mutations sensibles.
- Sauvegardes chiffrées et restauration testée.

Aucune base physique par module ou microservice sans ADR spécifique et preuves opérationnelles.

## 7. Événements et tâches

La modification métier et l'événement outbox sont écrits dans la même transaction. La livraison est at-least-once ; les consommateurs dédupliquent par eventId et sont idempotents. Les retries sont bornés et les échecs persistants sont visibles et opérables.

Voir [ADR-007](ADR-007-DOMAIN-EVENTS-OUTBOX-AND-JOBS.md).

## 8. Domaines métier

Fondations : identité, sessions, organisations, tenancy, accès, entitlements, audit, documents, notifications et workflows.

Éducation : administration, programmes, personnes/apprenants, responsables, admissions, inscriptions, personnel, affectations, emplois du temps, présences, enseignement, évaluations, résultats, dossiers académiques et université.

Commerce du produit : School Finance et SaaS Billing, séparés en domaines indépendants.

Plateforme : API, événements, jobs, imports/exports, reporting, recherche, i18n et offline contrôlé.

## 9. Activation par établissement

Le droit effectif d'utiliser un module est la conjonction de :
- état de l'organisation et de l'établissement ;
- état du produit/abonnement ;
- entitlement du module ;
- activation de l'établissement ;
- permission de l'utilisateur ;
- contexte et affectation valides.

États de module suggérés : COMING_SOON, AVAILABLE, TRIAL, ACTIVE, SUSPENDED, DISABLED. Les états sont définis côté serveur. Un module désactivé ne doit exposer ni route métier ni écran, et les jobs doivent également refuser les opérations.

## 10. Finance

School Finance et SaaS Billing ne partagent pas leurs agrégats métier. Les montants sont exacts, les écritures confirmées immuables, les commandes idempotentes et les paiements externes vérifiés côté serveur. Les règles de change, taxes, facturation, conservation et conformité restent soumises à revue juridique et comptable locale.

Voir [ADR-008](ADR-008-FINANCE-AND-IDEMPOTENCY.md).

## 11. Offline

La V1 offline est bornée aux brouillons et saisies non publiées. Pas de confirmation financière ni de publication officielle hors ligne. La synchronisation utilise expectedVersion, idempotence, validation serveur et résolution explicite des conflits. Pas de last-write-wins global.

Voir [ADR-009](ADR-009-OFFLINE-SYNCHRONIZATION.md).

## 12. Confidentialité et opérations

Données classées, minimisation, accès tracés, documents privés, QR opaques, politiques de conservation validées juridiquement. Environnements séparés, secrets gérés hors dépôt, métriques, logs sans PII inutile, sauvegardes hors hôte, exercices de restauration et runbooks.

Voir ADR-010 et ADR-011.

## 13. Structure cible

La structure exacte sera ajustée au premier commit applicatif, mais doit préserver les frontières :

    src/
      core/                 # primitives techniques non métier
      modules/
        identity/
        organizations/
        access-control/
        entitlements/
        school-administration/
        programs/
        people/
        guardians/
        admissions/
        enrollment/
        staff/
        timetable/
        attendance/
        teaching/
        assessment/
        academic-records/
        university/
        school-finance/
        saas-billing/
        communication/
        reporting/
        imports/
        exports/
      platform/
        api/
        events/
        jobs/
        storage/
        observability/
      infrastructure/
        database/
        cache/
        messaging/
        payments/
      test/

Cette structure est une cible ; elle ne doit pas être créée vide sans cas d'usage.

## 14. Livraison

Fondations et sécurité avant données réelles ; première tranche scolaire avant extension complète ; chaque module possède une gate. Les étapes, preuves et critères de sortie figurent dans [EXECUTION-PLAN-AND-QUALITY-GATES.md](EXECUTION-PLAN-AND-QUALITY-GATES.md) et [RELEASE-GATES.md](RELEASE-GATES.md).
