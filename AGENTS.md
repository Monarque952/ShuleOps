# Instructions pour Codex et les contributeurs automatiques

## Périmètre

- Modifier uniquement ce dépôt pour les tâches ShuleOps.
- Ne pas modifier Monarque Connect ni aucun autre dépôt.
- ShuleOps est autonome : ne pas copier de code, schéma, migration ou service d'un autre produit.
- Lire [docs/ADR-003-AUTONOMOUS-MODULAR-ARCHITECTURE.md](docs/ADR-003-AUTONOMOUS-MODULAR-ARCHITECTURE.md) avant toute modification structurelle.

## Architecture obligatoire

- Déploiement initial : monolithe modulaire.
- Base initiale : PostgreSQL unique pour tous les modules.
- Séparation logique stricte : tables, migrations et services organisés par module.
- Aucun accès direct aux repositories privés d'un autre module.
- Stockage objet séparé pour les documents.
- Aucun microservice ou base dédiée sans ADR spécifique et preuves techniques.
- Chaque module livré doit être exploitable indépendamment et activable par établissement.

## Avant de coder

Lire README.md, docs/ARCHITECTURE.md, docs/ADR-003-AUTONOMOUS-MODULAR-ARCHITECTURE.md, les exigences métier, les documents de sécurité, le plan d'exécution et les gates de release.

## Sécurité

- Contrôler côté serveur organizationId, establishmentId, schoolUnitId, rôle, affectation et module activé.
- studentId n'est pas User.id ; une personne peut exister sans compte.
- Versionner et auditer notes, bulletins, décisions, inscriptions, mutations financières et documents officiels.
- Tester isolation inter-tenant, BOLA/IDOR, suspension, révocation et accès à un module désactivé.
- Ne jamais placer de secret, donnée réelle d'élève, pièce d'identité ou identifiant d'authentification dans Git, les tests, les logs ou une IA externe.

## Livraison

- Travailler sur une branche et une PR relue.
- Utiliser fixtures synthétiques, migrations additives et contrats OpenAPI versionnés.
- Une CI verte ne signifie pas production-ready, conformité juridique ou disponibilité commerciale.
