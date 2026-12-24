# Feuille de route de développement — ShuleOps O.R.I.E.N.T.

**Statut : ordre cible proposé ; aucun lot ci-dessous n'est déclaré implémenté ou accepté.**  
**Règle : un seul module métier en cours ; passage au suivant uniquement après ACCEPTED du précédent.**

## 1. Architecture d'exécution

Le cadrage détaillé du premier lot S0 est défini dans [S0-FOUNDATION-SPEC.md](S0-FOUNDATION-SPEC.md). Les technologies listées dans ce document restent candidates jusqu'à validation des spikes et ADR de stack.

Le projet conserve le monolithe modulaire autonome défini dans ADR-003. Le socle technique transversal précède les modules métier. Il ne faut pas créer des dizaines de modules vides pour simuler l'avancement.

Chaque module métier suit intégralement le cycle du [Playbook de développement](DEVELOPMENT-PLAYBOOK.md) : Discovery → API Design → Backend → Frontend → Verification → Acceptance.

Les tâches transversales de maintenance, de sécurité et de CI peuvent être traitées si elles ne démarrent pas un autre module métier et ne contournent pas les gates.

## 2. Ordre de livraison

| Ordre | Lot / module | Contenu inclus | Dépend de | Critère principal de sortie |
|---:|---|---|---|---|
| 0 | Gouvernance produit | personas, périmètre V1, glossaire, scénarios, règles de validation, critères d'acceptation | aucun | backlog V1 priorisé et traçable |
| 1 | S0 — Socle exécutable | bootstrap backend, shell frontend minimal, configuration, environnements, PostgreSQL/Prisma, migrations, REST, OpenAPI, erreurs, logs, health/readiness, CI | 0 | application démarre, API documentée, build reproductible |
| 2 | Identity & Sessions | comptes, identifiants, authentification, sessions, récupération, révocation, politiques de sécurité | 1 | API et parcours UI d'identité testés ; sessions révocables |
| 3 | Organizations & Tenancy | organisations, établissements, unités, contexte actif, affiliations de base, isolation des données | 2 | tests négatifs inter-tenant et inter-établissement |
| 4 | Access Control | rôles, permissions, politiques, délégations, affectations, autorisation par ressource | 3 | matrice de droits testée sur routes, objets et actions |
| 5 | Entitlements & Module Activation | plans techniques, activation par établissement, suspension, limites et garde serveur | 3, 4 | routes, écrans, jobs et événements d'un module désactivé refusés |
| 6 | Audit | journal append-only logique, acteur, contexte, cible, motif, horodatage, recherche autorisée | 2 à 4 | mutations sensibles traçables et accès au journal contrôlé |
| 7 | Documents & Private Storage | métadonnées, versions, ACL, stockage objet privé, accès temporaire, inspection selon capacité retenue | 2 à 6 | aucun document privé accessible hors autorisation |
| 8 | School Administration | campus, unités scolaires, années académiques, périodes, calendriers, salles et paramètres d'établissement | 3 à 7 | établissement configuré sans données codées en dur |
| 9 | Programs & Curriculum | niveaux, cycles, filières, programmes versionnés, matières/UE de base et profils de cursus | 8 | programme daté, affectable et historisé |
| 10 | People & Learners | personnes, identités apprenants, dossiers, contacts et historique ; compte utilisateur distinct | 3, 7, 8 | dossier apprenant complet, sans compte obligatoire |
| 11 | Guardians & Relationships | responsables, liens, preuves, délégations, restrictions et révocation | 10 | accès familial démontré et révocable |
| 12 | Admissions | candidatures, pièces, critères, décisions humaines, listes d'attente, communication de décision | 7, 8, 10, 11 | candidature traitée de bout en bout |
| 13 | Enrollment | inscription, réinscription, affectation à une classe/parcours, transfert, suspension et sortie | 9 à 12 | cycle de vie d'une inscription historisé |
| 14 | Staff & Assignments | personnel, profils professionnels, affectations et responsabilités | 3, 8, 9 | affectations multi-unités contrôlées |
| 15 | Timetable & Resources | séances, emplois du temps, salles, ressources, contraintes et résolution de conflits | 8, 9, 13, 14 | planning validé sans conflit non résolu |
| 16 | Attendance | présence par séance, retards, absences, justificatifs, correction, clôture et audit | 13 à 15 | appel, correction et consultation traçables |
| 17 | Teaching & Learning | cours, activités, devoirs, ressources pédagogiques et progression V1 | 9, 13 à 16 | parcours pédagogique quotidien complet |
| 18 | Assessment & Results | évaluations, barèmes versionnés, notes, validations, délibérations et résultats | 9, 13, 14, 17 | résultat calculable, vérifiable et historisé |
| 19 | Academic Records | bulletins, relevés, décisions, certificats, historique et vérification documentaire | 7, 13, 18 | document officiel reproductible et traçable |
| 20 | School Finance | frais, grilles, échéanciers, remises, bourses, créances, encaissements, allocations, reçus, remboursements et rapprochement | 4, 7, 8, 13 | cycle financier scolaire exact, audité et idempotent |
| 21 | Communication & Notifications | annonces, audiences, préférences, consentements, modèles, livraisons et historique | 6, 10 à 20 | communications ciblées sans fuite d'audience |
| 22 | SaaS Billing | offres, abonnements ShuleOps, périodes, factures, paiements, renouvellement, suspension et résiliation | 4, 5, 6, 7 | facturation SaaS distincte de School Finance |
| 23 | University | facultés, départements, parcours, UE/EC, crédits, inscriptions semestrielles, jurys, stages, mémoires et relevés | 8 à 10, 13, 18, 19 | parcours universitaire complet validé selon profil |
| 24 | Reporting | tableaux de bord et rapports autorisés, projections, exports agrégés et provenance | modules sources acceptés | chiffres réconciliés avec les sources |
| 25 | Imports & Exports | modèles, mapping, prévisualisation, validation, jobs, erreurs, reprise, export et provenance | 7 et modules sources acceptés | import répétable sans doublon ni perte |
| 26 | Offline Synchronization | brouillons et opérations réconciliables, journal local, version, idempotence, conflits et reprise | workflows stables, 13 à 21 | conflits visibles et résolus sans écrasement silencieux |
| 27 | Production Readiness & Pilots | observabilité, charge, sauvegarde/restauration, sécurité indépendante, runbooks, support, pilotes Kolwezi puis Lubumbashi | lots requis acceptés | décision Go/No-Go documentée |

