> **PLAN HISTORIQUE — programme de réalisation détaillé remplacé par [EXECUTION-PLAN-AND-QUALITY-GATES.md](EXECUTION-PLAN-AND-QUALITY-GATES.md) le 19/11/2026.** Les statuts et séquences de ce plan initial sont indicatifs; le Core demeure en lecture seule.

# Feuille de route initiale ShuleOps

**Statut : proposition; pas un pourcentage de développement.**

| Étape | Travail à mener dans ShuleOps | Gate / preuve de sortie |
|---|---|---|
| S0 — Conception | ADR, rôles, écoles/campus, règles académiques et frontière Core | Architecture arbitrée et spécifications cohérentes |
| S1 — Contrats | Définir produit SHULEOPS, entitlements, identité de service et contrats Core nécessaires **sans modifier Core** | Documenter tous les blocs et obtenir autorisation séparée pour toute extension externe |
| S2 — Académique de base | Années, périodes, classes, élèves, responsables, personnels, admissions, inscriptions | API + migrations + isolation inter-école testées |
| S3 — Pédagogie | Matières, enseignements, emplois du temps, présences, évaluations, notes et bulletins | Parcours E2E et snapshots reproductibles |
| S4 — Finances scolaires | Catalogue des frais, échéanciers et orchestration des documents canoniques | Preuves d'intégration Core, autorisation, idempotence et rapprochement; bloqué tant que contrats insuffisants |
| S5 — Applications | Administration, secrétariat et enseignant; portail parents seulement après identité validée | Tests UX/E2E, permissions sur chaque parcours |
| S6 — Pilote | Observabilité, sauvegarde hors hôte, restauration, tests métier, confidentialité et support | Validation de déploiement distincte du statut CI |

**Prochain travail exécutable dans ce dépôt :** préciser S0 (modèle d'école, rôles, règles de notes, périmètre de la V1) puis mettre en place une API académique sous contrat. Ne pas annoncer S1 complet sans intégration autorisée du Core.

**Interdiction explicite du présent mandat :** aucune modification à `jupi-z/Monarque-Connect`. En cas de manque côté Core, créer une spécification de besoin ShuleOps et attendre un mandat distinct.
