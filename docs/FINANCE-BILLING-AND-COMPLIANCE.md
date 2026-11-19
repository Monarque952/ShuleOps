# Frais scolaires, devises, facturation et abonnement SaaS

**Statut : cadrage; pas d'intégration de paiement ou de nouvelle facturation livrée dans ShuleOps.**

## Séparation impérative

**Finance d'établissement (B2C)** : une école facture des frais à un parent/étudiant; ShuleOps définit ce qui est dû (année, niveau, catégorie, bourse, échéance, remise, exigibilité). **Monarque Connect** est source de vérité pour factures, paiements constatés, caisse, reçus, crédits et remboursements dès qu'un contrat d'intégration autorisé le permet.

**Billing SaaS (B2B)** : une organisation paie **ShuleOps** par abonnement annuel; exclusivement motorisé par le Billing/Subscriptions/Entitlements produit du Core. Jamais une facture de scolarité ne sert à payer l'abonnement SaaS.

## Règles scolaires cibles

- Définition des postes de frais par établissement/année/cycle/classe/activité, avec date, grille et politique versionnées; vérifier les frais autorisés par statut/autorité, sans préremplir des frais illégaux.
- Échéances, paiement partiel, crédit/excédent, remise, fratrie, bourse, exemption, arriérés, pénalité **seulement si permise et configurée**, engagements, relances respectueuses et litiges.
- Affectation d'un paiement au bon élève/débiteur/frais, y compris un parent payant pour plusieurs enfants; éviter les fusions de factures trans-tenant.
- Clôture, rapprochement et remboursements : tout état financier s'appuie sur le ledger Core; documents académiques ne portent pas de faux statut « payé ».
- Aucun blocage académique automatique pour impayés avant validation des règles légales et décision administrative explicite.

## RDC — point normatif sensible

La [Réglementation du change BCC publiée au Journal officiel du 28 mars 2014](https://www.bcc.cd/sites/default/files/pdffiles/reglementation_du_change_en_republique_democratique_du_congo.pdf), notamment son article 6, prévoit des règles particulières pour les **frais scolaires et académiques entre résidents**, fixés/payés en monnaie nationale selon ce texte. Une [communication provinciale relayée par l'ACP le 17/11/2025](https://acp.cd/province/maniema-rappel-au-respect-du-taux-de-change-officiel-pour-les-frais-scolaires/) rappelle l'usage du taux BCC dans la conversion de ces frais. **Application exacte 2026–2027, exceptions et éventuels textes ultérieurs : revue juridique/réglementaire à effectuer avant mise en service des règlements réels.**

Décision de conception : ShuleOps gère deux monnaies USD/CDF et peut stocker une **politique de taux par école**, mais **pas de taux arbitraire contraire aux normes applicables**. Une configuration doit contenir source BCC/autorité, nature du taux, valeur, date/heure, période de validité, opérateur, justification et preuve documentaire; un changement ne recalcule jamais rétroactivement une facture/payement déjà confirmé. Le Core doit faire l'évaluation monétaire et conserver le snapshot exact. Selon contexte réglementaire, afficher l'équivalent USD peut être distinct de l'autorisation de libeller/encaisser une dette scolaire en USD.

## Moyens de paiement

Abstraction Core `PaymentMethod/Provider` pour CASH, virement et dépôt bancaire, autres moyens manuels vérifiés, puis Mobile Money et PSP lorsque l'intégration homologuée/contractuelle sera disponible. Un établissement active seulement des méthodes autorisées **et techniquement vérifiées**. Aucun affichage « paiement réussi » fondé sur une réponse cliente non vérifiée. Certaines méthodes nécessiteront rapprochement humain jusqu'à livraison du provider.

La prise en charge de tous les moyens par le **schéma de données** ne signifie pas qu'ils seront tous opérationnels au lancement.

## Abonnement ShuleOps : décision commerciale

- Périodicité **annuelle uniquement**, tarifs/chiffres non fixés.
- **Pilote de 90 jours gratuits** pour les établissements sélectionnés, sans paiement, sans conversion automatique non consentie.
- **Offre commerciale ultérieure : remboursement intégral dans les 30 jours après le premier règlement annuel**, en cas d'insatisfaction selon conditions à établir par politique contractuelle versionnée.
- La garantie de 30 jours ne doit pas « consommer » les 90 jours du pilote : événements et droits séparés.
- Core Billing doit savoir représenter période, entitlements, plan, début, expiration, essai, première facture annuelle, demande de remboursement, approbation, remboursement provider, annulation et droits après remboursement.
- Remboursement effectif, frais de paiement, fraude, taxes, modalités de retrait, équivalence monnaie et preuve de restitution : à valider avant affichage public. Ne pas ajouter un bouton « remboursement automatique » si l'adaptateur Core n'existe pas.

## État actuel du Core

`PaymentService` accepte des `PaymentRecord` partiels sur Invoice émise et leurs reversals; les remboursements PSP live, les flux scolaires et les offres annuelles ShuleOps ne sont pas déclarés livrés. Le pilote Connect déployé le 18/11/2026 désactive explicitement le Billing commercial avec `PILOT_FREE_MODE`.

Sources : [payment.service.ts](https://github.com/jupi-z/Monarque-Connect/blob/main/src/sales/payment.service.ts), [billing-lifecycle.service.ts](https://github.com/jupi-z/Monarque-Connect/blob/main/src/billing/billing-lifecycle.service.ts), [pilote C9](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/152_C9_PILOT_DEPLOYMENT_EVIDENCE.md).

## Tests de recette

Un enfant avec deux responsables; parent payeur de deux enfants; remise datée; facture partiellement réglée; deux virements rapprochés, remboursement; avance; dette antérieure; taux modifié après émission; transaction en USD refusée si non permise; retry 20 fois d'un même encaissement => une écriture; facturation SaaS pilot distincte de l'encaissement scolaire.
