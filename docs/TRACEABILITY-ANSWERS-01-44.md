# Traçabilité des 44 réponses du propriétaire — 2026-11-19

> Les réponses métier ci-dessous restent la trace des décisions du propriétaire. Les références d'architecture et d'ownership ont été actualisées après l'adoption de l'autonomie ShuleOps (ADR-003 du 23/12/2026). Toute ancienne mention du Core comme autorité runtime est supersédée.

| Q | Décision ou délégation | Document de référence actuel |
|---|---|---|
| 01 | Maternelle, primaire, secondaire et université ; pas de centre autonome | PRODUCT_REQUIREMENTS_V1 |
| 02 | Public/privé ; priorité commerciale privé | PRODUCT_REQUIREMENTS_V1 |
| 03 | Kolwezi → Lubumbashi → RDC | PRODUCT_REQUIREMENTS_V1 |
| 04 | RDC et programmes internationaux, sans exclusion | ACADEMIC-DOMAIN-AND-POLICIES |
| 05 | Profils réglementaires et personnalisation bornée | ACADEMIC-DOMAIN-AND-POLICIES |
| 06 | Groupes scolaires ; séparation juridique des tenants | ADR-005 |
| 07 | Une personne, comptes facultatifs et rôles contextuels multiples | ADR-006 / IDENTITY-ROLE-LEARNER-RECORD |
| 08 | Identifiant apprenant durable + matricules locaux | IDENTITY-ROLE-LEARNER-RECORD |
| 09 | Rôles/permissions configurables avec bornes de sécurité | PERMISSIONS-AND-WORKFLOWS |
| 10 | Validation par acteurs et circuits scolaires habilités | PERMISSIONS-AND-WORKFLOWS |
| 11 | Admissions, candidatures web, secrétariat et sélection | ADMISSIONS-TRANSFERS-DOCUMENTS |
| 12 | Historique continu, transferts autorisés | IDENTITY-ROLE-LEARNER-RECORD |
| 13 | Événements administratifs variés, historisés | ADMISSIONS-TRANSFERS-DOCUMENTS |
| 14 | Responsables multiples, liens et délégations vérifiés | ADR-006 / IDENTITY-ROLE-LEARNER-RECORD |
| 15 | Documents administratifs selon niveau/autorité | ADMISSIONS-TRANSFERS-DOCUMENTS |
| 16 | Périodes et calendriers configurables/versionnés | ACADEMIC-DOMAIN-AND-POLICIES |
| 17 | Barèmes/coefficient selon régime, pas universels | ACADEMIC-DOMAIN-AND-POLICIES |
| 18 | Décisions humaines assistées par calculs auditables | ACADEMIC-DOMAIN-AND-POLICIES |
| 19 | Classements optionnels sous réserve des règles | ACADEMIC-DOMAIN-AND-POLICIES |
| 20 | Templates vérifiés + école, signature/QR minimal | ACADEMIC-DOMAIN-AND-POLICIES |
| 21 | Planning automatisé sous contraintes + contrôle humain | ACADEMIC-DOMAIN-AND-POLICIES |
| 22 | Appel à chaque séance, correction auditée | ACADEMIC-DOMAIN-AND-POLICIES |
| 23 | Devoirs/ressources/feedback/communication dans backend | PRODUCT_REQUIREMENTS_V1 |
| 24 | Grille frais définie par établissement, encadrée | FINANCE-BILLING-AND-COMPLIANCE |
| 25 | Partiel, avances, arriérés, crédits et exceptions cadrés | ADR-008 / FINANCE-BILLING-AND-COMPLIANCE |
| 26 | Moyens multiples sous condition technique/réglementaire | ADR-008 |
| 27 | CDF/USD et sources de taux, sous réserve des règles applicables | ADR-008 / FINANCE-BILLING-AND-COMPLIANCE |
| 28 | Finance scolaire et SaaS Billing autonomes, séparés | ADR-008 |
| 29 | Impayés, relances contrôlées, respect des droits | FINANCE-BILLING-AND-COMPLIANCE |
| 30 | Espaces tous rôles ; frontend par vagues | EXECUTION-PLAN-AND-QUALITY-GATES |
| 31 | Notifications ShuleOps avec adaptateurs optionnels | MODULE-CATALOG |
| 32 | Résilience et offline contrôlé | ADR-009 / ADR-011 |
| 33 | Portail familial riche et accès borné | PERMISSIONS-AND-WORKFLOWS |
| 34 | Page publique et admissions, sans exposition de PII | ADMISSIONS-TRANSFERS-DOCUMENTS |
| 35 | FR d'abord, EN préparé | MIGRATION-OFFLINE-OPERATIONS |
| 36 | Organisation, établissements et unités autonomes multi-tenant | ADR-005 |
| 37 | Migration Excel/CSV assistée avec provenance | MIGRATION-OFFLINE-OPERATIONS |
| 38 | Authentification et onboarding autonomes ShuleOps | ADR-006 |
| 39 | Conservation/exports à valider par juridiction | ADR-010 / MIGRATION-OFFLINE-OPERATIONS |
| 40 | SaaS Billing autonome ShuleOps | ADR-008 |
| 41 | Modèle prix non fixé, à étudier au moment voulu | PRODUCT_REQUIREMENTS_V1 |
| 42 | Pilote et garantie à formaliser avant commercialisation | ADR-008 |
| 43 | 1–2 pilotes par type d'école | EXECUTION-PLAN-AND-QUALITY-GATES |
| 44 | Backend V1 couvre les domaines, frontend échelonné | EXECUTION-PLAN-AND-QUALITY-GATES |

*La délégation de décision ne remplace pas les gates de vérification technique, réglementaire ou contractuelle. Les solutions retenues sont des décisions de produit/architecture, non une preuve de fonctionnalité implémentée.*
