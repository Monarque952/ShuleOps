# Permissions, approbations et parcours utilisateurs

**Statut : matrice métier cible à transformer en policies testées.**  
**Référence :** [ADR-006](ADR-006-IDENTITY-AND-AUTHORIZATION.md).

## Principes

L'identité UserAccount est autonome dans ShuleOps. Les rôles sont contextuels, multiples, datés et révocables. Le modèle d'autorisation combine RBAC et ABAC. Le rôle technique ou administratif ne donne pas automatiquement accès aux notes, dossiers ou données financières.

Les permissions sont atomiques, versionnées et contrôlées côté serveur. Les rôles personnalisés assemblent uniquement des permissions autorisées. Aucun rôle ne peut neutraliser une validation réglementaire, la séparation des tâches ou l'isolation tenant.

## Profils par défaut

| Profil | Accès de base | Limites |
|---|---|---|
| Administrateur plateforme | provisioning et sécurité | pas de lecture scolaire illimitée |
| Propriétaire/gestionnaire groupe | tenants explicitement délégués | aucun transfert financier implicite |
| Direction établissement | pilotage et arbitrages délégués | contrôle des conflits d'intérêts |
| Direction études / jury | validation pédagogique | séparation saisie/approbation |
| Secrétariat / admissions | candidatures, inscriptions, dossiers | pas de mutation de notes validées |
| Enseignant | cours affectés, appel, notes brouillon | pas d'accès hors affectation |
| Comptabilité / caissier | opérations financières autorisées | pas de lecture pédagogique globale |
| Responsable légal | enfants reliés et champs permis | relation vérifiée et révocable |
| Apprenant | son dossier et ressources permises | aucune lecture des autres dossiers |
| Auditeur / inspecteur | accès borné, tracé et expirant | aucune mutation |

## Règle d'autorisation

Chaque opération vérifie principal actif, tenant, établissement, unité, rôle, permission, affectation, relation à la ressource, validité temporelle et conflits d'intérêts. Le client ne fournit jamais la preuve de son propre scope.

## Workflows

Admission : candidature → contrôle → décision humaine → inscription.  
Résultats : saisie → vérification → délibération → approbation → publication → correction versionnée.  
Présences : appel par séance → clôture → justification/correction auditée.  
Paiement : échéance → commande idempotente → vérification → rapprochement → reçu.  
Transfert : demande → contrôle d'autorité → autorisation → justificatif → réception → conservation source.  
Communication : audience explicite → consentement/politique → livraison → historique.

## Séparation des tâches

Les initiateurs ne valident pas seuls les opérations sensibles lorsque la politique exige une seconde approbation. Les exceptions sont motivées, limitées dans le temps et auditées.

## Expérience utilisateur

Sélecteur de profil/organisation/établissement après connexion. Le changement de contexte déclenche une revalidation serveur. Le dashboard est dérivé du rôle actif ; masquer un bouton n'est jamais une mesure d'autorisation.
