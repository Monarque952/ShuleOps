# Imports, mode hors ligne, conservation et exploitation

**Statut : politique cible ; aucun mécanisme de production attesté.**  
**Références :** [ADR-009](ADR-009-OFFLINE-SYNCHRONIZATION.md), [ADR-010](ADR-010-SECURITY-PRIVACY-AND-AUDIT.md), [ADR-011](ADR-011-OPERATIONS-AND-RELIABILITY.md).

## Imports

Excel/CSV en priorité : validation des en-têtes, prévisualisation, mapping, contrôle des doublons, dates/programmes/notes, corrections manuelles, rapport d'anomalies, import idempotent, rollback logique et provenance. Fixtures synthétiques en développement et CI. Aucun scraping ni accès à la base d'un ancien logiciel sans mandat.

## Mode hors ligne

V1 limitée aux brouillons, appels de présence non finalisés et notes non publiées. Pas de confirmation financière, publication officielle, changement de permissions ou transfert inter-tenant hors connexion.

Chaque commande conserve identifiant, tenant, utilisateur/appareil, version attendue, clé d'idempotence et statut. À la reconnexion, le serveur revalide identité, tenant, permission, affectation, module et version. Conflit explicite ; pas de last-write-wins global. Chiffrement local, durée de cache bornée et cache sensible désactivé par défaut sur appareils partagés.

## Conservation et résiliation

Les durées de conservation par catégorie, mineur/majeur, archive, fiscalité et droits des personnes nécessitent une validation juridique locale. Aucune durée légale n'est inventée. Export chiffré, contrôle d'accès, preuve d'intégrité, retrait des accès et suppression selon politique validée.

## Exploitation

Séparer les environnements et secrets. Monitoring API, base, jobs, outbox, stockage et intégrations ; logs sans PII inutile ; accès support limité et audité ; sauvegardes chiffrées hors hôte ; restauration conjointe DB + objets testée ; RPO/RTO fixés avant pilote.

## Multilingue

Catalogue i18n avec identifiants de messages, formats de dates/monnaies et templates traduisibles. Français au lancement, anglais ensuite. Les contenus scolaires saisis restent dans leur langue originale ; aucune traduction automatique non approuvée.
