# Playbook universel de développement — ShuleOps O.R.I.E.N.T.

**Statut : ADOPTÉ — méthode obligatoire pour toute contribution depuis le 24/12/2026.**  
**Principe : API-first, modules livrés en séquence, qualité démontrée par des preuves.**

## 1. Règles non négociables

1. ShuleOps reste un monolithe modulaire autonome. Aucun microservice ni base dédiée sans ADR approuvé et preuves opérationnelles.
2. Toute capacité métier doit être utilisable par API sans interface graphique.
3. Le contrat API est conçu et approuvé avant l'implémentation backend.
4. Un module est livré en tranche verticale complète : contrat, backend, frontend connecté, tests, documentation et recette.
5. Le module suivant ne commence pas tant que le module courant n'est pas ACCEPTED.
6. L'interface n'est jamais une barrière de sécurité : chaque contrôle est appliqué et testé côté serveur.
7. Aucune donnée réelle d'élève en développement, démonstration ou CI sans autorisation formelle et dispositif approuvé.
8. Aucun test, audit, statut de conformité ou déploiement n'est déclaré sans preuve vérifiable.
9. Toute décision structurante est documentée dans un ADR avant de modifier silencieusement l'architecture.
10. Toute dette technique est enregistrée, qualifiée, attribuée et acceptée explicitement ou corrigée avant clôture.

## 2. Ce que signifie API-first

### 2.1 Source de vérité

- OpenAPI est le contrat de référence des API HTTP.
- Les schémas de requêtes/réponses, règles de validation, codes d'erreur, autorisations, exemples et limites sont documentés.
- Le contrat est versionné dans Git et validé automatiquement.
- Le backend respecte le contrat ; le frontend consomme ce contrat, jamais les détails internes du backend.
- La documentation interactive est générée à partir du contrat versionné.
- Les événements asynchrones possèdent leurs propres schémas et règles de compatibilité.

### 2.2 Flux obligatoire

1. Définir le besoin et les scénarios métier.
2. Définir les ressources, commandes, lectures, permissions et erreurs.
3. Écrire et faire relire le contrat OpenAPI.
4. Générer ou préparer un mock conforme au contrat.
5. Implémenter le backend et ses tests contre le contrat.
6. Vérifier le backend sans frontend avec tests API et clients HTTP.
7. Construire le frontend en consommant le client/API typé dérivé du contrat.
8. Exécuter les tests d'intégration et E2E sur le parcours complet.
9. Publier les preuves et obtenir l'acceptation.

Le backend reste un produit autonome. Le frontend ne reproduit pas les règles métier et n'accède jamais directement à la base.

### 2.3 Contrat API minimal

Chaque opération documente :
- méthode, chemin, objectif et module propriétaire ;
- authentification et permissions requises ;
- contexte organisation/établissement requis ;
- paramètres, schémas, contraintes et exemples ;
- réponses de succès et erreurs possibles ;
- pagination, tri et filtres si applicables ;
- règles d'idempotence pour les commandes rejouables ;
- effets de bord, événements et audit ;
- compatibilité et dépréciation.

Les changements incompatibles exigent une nouvelle version ou une stratégie de migration approuvée. Ne jamais modifier silencieusement le sens d'un champ ou d'un statut.

## 3. Cycle de vie obligatoire d'un module

Les étapes suivantes ne sont pas sautées.

### Gate A — Discovery / Ready

Livrables :
- périmètre V1 inclus et explicitement exclu ;
- utilisateurs, rôles et scénarios ;
- règles métier, exceptions et états ;
- dépendances vers les contrats publics d'autres modules ;
- propriétaire des données et modèle conceptuel ;
- risques, données personnelles et rétention ;
- critères d'acceptation vérifiables ;
- parcours UX, écrans et états d'interface ;
- ADR si une décision structurante est nécessaire.

**Sortie :** Product Owner et responsable technique approuvent le périmètre et les critères. Aucun code métier ne commence avant cette approbation.

### Gate B — API & Domain Design

Livrables :
- modèle de domaine et invariants ;
- OpenAPI complet pour le périmètre ;
- matrice endpoint × permission × contexte ;
- conventions de pagination, erreurs, validation et idempotence ;
- schémas d'événements si nécessaires ;
- stratégie de migration et d'audit ;
- exemples et mock API.

