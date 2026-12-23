# Programme exécutable de réalisation — ShuleOps autonome

**Statut : plan de livraison progressive d'un monolithe modulaire.**

## Méthode

ShuleOps est une application autonome avec NestJS/TypeScript/PostgreSQL/Prisma, API REST OpenAPI, migrations additives, outbox événementielle, fixtures synthétiques, tests et CI. Aucun module ne dépend d'un dépôt ou d'une base externe pour fonctionner en production.

## Lots exploitables

| Lot | Version exploitable | Contenu |
|---|---|---|
| S0 | Fondations | identité, établissements, permissions, activation, audit, workflows et documents |
| S1 | Scolarité essentielle | années, programmes, niveaux, classes, personnes, élèves, responsables et inscriptions |
| S2 | Fonctionnement quotidien | personnel, matières, affectations, horaires, présences et retards |
| S3 | Pédagogie | cours, devoirs, évaluations, barèmes, résultats et bulletins |
| S4 | Admissions et documents | candidatures, transferts, attestations, QR et exports |
| S5 | Finance scolaire | frais, échéanciers, paiements, reçus, remises, dettes et remboursements |
| S6 | Portails et communication | direction, secrétariat, enseignants, parents, élèves et notifications |
| S7 | Université | facultés, parcours, UE/EC, crédits, jurys et relevés |
| S8 | Migration et opérations | imports, offline borné, sauvegardes, restauration et observabilité |
| S9 | Pilotes | établissements pilotes à Kolwezi puis Lubumbashi |

Chaque lot est une version potentiellement exploitable et commercialisable. La fin du produit complet n'est pas nécessaire pour utiliser les versions précédentes.

## Première PR de développement

La première PR de code doit créer le socle S0 : structure NestJS modulaire, configuration, PostgreSQL/Prisma, organisations, établissements, contexte tenant, utilisateurs, sessions, authentification, rôles, permissions, activation des modules, audit, OpenAPI, fixtures, tests d'isolation et CI.

La PR suivante pourra commencer S1 avec `AcademicYear`, `ProgramVersion`, `SchoolUnit`, `ClassGroup`, `Person`, `LearnerIdentity`, `GuardianLink` et `Enrollment`.

## Règles de preuve

Chaque module doit fournir code, migration, OpenAPI, permissions, audit, fixtures, tests unit/integration/e2e, tests négatifs inter-tenant, documentation et gate de disponibilité. Un module désactivé ne doit exposer ni ses écrans ni ses routes métier.

## Tests transversaux prioritaires

1. Isolation complète de deux établissements.
2. Une personne avec plusieurs rôles et contextes.
3. Élève sans compte et responsables révocables.
4. Inscription et transfert avec historique.
5. Présence corrigée avec audit.
6. Notes versionnées et bulletins reproductibles.
7. Aucun accès à un module désactivé.
8. Paiement rejoué sans double écriture.
9. Exports sans fuite inter-tenant.
10. Sauvegarde et restauration vérifiées.