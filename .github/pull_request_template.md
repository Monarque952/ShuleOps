## Objectif et portée

Décrire le comportement modifié, les modules propriétaires et les utilisateurs concernés.

## Architecture et contrats
- [ ] ADR créé ou mis à jour si une décision change
- [ ] Frontières de modules et ownership respectés
- [ ] Aucun accès direct aux repositories/tables privés d'un autre module
- [ ] Aucun changement dans le dépôt Monarque Connect
- [ ] Contrats API/événements versionnés et compatibilité vérifiée

## Sécurité et données
- [ ] Autorisation côté serveur sur tenant, établissement, rôle, affectation et ressource
- [ ] Tests négatifs inter-tenant/BOLA/IDOR ajoutés
- [ ] Aucun secret ou donnée réelle d'élève dans la PR
- [ ] Audit, idempotence et séparation des tâches pour actions sensibles
- [ ] Documents privés et URLs temporaires protégés si concernés
- [ ] Aucun paiement confirmé sans vérification serveur

## Données et exploitation
- [ ] Migration additive, propriétaire identifié et rollback/forward plan documenté
- [ ] Tables classées dans le registre de données et policies testées
- [ ] Outbox/jobs idempotents et observables si concernés
- [ ] Sauvegarde/restauration, offline et concurrence testés si concernés

## Preuves
Indiquer commandes réellement exécutées, résultats, environnement, limites et gates non validés. Une CI verte ne vaut pas preuve de conformité ou de production readiness.