**Sortie :** contrat relu, cohérent avec les frontières de modules et validé par backend, frontend et QA.

### Gate C — Backend complete

Livrables :
- migrations détenues par le module ;
- logique métier et invariants côté serveur ;
- endpoints API et documentation générée ;
- validation d'entrée et autorisation au niveau ressource ;
- isolation tenant/établissement ;
- transactions, concurrence et idempotence si nécessaires ;
- audit des mutations sensibles ;
- outbox/jobs si nécessaires, avec retry borné et consommateurs idempotents ;
- tests unitaires, intégration DB, API, contrat et architecture ;
- données synthétiques et scripts reproductibles.

**Sortie :** le module est exploitable et testable sans interface graphique. Les tests API démontrent les parcours positifs et négatifs. OpenAPI correspond à l'implémentation.

### Gate D — Frontend complete

Livrables :
- tous les écrans et parcours inclus dans le périmètre ;
- intégration exclusivement via les API publiques ;
- états loading, empty, success, validation, error, forbidden et session expirée ;
- contrôles d'accès d'interface cohérents avec les droits serveur ;
- formulaires ergonomiques, sans remplacer la validation serveur ;
- responsive, navigation clavier, labels et messages compréhensibles ;
- français initial et chaînes préparées pour i18n ;
- gestion des erreurs réseau et des expirations de session ;
- aucun secret ou règle d'autorisation dans le client.

**Sortie :** les utilisateurs cibles terminent les scénarios acceptés sans contournement manuel ni accès direct aux données.

### Gate E — Verification / Security / Regression

Exécuter et conserver :
- tests unitaires ;
- tests d'intégration avec vraie base de test isolée ;
- tests de contrat OpenAPI et compatibilité ;
- tests E2E backend + frontend ;
- tests BOLA/IDOR, rôle, tenant, établissement et module désactivé ;
- tests d'entrées invalides, limites, concurrence et répétition lorsque pertinents ;
- tests de non-régression des modules déjà acceptés ;
- contrôles dépendances, secrets et vulnérabilités ;
- vérifications de performance adaptées au risque ;
- vérification accessibilité des parcours concernés ;
- revue des migrations, sauvegarde et stratégie de retour/forward.

**Sortie :** aucun défaut bloquant ou critique ouvert. Les risques résiduels sont documentés et approuvés par le responsable désigné.

### Gate F — Documentation / UAT / Acceptance

Livrables :
- guide utilisateur et guide opérateur nécessaires ;
- documentation API et exemples actualisés ;
- runbook, métriques et alertes si le module introduit un comportement exploité en production ;
- rapport de tests avec commandes, environnement et résultats ;
- démonstration sur données synthétiques ;
- recette métier acceptée explicitement ;
- liste de limitations et dette résiduelle ;
- commits, PR et version identifiables.

**Sortie :** Product Owner accepte les scénarios, responsable technique accepte les preuves et la PR est fusionnée selon la politique du dépôt. Le statut devient ACCEPTED.

## 4. Définition stricte de « module terminé »

Un module n'est ACCEPTED que si :
- le périmètre V1 et ses critères d'acceptation sont satisfaits ;
- le backend est complet pour ce périmètre ;
- l'API fonctionne sans frontend ;
- OpenAPI est valide, versionné et conforme au backend ;
- le frontend est complet et connecté aux API ;
- permissions et isolation sont appliquées côté serveur ;
- migrations, audit, événements et jobs sont validés si concernés ;
- tests unitaires, intégration, contrat, E2E et sécurité pertinents réussissent ;
- aucune régression n'affecte les modules acceptés ;
- documentation et support minimum sont livrés ;
- recette métier obtenue ;
- aucune dette P0/P1 non résolue ;
- les dettes P2/P3 sont enregistrées, estimées, assignées et approuvées ;
- preuves et version de livraison sont archivées.

Une fonctionnalité presque terminée, un backend seul, une maquette ou une interface avec données fictives ne constitue pas un module terminé.

## 5. Politique de dette technique

