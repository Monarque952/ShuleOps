# ADR-010 — Sécurité, confidentialité et audit

**Date :** 2026-12-24  
**Statut : ADOPTÉ POUR LA CONCEPTION ; revue juridique et tests opérationnels requis.**  
**Dépend de :** ADR-005, ADR-006, ADR-007

## Classification

- Public : informations publiées volontairement.
- Internal : données opérationnelles non publiques.
- Confidential : identité, inscriptions, coordonnées, relations familiales et documents.
- Restricted : informations sensibles, incidents de protection, santé/besoins spécifiques, décisions disciplinaires, secrets et preuves d'identité.

Chaque attribut/document doit avoir une finalité, un propriétaire, une règle d'accès, une durée de conservation à valider et une politique d'export.

## Audit

L'audit append-only des actions sensibles contient acteur/type de principal, tenant, établissement, contexte, action, ressource, résultat, horodatage serveur, motif requis, correlationId et références/empreintes de versions avant/après. Il ne recopie pas les contenus sensibles.

Les utilisateurs ordinaires ne peuvent pas modifier ou supprimer les événements d'audit. La consultation de l'audit est elle-même auditée. Aucun secret, mot de passe, token, document complet ou donnée personnelle non nécessaire n'est journalisé.

## Documents et fichiers

Les objets sont privés par défaut, hors PostgreSQL, chiffrés en transit et au repos selon l'infrastructure. Les téléchargements passent par autorisation serveur et URLs signées courtes. Les noms/chemins ne sont pas des contrôles d'accès. Validation MIME, limites de taille, quotas, empreintes, versionnage et suppression contrôlée sont requis.

Les QR utilisent des identifiants opaques et un endpoint de vérification minimal. Aucun bulletin, nom complet, numéro national, date de naissance ou secret n'est encodé dans le QR.

## Données personnelles et mineurs

Avant pilote avec données réelles : cartographier finalités ; identifier responsables et sous-traitants ; faire valider base légale, information des représentants, droits des mineurs et représentants, majorité, conservation et effacement ; évaluer transferts internationaux, hébergement, sauvegardes et fournisseurs ; définir incident, accès/correction/export et suppression lorsque permise ; obtenir une revue juridique locale des obligations RDC.

Ce document ne déclare aucune conformité légale automatique. Les durées non vérifiées restent RETENTION_REVIEW_REQUIRED.

## Sécurité du développement

Secrets dans un gestionnaire dédié ; dépendances verrouillées et licences inventoriées ; SAST, scan de dépendances, secrets et conteneurs en CI ; validation stricte des entrées, sorties, fichiers et callbacks ; CSRF si cookies, CORS restrictif, CSP, HSTS et rate limits ; sauvegardes chiffrées et restauration testée ; processus de vulnérabilité avec gravité, responsable, délai et preuve de correction.

Aucune donnée réelle d'élève dans Git, tests, tickets, captures publiques ou outils externes non approuvés.

## Références

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Code du numérique RDC — Ministère de l'Économie numérique](https://economienumerique.gouv.cd/mediatheque/documents)
