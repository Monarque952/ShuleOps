# Programme exécutable — ShuleOps autonome

**Statut : plan de livraison progressive ; aucun lot déclaré livré par ce document.**

## Méthode

Application autonome NestJS/TypeScript/PostgreSQL/Prisma, API REST/OpenAPI, migrations additives, outbox, fixtures synthétiques, tests et CI. Aucun module ne dépend d'un dépôt ou d'une base externe pour fonctionner.

## Ordre de livraison recommandé

| Lot | Contenu | Gate de sortie |
|---|---|---|
| S0 — Architecture exécutable | bootstrap, configuration, health/readiness, logs, erreurs, OpenAPI, CI | build reproductible, configuration sûre |
| S1 — Sécurité et tenancy | comptes/sessions, organisations, établissements, contexte, permissions, isolation | tests négatifs inter-tenant et sessions |
| S2 — Fondations opérationnelles | activation modules, audit, documents privés, outbox, jobs | tests de révocation, accès fichier et reprise outbox |
| S3 — Scolarité essentielle | programmes, années, niveaux, classes, personnes, apprenants, responsables, inscriptions | parcours école pilote de bout en bout |
| S4 — Fonctionnement quotidien | personnel, matières, affectations, horaires, présence par séance | tests de conflits, corrections et audit |
| S5 — Pédagogie | évaluations, barèmes versionnés, résultats, bulletins | tests multi-profils, publication et versionnage |
| S6 — Admissions et documents | candidatures, transferts, attestations, QR et exports | tests de provenance et anti-divulgation |
| S7 — School Finance | frais, échéances, encaissements, reçus, remises, dettes et remboursements | idempotence, concurrence et rapprochement |
| S8 — Portails et communication | direction, secrétariat, enseignants, familles, notifications | tests d'audience et consentement |
| S9 — Université | facultés, parcours, UE/EC, crédits, jurys et relevés | parcours LMD validé |
| S10 — Offline et opérations | imports, synchronisation bornée, sauvegardes, restauration, observabilité | tests de conflit, restauration et charge |
| S11 — Pilotes | écoles pilotes à Kolwezi puis Lubumbashi | go/no-go produit, sécurité et support |

## Première PR applicative

Créer le socle S0 sans créer des modules métier vides. Puis S1 avec authentification autonome et isolation vérifiée. Aucune donnée réelle d'élève avant les gates de confidentialité et de sécurité.

## Critères de preuve par module

Code, migration, OpenAPI, permissions, audit, fixtures synthétiques, tests unit/integration/e2e, tests négatifs inter-tenant, documentation, métriques et recette métier. Une interface masquée ne remplace pas le refus serveur d'une route ou d'un job.

## Tests transversaux prioritaires

1. Isolation complète de deux organisations et de deux établissements.
2. Une personne avec plusieurs rôles/contextes.
3. Élève sans compte et responsables révocables.
4. Inscription, réinscription et transfert avec historique.
5. Présence corrigée avec audit.
6. Notes versionnées et bulletins reproductibles.
7. Aucun accès à un module désactivé.
8. Paiement rejoué et concurrent sans double écriture.
9. Exports et documents sans fuite inter-tenant.
10. Outbox/jobs après crash et retry.
11. Synchronisation offline avec conflit.
12. Sauvegarde/restauration DB + stockage objet.

## Règle de statut

Un lot est NOT_STARTED, IN_PROGRESS, BLOCKED, READY_FOR_REVIEW ou ACCEPTED. ACCEPTED exige commit, version, rapport de tests et recette. Une CI verte ne prouve ni production readiness ni conformité légale.
