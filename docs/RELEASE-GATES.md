# Gates de validation ShuleOps

Statut initial du dépôt : **DOCUMENTATION_ONLY**. Aucune API scolaire, migration, interface ou intégration financière n'a été implémentée.

| Gate | Exigence | Statut de départ |
|---|---|---|
| G0 — Architecture | ADR choisi + frontière service/Core + schéma cible | PROPOSÉ |
| G1 — Contrats | Identité de service, productCode, entitlements, OpenAPI versionné | NON_TESTÉ |
| G2 — Confidentialité | Tests inter-école, établissement, classe, affectation et responsable | NON_TESTÉ |
| G3 — Académique | Année, inscription, évaluations, calcul notes et bulletins E2E | NON_IMPLÉMENTÉ |
| G4 — Finance | Une facture et un paiement canonique par opération rejouée | BLOQUÉ_PAR_CONTRAT |
| G5 — Documents | Rendu versionné et permission d'accès aux exports | NON_IMPLÉMENTÉ |
| G6 — Déploiement | Sauvegarde hors hôte, restauration, observabilité et charge métier | NON_TESTÉ |
| G7 — Externe | Vérifications applicables aux données de mineurs, paiements et fiscalité | NON_VÉRIFIÉ |

Un gate n'est marqué PASS qu'avec commit, version, rapport de tests et contexte d'environnement; une preuve CI synthétique n'atteste pas une conformité opérationnelle.

## Mise à jour de cadrage du 19/11/2026

Le [programme S0–S9](EXECUTION-PLAN-AND-QUALITY-GATES.md) ajoute les recettes précises pour maternelle, primaire, secondaire général/technique et LMD, dossier académique inter-école, multi-rôle, idempotence financière et portail des parents. L'ajout de la présente documentation **ne fait passer aucun gate à PASS** : le backend scolaire reste à développer.
