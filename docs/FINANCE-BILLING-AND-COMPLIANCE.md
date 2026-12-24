# Finance scolaire, SaaS Billing, devises et conformité

**Statut : cadrage ; aucun paiement réel ou moteur financier n'est déclaré livré.**  
**Référence :** [ADR-008](ADR-008-FINANCE-AND-IDEMPOTENCY.md).

## Séparation impérative

ShuleOps est autonome et possède deux domaines financiers distincts :

- **School Finance** : définition des frais dus, échéanciers, remises, bourses, créances, allocations, paiements, reçus, crédits, remboursements et rapprochement propres à chaque établissement.
- **SaaS Billing** : plans, essais, abonnements, factures, paiements, renouvellements, suspension et résiliation du produit ShuleOps.

Aucun paiement de frais scolaires ne règle l'abonnement SaaS. Aucun agrégat, journal ou solde n'est partagé entre les deux domaines.

## Invariants techniques

- Montants en unités mineures entières, devise explicite ; aucun float binaire.
- Écritures confirmées immuables ; correction par contre-écriture liée.
- Clé d'idempotence et empreinte de requête pour encaissements, remboursements et callbacks.
- Même clé + même payload = résultat initial ; même clé + payload différent = rejet.
- Transactions et contrôles de concurrence empêchent double débit ou solde incohérent.
- Paiement externe en attente jusqu'à vérification serveur authentifiée.
- Reçu et statut payé uniquement après écriture confirmée.
- Rapprochement explicite ; écarts visibles.
- Aucun blocage académique automatique pour impayé sans décision et validation réglementaire.

## RDC — change, frais et fiscalité

La réglementation BCC sur le change et les règles applicables aux frais scolaires doivent être revérifiées avant toute mise en production. Le schéma peut gérer CDF et USD, mais cela ne vaut pas autorisation de facturer ou encaisser dans les deux devises. Chaque taux conserve source, date, validité, opérateur et preuve ; aucune opération confirmée n'est recalculée rétroactivement.

Les taxes, frais, pénalités, taux, règles de remboursement et obligations fiscales restent inactifs tant que leur source officielle, leur champ d'application et leur version n'ont pas été vérifiés par une revue compétente. La présence d'une référence dans ce dépôt n'est pas un avis juridique.

## Moyens de paiement

Cash, virement, dépôt et autres méthodes manuelles peuvent être modélisés, mais un règlement manuel doit être vérifié et rapproché par un rôle autorisé. Mobile Money et PSP restent des adaptateurs optionnels, non opérationnels avant tests sandbox/live autorisés, signatures, retries, rapprochement et remboursement.

## SaaS Billing

Aucun tarif chiffré n'est fixé ici. Le pilote gratuit, la conversion commerciale, le renouvellement et la résiliation doivent être des états distincts avec consentement explicite. La garantie de remboursement n'est pas affichée avant validation contractuelle, juridique et technique.

## Références

- [BCC — Réglementation du change en RDC](https://www.bcc.cd/sites/default/files/pdffiles/reglementation_du_change_en_republique_democratique_du_congo.pdf)
- [OWASP — Business Logic Security](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html)
- [Registre de recherche et validation](RESEARCH-AND-VALIDATION-REGISTER.md)
