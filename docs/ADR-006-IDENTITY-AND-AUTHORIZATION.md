# ADR-006 — Identité autonome et autorisation

**Date :** 2026-12-24  
**Statut : ADOPTÉ POUR LA CONCEPTION ; aucun fournisseur externe requis.**  
**Dépend de :** ADR-003, ADR-005

## Décision

ShuleOps possède son propre plan d'identité et d'accès. Il ne dépend pas de Monarque Connect pour authentifier un utilisateur ou autoriser une opération. Une fédération OIDC ultérieure est un adaptateur optionnel.

Trois concepts restent distincts :

- UserAccount : compte de connexion et de sécurité ShuleOps.
- Person : personne métier/civile, qui peut exister sans compte.
- AcademicAffiliation : rôle contextuel, daté et révocable dans une organisation, un établissement, une unité, une classe ou un cours.

Un élève ou un parent n'est pas obligé de posséder un compte. Une personne n'est jamais fusionnée automatiquement sur la base du nom, téléphone ou email.

## Authentification

La V1 doit définir et tester :
- stockage des mots de passe avec un algorithme moderne adapté ; Argon2id est recommandé si la bibliothèque est correctement maintenue et paramétrée ;
- sessions révocables, rotation des refresh tokens et détection de réutilisation ;
- cookies web HttpOnly, Secure et SameSite approprié, ou stockage mobile sécurisé ;
- MFA pour comptes privilégiés et opérations à risque ;
- vérification d'adresse et récupération de compte résistante à l'énumération ;
- limitation des tentatives et protection contre credential stuffing ;
- invalidation des sessions après suspension, révocation ou changement sensible ;
- secrets dans un gestionnaire dédié, jamais dans Git.

## Autorisation

Le modèle est RBAC + ABAC. Une autorisation exige cumulativement : principal actif, organisation et produit actifs, établissement/unité accessibles, affiliation valide, permission atomique, relation à la ressource et absence de conflit d'intérêts.

Le frontend n'est jamais une frontière de sécurité. Routes, exports, fichiers, jobs, recherche, websocket et liens de vérification appliquent les mêmes politiques.

Les rôles sont des ensembles de permissions dans un contexte. Les rôles personnalisés ne peuvent créer des permissions système ni neutraliser une validation obligatoire.

## Mineurs et responsables

Le parent/tuteur accède uniquement aux enfants dont le lien est vérifié, actif et autorisé. Garde, restrictions, majorité et révocation doivent être modélisées selon les règles applicables et validées juridiquement. À la majorité ou à la fin d'une autorité, les droits sont réévalués ; ils ne persistent pas automatiquement. Plusieurs responsables n'ont pas nécessairement les mêmes droits.

## Conflits d'intérêts

Un utilisateur ne peut pas approuver seul une opération sensible qu'il a initiée lorsque la séparation des tâches est requise. Un enseignant ne peut pas modifier ou valider ses propres résultats comme apprenant.

## Fédération future

OIDC peut être ajouté via issuer + subject, audience, scopes, validation de signature, rotation de clés, expiration et révocation. Un JWT signé n'est pas accepté sans validation de l'émetteur, audience, algorithme, claims, scopes et contexte. L'authentification locale reste disponible selon la politique de déploiement.

## Références

- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP — Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
