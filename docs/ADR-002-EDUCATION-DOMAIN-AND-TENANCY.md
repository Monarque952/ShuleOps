# ADR-002 — Topologie scolaire, multi-tenancy et frontières du Core

**Date :** 2026-11-19 | **Statut : ADOPTÉ COMME ORIENTATION PRODUIT, sous réserve de recette technique; aucun changement Core autorisé par ce document.**

## Décision

**Monarque Connect reste le Core souverain** : identité authentifiée, organisation, établissements, utilisateurs, membership principal staff, gestion produit/entitlement, SaaS Billing, transactions commerciales, événements et réseau B2B.

**ShuleOps porte le domaine académique propriétaire** : apprenants, responsables, parcours, programmes, admissions, affectations, présences, évaluation, diplômes, historique scolaire, calendrier, documents académiques et autorisations pédagogiques fines.

Déploiement privilégié : **service académique modulaire indépendant** versionné dans le dépôt ShuleOps, base PostgreSQL académique séparée et **intégration autorisée via API/événements du Core**. Aucun accès SQL inter-services, copie de schéma Core ni réplication d'état financier canonique. Un domaine scolaire peut exploiter une projection minimale de référentiels Core par événements si contractuellement autorisée; elle ne devient pas autorité.

Cette préférence de topologie pourra être réévaluée par ADR sur preuves, sans violer les frontières du Core. Le but « dépend entièrement du Core » signifie **dépendance aux services communs et à leur autorité**, pas obligation de placer toutes les tables pédagogiques dans le même dépôt/DB.

## Personnes morales, réseaux et campus

- **Organisation Core = tenant contractant ou entité juridique/gestionnaire selon vérification.**
- **Establishment Core = site/campus/école opérationnelle** quand plusieurs établissements dépendent réellement d'une même organisation et partagent les règles d'exploitation autorisées.
- **Groupement d'écoles juridiquement distinctes = plusieurs Organizations**; dashboard de groupe = délégations vérifiées, non accès direct à la même base.
- **SchoolUnit académique** = unité éducative liée à `organizationId`, éventuellement `establishmentId`; ses cycles, sections, classes, facultés n'impliquent pas de nouvelles Organizations.
- Prévoir cas école maternelle + primaire + secondaire sur un même campus et université avec plusieurs facultés/campus.
- Chaque écriture pédagogique est scope `organizationId` + `schoolUnitId` + période; `establishmentId` quand applicable. Les identifiants Core sont des références externes validées.

## Isolation

Base académique PostgreSQL partagée initialement avec clés/contraintes de tenant et politiques défensives testées. Ne pas promettre une DB par école, même à l'intérieur d'un groupe; déploiements dédiés possibles plus tard après ADR. Séparer stockage documentaire et tables de données, avec autorisation serveur systématique et sauvegardes hors hôte. Tests BOLA et permissions, fuite par export/log/URL/QR, par rôle, établissement, classe et étudiant.

## Compatibilité produit

Le code `SHULEOPS` est absent de l'actuel `src/products/product-code.ts` du Core (`MONARQUE_CONNECT`, `ZAMUREK` seulement), absent aussi des seeds. **Demande de changement à préparer** dans `MONARQUE_CONNECT`, sans accès par fallback aux droits de Connect ni de Zamurek. Un abonnement ShuleOps ne donne pas un abonnement Monarque Connect; un même tenant pourra avoir plusieurs produits et profiter de services partagés **seulement si ses entitlements spécifiques le permettent**.

## Conséquences

- La facturation des frais et le Billing SaaS sont deux flux strictement distincts, tous deux canoniques côté Core.
- Un élève peut ne pas avoir d'identité de connexion; une même identité de connexion peut détenir différents profils/rôles par établissement.
- Pas de synchronisation bidirectionnelle des ledgers, pas de détournement de `BusinessParty` en identité élève.
- Une panne du Core peut imposer un mode dégradé académique borné, mais **aucun accès non autorisé et aucune confirmation financière**.
- Configuration du fonctionnement d'une école selon des politiques versionnées (national/international/établissement), avec lois prioritaires.

## Preuves à produire

2 tenants indépendants; groupe multi-campus; même personne enseignante dans A/étudiante dans B/directrice dans C; élève sans compte; parent ayant deux enfants dans deux écoles; suspension uniquement de ShuleOps; test d'accès interécole interdit; publication B2B opt-in; arrêts réseau/retry/restore.

Références : [ADR Core](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/104_ADR_039_SHARED_COMMERCE_CORE_ZAMUREK.md), [Core product scope](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/116_C1_PRODUCT_CATALOG_AND_ENTITLEMENTS_CONTRACT.md).