Chaque dette est inscrite dans un registre avec identifiant, description, cause, module, impact, sévérité, solution, coût estimé, responsable, échéance et décision.

- **P0 — critique :** faille, perte/corruption de données, isolation rompue, risque financier majeur. Arrêt immédiat.
- **P1 — élevée :** défaut compromettant le périmètre, la sécurité ou la maintenabilité. Corriger avant ACCEPTED.
- **P2 — moyenne :** amélioration nécessaire avec contournement sûr. Acceptation explicite requise.
- **P3 — faible :** amélioration non bloquante, planifiable.

Pas de TODO silencieux, de type non maîtrisé injustifié, de duplication métier, de contournement temporaire sans ticket, de code mort sans raison ni de désactivation de tests pour faire passer la CI.

## 6. Architecture et règles de code

- Une donnée et une règle métier ont un seul module propriétaire.
- Communication inter-module par interfaces publiques, contrats ou événements ; jamais par repository privé ou table d'un autre module.
- Dépendances orientées vers les contrats, pas vers les implémentations.
- Pas de logique métier dans les controllers, composants UI, jobs génériques ou adaptateurs.
- Transactions locales au module autant que possible ; processus inter-modules orchestrés explicitement.
- Les événements représentent des faits validés ; l'outbox est atomique avec la transaction métier.
- Les consommateurs tolèrent doublons, retries et ordre non garanti lorsque pertinent.
- Les migrations sont additives par défaut ; suppression/renommage destructif exige une stratégie en plusieurs étapes.
- Pas de float pour les montants ; types monétaires exacts et devise explicite.
- Dates, fuseaux horaires, périodes académiques et calendriers explicites.
- Logs sans secrets, tokens ou données personnelles non nécessaires.
- Fixtures et jeux de démonstration synthétiques.
- Toute dépendance ajoutée est justifiée, maintenue, licenciée et évaluée côté sécurité.

## 7. Tests minimums

### Backend
- tests unitaires des règles et invariants ;
- tests d'intégration DB, transactions, migrations et adaptateurs ;
- tests API positifs et négatifs ;
- tests d'autorisation au niveau objet ;
- tests tenant/établissement avec au moins deux contextes isolés ;
- tests de concurrence, idempotence et reprise pour opérations sensibles.

### Frontend
- tests des composants et formulaires à risque ;
- tests des états d'erreur, accès refusé, session expirée et absence de données ;
- tests des parcours utilisateur ;
- E2E sur scénarios d'acceptation.

### Architecture
- vérification automatisée des imports autorisés entre modules ;
- détection des dépendances circulaires ;
- interdiction d'importer les couches privées d'un autre module ;
- contrôle de conformité du contrat API ;
- contrôle des migrations et de l'ownership.

Les outils exacts sont sélectionnés après le socle S0, puis documentés. Ne pas ajouter plusieurs outils qui font le même contrôle sans justification.

## 8. Git, Pull Requests et revue

- Une branche de travail par tâche cohérente ; branches courtes et petites PR.
- Une PR référence un module, un périmètre et des critères d'acceptation.
- Les PR sont relues par une autre personne que leur auteur lorsque l'équipe le permet.
- Pas de merge si les checks obligatoires échouent ou n'ont pas été exécutés.
- Si CI est indisponible pour une raison externe, le statut reste BLOCKED/UNVERIFIED ; les commandes locales et preuves sont conservées, mais ne sont pas présentées comme une CI verte.
- Pas de mélange de refactor massif, fonctionnalité et mise à jour de dépendances dans une même PR sans raison.
- Les changements de contrat ou de données sont explicitement signalés.
- Une PR ne peut pas ouvrir le module suivant avant ACCEPTED du module courant.

## 9. Statuts officiels

- NOT_STARTED : pas de travail commencé.
- DISCOVERY : périmètre et règles en préparation.
- API_DESIGN : contrat en conception/revue.
- BACKEND : implémentation backend.
- FRONTEND : interface et intégration.
- VERIFICATION : tests, sécurité et non-régression.
- READY_FOR_ACCEPTANCE : preuves complètes, recette en attente.
- BLOCKED : dépendance ou défaut empêche l'avancement.
- ACCEPTED : tous les critères de sortie sont satisfaits.
- DEPRECATED : module retiré par décision documentée.

