# ADR-008 — Finance scolaire autonome et facturation SaaS

**Date :** 2026-12-24  
**Statut : ADOPTÉ POUR LE MODÈLE ; paiements réels et conformité soumis à validation.**  
**Dépend de :** ADR-003, ADR-004, ADR-007

## Décision

ShuleOps possède ses propres domaines financiers et commerciaux. Aucune dépendance runtime à Monarque Connect n'est requise.

Deux sous-domaines distincts sont obligatoires :

1. School Finance : frais, échéanciers, débiteurs, allocations, remises, bourses, paiements, reçus, crédits, remboursements, rapprochement et clôture d'une école.
2. SaaS Billing : plans, essais, abonnements, factures d'abonnement, paiements, renouvellements, suspension et résiliation de ShuleOps.

Ils peuvent partager des primitives techniques génériques, mais jamais leurs agrégats, comptes, règles ou journaux métier. Un paiement parent ne règle jamais un abonnement SaaS.

## Invariants financiers

- Montants en unités mineures entières, devise explicite et précision définie par devise.
- Aucun float binaire pour les montants.
- Écritures confirmées immuables ; corrections par contre-écriture/annulation et nouvelle écriture liée.
- Chaque commande d'encaissement/remboursement possède une clé d'idempotence, une portée, une empreinte de requête et un résultat durable.
- Même clé et même payload : résultat initial ; même clé et payload différent : rejet.
- Opérations concurrentes protégées par transaction, verrouillage, contrainte ou mise à jour conditionnelle.
- Paiements externes PENDING jusqu'à vérification serveur par callback signé ou interrogation authentifiée du fournisseur.
- Callbacks authentifiés, idempotents et corrélés à une opération connue.
- Aucun statut payé fondé sur une capture, paramètre client ou réponse frontend.
- Remboursements distincts, liés à l'encaissement original, autorisés et justifiés.
- Rapprochement bancaire/PSP ; les écarts restent visibles et ne sont pas résolus automatiquement.

## Autorité et conformité

Chaque établissement possède un périmètre comptable explicite. Le modèle distingue créance, encaissement, allocation, crédit, remboursement et correction. Les règles comptables, taxes, pièces, clôture et plan de comptes doivent être validés par un professionnel compétent en RDC avant production.

La prise en charge de CDF et USD dans le schéma n'autorise pas à libeller ou encaisser dans les deux devises. Les règles de change, frais scolaires, fiscalité et moyens de paiement doivent être revérifiés avant production. Chaque taux conserve source, date, validité, opérateur et preuve ; aucune opération confirmée n'est recalculée rétroactivement.

Aucune taxe, pénalité, garantie ou règle de remboursement n'est codée en dur sans source officielle datée et revue juridique. Une règle incertaine reste inactive en PENDING_VERIFICATION.

## SaaS Billing

Ne pas supposer de tarifs, périodicités, taxes ou garantie de remboursement non approuvés. Pilote gratuit, conversion payante et résiliation sont des états et consentements distincts. Aucun prélèvement ou renouvellement automatique sans base contractuelle et consentement explicite.

## Fournisseurs

Les adaptateurs Mobile Money, PSP, banque, email et SMS sont facultatifs. Un fournisseur n'est déclaré opérationnel qu'après tests sandbox, signature, retries, rapprochement, remboursements et preuve d'environnement réel autorisé.

## Références

- [OWASP — Business Logic Security](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html)
- [BCC — Réglementation du change en RDC](https://www.bcc.cd/sites/default/files/pdffiles/reglementation_du_change_en_republique_democratique_du_congo.pdf)
