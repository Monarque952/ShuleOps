# Admissions, vie scolaire, transferts et documents

**Statut : modèle opératoire cible.**

## Parcours admission/réinscription

1. Paramétrer campagne/année et places par niveau, pièces demandées, critères de sélection autorisés et dates.
2. Candidature en ligne facultative ou saisie au secrétariat; contrôle pièces, dédoublonnage assisté, archivage des décisions et liste d'attente.
3. Décision humaine admission/refus/ajournement; offre de place, acceptation, inscription effective et attribution matricule d'établissement.
4. Réinscription depuis le dossier historique, sans écraser l'inscription précédente; nouvelles options/classe/période suivant progression réelle.
5. Parcours exceptions : transfert entrant/sortant, abandon, départ, redoublement, suspension, exclusion avec fondement, réadmission, décès; chaque changement possède motif, date, auteur et droits.
6. Documents officiels selon programme/autorité, avec nom, version et chaîne de validation d'établissement; aucune émission de diplôme d'État au nom d'une autorité que ShuleOps ne représente pas.

## Continuité, mobilité et antériorité

`Enrollment` et `AcademicRecord` sont **historiques/append-only par établissement**, mais indexés par `LearnerId` lorsque l'identité est prouvée. Transfert via demande et partage des attestations/résultats autorisés; l'école d'arrivée ne récupère pas automatiquement les données d'autres tenants.

- Contrôle des pièces importées : source, signature/QR, autorité émettrice, date, état `UNVERIFIED/VERIFIED/REJECTED`.
- Données inconnues restent inconnues; ne jamais « remplir » les trous d'un ancien dossier.
- Un QR vérifie une référence opaque et un statut documentaire; ne révèle pas automatiquement le dossier intégral.
- Une école désabonnée doit pouvoir exporter les dossiers qu'elle est autorisée à restituer; ne pas effacer ses preuves historiques sans examen juridique.

## Documents cibles par niveau

- Tous : justificatif d'inscription, attestation, carte, certificat de fréquentation, liste de classe, registre des présences, dossier académique.
- Primaire/secondaire : bulletin, relevé, attestation de transfert, résultats et référence aux examens nationaux vérifiés.
- Université : certificat d'inscription, relevé semestriel, relevé de crédits/UE/EC, délibération, attestation de réussite, diplomation quand l'établissement est juridiquement habilité.
- Maternelle : bilans d'observation et progression, sans classements standardisés imposés.

## Communications et relations

Affectation du parent au mineur avec preuves, validité, limitation des droits, statut de garde et historique de révocation. Parents informés de présence, devoirs, résultats publiés, échéances, calendrier et rendez-vous; école peut publier une page publique et des annonces dans les limites des autorisations. Aucune donnée sur l'enfant dans les messages publics.
