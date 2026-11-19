# Instructions pour Codex et les contributeurs automatiques

## Périmètre autorisé
- **Modifier uniquement ce dépôt ShuleOps** lorsque la tâche concerne ShuleOps, sauf autorisation nouvelle, explicite et spécifique pour un autre dépôt.
- **NE PAS modifier `jupi-z/Monarque-Connect`** : accès strictement lecture seule pour audit et consommation de contrats. Ne pas y ouvrir de PR, issue, commit, migration ni effectuer de mutation.
- Ameno-IP-Vault est le registre des notices; ne pas y modifier les droits d'autres projets sous prétexte d'une tâche scolaire.
- Ne jamais copier les sources, schémas, services NestJS ou migrations du Core dans ShuleOps; ne jamais créer de ledger concurrent pour les factures, paiements et mouvements de caisse.

## Avant de coder
1. Lire `README.md`, `docs/PRODUCT_REQUIREMENTS_V1.md`, `docs/ADR-002-EDUCATION-DOMAIN-AND-TENANCY.md`, `docs/CORE-CHANGE-REQUESTS-READ-ONLY.md`, `docs/IDENTITY-ROLE-LEARNER-RECORD.md`, `docs/ACADEMIC-DOMAIN-AND-POLICIES.md`, `docs/FINANCE-BILLING-AND-COMPLIANCE.md`, `docs/EXECUTION-PLAN-AND-QUALITY-GATES.md`, `docs/RESEARCH-AND-VALIDATION-REGISTER.md` et `docs/RELEASE-GATES.md`.
2. Vérifier les contrats effectivement disponibles du Core en lecture seule; conserver URL, version et SHA de provenance, distinguer `LIVRÉ`, `PROPOSÉ`, `BLOQUÉ`, `TESTÉ`.
3. Avant tout changement structurel, proposer un ADR avec alternatives, frontières de données, autorisations, tests et compatibilité.
4. Aucune supposition concernant les endpoints, les prix, le système d'identité parent/élève, l'existence de `SHULEOPS` dans le catalogue Core, ni la disponibilité de PSP/IA/fiscalisation.

## Invariants de sécurité
- `organizationId`, `establishmentId`, `productCode`, affectations académiques et liens responsable-élève sont contrôlés côté serveur.
- `studentId` n'est pas `User.id`; une personne peut exister sans compte.
- Privilèges scolaires explicites : ne pas mapper automatiquement les rôles enseignants, directeurs, parents ou élèves sur des rôles financiers Core.
- Tests négatifs d'isolation école/établissement/classe/élève, BOLA/IDOR, suspension et droits de produit.
- Notes, bulletins, décisions scolaires et mutations financières : versionner, auditer, exiger les validations humaines appropriées.
- Aucun secret, donnée élève réelle, pièce d'identité ou information d'authentification dans Git, tests, logs ou IA externe.

## Livraison
- Travailler sur branche et PR relue; utiliser des fixtures synthétiques, des migrations additives et des contrats versionnés.
- CI verte ne signifie ni production-ready, ni conformité juridique, ni intégration au Core.
- En cas de dépendance manquante dans Monarque Connect, documenter le blocage et proposer le contrat **dans ShuleOps uniquement**. Attendre une autorisation séparée avant toute modification du Core.
