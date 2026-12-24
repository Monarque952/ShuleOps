# Configuration GitHub — ShuleOps O.R.I.E.N.T.

**État observé le 24 décembre 2026.** Ce document distingue les paramètres observés des recommandations qui restent à appliquer manuellement.

## État du dépôt

- **Dépôt :** `Monarque952/ShuleOps`
- **Visibilité observée :** public. Aucune modification de visibilité n'a été effectuée par cette procédure.
- **Branche par défaut :** `main`
- **Description observée :** ShuleOps O.R.I.E.N.T. — Plateforme autonome de gestion scolaire et universitaire, construite sur une architecture modulaire propriétaire.
- **Architecture :** monolithe modulaire autonome ; aucune dépendance runtime à Monarque Connect.
- **Licence :** aucune licence open source ; `LICENSE` et `NOTICE` expriment les conditions propriétaires du dépôt.

## Topics recommandés

`shuleops`, `orient`, `school-management`, `education`, `edtech`, `modular-monolith`, `multi-tenant`, `typescript`, `api-first`.

Ne pas utiliser `monarque-connect` comme topic d'intégration ou de dépendance : le Core n'est pas requis par ShuleOps.

## Paramètres de sécurité à vérifier dans Settings

- Branch ruleset sur `main` : PR obligatoire, interdiction de force-push et suppression.
- Exiger la CI documentaire et, dès que disponible, les checks applicatifs du build.
- Exiger une revue indépendante lorsque l'équipe le permet.
- Réviser régulièrement les collaborateurs, tokens et permissions des intégrations.
- Activer secret scanning, push protection et Dependabot alerts si disponibles dans le plan GitHub.
- Ne créer aucun secret de production dans les workflows documentaires.
- Protéger les environnements et exiger une approbation avant tout déploiement futur.

**Important :** les points ci-dessus sont des recommandations. Leur présence dans ce document ne prouve pas qu'ils sont activés. Vérifier les règles réelles dans GitHub Settings avant de déclarer le dépôt protégé.