## 3. Précisions de séquencement

### 3.1 Socle avant métier

S0 prépare les mécanismes communs sans créer des modules métier vides. Identity, Tenancy et Access Control sont ensuite terminés dans cet ordre : les domaines métier reposent sur une identité fiable, un contexte d'organisation validé et une autorisation serveur.

### 3.2 Audit et documents tôt

Audit et stockage privé sont livrés avant les dossiers d'élèves, pièces d'admission et documents officiels. On évite ainsi de construire des modules manipulant des informations sensibles sans traçabilité ni stockage adapté.

### 3.3 Scolarité générale avant spécialisation

Les fondations académiques communes sont réalisées avant la spécialisation universitaire. University réutilise les contrats publics des domaines communs, sans écrire dans leurs tables privées.

### 3.4 Finance scolaire et SaaS Billing

School Finance concerne les sommes dues par les apprenants ou familles à l'établissement. SaaS Billing concerne les sommes dues par l'établissement à l'éditeur ShuleOps. Les deux domaines restent séparés dans le code, les données, les permissions et les rapprochements.

Le paiement scolaire ne doit pas être confondu avec le paiement de l'abonnement ShuleOps. Aucune règle fiscale ou tarifaire locale n'est activée sans validation compétente.

### 3.5 Offline en dernier

L'offline est reporté après stabilisation des workflows en ligne. La première version ne synchronise que les brouillons et actions réconciliables. Pas de paiement confirmé, publication officielle, changement de permission ou mutation irréversible hors ligne.

### 3.6 Pilote

Un établissement pilote ne reçoit que les modules nécessaires et acceptés. L'activation commerciale ou technique d'un module ne remplace jamais son acceptation qualité.

## 4. Chemin critique vers une école pilote

Le premier pilote privé à Kolwezi ne nécessite pas que chaque module de la plateforme soit terminé. Il nécessite un parcours opérationnel complet et cohérent sur les modules retenus :

1. Identity & Sessions
2. Organizations & Tenancy
3. Access Control
4. Entitlements & Module Activation
5. Audit
6. Documents & Private Storage
7. School Administration
8. Programs & Curriculum
9. People & Learners
10. Guardians & Relationships
11. Admissions
12. Enrollment
13. Staff & Assignments
14. Timetable & Resources
15. Attendance
16. Teaching & Learning selon le besoin pilote
17. Assessment & Results
18. Academic Records
19. School Finance si le pilote l'utilise
20. Communication & Notifications selon le besoin pilote

Le périmètre exact du pilote est défini par un dossier de recette spécifique, pas par une réduction implicite des gates.

## 5. Portée V1 de chaque module

Avant de commencer un module, le Product Owner fixe :
- cas d'usage obligatoires et cas explicitement exclus ;
- rôles concernés ;
- variantes maternelle/primaire/secondaire/université applicables ;
- règles RDC vérifiées et règles restant configurables ;
- profils internationaux concernés ;
- critères de migration et d'import ;
- métriques d'acceptation.

« Module terminé » signifie que son périmètre V1 approuvé est livré ; cela ne signifie pas que toutes les extensions futures du domaine sont réalisées.

## 6. Conditions de démarrage du développement applicatif

Aucun premier module métier ne démarre avant :
- validation de l'architecture et des ADR ;
- validation du playbook ;
- stack et structure de dépôt documentées ;
- conventions de code, migrations, erreurs, logs et configuration décidées ;
- CI et tests locaux reproductibles ;
- politique de sécurité et secrets en place ;
- contrat OpenAPI initial vérifié ;
- stratégie de tests et données synthétiques opérationnelle.

Si la CI distante est indisponible, le lot reste non vérifié côté CI ; les validations locales ne sont pas présentées comme équivalentes à une CI verte.

## 7. Références de méthode

- OpenAPI Specification : description standardisée, indépendante du langage, des API HTTP.
- OWASP ASVS 5.0 et OWASP API Security Top 10 : exigences de sécurité et risques API.
- DORA : intégration continue, petits lots et boucles de feedback rapides.
- Pact : vérification des contrats entre consommateurs et fournisseurs.

Voir [DEVELOPMENT-PLAYBOOK.md](DEVELOPMENT-PLAYBOOK.md) pour les gates et responsabilités obligatoires.
