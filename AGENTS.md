# Instructions pour Codex et les contributeurs automatiques

## Périmètre

- Modifier uniquement ce dépôt pour les tâches ShuleOps.
- Ne pas modifier Monarque Connect ni aucun autre dépôt.
- ShuleOps est autonome ; ne pas copier code, schéma, migration ou service d'un autre produit.
- Lire README.md, docs/ARCHITECTURE.md, docs/DEVELOPMENT-PLAYBOOK.md, docs/IMPLEMENTATION-ROADMAP.md, docs/MODULE-CATALOG.md, ADR-003 à ADR-011 et le document métier concerné avant toute modification structurelle.

## Architecture obligatoire

- Déploiement initial : monolithe modulaire ; PostgreSQL partagé.
- Chaque module possède ses règles, données, migrations, interfaces publiques et tests.
- Aucun accès direct aux repositories ou tables privés d'un autre module.
- Les dépendances inter-modules sont déclarées et testées.
- L'accès tenant est fail-closed ; le client ne choisit pas son tenant comme preuve.
- RLS est une défense supplémentaire si son intégration au pool/ORM est testée.
- Stockage objet privé pour documents ; pas de binaire documentaire dans les tables métier.
- Outbox transactionnelle, consommateurs idempotents et retries bornés.
- Pas de microservice ou base dédiée sans ADR et preuves techniques.
- Modules activables côté serveur par établissement ; routes, écrans et jobs doivent tous respecter l'état.

## API-first et séquencement obligatoire

- OpenAPI est le contrat de référence des API HTTP ; il est conçu et relu avant le backend.
- Toute capacité métier doit être utilisable sans frontend.
- Le frontend consomme les API publiques ; aucune règle métier ou autorisation ne repose uniquement sur le client.
- Un seul module métier est en cours à la fois.
- Ne pas commencer le module suivant tant que le module courant n'est pas ACCEPTED backend ET frontend.
- Suivre toutes les gates du DEVELOPMENT-PLAYBOOK.md ; aucune étape ne peut être sautée.
- Les travaux transversaux autorisés ne doivent pas masquer un module incomplet ni contourner les gates.
- Toute tâche doit annoncer le module, le périmètre V1, les critères d'acceptation et les dépendances avant de coder.

## Sécurité et données

- Vérifier côté serveur tenant, établissement, unité, affiliation, rôle, permission et relation à la ressource.
- UserAccount, Person et LearnerIdentity sont distincts ; un élève peut exister sans compte.
- Versionner et auditer notes, bulletins, décisions, inscriptions, documents officiels et mutations financières.
- Pas de données réelles d'élève, secrets, tokens ou pièces d'identité dans Git, tests, logs, tickets ou outils externes non approuvés.
- Pas de paiement confirmé sans vérification serveur ; aucune écriture monétaire en float.
- Pas de mutation financière, publication officielle ou changement de permission offline.
- Toute règle légale ou fiscale non vérifiée reste inactive.

## Avant de coder

Lire les exigences métier, le catalogue des modules, le playbook, la feuille de route, les ADR pertinents, les documents de sécurité, le plan d'exécution et les gates de release. Vérifier les contradictions et proposer un ADR si la décision change.

## Livraison

- Branche dédiée et Pull Request relue.
- Migrations additives, fixtures synthétiques, OpenAPI versionné.
- Tests unitaires, intégration, contrats, E2E, isolation négative et architecture.
- Déclarer dépendances et licences.
- Consigner toute dette technique avec sévérité, responsable et décision.
- Si CI est indisponible, ne jamais déclarer les checks comme réussis ; marquer la validation CI comme BLOCKED/UNVERIFIED.
- Une CI verte ne signifie ni production-ready ni conformité juridique.
