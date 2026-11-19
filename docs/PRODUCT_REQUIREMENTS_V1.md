# ShuleOps O.R.I.E.N.T. — exigences métier V1

**Date :** 2026-11-19 | **Statut :** cadrage propriétaire consolidé à partir des réponses 01–44 | **Produit :** ShuleOps | **Code livré :** aucun backend scolaire à cette date.

## Mission et périmètre

Gérer le cycle de vie scolaire et académique, de la maternelle à l'enseignement supérieur/universitaire, sur un **compte d'identité commun**, des écoles multi-tenant et un Core de services transversal Monarque Connect. **Les centres de formation indépendants et l'éducation non formelle sont hors cible V1**. Les filières techniques/professionnelles *des établissements secondaires reconnus* restent comprises.

Marché : tous les établissements scolaires/universitaires publics, privés et assimilés; priorité commerciale privée, pilote à Kolwezi puis Lubumbashi, expansion nationale. Prise en charge des établissements à programme RDC et des établissements internationaux par profils de cursus explicites, jamais par hypothèse d'équivalence.

## Règles de produit décidées

- Backend V1 **complet en termes de domaines définis et de parcours métier validés** pour tous les niveaux. Cela n'autorise pas d'annoncer une disponibilité avant développement, tests et mise en service. Les interfaces peuvent faire l'objet de vagues de livraison indépendantes.
- Configuration multi-niveaux via **profils réglementaires/versionnés + réglages établissements contraints**, plutôt que liberté totale pouvant violer un programme applicable.
- Un utilisateur connecté = une identité du Core, avec plusieurs mandats et appartenances simultanés; ne pas fusionner compte et dossier scolaire. Même personne, rôles différents dans des organisations différentes.
- Les écoles contrôlent l'accès à leurs documents; la continuité du dossier académique ne signifie **jamais** que tout autre établissement peut lire un dossier sans autorisation.
- Les notes, crédits, bulletins, délibérations, paiements et documents officiels disposent d'un historique et d'un workflow de validation; pas de décisions irréversibles automatiques non autorisées.
- ShuleOps tire le maximum des capacités réellement livrées du Core; les changements nécessaires sont spécifiés à part, sans modifier le dépôt Monarque Connect dans ce mandat.
- FR pour le lancement, i18n et séparation chaînes/traductions dès V1, EN ensuite.
- Web responsive en priorité, conception offline résiliente limitée aux opérations pouvant être réconciliées sans conflit; les écritures financières sensibles ne sont pas « confirmées » offline.
- Intégrer à terme le réseau B2B de Connect pour les établissements, uniquement selon les droits de publication/visibilité et consentements autorisés.

## Domaines fonctionnels V1 backend

| Domaine | Couverture prévue |
|---|---|
| Fondation | Provisioning école, organisation/campus, identité, rôles, produits, droits, audit, réglages versionnés |
| Scolarité | Candidature, admission, liste attente, inscription/réinscription, classe, transfert, abandon, suspension, réadmission, sortie |
| Dossier apprenant | Identité pédagogique globale, inscriptions locales, historique, pièces et attestations vérifiables, transferts consentis |
| Personnel | Affectation enseignants/admin dans plusieurs structures; disponibilité, enseignements, salles et ressources |
| Maternelle | Progression par compétences/observations, présence, bilans qualitatifs, responsables légaux |
| Primaire et secondaire | Matières, programmes, devoirs, cotations, périodes, conseils, classements paramétrables, bulletins et résultats certificatifs importés |
| Enseignement supérieur | Domaine/faculté/département, parcours LMD, UE/EC, semestres, crédits, sessions, jurys, mémoire/stage, relevé de notes |
| Temps et vie scolaire | Emploi du temps, conflits, présence par séance, retards et justificatifs, discipline proportionnée, communication |
| Finance métier | Grilles de frais/échéances/remises/dettes/bourses; ordre économique canonique Core, caisse, dépenses et rapprochement |
| Documents | Cartes, certificats, attestations, feuilles d'appel, bulletins/relevés, QR de vérification avec anti-divulgation |
| Relations familles | Liens parent-enfant, délégations vérifiables, communication, visibilité adaptée à l'âge et autorité |
| Canaux | Espaces admin, direction, enseignants, apprenants, responsables, comptabilité; page publique et admissions |
| Plateforme | Notifications, tableaux de bord, import assisté, exports, journal de provenance, confidentialité, sauvegardes |

Les moteurs de caisse/vente, les abonnements SaaS et les droits interproduits sont **hors backend scolaire** : ils appartiennent au Core.

## Stratégie de livraison

Le développement vise un **backend V1 à couverture large**, mais la **mise en production est conditionnée par parcours et gates**, y compris pour chaque niveau d'enseignement; une interface masquée ne compense pas un backend insuffisant. Test pilote : 1–2 établissements pour chacun des quatre ensembles (maternelle, primaire, secondaire, supérieur), soit 4–8 établissements souhaités si disponibles; ces chiffres sont des objectifs de recrutement, pas des établissements acquis.

## Commercial (décisions / propositions)

**Confirmé :** abonnement annuel; moteur Billing exclusivement Core; pilote établissement gratuit **90 jours**; proposition commerciale d'une **garantie de remboursement intégral pendant 30 jours à partir du premier paiement annuel**, dont les conditions devront être formalisées et le remboursement réellement pris en charge par le Core. Aucun tarif chiffré n'est fixé. **Attention :** le pilote 90 jours et la garantie 30 jours après achat sont deux programmes différents, non cumulés automatiquement en 120 jours de test.

**À cadrer avant commercialisation :** conditions exactes de garantie, offres éligibles, paiement initial, éventuels frais de déploiement, pays/résidence, prélèvements, fraude, date limite, canaux de remboursement et politique de données après résiliation.

## Anti-exigences

- Pas de deuxième auth, de deuxième portail de souscription, de deuxième ledger de paiements ou de copie de moteur commercial.
- Pas de centre de formation autonome, de « note standard » universelle, de frais inventés comme légalement dus, de QR exposant des données sensibles, ni de copie globale des dossiers inter-écoles.
- Pas de promesse de conformité (MINEDU/ESU/BCC/données personnelles) sans validation documentaire versionnée.

## Références

- [MINEDU-NC — niveaux](https://edu-nc.gouv.cd/niveaux), [examens certificatifs](https://edu-nc.gouv.cd/epreuves-certificatives), [programmes](https://edu-nc.gouv.cd/programmes-nationaux).
- [MINESURSI — Instruction académique 027 (LMD)](https://minesursi.gouv.cd/images/INSTRUCTION%20027.pdf).
- [UNESCO UIS — ISCED](https://www.uis.unesco.org/en/methods-and-tools/isced), classification de référence et non prescription nationale.
- [Monarque Connect — architecture partagée](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/104_ADR_039_SHARED_COMMERCE_CORE_ZAMUREK.md).
