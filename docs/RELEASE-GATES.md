# Gates de validation ShuleOps

**Statut initial : DOCUMENTATION_ONLY. Aucun backend scolaire, migration, interface ou intégration de paiement réel n'est déclaré livré.**

| Gate | Exigence | Statut de départ |
|---|---|---|
| G0 — Architecture | ADR-003 à ADR-011, frontières et ownership | DOCUMENTÉ, non testé dans le code |
| G1 — Build et CI | build reproductible, lint, types, tests et scan dépendances | NON_TESTÉ |
| G2 — Identité | sessions, récupération, révocation, MFA privilégiée | NON_IMPLÉMENTÉ |
| G3 — Tenancy | contexte fail-closed, clés tenant, RLS si retenu, tests BOLA/IDOR | NON_IMPLÉMENTÉ |
| G4 — Permissions | RBAC/ABAC serveur, conflits d'intérêts, révocation | NON_IMPLÉMENTÉ |
| G5 — Modules | contrats publics, absence de cycles et accès privé | NON_IMPLÉMENTÉ |
| G6 — Académique | année, inscription, présence, notes et bulletins E2E | NON_IMPLÉMENTÉ |
| G7 — Finance | exactitude monétaire, idempotence, concurrence, rapprochement | NON_IMPLÉMENTÉ |
| G8 — Documents | stockage privé, autorisation, QR minimal, audit | NON_IMPLÉMENTÉ |
| G9 — Offline | cache protégé, commandes idempotentes, conflits explicites | NON_IMPLÉMENTÉ |
| G10 — Résilience | outbox, jobs, sauvegarde et restauration DB + objets | NON_TESTÉ |
| G11 — Opérations | observabilité, alertes, runbooks, RPO/RTO approuvés | NON_TESTÉ |
| G12 — Externe | validation juridique, données de mineurs, paiements, fiscalité | NON_VÉRIFIÉ |

Un gate est PASS uniquement avec commit, version, rapport de tests et contexte d'environnement. Une CI synthétique ne prouve pas une conformité opérationnelle. Les gates légaux et de paiement ne peuvent pas être validés par les seuls développeurs.
