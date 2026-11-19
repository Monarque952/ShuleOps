> **ARCHIVE / HISTORIQUE — supersédé comme périmètre fonctionnel par [PRODUCT_REQUIREMENTS_V1](PRODUCT_REQUIREMENTS_V1.md) (19/11/2026).** Les décisions ci-dessous restent conservées comme trace du cadrage initial; ne pas les utiliser pour restreindre la V1 backend multi-niveaux.

# ShuleOps — périmètre de MVP envisagé

**Statut : conception, non implémenté.** Les intitulés ci-dessous sont des objectifs et non des fonctionnalités disponibles.

## Administration et scolarité
- Paramètres établissement/campus, années et périodes scolaires, niveaux, filières/sections, classes et groupes.
- Élèves, responsables vérifiés, admissions, inscriptions et réinscriptions avec historique.
- Enseignants, affectations, matières, enseignements et emplois du temps simples.
- Présences datées, corrections auditées.
- Évaluations, notes, règles déterministes de calcul, validation et bulletins versionnés.
- Opérations de secrétariat et exports sécurisés.

## Fonctions partagées envisagées via Core
- Identités du personnel, organisations, établissements, entitlements et rôles de base.
- Frais scolaires, échéances et remises **modélisés dans ShuleOps**; documents financiers, paiement constaté et caisse **canoniques dans Monarque Connect** après contrat adéquat.
- Documents sensibles selon des règles de stockage et de portée validées; les pièces financières sont émises par le Core.

## Non inclus en MVP initial
- Paie/RH complète; internat, bibliothèque, transport et cantine; application mobile native.
- Accès parent/élève en production avant parcours d'identification et de délégation testé.
- PSP, facturation fiscale officielle ou conformité déclarée sans preuves externes.
- Moteur IA/agent autonome et toute décision scolaire finale prise sans validation autorisée.

## Acceptation
- Parcours complet directeur / secrétariat / enseignant avec données de démonstration.
- Isolation testée sur 2 organisations, 2 établissements et des classes/élèves distincts.
- Toute correction de note laisse un historique explicite; bulletin calculé depuis snapshot reproductible.
- Permissions et export soumis à contrôle serveur; absence de données privées dans les logs.
- Rejeu d'une émission financière sans duplication; aucun montant confirmé sur simple requête cliente.
- Tests unitaires, PostgreSQL, HTTP E2E, contrat API et procédure de restauration validés avant usage réel.
