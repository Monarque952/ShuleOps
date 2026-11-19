# Domaines académiques et moteur de règles versionnées

**Statut : spécification cible, aucun moteur livré.**

## Cœur commun

`EducationProgram`, `ProgramVersion`, `SchoolUnit`, `AcademicCalendar`, `AcademicYear`, `AcademicPeriod`, `Level`, `Track`, `ClassGroup`, `Course`, `TeachingAssignment`, `Room`, `TimetableVersion`, `LearnerIdentity`, `Enrollment`, `GuardianLink`, `Session`, `AttendanceEvent`, `AssessmentSchemeVersion`, `Assessment`, `ResultVersion`, `Decision`, `Certificate` et `AcademicDocument`.

Tous les référentiels sont scoppés par autorité scolaire, programme/version et dates de validité. Les événements de changement conservent ancien/nouveau et la provenance. Les noms/formes de tables exacts seront fixés en S0 après atelier de modélisation et tests des cas RDC/internationaux.

## Niveau maternel (pas une école primaire miniaturisée)

Éveils, observables et compétences, observation qualitative et bilans de développement, présence par séance quand pertinent, communication parents; absence de classement ou de moyenne numérique par défaut. Exiger consentement spécifique pour données sensibles du développement.

## Primaire et secondaire

Programmes de référence **RDC** paramétrés selon sources officielles et version; primaire six ans, cycle terminal 7e–8e, humanités générales/techniques/professionnelles avec durées/configurations spécifiques. Examens de fin de cycle ENAFEP, TENASOSP, EXETAT : enregistrement du résultat vérifié et documents reconnus, **jamais génération frauduleuse d'un titre ministériel**.

Des établissements internationaux peuvent créer des programmes distincts (ex. années, unités, rubriques et terminologie), avec preuve du référentiel et sans convertir mécaniquement les diplômes ou notes en système RDC.

## Enseignement supérieur et universitaire

Structure LMD : faculté/école/institut, département, domaine/mention/parcours, unités d'enseignement (UE), éléments constitutifs (EC), semestre, crédits, prérequis, inscription aux enseignements, examens, seconde session/rattrapage, validation des crédits, mémoires/stages, jury et relevés. Permettre les cas d'ancien régime **uniquement si établissement et norme applicable le justifient**, pas supposer l'équivalence automatique avec LMD.

Références : [MINESURSI Instruction académique 027](https://minesursi.gouv.cd/images/INSTRUCTION%20027.pdf) et [décret LMD 22/39](https://www.leganet.be/Legislation/Droit%20administratif/Enseignement/decret-22-39-06-12-2022-LMD-leganet.html).

## Moteur de notation

- Politique `AssessmentSchemeVersion` selon programme, classe/période, faculté, matière/UE; barème, coefficient, arrondi, seuil, rattrapage, compensation, absence, dispense, invalidation, crédits, conduite si permis.
- **Aucune formule universelle** de réussite ou de conversion des notes. Référentiel réglementaire d'abord; l'école ne personnalise que les champs autorisés.
- Cycle de vie : brouillon → soumis → vérifié → délibéré/validé → publié → rectifié par nouvelle version; chaque transition selon permissions.
- Conservation des notes saisies, barème et formule effectivement utilisés au moment d'un bulletin; pas de recalcul rétroactif non consenti quand la règle change.
- Classements facultatifs; interdits par défaut à la maternelle, configurables selon régime et règles de confidentialité dans les autres cycles.

## Décisions et documents

- Promotion, redoublement, orientation, exclusion et délivrance de document : décisions de l'autorité habilitée, recommandations calculables, jamais acte de pure automatique.
- Bulletin/relevé : moteur de template versionné; modèles réglementaires vérifiés + variantes école autorisées; valeurs et signature/rôle de validation figés à publication.
- QR : preuve de validité via un identifiant opaque et un service sécurisé; **ne pas encoder le bulletin complet ou les données sensibles**.
- Dossier élève : certificat de fréquentation, attestation, carte, relevé, transfert; distinguer « généré par l'école » et « émis par une autorité publique ».

## Horaire, présence et participation

- Recommandation : planification automatique sous contraintes (enseignant, local, volume horaire, disponibilité, matière) + intervention/validation humaine.
- **Présence prise pour chaque séance** de cours (règle utilisateur), avec séance, appel, statut présent/retard/absent/excusé, correctif/auteur/horodatage; récapitulatif par jour, classe, cours et période. Maternelle : séance ou demi-journée si l'organisation réelle ne dispose pas de cours distincts.
- Éviter fausse précision de « participation » : un indicateur qualitatif ne découle pas automatiquement de la présence.
- Feuille d'appel téléchargeable seulement pour la classe/cours autorisé; notifications parentes non immédiates sans délai de vérification.

## Pédagogie complémentaire

Backend V1 : devoirs et ressources, cahier de textes, remise et suivi des devoirs, communication classe/parent, feedback enseignant, progression de compétences; intégration visuelle en vagues. V1 n'est pas un LMS complet avec visioconférence ou proctoring à distance.

## Prérequis de qualité

Tester scénarios au moins : école maternelle à bilan narratif; primaire RDC; secondaire technique; université LMD à 30 crédits/semestre dans le référentiel applicable; école internationale à calendrier/notes distincts; enseignant multisite; révision d'une note publiée; transfert entre tenants; diplôme extérieur non vérifié.

Sources : [MINEDU niveaux](https://edu-nc.gouv.cd/niveaux), [examens](https://edu-nc.gouv.cd/epreuves-certificatives), [programme](https://edu-nc.gouv.cd/programmes-nationaux), [UNESCO ISCED](https://www.uis.unesco.org/en/methods-and-tools/isced).
