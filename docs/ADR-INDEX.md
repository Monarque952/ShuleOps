# Index des décisions d'architecture — ShuleOps

**Dernière revue : 2026-12-24**

Cet index identifie la décision applicable. En cas de contradiction entre un document historique et une ADR adoptée plus récente, l'ADR adoptée la plus récente prévaut. Les documents métier précisent le comportement fonctionnel sans renverser les décisions d'architecture.

| ADR | Sujet | Statut | Portée |
|---|---|---|---|
| [ADR-001](ADR-001-ARCHITECTURE.md) | Proposition initiale liée au Core | SUPERSEDED | Historique uniquement |
| [ADR-002](ADR-002-EDUCATION-DOMAIN-AND-TENANCY.md) | Topologie initiale dépendante du Core | SUPERSEDED | Éléments métier conservés ; topologie remplacée |
| [ADR-003](ADR-003-AUTONOMOUS-MODULAR-ARCHITECTURE.md) | Autonomie et monolithe modulaire | ADOPTÉ | Décision racine |
| [ADR-004](ADR-004-MODULE-BOUNDARIES-AND-CONTRACTS.md) | Frontières, ownership et contrats | ADOPTÉ | Structure interne |
| [ADR-005](ADR-005-MULTITENANCY-AND-DATA-ISOLATION.md) | Multi-tenancy et isolation PostgreSQL | ADOPTÉ POUR LA CONCEPTION | Sécurité des données |
| [ADR-006](ADR-006-IDENTITY-AND-AUTHORIZATION.md) | Identité et autorisation autonomes | ADOPTÉ POUR LA CONCEPTION | Comptes, sessions, RBAC/ABAC |
| [ADR-007](ADR-007-DOMAIN-EVENTS-OUTBOX-AND-JOBS.md) | Outbox, événements et jobs | ADOPTÉ | Cohérence asynchrone |
| [ADR-008](ADR-008-FINANCE-AND-IDEMPOTENCY.md) | Finance et SaaS Billing | ADOPTÉ POUR LE MODÈLE | Intégrité financière |
| [ADR-009](ADR-009-OFFLINE-SYNCHRONIZATION.md) | Synchronisation offline | ADOPTÉ POUR UNE V1 LIMITÉE | Écritures différées |
| [ADR-010](ADR-010-SECURITY-PRIVACY-AND-AUDIT.md) | Sécurité, confidentialité et audit | ADOPTÉ POUR LA CONCEPTION | Protection des données |
| [ADR-011](ADR-011-OPERATIONS-AND-RELIABILITY.md) | Exploitation et résilience | ADOPTÉ POUR LA CONCEPTION | Production et continuité |

## Règles de gouvernance

- Une ADR est PROPOSÉE jusqu'à décision explicite.
- Une ADR ADOPTÉE est applicable, mais sa présence ne prouve pas son implémentation.
- Une ADR SUPERSEDED reste consultable et ne doit plus guider de nouveaux développements.
- Toute décision qui change une ADR adoptée crée une nouvelle ADR ; ne pas réécrire silencieusement l'historique.
- Une décision de conception n'est déclarée opérationnelle qu'après code, tests, revue et preuve d'environnement.
- Les contraintes juridiques, fiscales, éducatives et de protection des mineurs nécessitent une validation qualifiée distincte.
