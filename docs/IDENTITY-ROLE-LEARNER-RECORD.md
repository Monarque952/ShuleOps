# Identité unique, rôles simultanés et dossier de scolarité continu

**Statut : exigences cibles — non implémentées.**

## Trois concepts distincts

1. **User (Core)** : compte d'accès mondial du système, `userId` unique; une seule authentification. Monarque Auth pourra ensuite s'y fédérer selon le contrat `issuer + subject` existant. Pas de login parallèle ShuleOps.
2. **Person / LearnerIdentity (ShuleOps)** : identité civile/pédagogique d'une personne (élève, étudiant, enseignant, parent); existe éventuellement **sans User**; liaison au User après preuves et éventuelles vérifications.
3. **Affiliation / AcademicRoleAssignment (ShuleOps)** : rôle **contextuel, simultané, daté, révocable**, dans une organisation/campus/unité académique et éventuellement un cours/classe. Une même personne peut porter plusieurs affiliations, sans devenir un compte distinct.

Le `membership` Core actuel porte un rôle commercial/tenant unique par membership, avec un ensemble de rôles prédéfinis. **Ne pas remplacer ces rôles par « TEACHER » ou « STUDENT » dans le type existant**; introduire une couche pédagogique et ses droits, adossée à une identité/membership Core vérifiée quand applicable.

## Cas à supporter

- Enseignant de deux écoles indépendantes, sans pouvoir lire leurs données réciproques.
- Étudiant d'une université, enseignant d'un secondaire et directeur d'une autre école, à la même date; sélecteur de contexte explicite.
- Enseignant devenant directeur, conservant l'historique des anciens rôles et actions.
- Une personne parent dans plusieurs écoles avec plusieurs enfants; accès borné par relation vérifiée et éventuelles décisions légales.
- Étudiant majeur pouvant accéder à son dossier sans devoir être rattaché comme STAFF à l'université.
- Apprenant mineur sans compte; administrateur/parent avec accès autorisés.
- Une personne avec plusieurs dossiers administratifs historiques dus à import doublon : rapprochement contrôlé, jamais fusion automatique par nom, numéro ou e-mail.
- Personne pouvant appartenir à une même école comme personnel **et** apprenant : rôles disjoints; aucune capacité d'auto-correction/auto-validation de ses notes ou frais.

## Dossier scolaire continu et transferts

- **LearnerId opaque permanent ShuleOps** (global seulement à l'intérieur de ShuleOps), + **matricule local par établissement et période**; numéro national officiel éventuel stocké comme attribut externe validé, pas inventé.
- Établissement A reste titulaire de ses notes et décisions sources; les enregistrements restent tenant-scopés et immuables après validation.
- Une **AcademicRecordIndex** minimale permet au propriétaire du dossier de retrouver les établissements qui ont produit des attestations, **sans exposer leur contenu au nouvel établissement par défaut**.
- Transfert via demande, autorisation/justificatif adapté à l'âge et au cadre légal, émission de justificatifs de provenance signés/QR à métadonnées minimales, vérification par école destinataire, audit et possibilité de révocation des accès futurs.
- Ne pas prétendre reconstituer l'histoire d'une école extérieure à ShuleOps : import de justificatifs avec origine et niveau de vérification.
- Les dossiers déjà émis ne sont pas réécrits lorsqu'un étudiant change d'école; toute rectification est une nouvelle version avec lien à l'original.

## Scopes et défense

Une action est admise si et seulement si : principal Core authentifié (ou processus système délégué vérifié) + tenant/produit actif + établissement accessible + affiliation pédagogique active + relation à la ressource + action permise + exceptions de conflit d'intérêt absentes. Pour parent/élève, un modèle de principal externe sécurisé doit être développé côté Core; jamais le contourner par un faux membership staff.

Exiger double vérification pour le transfert trans-tenant, expiration des grants, historiques de consultation pour dossiers sensibles, suspension tenant prioritaire et traçabilité des décisions de fusion identité. Protection contre sur-autorisation par proxy, tokens ou QR.

## Points à faire valider dans Core

- Acteur SCHOOL_STAFF / GUARDIAN / LEARNER vérifié (pas uniquement STAFF), sans droits commerciaux par défaut.
- Provisioning d'un établissement via un compte utilisateur existant avec lien de groupe autorisé.
- Support des liens compte-personne sans obligation de compte pour chaque élève et de MFA adaptée aux fonctions sensibles.
- Audience et délégation de service Core→ShuleOps, introspection/scope et révocation; éviter les JWT délivrés à des tiers non autorisés.

Sources : [C2 identité](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/119_C2_IDENTITY_TENANCY_CONTRACT.md), [preuve C2](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/121_C2_CLOSURE_EVIDENCE.md).
