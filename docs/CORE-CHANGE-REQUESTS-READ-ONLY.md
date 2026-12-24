> **ARCHIVE HISTORIQUE — NON AUTORITAIRE POUR L'ARCHITECTURE ACTUELLE.** Ce document décrivait des évolutions à apporter au Core Monarque Connect, dans l'hypothèse d'une dépendance de ShuleOps à ce produit. Cette hypothèse a été abandonnée par l'ADR-003 du 23/12/2026. Ces demandes ne constituent pas un backlog actif ni une autorisation de modifier un autre dépôt. ShuleOps doit fonctionner de manière autonome. Toute intégration future est optionnelle, contractuelle et soumise à un mandat distinct.

# Demandes historiques d'évolution du Core Monarque Connect — lecture seule

Les informations ci-dessous sont conservées pour la traçabilité de l'analyse du 19/11/2026. Elles ne doivent pas être utilisées comme prérequis d'implémentation ShuleOps.

## Référence historique

Dépôt examiné : jupi-z/Monarque-Connect, branche main, référence 9572010106f365e4a821808657e8263a5441b2aa, le 19/11/2026. Les constats ne décrivent pas nécessairement l'état actuel du dépôt externe.

## Règle actuelle

- Ne pas modifier Monarque Connect.
- Ne pas créer de dépendance runtime à ses identités, bases, entitlements ou ledgers.
- Ne pas copier ses schémas ou services.
- Les domaines ShuleOps sont définis dans [MODULE-CATALOG.md](MODULE-CATALOG.md).
- Toute intégration éventuelle doit suivre [INTEGRATION-CORE.md](INTEGRATION-CORE.md) et ne doit pas être nécessaire au fonctionnement du produit.
