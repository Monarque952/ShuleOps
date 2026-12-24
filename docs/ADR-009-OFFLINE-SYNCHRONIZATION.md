# ADR-009 — Mode hors ligne et synchronisation contrôlée

**Date :** 2026-12-24  
**Statut : ADOPTÉ POUR UNE V1 LIMITÉE ; aucune synchronisation production attestée.**  
**Dépend de :** ADR-005, ADR-006, ADR-007

## Décision

Le mode hors ligne est limité aux opérations explicitement déclarées compatibles. Il n'est pas un second système d'autorité.

### Autorisé par défaut en V1

- brouillons de saisie ;
- appels de présence non finalisés ;
- notes non publiées ;
- préparation d'import et documents non officiels ;
- cache de consultation minimal si utilisateur et appareil autorisés.

### Interdit par défaut hors ligne

- encaissement, remboursement et confirmation de paiement ;
- publication de notes, bulletins, délibérations ou documents officiels ;
- changement de rôle, permission, relation parent-enfant ou affiliation ;
- transfert inter-tenant ;
- révocation, suspension ou opération nécessitant autorisation immédiate ;
- consultation massive de dossiers de mineurs sur appareil partagé.

## Commandes et synchronisation

Chaque mutation offline est un PendingCommand avec commandId opaque, tenant, utilisateur/appareil d'origine, type/version de schéma, ressource, expectedVersion, date client indicative, date serveur de réception, clé d'idempotence, payload minimal et statut QUEUED, UPLOADING, ACCEPTED, CONFLICT, REJECTED ou APPLIED.

Le serveur est l'autorité. L'horloge client n'est jamais une preuve de date réglementaire.

## Conflits

- contrôle optimiste de version ;
- aucune règle générale last write wins pour les données scolaires ;
- conflit explicite et file de résolution ;
- merge automatique seulement pour les champs prouvés commutatifs et sans risque métier ;
- résolution manuelle attribuée et auditée ;
- commande idempotente et rejouable sans double mutation.

## Sécurité terminal

Chiffrement local avec clé protégée par le système, durée de cache bornée, verrouillage de session, révocation appareil, protection contre extraction, cache désactivé par défaut sur appareil partagé pour données sensibles. À la reconnexion, authentification, tenant, affiliation, permission, module et version de ressource sont revérifiés.

Une révocation ne peut pas être instantanée sur un appareil totalement déconnecté. La durée de vie locale doit donc être courte ; les opérations sensibles restent interdites offline.

## Tests

Perte réseau avant/après upload, retry, doublon, appareil révoqué, utilisateur suspendu, permission expirée, conflit de version, changement de tenant, horloge erronée, base locale corrompue, stockage plein et reprise après crash.

## Références

- [OWASP MASVS](https://mas.owasp.org/MASVS/)
- [Microsoft — Azure Architecture Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
