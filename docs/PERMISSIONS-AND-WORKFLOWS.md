# Permissions, approbations et parcours des utilisateurs

**Statut : proposition de matrice métier à transformer en policy testée.**

## Principes

L'identité `User` est globale et unique; les rôles ShuleOps sont **contextuels et multiples**; le rôle Core `OWNER/ADMIN/SALES/FINANCE/OPERATIONS/VIEWER` ne remplace pas les rôles métier scolaires et ne doit pas leur accorder des droits par conversion automatique. Autoriser des rôles personnalisés **à partir de permissions fines approuvées**, sans possibilité de créer arbitrairement un rôle PLATFORM ou de supprimer les validations réglementaires.

## Profils par défaut

| Profil | Accès de base | Limites / validation |
|---|---|---|
| Administrateur plateforme Core | Provisioning, sécurité/tenancy, support sécurisé | Pas de lecture illimitée des notes/dossiers par défaut |
| Propriétaire/gestionnaire du groupe scolaire | Pilotage du ou des tenants explicitement délégués | Aucun transfert financier inter-tenant implicite |
| Direction d'établissement | Gestion académique, arbitrages selon délégations | Ne valide pas une opération dont elle est bénéficiaire en conflit d'intérêt |
| Direction des études / doyen / jury | Validation programmes/notes/délibérations/relevés | Séparation saisie et approbation quand requise |
| Secrétariat / admissions | Candidatures, inscriptions, dossiers, attestations | Ne modifie pas notes validées ou paiements |
| Enseignant / professeur | Planning, cours affectés, appel à chaque séance, cotation brouillon | Aucune modification de notes d'autres cours ou des siennes comme apprenant |
| Comptabilité / caissier | Frais/échéances et écritures financières autorisées par Core | Pas de droit de lecture pédagogique global |
| Responsable légal | Enfants reliés et champs autorisés par lien vérifié | Révocation, garde et restrictions documentées |
| Apprenant | Son propre dossier et ressources permises selon âge | Aucune lecture du dossier des autres |
| Auditeur / inspecteur | Accès expressément borné, tracé et expirant | Ne peut pas muter les résultats ni règlements |

## Workflows d'approbation

1. **Admission** : demande → contrôle pièces → sélection/décision motivée → inscription → notification. Liste d'attente et réinscription distinctes.
2. **Résultats** : saisie enseignant → verrouillage période → vérification/contrôle → délibération → approbation et publication → correction motivée (version ultérieure).
3. **Présences** : appel par séance → clôture → justification avec preuve si applicable → contestation/révision auditée.
4. **Paiement** : attribution échéance/finance scolaire → commande canonique Core → paiement **vérifié** → rapprochement → reçu → exception/remboursement par capacité Core.
5. **Transfert** : demande → vérification identité/qualité du demandeur → autorisation → délivrance de relevé signé → réception → conservation dans l'école source.
6. **Communication** : établissement émetteur, destinataires explicitement visés, consentements et canaux, historique expéditeur/notifications/erreurs.

## ABAC + RBAC

Résolution côté serveur : sujet authentifié/délégué + tenant + produit + établissement + rôle scolaire + affectation + ressource + action + validité temporelle + conflits d'intérêts. Les rôles par défaut facilitent l'initialisation; les permissions atomiques rendent la politique auditable.

Les permissions personnalisées n'autorisent ni contournement des droits Core, ni accès aux logs/secrets, ni suppression de la provenance, ni élargissement d'accès aux mineurs sans revue.

## Expérience utilisateur

Sélecteur **profil/organisation/établissement** après login unique, sans afficher simultanément les données d'établissements indépendants; changement de contexte avec revalidation serveur. Dashboard dépendant du rôle actif et activités accessibles, jamais des permissions supposées côté frontend.