Un seul module métier peut être en cours à la fois. Les tâches de maintenance, sécurité et infrastructure transversales peuvent continuer si elles ne changent pas le périmètre du module en cours.

## 10. Rôles d'équipe

Les rôles peuvent être cumulés dans une petite équipe, mais les responsabilités restent explicites :
- Product Owner : priorités, périmètre, règles et recette métier.
- Tech Lead/Architecte : décisions, frontières, qualité et arbitrages techniques.
- Backend : contrat, domaine, données, API, migrations et tests serveur.
- Frontend : UX, accessibilité, intégration API et tests client.
- QA : stratégie de test, scénarios, preuves et non-régression.
- Security reviewer : menaces, permissions, données, secrets et vérifications.
- Release owner : CI, version, déploiement, sauvegarde et rollback.

## 11. Rapport de fin de module obligatoire

Chaque PR d'acceptation inclut :
- module, version et statut ;
- périmètre inclus et exclus ;
- liens vers exigences, ADR et OpenAPI ;
- migrations et impacts de données ;
- routes API et permissions ;
- écrans et parcours livrés ;
- tests exécutés avec commandes et résultats ;
- contrôles sécurité et non-régression ;
- démonstration ou recette ;
- dette résiduelle acceptée ;
- limites, risques et procédure de retour ;
- décision d'acceptation et responsable.

## 12. Références techniques

- OpenAPI Specification : contrat HTTP machine-readable, indépendant du langage.
- OWASP ASVS 5.0 : exigences vérifiables de sécurité applicative et API.
- OWASP API Security Top 10 : risques API, notamment autorisation objet, authentification et exposition de propriétés.
- DORA : petits lots, intégration fréquente et tests automatisés.
- Pact : tests de contrats consommateur/fournisseur lorsque plusieurs consommateurs ou intégrations doivent vérifier leur compatibilité.

Ces références guident la méthode ; leur mention ne signifie pas que ShuleOps est certifié ou conforme.

**Statut : méthode obligatoire proposée pour toute contribution ; à appliquer après validation de la PR architecturale.**  
**Principe : API-first, modules livrés en séquence, qualité démontrée par des preuves.**

## 1. Règles non négociables

1. ShuleOps reste un monolithe modulaire autonome. Aucun microservice ni base dédiée sans ADR approuvé et preuves opérationnelles.
2. Toute capacité métier doit être utilisable par API sans interface graphique.
3. Le contrat API est conçu et approuvé avant l'implémentation backend.
4. Un module est livré en tranche verticale complète : contrat, backend, frontend connecté, tests, documentation et recette.
5. Le module suivant ne commence pas tant que le module courant n'est pas ACCEPTED.
6. L'interface n'est jamais une barrière de sécurité : chaque contrôle est appliqué et testé côté serveur.
7. Aucune donnée réelle d'élève en développement, démonstration ou CI sans autorisation formelle et dispositif approuvé.
8. Aucun test, audit, statut de conformité ou déploiement n'est déclaré sans preuve vérifiable.
9. Toute décision structurante est documentée dans un ADR avant de modifier silencieusement l'architecture.
10. Toute dette technique est enregistrée, qualifiée, attribuée et acceptée explicitement ou corrigée avant clôture.

## 2. Ce que signifie API-first

### 2.1 Source de vérité

- OpenAPI est le contrat de référence des API HTTP.
- Les schémas de requêtes/réponses, règles de validation, codes d'erreur, autorisations, exemples et limites sont documentés.
- Le contrat est versionné dans Git et validé automatiquement.
- Le backend respecte le contrat ; le frontend consomme ce contrat, jamais les détails internes du backend.
- La documentation interactive est générée à partir du contrat versionné.
- Les événements asynchrones possèdent leurs propres schémas et règles de compatibilité.

### 2.2 Flux obligatoire

