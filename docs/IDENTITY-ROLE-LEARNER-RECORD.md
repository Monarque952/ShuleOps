# Identité, rôles simultanés et dossier scolaire continu

**Statut : exigences cibles — non implémentées.**  
**Référence :** [ADR-006](ADR-006-IDENTITY-AND-AUTHORIZATION.md).

## Trois concepts distincts

1. **UserAccount ShuleOps** : compte d'accès et d'authentification autonome.
2. **Person / LearnerIdentity** : identité civile ou pédagogique d'une personne ; existe éventuellement sans compte.
3. **AcademicAffiliation** : rôle contextuel, simultané, daté et révocable dans une organisation, un établissement, une unité, une classe ou un cours.

Aucune dépendance à un compte Monarque Connect n'est requise. Une fédération OIDC pourra être un adaptateur optionnel. Un compte peut être lié à une personne après preuve ; aucune fusion automatique par nom, numéro ou email.

## Cas à supporter

- Enseignant dans deux écoles indépendantes, sans lecture croisée.
- Même personne étudiant, enseignant et directeur dans des contextes différents.
- Enseignant devenant directeur avec conservation de l'historique.
- Parent dans plusieurs écoles avec accès limité à chaque relation vérifiée.
- Étudiant majeur avec accès à son propre dossier.
- Apprenant mineur sans compte.
- Doublons importés rapprochés sous contrôle humain, jamais fusionnés automatiquement.
- Personnel également apprenant : séparation des rôles et prévention des conflits d'intérêts.

## Dossier et transferts

LearnerId opaque permanent dans ShuleOps et matricule local par établissement/période. Les numéros nationaux éventuels sont des attributs externes vérifiés, jamais inventés.

L'établissement source reste propriétaire de ses notes et décisions. Un index minimal peut indiquer l'existence d'un dossier, sans en exposer le contenu. Transfert via demande, autorisation, preuve, justificatif de provenance, vérification de l'école destinataire et audit. Aucun partage automatique inter-tenant.

Les documents émis ne sont pas réécrits lors d'un transfert. Toute correction crée une nouvelle version liée à l'original.

## Autorisation

Une action requiert principal authentifié, tenant actif, établissement accessible, affiliation active, permission atomique, relation à la ressource et absence de conflit d'intérêts. La suspension et la révocation doivent être vérifiées côté serveur.

Les règles de garde, majorité, délégation et droits des représentants doivent être validées juridiquement avant données réelles.
