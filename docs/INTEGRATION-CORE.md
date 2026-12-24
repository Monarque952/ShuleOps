# Intégrations externes et éventuelle fédération avec Monarque Connect

**Statut : aucune intégration runtime ShuleOps ↔ Monarque Connect n'est requise ni déclarée livrée.**

## Principe souverain

ShuleOps fonctionne de manière autonome : authentification, sessions, organisations, établissements, permissions, modules, données scolaires, School Finance et SaaS Billing sont gérés par ShuleOps.

Monarque Connect peut être étudié comme fournisseur externe facultatif de capacités partagées uniquement après mandat distinct, contrat versionné, revue de sécurité et tests de compatibilité. Son indisponibilité ne doit pas empêcher les fonctions autonomes de ShuleOps.

Aucun accès direct à sa base, copie de schéma, dépendance d'identifiants internes ou fallback vers ses entitlements n'est autorisé.

## Ownership ShuleOps

| Donnée / capacité | Autorité actuelle |
|---|---|
| Comptes, sessions, authentification locale | ShuleOps |
| Organization, Establishment, SchoolUnit | ShuleOps |
| Rôles, permissions, affiliations | ShuleOps |
| Élèves, responsables, admissions, inscriptions | ShuleOps |
| Programmes, cours, présence, notes, bulletins | ShuleOps |
| Frais scolaires, encaissements et rapprochement | School Finance ShuleOps |
| Plans, abonnements et facturation ShuleOps | SaaS Billing ShuleOps |
| Documents scolaires et audit | ShuleOps |

## Contrat d'intégration future

Tout adaptateur futur doit documenter :
- objectif et propriétaire de la donnée ;
- autorité source et destination ;
- OpenAPI/schema versionné ;
- authentification, audience, scopes et révocation ;
- timeout, retry, idempotence et corrélation ;
- comportement en panne et mode dégradé ;
- minimisation et classification des données ;
- compatibilité et tests contractuels ;
- conditions de sortie et de suppression.

Une intégration ne transfère jamais la propriété d'un domaine par simple commodité technique.

## Périmètre interdit

Cette documentation n'autorise aucune modification du dépôt Monarque Connect, aucun appel runtime implicite et aucune dépendance à une fonctionnalité non vérifiée. Les anciennes demandes de changement restent historiques et ne sont pas un backlog autorisé.

Voir [ADR-003](ADR-003-AUTONOMOUS-MODULAR-ARCHITECTURE.md) et [ADR-006](ADR-006-IDENTITY-AND-AUTHORIZATION.md).