1. Définir le besoin et les scénarios métier.
2. Définir les ressources, commandes, lectures, permissions et erreurs.
3. Écrire et faire relire le contrat OpenAPI.
4. Générer ou préparer un mock conforme au contrat.
5. Implémenter le backend et ses tests contre le contrat.
6. Vérifier le backend sans frontend avec tests API et clients HTTP.
7. Construire le frontend en consommant le client/API typé dérivé du contrat.
8. Exécuter les tests d'intégration et E2E sur le parcours complet.
9. Publier les preuves et obtenir l'acceptation.

Le backend reste un produit autonome. Le frontend ne reproduit pas les règles métier et n'accède jamais directement à la base.

### 2.3 Contrat API minimal

Chaque opération documente :
- méthode, chemin, objectif et module propriétaire ;
- authentification et permissions requises ;
- contexte organisation/établissement requis ;
- paramètres, schémas, contraintes et exemples ;
- réponses de succès et erreurs possibles ;
- pagination, tri et filtres si applicables ;
- règles d'idempotence pour les commandes rejouables ;
- effets de bord, événements et audit ;
- compatibilité et dépréciation.

Les changements incompatibles exigent une nouvelle version ou une stratégie de migration approuvée. Ne jamais modifier silencieusement le sens d'un champ ou d'un statut.

## 3. Cycle de vie obligatoire d'un module

Les étapes suivantes ne sont pas sautées.

### Gate A — Discovery / Ready

Livrables :
- périmètre V1 inclus et explicitement exclu ;
- utilisateurs, rôles et scénarios ;
- règles métier, exceptions et états ;
- dépendances vers les contrats publics d'autres modules ;
- propriétaire des données et modèle conceptuel ;
- risques, données personnelles et rétention ;
- critères d'acceptation vérifiables ;
- parcours UX, écrans et états d'interface ;
- ADR si une décision structurante est nécessaire.

**Sortie :** Product Owner et responsable technique approuvent le périmètre et les critères. Aucun code métier ne commence avant cette approbation.

### Gate B — API & Domain Design

Livrables :
- modèle de domaine et invariants ;
- OpenAPI complet pour le périmètre ;
- matrice endpoint × permission × contexte ;
- conventions de pagination, erreurs, validation et idempotence ;
- schémas d'événements si nécessaires ;
- stratégie de migration et d'audit ;
- exemples et mock API.

**Sortie :** contrat relu, cohérent avec les frontières de modules et validé par backend, frontend et QA.

### Gate C — Backend complete

Livrables :
- migrations détenues par le module ;
- logique métier et invariants côté serveur ;
- endpoints API et documentation générée ;
- validation d'entrée et autorisation au niveau ressource ;
- isolation tenant/établissement ;
- transactions, concurrence et idempotence si nécessaires ;
- audit des mutations sensibles ;
- outbox/jobs si nécessaires, avec retry borné et consommateurs idempotents ;
- tests unitaires, intégration DB, API, contrat et architecture ;
- données synthétiques et scripts reproductibles.

**Sortie :** le module est exploitable et testable sans interface graphique. Les tests API démontrent les parcours positifs et négatifs. OpenAPI correspond à l'implémentation.

### Gate D — Frontend complete

Livrables :
- tous les écrans et parcours inclus dans le périmètre ;
- intégration exclusivement via les API publiques ;
- états loading, empty, success, validation, error, forbidden et session expirée ;
- contrôles d'accès d'interface cohérents avec les droits serveur ;
- formulaires ergonomiques, sans remplacer la validation serveur ;
- responsive, navigation clavier, labels et messages compréhensibles ;
- français initial et chaînes préparées pour i18n ;
- gestion des erreurs réseau et des expirations de session ;
- aucun secret ou règle d'autorisation dans le client.

**Sortie :** les utilisateurs cibles terminent les scénarios acceptés sans contournement manuel ni accès direct aux données.

### Gate E — Verification / Security / Regression

Exécuter et conserver :
- tests unitaires ;
- tests d'intégration avec vraie base de test isolée ;
- tests de contrat OpenAPI et compatibilité ;
- tests E2E backend + frontend ;
- tests BOLA/IDOR, rôle, tenant, établissement et module désactivé ;
- tests d'entrées invalides, limites, concurrence et répétition lorsque pertinents ;
- tests de non-régression des modules déjà acceptés ;
- contrôles dépendances, secrets et vulnérabilités ;
- vérifications de performance adaptées au risque ;
- vérification accessibilité des parcours concernés ;
- revue des migrations, sauvegarde et stratégie de retour/forward.

