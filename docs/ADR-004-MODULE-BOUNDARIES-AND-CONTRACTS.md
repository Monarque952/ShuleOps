# ADR-004 — Frontières des modules et contrats internes

**Date :** 2026-12-24  
**Statut : ADOPTÉ**  
**Dépend de :** ADR-003

## Contexte

Une arborescence par domaine ne suffit pas à garantir un monolithe modulaire. Les imports, requêtes SQL, transactions et dépendances peuvent recréer un système fortement couplé.

## Décision

Chaque module possède exclusivement son modèle de domaine, ses règles, ses cas d'usage, ses ports/adaptateurs, ses tables et migrations, ses contrats publics, ses permissions, ses événements, ses tests et sa documentation.

Un module consommateur n'accède jamais aux entités internes, repositories, tables ou migrations privées d'un autre module.

### Contrats autorisés

1. API applicative publique : commandes et requêtes typées exposées par le module propriétaire.
2. Événements : faits immuables, versionnés et publiés via l'outbox.
3. Projections de lecture : read models explicitement publiés et non modifiables par le consommateur.
4. Adaptateurs externes : via des ports appartenant au module consommateur.

Les appels synchrones entre modules sont permis via leurs interfaces publiques. Les événements ne remplacent pas un appel synchrone lorsqu'une réponse cohérente immédiate est requise.

## Dépendances et transactions

- Les modules métier peuvent dépendre de contrats de fondation stables.
- Aucun module ne dépend d'un autre par import circulaire.
- Les dépendances inter-domaines sont déclarées dans un registre.
- Les DTO publics ne réexportent pas les modèles ORM ou objets de persistence.
- Une transaction locale peut couvrir plusieurs écritures d'un cas d'usage cohérent, sans autoriser l'accès aux tables privées d'un autre module.
- Les workflows inter-modules longs utilisent états explicites, événements, idempotence et compensation si nécessaire.
- Ne pas introduire CQRS ou event sourcing global sans besoin démontré.

## Contrôles obligatoires

Tests d'architecture pour imports interdits et cycles ; tests d'accès aux tables privées ; contrats publics versionnés ; migrations détenues par un seul module ; revue des changements de frontière ; graphe de dépendances généré en CI.

Le catalogue de responsabilité est défini dans [MODULE-CATALOG.md](MODULE-CATALOG.md). Il décrit une cible et ne signifie pas que les modules sont livrés.

## Conséquence

L'extraction future d'un module pourra être étudiée, mais n'est ni garantie ni un objectif prématuré.

## Références

- [GitLab — Modular monolith](https://handbook.gitlab.com/handbook/engineering/architecture/design-documents/modular_monolith/)
- [Microsoft — Modular Monolith](https://github.com/microsoft/multi-agent-reference-architecture/blob/main/docs/design-options/Modular-Monolith.md)
