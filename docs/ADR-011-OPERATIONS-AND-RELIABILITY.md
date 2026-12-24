# ADR-011 — Exploitation, résilience et observabilité

**Date :** 2026-12-24  
**Statut : ADOPTÉ POUR LA CONCEPTION ; objectifs chiffrés à définir avant pilote.**  
**Dépend de :** ADR-003, ADR-005, ADR-007, ADR-010

## Décision

Le monolithe est un seul produit déployable. Les processus web, workers et tâches planifiées peuvent être exécutés avec des profils séparés à partir du même code et des mêmes contrats. Cela ne crée pas de microservices.

## Environnements

Local, test, staging et production sont séparés : secrets, bases, stockage, clés et fournisseurs. Aucune donnée réelle n'est copiée vers un environnement non qualifié. Déploiements reproductibles, configuration externalisée et migrations exécutées par un rôle dédié.

## Dégradation

Chaque intégration externe possède timeout, retry borné et circuit breaker si pertinent. Une panne email/SMS/OCR ne bloque pas une inscription ou une note. Une panne du fournisseur de paiement ne produit jamais une confirmation financière. Préférer une indisponibilité explicite à une validation non sûre.

## Observabilité

Logs structurés sans secrets ni PII inutile ; métriques API, DB, workers, files, outbox, stockage et fournisseurs ; traces/correlationId ; alertes erreurs, latence, saturation, backlog, dead letters, échecs de sauvegarde et capacité disque ; runbooks et accès audités.

Mesures de référence : taux d'erreur, latence p50/p95/p99, disponibilité, traitement des jobs, âge outbox, conflits offline et résultats de restauration.

## Sauvegarde et reprise

Sauvegardes chiffrées hors hôte et accès distinct ; stratégie PostgreSQL avec restauration point-in-time si disponible ; versionnage/sauvegarde cohérente du stockage objet ; restauration conjointe DB + objets ; exercices sur environnement isolé ; RPO/RTO approuvés avant pilote.

Une sauvegarde non restaurée avec succès ne prouve pas la récupérabilité.

## Déploiement et migrations

Migrations additives et rétrocompatibles autant que possible ; expand/contract pour les changements incompatibles ; sauvegarde vérifiée avant migration à risque ; migration séparée du démarrage web ; readiness/liveness distinctes ; déploiement progressif et rollback documenté ; pas de suppression de colonne/donnée sans plan de transition.

## Capacité

Scénarios de charge : appel de présence par classe, saisie simultanée des notes, bulletins, import massif, export, rentrée et clôture. Mesurer avant de fixer des seuils. Aucun SLA, RPO ou RTO chiffré n'est inventé ici.

## Références

- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