**Sortie :** aucun défaut bloquant ou critique ouvert. Les risques résiduels sont documentés et approuvés par le responsable désigné.

### Gate F — Documentation / UAT / Acceptance

Livrables :
- guide utilisateur et guide opérateur nécessaires ;
- documentation API et exemples actualisés ;
- runbook, métriques et alertes si le module introduit un comportement exploité en production ;
- rapport de tests avec commandes, environnement et résultats ;
- démonstration sur données synthétiques ;
- recette métier acceptée explicitement ;
- liste de limitations et dette résiduelle ;
- commits, PR et version identifiables.

**Sortie :** Product Owner accepte les scénarios, responsable technique accepte les preuves et la PR est fusionnée selon la politique du dépôt. Le statut devient ACCEPTED.

## 4. Définition stricte de « module terminé »

Un module n'est ACCEPTED que si :
- le périmètre V1 et ses critères d'acceptation sont satisfaits ;
- le backend est complet pour ce périmètre ;
- l'API fonctionne sans frontend ;
- OpenAPI est valide, versionné et conforme au backend ;
- le frontend est complet et connecté aux API ;
- permissions et isolation sont appliquées côté serveur ;
- migrations, audit, événements et jobs sont validés si concernés ;
- tests unitaires, intégration, contrat, E2E et sécurité pertinents réussissent ;
- aucune régression n'affecte les modules acceptés ;
- documentation et support minimum sont livrés ;
- recette métier obtenue ;
- aucune dette P0/P1 non résolue ;
- les dettes P2/P3 sont enregistrées, estimées, assignées et approuvées ;
- preuves et version de livraison sont archivées.

Une fonctionnalité presque terminée, un backend seul, une maquette ou une interface avec données fictives ne constitue pas un module terminé.

## 5. Politique de dette technique

Chaque dette est inscrite dans un registre avec identifiant, description, cause, module, impact, sévérité, solution, coût estimé, responsable, échéance et décision.

- **P0 — critique :** faille, perte/corruption de données, isolation rompue, risque financier majeur. Arrêt immédiat.
- **P1 — élevée :** défaut compromettant le périmètre, la sécurité ou la maintenabilité. Corriger avant ACCEPTED.
- **P2 — moyenne :** amélioration nécessaire avec contournement sûr. Acceptation explicite requise.
- **P3 — faible :** amélioration non bloquante, planifiable.

Pas de TODO silencieux, de type non maîtrisé injustifié, de duplication métier, de contournement temporaire sans ticket, de code mort sans raison ni de désactivation de tests pour faire passer la CI.

## 6. Architecture et règles de code

- Une donnée et une règle métier ont un seul module propriétaire.
- Communication inter-module par interfaces publiques, contrats ou événements ; jamais par repository privé ou table d'un autre module.
- Dépendances orientées vers les contrats, pas vers les implémentations.
- Pas de logique métier dans les controllers, composants UI, jobs génériques ou adaptateurs.
- Transactions locales au module autant que possible ; processus inter-modules orchestrés explicitement.
- Les événements représentent des faits validés ; l'outbox est atomique avec la transaction métier.
- Les consommateurs tolèrent doublons, retries et ordre non garanti lorsque pertinent.
- Les migrations sont additives par défaut ; suppression/renommage destructif exige une stratégie en plusieurs étapes.
- Pas de float pour les montants ; types monétaires exacts et devise explicite.
- Dates, fuseaux horaires, périodes académiques et calendriers explicites.
- Logs sans secrets, tokens ou données personnelles non nécessaires.
- Fixtures et jeux de démonstration synthétiques.
- Toute dépendance ajoutée est justifiée, maintenue, licenciée et évaluée côté sécurité.

## 7. Tests minimums

### Backend
- tests unitaires des règles et invariants ;
- tests d'intégration DB, transactions, migrations et adaptateurs ;
- tests API positifs et négatifs ;
- tests d'autorisation au niveau objet ;
- tests tenant/établissement avec au moins deux contextes isolés ;
- tests de concurrence, idempotence et reprise pour opérations sensibles.

