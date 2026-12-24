# ADR-007 — Événements, outbox et tâches asynchrones

**Date :** 2026-12-24  
**Statut : ADOPTÉ**  
**Dépend de :** ADR-003, ADR-004

## Écriture atomique

Lorsqu'un cas d'usage modifie l'état métier et doit publier un événement :
1. valider invariants et autorisation ;
2. écrire les changements métier ;
3. écrire l'événement dans l'outbox dans la même transaction ;
4. commit ;
5. un worker publie l'événement et marque sa livraison.

Un crash avant commit ne laisse ni changement métier ni événement. Un crash après commit mais avant publication laisse un événement récupérable.

## Livraison et consommation

Le système vise une livraison at-least-once, pas une promesse d'exactly-once de bout en bout. Chaque événement possède eventId opaque unique, eventType, schemaVersion, occurredAt UTC, producerModule, aggregateType/aggregateId, organizationId si pertinent, correlationId, causationId et payload minimal.

Les consommateurs dédupliquent durablement par eventId et rendent leurs handlers idempotents. Les retries sont bornés avec backoff. Les échecs persistants passent en dead-letter/parking lot avec alerte et procédure de reprise.

## Contrats

- Événements nommés au passé, par exemple LearnerEnrolled.
- Schémas versionnés et compatibilité ascendante pour consommateurs actifs.
- Les événements sont des faits immuables, jamais des commandes cachées.
- Les payloads contiennent le minimum ; les détails sont relus via une API autorisée.
- Aucun mot de passe, token, secret, pièce d'identité ou bulletin complet dans un événement.

## Jobs et workflows

Chaque job possède identifiant, clé d'idempotence, propriétaire, échéance, nombre de tentatives, statut et politique de reprise. Les jobs revalident tenant, permissions, module activé et version de ressource avant toute mutation sensible.

Les opérations multi-étapes modélisent états, délais, retries, compensation et réconciliation. Ne pas simuler une transaction distribuée.

## Observabilité

Propager correlationId dans API, événements et jobs. Mesurer âge de l'événement le plus ancien non publié, retries, dead letters et latence. Les logs ne contiennent pas de payload sensible.

## Références

- [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Microsoft — Minimize coordination](https://learn.microsoft.com/en-gb/azure/architecture/guide/design-principles/minimize-coordination)
