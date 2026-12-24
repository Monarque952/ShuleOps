# Programme exécutable — ShuleOps autonome

**Statut : plan cible ; aucun lot n'est déclaré livré par ce document.**

## Documents de pilotage

- [Feuille de route séquentielle](IMPLEMENTATION-ROADMAP.md) : ordre complet des lots, dépendances, chemin pilote et règles de séquencement.
- [Playbook universel](DEVELOPMENT-PLAYBOOK.md) : méthode obligatoire, API-first, cycle complet backend/frontend, tests, dette technique, revue et critères ACCEPTED.
- [Catalogue des modules](MODULE-CATALOG.md) : ownership des données et responsabilités.
- [Gates de release](RELEASE-GATES.md) : conditions de livraison et de mise en production.
- [Architecture](ARCHITECTURE.md) et ADR-003 à ADR-011 : décisions structurantes.

## Règle d'exécution

Un seul module métier est en cours à la fois. Le module suivant ne démarre qu'après acceptation formelle du précédent. Les travaux transversaux d'infrastructure, sécurité, documentation et maintenance peuvent continuer s'ils ne contournent pas cette règle.

Chaque module suit obligatoirement :

1. Discovery / Ready : périmètre V1, scénarios, règles, risques, UX et critères d'acceptation.
2. API & Domain Design : modèle, contrat OpenAPI, permissions, erreurs, événements et stratégie de données.
3. Backend complete : code, migrations, API autonome, autorisation, audit et tests.
4. Frontend complete : tous les parcours V1, connectés exclusivement aux API publiques.
5. Verification : tests de contrat, intégration, E2E, sécurité et non-régression.
6. Documentation / UAT / Acceptance : preuves, documentation, recette métier et décision d'acceptation.

## Définition de ACCEPTED

Un module n'est accepté que si son périmètre V1 est complet en backend ET frontend, l'API fonctionne sans interface, OpenAPI correspond à l'implémentation, les permissions et l'isolation sont testées côté serveur, les tests pertinents réussissent, la documentation est livrée et la recette métier est acceptée.

Aucun défaut P0/P1 ne peut rester ouvert. Les dettes P2/P3 doivent être consignées, attribuées, estimées et approuvées explicitement.

## Première livraison applicative

Le lot S0 prépare le socle technique et les outils de travail sans créer de modules métier vides. Aucun module métier ne commence avant que :
- l'architecture et les ADR soient validés ;
- la structure applicative, la stack et les conventions soient documentées ;
- OpenAPI, migrations, erreurs, logs et configuration soient définis ;
- les tests locaux soient reproductibles ;
- la CI distante fonctionne ou que son indisponibilité soit formellement enregistrée sans prétendre qu'elle est verte ;
- les données synthétiques et les règles de sécurité soient prêtes.

## Tests transversaux à maintenir

1. Isolation de deux organisations et de deux établissements.
2. Plusieurs rôles et contextes pour une personne.
3. Élève sans compte et responsables révocables.
4. Inscription, réinscription et transfert historisés.
5. Présence corrigée avec audit.
6. Notes versionnées et bulletins reproductibles.
7. Refus d'accès à tout module désactivé, y compris routes et jobs.
8. Paiement rejoué et concurrent sans double écriture.
9. Exports et documents sans fuite inter-tenant.
10. Outbox/jobs après crash et retry.
11. Synchronisation offline avec conflit explicite.
12. Sauvegarde et restauration DB + stockage objet.

## Statuts officiels

NOT_STARTED, DISCOVERY, API_DESIGN, BACKEND, FRONTEND, VERIFICATION, READY_FOR_ACCEPTANCE, BLOCKED, ACCEPTED, DEPRECATED.

ACCEPTED exige un commit/version identifiable, un rapport de tests avec commandes et résultats, les preuves de recette et la décision d'acceptation. Une CI verte ne prouve ni production readiness ni conformité légale.
