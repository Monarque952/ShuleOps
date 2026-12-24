# ADR-005 — Multi-tenancy et isolation PostgreSQL

**Date :** 2026-12-24  
**Statut : ADOPTÉ POUR LA CONCEPTION ; implémentation et tests requis avant toute donnée réelle.**  
**Dépend de :** ADR-003, ADR-004

## Hiérarchie des périmètres

- Organization : tenant contractant et propriétaire logique des données.
- Establishment : site ou établissement opérationnel rattaché à une organisation.
- SchoolUnit : unité éducative interne (cycle, section, faculté, institut ou département).
- AcademicPeriod : contexte temporel scolaire/universitaire.
- Resource scope : classe, cours, inscription, élève, affectation ou ressource précise.

Ces niveaux ne sont pas interchangeables. Une classe, section ou faculté n'est pas automatiquement un tenant.

Chaque table doit être classée comme TENANT_OWNED, ESTABLISHMENT_SCOPED, SCHOOL_UNIT_SCOPED, GLOBAL_REFERENCE ou PLATFORM_CONTROL dans un registre de données.

## Résolution du contexte

Le client ne peut pas imposer organizationId, establishmentId, rôle ou affectation comme preuve d'autorisation. Le serveur résout le contexte depuis la session et les affiliations actives, puis vérifie la ressource demandée.

Absence, ambiguïté, expiration ou incohérence du contexte = refus. Aucun fallback vers une requête non filtrée.

## Défense en profondeur

1. Autorisation applicative ABAC/RBAC sur chaque opération.
2. Contraintes relationnelles, notamment clés étrangères composites incluant le tenant lorsque pertinent.
3. PostgreSQL Row-Level Security (RLS) pour les tables tenant-owned, après preuve de faisabilité avec Prisma et le pool de connexions.
4. Rôle SQL runtime non propriétaire des tables, non superuser et sans BYPASSRLS.
5. FORCE ROW LEVEL SECURITY lorsque compatible.
6. Contexte tenant défini transactionnellement avec SET LOCAL ou set_config(..., true), puis automatiquement abandonné à la fin de la transaction.
7. Compte de migration distinct du compte applicatif ; accès privilégié explicite et audité.

RLS est une barrière défensive supplémentaire, pas un remplacement de l'autorisation applicative. Les tables globales, jobs système et accès de support ont des politiques distinctes et documentées.

## Tests obligatoires

- Deux organisations indépendantes et deux établissements d'une organisation.
- Connexions réutilisées dans un pool : contexte A puis B sans fuite.
- Absence de contexte : aucune donnée visible et écritures refusées.
- CRUD, relations, recherche, pagination, exports, fichiers, QR, notifications et jobs.
- Tentatives BOLA/IDOR avec identifiants appartenant à un autre tenant.
- Inventaire automatique : aucune table tenant-scoped sans classification, policy et test.
- Vérification que le rôle applicatif ne possède ni rolsuper ni rolbypassrls.

Le support plateforme ne bénéficie pas d'un accès permanent aux contenus scolaires. Toute intervention exceptionnelle exige motif, périmètre, approbation, durée limitée, journalisation et révocation.

## Références

- [OWASP — Multi-Tenant Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Microsoft — PostgreSQL multitenant guidance](https://learn.microsoft.com/en-gb/azure/architecture/guide/multitenant/service/postgresql)
