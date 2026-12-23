# Architecture complète — ShuleOps O.R.I.E.N.

**Architecture cible : monolithe modulaire autonome.** Chaque module livré doit être exploitable indépendamment.

## Vue globale

```mermaid
flowchart TB
    U["Utilisateurs"] --> I["Web, mobile, site public, API"]
    I --> A["CDN, gateway, authentification, autorisation"]
    A --> M["Monolithe modulaire ShuleOps"]
    M --> F["Fondations : identité, tenancy, permissions, audit, documents, notifications"]
    M --> S["Administration : écoles, années, programmes, niveaux, classes, personnel"]
    M --> L["Dossiers : personnes, élèves, responsables, inscriptions, transferts"]
    M --> P["Pédagogie : cours, évaluations, résultats, bulletins, certificats"]
    M --> V["Vie scolaire : horaires, présences, retards, discipline, communication"]
    M --> AD["Admissions : candidatures, sélection, décisions, préinscription"]
    M --> FI["Finance autonome : frais, paiements, reçus, dettes, remboursements"]
    M --> UN["Université : facultés, parcours, UE, EC, crédits, jurys"]
    M --> PL["Plateforme : API, événements, jobs, recherche, imports, exports, offline"]
    M --> D["PostgreSQL, Redis, outbox, stockage objet, index"]
    M --> X["Paiements, email, SMS, WhatsApp et OCR optionnels"]
    D --> B["Sauvegardes chiffrées"]
    M --> O["Monitoring, logs, sécurité, confidentialité"]
```

## Modules

| Domaine | Couverture |
|---|---|
| Fondations | comptes, authentification, organisations, établissements, rôles, permissions, activation, audit, workflows, documents, notifications |
| Administration | campus, unités scolaires, années, calendriers, programmes, niveaux, filières, classes, personnel, salles, ressources |
| Dossiers | personnes, élèves, étudiants, responsables, liens familiaux, inscriptions, transferts, historique |
| Admissions | candidatures, sélection, listes d'attente, décisions, préinscription |
| Vie scolaire | emplois du temps, présences, retards, discipline, communication, activités |
| Pédagogie | cours, devoirs, évaluations, barèmes, compétences, résultats, bulletins, conseils, certificats |
| Finance | frais, échéanciers, paiements, reçus, remises, bourses, dettes, remboursements, rapprochement |
| Université | facultés, départements, parcours, UE, EC, crédits, semestres, rattrapages, stages, mémoires, jurys |
| Plateforme | API, événements, tâches, recherche, imports, exports, reporting, i18n, offline contrôlé |
| Espaces | direction, secrétariat, enseignant, parent, élève/étudiant, comptabilité |

## Activation par établissement

```mermaid
flowchart TD
    O["Établissement"] --> F["Formule / abonnement"]
    F --> M["Modules activés"]
    M --> P["Permissions"]
    P --> UI["Fonctions visibles"]
    P --> API["Routes accessibles"]
    API --> S["Données limitées au tenant"]
```

États : `COMING_SOON`, `AVAILABLE`, `TRIAL`, `ACTIVE`, `SUSPENDED`, `DISABLED`.

## Structure interne de chaque module

```mermaid
flowchart TB
    M["Module"] --> D["Domaine : règles métier"]
    M --> A["Application : cas d usage"]
    M --> I["Infrastructure : base et services"]
    M --> P["Présentation : API et interface"]
    M --> T["Tests et gate de disponibilité"]
```

Les modules ne partagent pas leurs repositories privés. Ils communiquent par services publics, commandes, requêtes et événements internes.

## Données et frontières

- PostgreSQL unique au départ, avec migrations et tables organisées par module.
- Isolation par `organizationId`, `establishmentId`, `schoolUnitId` et contexte académique.
- Documents dans un stockage objet séparé.
- `outbox_events` pour les événements fiables.
- Redis et workers pour cache et traitements asynchrones.
- Finance scolaire et facturation SaaS restent deux domaines séparés.
- Aucun module ne devient propriétaire des tables internes d un autre module.

## Livraison progressive

```mermaid
flowchart LR
    S0["Fondations"] --> V1["Scolarité essentielle"]
    V1 --> V2["Admissions et documents"]
    V2 --> V3["Finance scolaire"]
    V3 --> V4["Portails utilisateurs"]
    V4 --> V5["Université"]
    V5 --> V6["Mobile et offline avancé"]
```

Chaque version possède son interface, ses règles, ses permissions, ses migrations, ses tests, son audit et sa recette métier.

## Structure de code

```text
src/
├── core/ identity/ tenancy/ permissions/ entitlements/ audit/ workflows/
├── modules/ administration/ learners/ admissions/ enrollment/ staff/
│   academic/ attendance/ assessments/ report-cards/ university/
│   school-finance/ communication/ reporting/ imports/ exports/
├── platform/ api/ events/ jobs/ search/ offline/ storage/
└── infrastructure/ database/ cache/ queues/ payments/ messaging/ monitoring/
```

## Évolution

Le monolithe est le mode de déploiement initial. Une extraction en microservice sera envisagée seulement après des mesures réelles de charge, de disponibilité, de complexité et d indépendance.