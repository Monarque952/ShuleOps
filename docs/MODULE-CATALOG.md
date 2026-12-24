# Catalogue des modules et responsabilités

**Statut : cible architecturale ; aucun module métier n'est déclaré implémenté.**  
Ce catalogue attribue la responsabilité des données et règles sans figer prématurément chaque table.

**Pilotage du développement :** suivre impérativement [la feuille de route séquentielle](IMPLEMENTATION-ROADMAP.md) et le [playbook universel](DEVELOPMENT-PLAYBOOK.md). Le catalogue décrit les responsabilités ; il ne permet pas de démarrer plusieurs modules simultanément.

## Fondations

| Module | Propriétaire | Responsabilité |
|---|---|---|
| Identity & Sessions | comptes, sessions, authentification | ne possède pas les dossiers scolaires |
| Organizations & Tenancy | organisations, établissements, unités, contexte | ne décide pas des règles académiques |
| Access Control | permissions, rôles, affiliations, délégations | autorisation serveur |
| Entitlements | plans, modules activés, quotas et suspension | distinct des frais scolaires |
| Audit & Compliance | événements d'audit et politiques | sans payload sensible |
| Documents | métadonnées, versions, ACL, références de stockage | binaires hors PostgreSQL |
| Notifications | préférences, consentements, livraisons, modèles | transport via adaptateurs |
| Workflow | instances et transitions génériques | règles métier dans leur module |

## Domaines métier

| Module | Propriétaire | Responsabilité |
|---|---|---|
| School Administration | campus, unités, années, calendriers, salles, ressources | référentiel d'établissement |
| Programs & Curriculum | programmes, versions, niveaux, filières | référentiels datés et vérifiés |
| People & Learners | personnes, identités apprenants, dossiers | ne crée pas automatiquement des comptes |
| Guardians & Relationships | liens responsables/apprenants, preuves, révocations | droits vérifiés |
| Admissions | candidatures, sélection, décisions, listes d'attente | décision finale humaine |
| Enrollment | inscriptions, réinscriptions, transferts, sorties | historique préservé |
| Staff & Assignments | personnel et affectations professionnelles | droits effectifs gérés par Access Control |
| Timetable & Resources | séances, horaires, salles | contraintes et validation humaine |
| Attendance | appels par séance, retards, justificatifs, corrections | pas de déduction automatique de participation |
| Teaching & Learning | cours, devoirs, ressources, progression | pas de LMS complet en V1 |
| Assessment & Results | barèmes versionnés, évaluations, résultats, délibérations | aucune formule universelle |
| Academic Records | bulletins, relevés, certificats, historique | autorité émettrice explicitée |
| University | facultés, départements, UE/EC, crédits, jurys, stages, mémoires | régime applicable paramétré |
| School Finance | frais dus, échéanciers, allocations, écritures scolaires | séparé du SaaS Billing |
| SaaS Billing | plans, abonnements, factures et paiements ShuleOps | séparé de School Finance |
| Communication | annonces et communication pédagogique | consentement et audience contrôlés |
| Reporting | projections et agrégats autorisés | pas d'accès direct aux tables privées |
| Imports & Exports | mappings, jobs, rapports, provenance | validation et idempotence |

## Capacités techniques

API REST/OpenAPI, événements/outbox, jobs, recherche, cache, stockage objet, observabilité, i18n et synchronisation offline sont des capacités de plateforme, pas des domaines métier fourre-tout.

## Règles de propriété

Une donnée métier possède un seul module propriétaire. Les autres domaines la consomment via contrats publics ou projections publiées. Un rapport transverse utilise des read models explicitement autorisés. Les noms finaux et agrégats sont validés par modélisation métier avant migration initiale.
