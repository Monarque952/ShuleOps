# Import, synchronisation, conservation et exploitation

**Statut : politique de conception; aucun mécanisme de production attesté.**

## Onboarding et import de données

Établissement vérifié par la plateforme, puis création/association à l'Organization du Core et activation produit ShuleOps avec droits distincts. L'onboarding libre pourra être envisagé après contrôle des abus, du cycle d'abonnement et des permissions. Ne pas demander deux comptes au même utilisateur s'il appartient déjà à Connect.

Importer depuis Excel/CSV (prioritaire), fichiers structurés ou exports d'autres logiciels, via validation d'entêtes, prévisualisation, correspondance des colonnes, contrôle d'unicité, dates/programmes/notes, corrections manuelles, rapport d'anomalies, import idempotent, rollback logique et preuve de provenance. Préparer un modèle d'import par niveau et des tests avec données fictives. Aucun scraping ou accès à la base de l'ancien logiciel sans mandat.

## Déconnexion

- UI progressive/offline pour brouillons non financiers et saisies de présence/notes **non publiées**, par établissement, avec dispositif autorisé, chiffrement local, durée de conservation bornée et synchronisation versionnée.
- La déconnexion ne crée ni nouvelle autorité tenant, ni facture réglée, ni bulletin publié, ni accès à dossier après révocation non vérifiée.
- Reconnexion : revalidation de l'identité, permission, affectation et période avant commit; conflit → file de résolution auditable, jamais dernier auteur gagnant silencieusement.
- Ne pas activer offline de données mineurs sur appareil partagé sans mesure de sécurité adaptée.

## Conservation et résiliation

À préciser légalement (durées de conservation par type de document, majeure/mineur, archives d'établissement, fiscalité). Propositions de contrôle : politique versionnée par juridiction; conservation du minimum nécessaire; export autorisé chiffré; preuve d'intégrité; chiffrement au repos, journal des accès, sauvegarde hors VPS, exercice de restauration, retrait d'accès à la résiliation. **Aucune durée légale précise n'est affirmée sans revue applicable.**

## Exploitation technique

Monitoring santé API et intégrations, corrélation requests, journaux sans PII, limitation d'accès staff support, rotation secrets, supervision externe, SLA cible à fixer plus tard, exercices restauration DB + objet, mesure p95 sur parcours académiques (pas seulement /health).

## Multilingue

Catalogue i18n dès le début avec identifiants de message, formats locale/date/monnaie et templates de documents traduisibles. Français en première interface; anglais ensuite. Notes et contenus saisis par les écoles restent dans leur langue originale, aucune traduction automatique non approuvée.
