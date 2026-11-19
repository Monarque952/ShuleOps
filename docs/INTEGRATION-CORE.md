# Contrat cible ShuleOps ↔ Monarque Connect

**Statut : cible; aucun runtime ShuleOps ↔ Core n'est déclaré livré. Monarque Connect est en lecture seule dans cette mission.**

## Ownership des données

| Référentiel / opération | Autorité |
|---|---|
| Utilisateur interne, sessions staff, Organization, Establishment | Monarque Connect |
| Catalogue produit, subscription, entitlements, quotas et suspension | Monarque Connect |
| Élève, responsable, année, classe, matière, affectation, présence, note, bulletin | ShuleOps |
| Définition des frais, échéancier et attribution de remise/bourse scolaire | ShuleOps |
| Facture commerciale effective, PaymentRecord, compte/mouvement de caisse, reçu financier | Monarque Connect |
| Provenance événements et écritures financières canoniques | Monarque Connect |

## Scopes et identité

- Le client ne choisit jamais son rôle, tenant, produit ou établissement comme preuve d'autorisation.
- `organizationId` et `establishmentId` doivent être résolus et contrôlés par le serveur.
- `productCode = SHULEOPS` n'existe pas encore dans le registre observé du Core; aucune permission ShuleOps n'est donc disponible par ce seul document.
- Staff : membership valide + entitlements + rôle scolaire + affectation à la ressource.
- Élève : `studentId` distinct de `User.id`; compte de connexion facultatif.
- Responsable : liaison à l'élève avec preuves, statut, révocation et audit; pas de rapprochement automatique par adresse email.
- Identité de service : à concevoir et tester (authentification du consommateur, délégation limitée, vérification de l'acteur, anti-rejeu, rotation secrets et droits minimaux).

## Contrats techniques

1. L'OpenAPI du Core est la référence des capacités **actuellement** exposées, pas des APIs imaginées par ShuleOps.
2. Toute façade scolaire suit un OpenAPI versionné autonome; pour chaque opération Core consommée, consigner URL de source, SHA, schéma d'entrée/sortie et capacités exigées.
3. Ne jamais réécrire les migrations publiées du Core, ni partager directement ses tables ou ses identifiants privés au-delà des contrats.
4. Les workflows multi-services appliquent idempotence + corrélation + retry borné + événements durables + compensation/réconciliation. L'état « payé » exige une écriture canoniquement vérifiée, pas un callback non authentifié.
5. Les factures SaaS des écoles clientes et les frais scolaires des familles sont deux domaines distincts.
6. Les opérations bloquées par les contrats Core manquants restent `BLOCKED_CORE_CONTRACT`, sans endpoints fictifs.

## Preuves minimales avant intégration
- École A et B, établissement A1/A2, comptes staff autorisés/non autorisés, produits Connect et ShuleOps.
- Tests de refus inter-organisation, inter-établissement, inter-produit, élève non lié et enseignant non affecté.
- Suspension d'un seul produit n'ouvre ni ne désactive les autres de manière implicite.
- 2 appels concurrents et 2 retries d'une même facture = 1 écriture canonique, audit et résultat reproductible.
- Révocation d'une délégation effective dès la requête suivante.

Sources : [C2 Identity](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/119_C2_IDENTITY_TENANCY_CONTRACT.md), [contrats interproduits](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/106_SHARED_PRODUCT_CONTRACTS.md), [C8 handoff](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/150_C8_BACKEND_TO_FRONTEND_PILOT_HANDOFF.md).
