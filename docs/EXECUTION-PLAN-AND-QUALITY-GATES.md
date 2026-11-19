# Programme exécutable de réalisation — ShuleOps V1 backend complète

**Statut : plan proposé à exécuter dans ShuleOps; certaines tâches restent bloquées par des extensions Core non autorisées dans ce mandat. Pas de dates ni pourcentages inventés.**

## Méthode de livraison

Monolithe académique modulaire (si ADR-002 confirmé) avec NestJS / TypeScript / PostgreSQL / Prisma par cohérence technique, **sans dupliquer le schéma Core**; séparation en modules métier, OpenAPI versionné, outbox propre au domaine scolaire si nécessaire (pas de double ledger financier), fixtures synthétiques, migrations additives, lint/typecheck/test/build, CI par PR. Changer de stack implique un ADR, pas une intuition.

## Programme par workstream

| Lot | Développement dans ShuleOps | Gate de clôture |
|---|---|---|
| S0 — Contracts & security | Préciser modèles, règles, permissions, acteurs, version OpenAPI, test d'architecture | ADR, maquettes parcours, modèles signés/acceptés et tests contractuels |
| S1 — Base académique | SchoolUnit, programme/version, année, niveau, classe, personne, inscription, responsable, affiliations | Migrations + tests RBAC/ABAC et tenant A/B |
| S2 — Vie scolaire | Admissions, transferts, cas administratifs, documents, présence par cours, calendrier et horaires | Scénarios par niveau + audit/réconciliation |
| S3 — Pédagogie scolaire | Progression maternelle, cours/devoirs, notes, validations, délibérations, bulletins et examens nationaux référencés | Formules versionnées, différentiel et tests K-12 |
| S4 — Universités | UE/EC, crédits, semestres, cours, parcours LMD, rattrapages, jury, relevés, diplomation sous autorité | Test de parcours d'étudiant de l'inscription au relevé |
| S5 — Finances | Grilles de frais et échéances, demandes de facturation et vue consolidée du ledger Core | **BLOQUÉ** jusqu'à contrats Core exécutables et tests d'idempotence |
| S6 — Convergence | Contrats Core, SSO, rôles parents/étudiants, entitlements, réseau B2B opt-in | **BLOQUÉ** jusqu'aux demandes MC-EDU-01…06 |
| S7 — Communication/portails | API des espaces utilisateurs, notifications, parents, admissions publiques, cours et reporting | Permissions + consentement + localisation FR |
| S8 — Migration/ops | Import, offline borné, supervision, sauvegardes, documentation exploitant | Restore, charge métier, sécurité et BOLA |
| S9 — Pilotes | Enrôler 1–2 établissements par catégorie à Kolwezi puis Lubumbashi | Recette par type, data ownership, risques, consentement et go/no-go |

**Important :** S1–S4 peuvent progresser avec faux adaptateurs de Core **strictement de test** et contrats bloquants déclarés. **Ne jamais** transformer ces doubles en services d'auth ou billing de production. Les lots S5/S6 ne peuvent pas être considérés livrés sans travaux Core et autorisation séparée.

## Règles de preuve

Pour chaque lot : issue/PR, description fonctionnelle, code, migration DB, OpenAPI, tests unit/integration/e2e, attaque négative inter-école, audit, fixtures, métriques performance, compatibilité, SHA CI PR/postmerge. Ne pas supprimer un test pour passer la CI; pas de secrets ni PII.

## Tests produit transverses P0

1. Une seule connexion, trois mandats simultanés (prof A, étudiante B, directrice C), context switch et séparation totale.
2. Personne élève sans compte + deux responsables dont un révoqué; refus immédiat de l'ancien accès.
3. Dossier élève multi-écoles, transfert par consentement, reçus de provenance et absence de lecture trans-tenant.
4. Maternelle bilan qualitatif sans note numérique; primaire bulletin conforme au profil choisi.
5. Secondaire technique et général à règles distinctes, examen certificatif externe avec preuve.
6. Université LMD semestres/UE/EC/crédits/rattrapage, statut calculé et décision jury.
7. Présence pour chaque séance, correctif audit; planning refuse double réservation.
8. Retenue d'une note publiée : correction versionnée, signature d'un rôle différent si conflit.
9. Frais en CDF et USD visibles selon normes applicables, taux officiel/source historisé, pas de réévaluation rétroactive.
10. Parent payeur de deux enfants, paiement partiel, trop-perçu, refund, concurrence/replay sans écriture double Core.
11. Pilote gratuit 90 jours et abonnement annuel garantie 30 jours strictement séparés dans le Billing Core.
12. Historique scolaire exporté puis organisation suspendue; accès/portabilité validés sans fuite.

## Jalons de livraison frontend (séparés)

F0 backoffice direction/secrétariat + enseignant; F1 portail parents/apprenants après identity; F2 expérience universités; F3 mini-site école et mobile adaptatif; ajuster par besoin pilote réel. L'ordre du frontend n'amoindrit pas le périmètre backend voulu.

## Prochaines demandes Codex

**Première PR à autoriser dans ShuleOps :** générer OpenAPI scolaire et domaine de modèles minimum du lot S0 + tests d'architecture **sans appel ni changement du Core**. Ensuite préparer le prototype de ressource SchoolUnit/ProgramVersion/LearnerIdentity/Enrollment sur DB académique fictive et tests d'isolation.

**Workstream indépendant, documentaire seulement :** préparer pour approbation les contrats MC-EDU-01…06 dans `docs/CORE-CHANGE-REQUESTS-READ-ONLY.md`; ne créer aucun fichier dans Monarque Connect, ni ses issues/PR.
