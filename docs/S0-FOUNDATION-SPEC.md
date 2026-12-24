# S0 — Spécification du socle exécutable

**Statut : cadrage préparatoire ; aucune technologie candidate n'est encore figée par un ADR.**  
**Objectif : livrer un dépôt exécutable, testable et API-first avant le premier module métier.**

## 1. Périmètre S0

S0 construit uniquement le socle technique partagé. Il ne doit pas commencer à implémenter Identity, Tenancy, Access Control ou un domaine scolaire. Ces lots restent séparés et seront livrés dans l'ordre de la roadmap.

### Inclus

- workspace et structure séparant application API, application web et contrats ;
- configuration validée au démarrage et gestion des environnements ;
- bootstrap NestJS et serveur HTTP ;
- bootstrap frontend web responsive minimal ;
- PostgreSQL et Prisma avec migrations reproductibles ;
- REST JSON et contrat OpenAPI versionné ;
- format d'erreur stable et validation des entrées ;
- logs structurés, correlation/request ID et redaction des données sensibles ;
- endpoints de liveness et readiness sans fuite d'informations ;
- scripts reproductibles de développement, build, lint, typecheck et tests ;
- CI de build et tests, distincte de la CI documentaire ;
- tests unitaires, intégration DB, contrat API et smoke E2E du shell ;
- documentation d'installation, de configuration et de dépannage.

### Explicitement exclus

- comptes, mots de passe, sessions, MFA et récupération de compte ;
- organisations, établissements, affiliations et règles d'isolation métier ;
- rôles, permissions et délégations ;
- modules scolaires, documents métier et workflows ;
- paiements, SaaS Billing et School Finance ;
- synchronisation offline ;
- Redis, broker, microservices et stockage objet tant qu'un besoin S0 démontré ne l'impose pas.

Le socle peut fournir des interfaces techniques et des points d'extension, mais ne doit pas créer des modules métier vides.

## 2. Stack candidate à éprouver

Les éléments ci-dessous sont des candidats de travail pour un spike S0, pas des décisions irréversibles. Les versions exactes seront verrouillées dans les manifests et ADR après vérification de compatibilité et de disponibilité chez l'hébergeur retenu.

| Couche | Candidat | Motif / vérification |
|---|---|---|
| Runtime | Node.js 26 LTS | branche Active LTS ; vérifier images et hébergement |
| Langage | TypeScript strict | cohérence backend/frontend et contrats |
| Backend | NestJS 12.x | déjà retenu dans l'architecture ; vérifier l'adapter HTTP et les versions de dépendances |
| Frontend | Vue 3.5 stable + Vite 8.4 | web responsive, TypeScript ; ne pas utiliser une préversion Vue 3.6 |
| Base | PostgreSQL 18.x | version mature et supportée ; confirmer le support du fournisseur |
| ORM | Prisma ORM 8.x candidat, avec comparaison ciblée à Prisma 7 | Prisma 8 vient de sortir ; vérifier migrations, driver, transactions, RLS et pool avant décision |
| API | REST JSON + OpenAPI 3.2.1 candidate | vérifier le support réel par le générateur, le validateur et le client généré |
| Tests | outils TypeScript séparés par besoin | choisir un seul outil par catégorie après spike ; intégrer PostgreSQL réel en tests |
| Dépendances | gestionnaire avec lockfile obligatoire | choisir après compatibilité Prisma/workspaces et reproductibilité CI |

### Points de vigilance versions

- Node.js 26 est en Active LTS selon le calendrier officiel Node.js.
- NestJS 12.7.6 est la version publiée observée le 22 décembre 2026 ; retenir le dernier correctif compatible au moment du bootstrap.
- Prisma ORM 8.0.1 a été publié le 22 décembre 2026. PostgreSQL y est indiqué Generally Available, mais la rupture de packaging et la jeunesse de la version justifient un spike dédié. Ne pas copier la configuration Prisma 7 dans Prisma 8.
- PostgreSQL 19 est sorti le 19 novembre 2026 ; S0 doit comparer la disponibilité réelle et le support Prisma/hébergeur avant de choisir 18 ou 19. Le candidat prudent initial est PostgreSQL 18.x.
- OpenAPI 3.2.1 est la spécification publiée la plus récente à la date du présent cadrage. Si les outils NestJS ne la prennent pas correctement en charge, utiliser la version compatible la plus récente et consigner le choix dans un ADR.

## 3. Architecture de dépôt candidate

Structure de départ suggérée :

    apps/
      api/                 # NestJS : application serveur et workers futurs
      web/                 # Vue : application web
    contracts/
      openapi/              # contrat HTTP versionné et source de vérité
      events/               # réservé aux schémas d'événements futurs
    tooling/
      scripts/              # scripts reproductibles
    docs/
    .github/
      workflows/

Les modules métier ne sont créés qu'au moment où leur lot commence. Les contrats publics ne contiennent jamais les modèles Prisma.

## 4. Contrat API