### Frontend
- tests des composants et formulaires à risque ;
- tests des états d'erreur, accès refusé, session expirée et absence de données ;
- tests des parcours utilisateur ;
- E2E sur scénarios d'acceptation.

### Architecture
- vérification automatisée des imports autorisés entre modules ;
- détection des dépendances circulaires ;
- interdiction d'importer les couches privées d'un autre module ;
- contrôle de conformité du contrat API ;
- contrôle des migrations et de l'ownership.

Les outils exacts sont sélectionnés après le socle S0, puis documentés. Ne pas ajouter plusieurs outils qui font le même contrôle sans justification.

## 8. Git, Pull Requests et revue

- Une branche de travail par tâche cohérente ; branches courtes et petites PR.
- Une PR référence un module, un périmètre et des critères d'acceptation.
- Les PR sont relues par une autre personne que leur auteur lorsque l'équipe le permet.
- Pas de merge si les checks obligatoires échouent ou n'ont pas été exécutés.
- Si CI est indisponible pour une raison externe, le statut reste BLOCKED/UNVERIFIED ; les commandes locales et preuves sont conservées, mais ne sont pas présentées comme une CI verte.
- Pas de mélange de refactor massif, fonctionnalité et mise à jour de dépendances dans une même PR sans raison.
- Les changements de contrat ou de données sont explicitement signalés.
- Une PR ne peut pas ouvrir le module suivant avant ACCEPTED du module courant.

## 9. Statuts officiels

- NOT_STARTED : pas de travail commencé.
- DISCOVERY : périmètre et règles en préparation.
- API_DESIGN : contrat en conception/revue.
- BACKEND : implémentation backend.
- FRONTEND : interface et intégration.
- VERIFICATION : tests, sécurité et non-régression.
- READY_FOR_ACCEPTANCE : preuves complètes, recette en attente.
- BLOCKED : dépendance ou défaut empêche l'avancement.
- ACCEPTED : tous les critères de sortie sont satisfaits.
- DEPRECATED : module retiré par décision documentée.

Un seul module métier peut être en cours à la fois. Les tâches de maintenance, sécurité et infrastructure transversales peuvent continuer si elles ne changent pas le périmètre du module en cours.

## 10. Rôles d'équipe

Les rôles peuvent être cumulés dans une petite équipe, mais les responsabilités restent explicites :
- Product Owner : priorités, périmètre, règles et recette métier.
- Tech Lead/Architecte : décisions, frontières, qualité et arbitrages techniques.
- Backend : contrat, domaine, données, API, migrations et tests serveur.
- Frontend : UX, accessibilité, intégration API et tests client.
- QA : stratégie de test, scénarios, preuves et non-régression.
- Security reviewer : menaces, permissions, données, secrets et vérifications.
- Release owner : CI, version, déploiement, sauvegarde et rollback.

## 11. Rapport de fin de module obligatoire

Chaque PR d'acceptation inclut :
- module, version et statut ;
- périmètre inclus et exclus ;
- liens vers exigences, ADR et OpenAPI ;
- migrations et impacts de données ;
- routes API et permissions ;
- écrans et parcours livrés ;
- tests exécutés avec commandes et résultats ;
- contrôles sécurité et non-régression ;
- démonstration ou recette ;
- dette résiduelle acceptée ;
- limites, risques et procédure de retour ;
- décision d'acceptation et responsable.

## 12. Références techniques

- OpenAPI Specification : contrat HTTP machine-readable, indépendant du langage.
- OWASP ASVS 5.0 : exigences vérifiables de sécurité applicative et API.
- OWASP API Security Top 10 : risques API, notamment autorisation objet, authentification et exposition de propriétés.
- DORA : petits lots, intégration fréquente et tests automatisés.
- Pact : tests de contrats consommateur/fournisseur lorsque plusieurs consommateurs ou intégrations doivent vérifier leur compatibilité.

Ces références guident la méthode ; leur mention ne signifie pas que ShuleOps est certifié ou conforme.
