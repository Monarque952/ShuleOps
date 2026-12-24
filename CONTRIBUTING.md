# Contribution à ShuleOps

Projet privé et propriétaire. L'accès au dépôt ne confère aucun droit de redistribution ou d'exploitation.

## Avant toute contribution

- Lire README.md, AGENTS.md, docs/ARCHITECTURE.md, docs/MODULE-CATALOG.md et les ADR applicables.
- Vérifier que la proposition ne contredit pas une décision adoptée.
- Ouvrir une branche dédiée et une Pull Request décrivant périmètre, risques, preuves et limites.
- Toute modification de frontière, ownership, sécurité, données, finance ou topologie nécessite un ADR.
- Ne pas modifier Monarque Connect ni aucun autre dépôt dans le cadre d'une tâche ShuleOps.

## Architecture et qualité

- Respecter les frontières des modules et leurs contrats publics.
- Ajouter des tests tenant/établissement, permissions, workflows et cas négatifs.
- Vérifier idempotence, concurrence, audit et révocation pour toute opération sensible.
- Utiliser exclusivement des données synthétiques en développement et CI.
- Toute migration doit être additive autant que possible et détenue par son module.
- Déclarer dépendances, versions et licences ; aucune dépendance non revue.
- Respecter les gates de docs/RELEASE-GATES.md.

## Preuves

Indiquer les commandes réellement exécutées, résultats, environnement, captures ou rapports non sensibles, gates encore bloqués et raisons. Ne jamais déclarer production-ready ou conforme sur la seule base d'une CI verte.

## Propriété intellectuelle

Avant toute contribution externe, documenter les conditions de propriété et d'exploitation applicables ; aucune cession automatique n'est présumée.