- REST JSON sous un préfixe stable, par exemple `/api/v1`.
- OpenAPI versionné dans Git et relu avant l'implémentation des endpoints.
- Le backend valide sa conformité au contrat dans la CI.
- Les clients TypeScript sont générés à partir du contrat ; aucune copie manuelle des DTO entre frontend et backend.
- Erreurs cohérentes basées sur RFC 9457 (Problem Details), avec codes métier stables et identifiant de corrélation.
- Pagination, tri, filtres, limites, formats de dates et conventions d'identifiants documentés avant leur première utilisation.
- Aucun endpoint métier ne doit dépendre d'un écran ou d'une session navigateur pour être utilisable.

## 5. Base et migrations

- Une instance PostgreSQL pour l'environnement local et une base isolée par exécution de tests d'intégration.
- Migrations versionnées ; pas de `db push` en CI ou en production.
- Rôle de migration séparé du rôle runtime.
- Secrets uniquement via variables d'environnement ou gestionnaire de secrets ; aucun secret réel dans Git.
- Les migrations de S0 ne créent pas de tables métier.
- Le spike Prisma doit vérifier transaction interactive, pool, migrations et propagation de contexte transactionnel compatible avec la future RLS.
- Aucune RLS de production n'est déclarée active par S0 ; son implémentation est traitée avec Tenancy.

## 6. Observabilité et fiabilité

- Logs JSON structurés avec timestamp UTC, niveau, service, environnement, requestId et correlationId.
- Exclure mots de passe, cookies, tokens, secrets, contenus de documents et données personnelles non nécessaires.
- `/health/live` indique que le processus est vivant.
- `/health/ready` vérifie les dépendances obligatoires et retourne un état non prêt si PostgreSQL est indisponible.
- Les réponses de santé ne révèlent ni URL de connexion, ni stack trace, ni configuration secrète.
- Arrêt propre du serveur et fermeture des connexions.
- Timeouts explicites et limites de payload.
- Redis, files de messages et stockage objet sont différés tant qu'aucun cas S0 ne les justifie.

## 7. CI obligatoire du socle

La CI applicative doit exécuter au minimum :

1. installation reproductible depuis le lockfile ;
2. format et lint ;
3. vérification TypeScript stricte ;
4. validation du contrat OpenAPI ;
5. tests unitaires ;
6. tests d'intégration avec PostgreSQL ;
7. tests de migrations depuis une base vide ;
8. tests de conformité contrat API ;
9. build de production API et web ;
10. smoke E2E du shell ;
11. contrôle des secrets et dépendances ;
12. contrôle des frontières de modules et imports interdits.

La CI documentaire actuelle reste distincte : son succès ne signifie pas que les contrôles ci-dessus existent ou réussissent.

## 8. Gates de sortie S0

S0 est ACCEPTED uniquement si :

- un nouveau développeur peut installer et lancer le projet depuis la documentation ;
- les builds API et web sont reproductibles ;
- le serveur démarre sans interface web et expose son contrat API ;
- le contrat OpenAPI est valide et versionné ;
- un client indépendant peut appeler les endpoints techniques documentés ;
- migrations et tests DB fonctionnent sur une base propre ;
- aucun secret ou donnée réelle n'est présent dans les fixtures ;
- logs, correlation ID, health et readiness sont vérifiés ;
- tous les checks applicatifs requis passent dans CI ;
- le shell frontend est connecté au backend technique, sans logique métier ;
- les limites et dettes restantes sont consignées ;
- le rapport d'acceptation S0 est publié et approuvé.

**Après S0 seulement :** Identity & Sessions devient le seul lot métier autorisé à démarrer.

## 9. Décisions à produire pendant S0

Le responsable technique doit créer les ADR de stack et consigner les résultats des spikes :

- Node/Nest/TypeScript : versions, adapter HTTP, validation et shutdown ;
- Vue/Vite : structure web, routing, accessibilité et stratégie de tests ;
- Prisma 7 vs Prisma 8 : migration, génération, transactions, RLS/pool et maturité ;
- PostgreSQL 18 vs 19 : support de l'hébergeur, extensions, sauvegardes et compatibilité ORM ;
- OpenAPI 3.2.1 vs version compatible : validation, génération de client et documentation ;
- workspace et gestionnaire de paquets ;
- CI applicative, images de build et environnement local ;
- format de réponse d'erreur, logs et conventions de configuration.

Aucune technologie n'est conservée uniquement parce qu'elle est à la mode ou la plus récente. Le choix doit être reproductible, maintenable, supporté et testé avec le stack réel.

## 10. Références vérifiées au 24 décembre 2026

- [Node.js — calendrier des versions](https://github.com/nodejs/Release)
- [NestJS — releases](https://github.com/nestjs/nest/releases)
- [Prisma ORM — release status](https://www.prisma.io/docs/orm/release-status)
- [Prisma ORM 8 — versions supportées](https://www.prisma.io/docs/orm/supported-versions)
- [Prisma ORM 8 — bases supportées](https://www.prisma.io/docs/orm/supported-databases)
- [PostgreSQL — versioning policy](https://www.postgresql.org/support/versioning/)
- [Vue.js — releases](https://vuejs.org/about/releases)
- [Vite — releases](https://vite.dev/releases)
- [OpenAPI Specification 3.2.1](https://spec.openapis.org/oas/v3.2.1.html)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)

