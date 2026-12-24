# ShuleOps O.R.I.E.N.T. — exigences métier V1

**Date :** 2026-12-24  
**Statut : cadrage propriétaire ; aucun backend scolaire fonctionnel déclaré livré.**

## Mission et périmètre

Gérer le cycle de vie scolaire et universitaire de la maternelle à l'enseignement supérieur/universitaire. Les centres de formation indépendants et l'éducation non formelle sont hors cible V1. Les filières techniques/professionnelles des établissements secondaires reconnus restent comprises.

Marché : établissements publics, privés et assimilés ; priorité commerciale privée ; pilote à Kolwezi puis Lubumbashi ; expansion nationale. Les établissements internationaux utilisent des profils de cursus explicites, sans équivalence présumée.

## Architecture produit

ShuleOps est autonome selon ADR-003. Il possède ses comptes/sessions, organisations, établissements, permissions, données académiques, School Finance et SaaS Billing. Aucune dépendance à Monarque Connect n'est requise. Une fédération externe future est optionnelle et doit faire l'objet d'un contrat et d'une revue de sécurité.

## Règles de produit

- Backend couvrant les domaines validés, mais disponibilité déclarée seulement après code, tests, recette et mise en service.
- Profils réglementaires versionnés et réglages d'établissement contraints.
- Une personne peut avoir plusieurs affiliations simultanées ; compte et dossier scolaire restent distincts.
- Les écoles contrôlent leurs documents ; continuité du dossier ne signifie jamais lecture inter-tenant automatique.
- Notes, crédits, bulletins, décisions, paiements et documents ont historique et validation.
- Français au lancement ; i18n dès V1.
- Web responsive en priorité ; offline limité aux opérations réconciliables.
- Les intégrations externes ne sont pas des dépendances de fonctionnement.

## Domaines fonctionnels V1

| Domaine | Couverture prévue |
|---|---|
| Fondations | comptes, sessions, organisations, établissements, permissions, audit, réglages |
| Scolarité | admissions, listes d'attente, inscriptions, réinscriptions, classes, transferts, sorties |
| Dossier apprenant | identité pédagogique, historique, pièces, attestations vérifiables |
| Personnel | enseignants, personnel, affectations multi-structures |
| Maternelle | observations, compétences, bilans qualitatifs, présence |
| Primaire/secondaire | matières, programmes, devoirs, cotations, conseils, bulletins |
| Supérieur | facultés, départements, parcours LMD, UE/EC, crédits, jurys, mémoires, stages |
| Vie scolaire | emplois du temps, présence par séance, retards, justificatifs, discipline |
| School Finance | grilles, échéances, remises, bourses, créances, encaissements, remboursements |
| SaaS Billing | abonnement ShuleOps, essais, factures, renouvellement et résiliation |
| Documents | cartes, certificats, attestations, feuilles d'appel, bulletins, QR opaques |
| Familles | relations parent-enfant vérifiées, délégations et communications |
| Plateforme | notifications, tableaux de bord, imports, exports, provenance, offline contrôlé |

## Anti-exigences

- Pas de dépendance fonctionnelle à Monarque Connect.
- Pas de centre de formation autonome en V1.
- Pas de note universelle, frais présumés légaux ou conversion automatique des diplômes.
- Pas de QR exposant des données sensibles.
- Pas de copie globale de dossiers inter-écoles.
- Pas de confirmation financière offline.
- Pas de promesse de conformité réglementaire sans validation.

## Commercial et conformité

Aucun tarif, taxe, périodicité, garantie ou condition de remboursement n'est fixé par ce document. Toute offre commerciale doit être approuvée, contractualisée et techniquement opérable avant publication.

Les références RDC et internationales du [registre de recherche](RESEARCH-AND-VALIDATION-REGISTER.md) guident la conception, mais ne remplacent pas une validation officielle et juridique actualisée.
