> **NOTE HISTORIQUE — l'orientation métier détaillée est documentée dans [ADR-002](ADR-002-EDUCATION-DOMAIN-AND-TENANCY.md).** Cette ADR-001 subsiste pour traçabilité, sans autoriser de modification du Core.

# ADR-001 — Domaine académique ShuleOps et Core Monarque Connect

**Date :** 2026-11-19  
**Statut :** PROPOSÉ — décision de déploiement à arbitrer; aucune implémentation approuvée par ce seul document.

## Constat vérifié

Le backend Monarque Connect est un monolithe modulaire API-first NestJS / PostgreSQL / Prisma. Il gère organisations, établissements, utilisateurs et droits staff, scopes produit, quotas, opérations financières, documents et Outbox. Le Core est réutilisé dans la stratégie multi-produit existante avec ZAMUREK (ADR-039).

Le catalogue produit observé dans `prisma/seed.ts` comprend `MONARQUE_CONNECT` et `ZAMUREK`, **pas `SHULEOPS`**. L'authentification runtime parent/élève et les modules pédagogiques ne sont pas documentés comme livrés.

Sources audit du 19/11/2026 : [AppModule](https://github.com/jupi-z/Monarque-Connect/blob/main/src/app.module.ts), [ADR-039](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/104_ADR_039_SHARED_COMMERCE_CORE_ZAMUREK.md), [produits/entitlements](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/116_C1_PRODUCT_CATALOG_AND_ENTITLEMENTS_CONTRACT.md), [passation C8](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/150_C8_BACKEND_TO_FRONTEND_PILOT_HANDOFF.md). Référence `main@9572010106f365e4a821808657e8263a5441b2aa`.

## Proposition

1. ShuleOps est un produit scolaire distinct; pas de dépendance à ERPNext ou Frappe Education.
2. Le dépôt ShuleOps porte la logique académique, ses modèles, applications clientes, adaptateurs, contrats et tests.
3. Le Core reste l'autorité des identités internes, `organizationId`, établissements, entitlements et écritures commerciales canoniques. Les ressources scolaires gardent une autorisation plus fine.
4. Une école ou entité gestionnaire correspond *en hypothèse de travail* à une Organization; un campus peut correspondre à un Establishment après validation métier. Classes, sections et groupes ne sont jamais des établissements du Core.
5. `SHULEOPS` sera un code produit distinct, à ajouter au registre du Core **uniquement après autorisation spécifique sur ce dépôt externe**. Les resolveurs historiques Connect restent exclusivement Connect.
6. Une inscription, une note ou un bulletin sont des vérités académiques, non des SalesOrder. Les frais scolaires utilisent des règles métiers ShuleOps, mais la facturation/paiement effectifs doivent reposer sur les ressources canoniques Core après développement des contrats nécessaires.
7. L'échec d'un service IA ne doit jamais empêcher les parcours académiques; aucun moteur IA autonome n'est requis pour la première version.

## Alternatives à instruire

**A — Module scolaire dans le monolithe Core.** Facilite les transactions uniques et l'identité commune; couplage fort des releases et nécessité de modifier Monarque Connect.

**B — Service académique autonome relié au Core par API.** Séparation des règles, déploiement et données pédagogiques; exige un mécanisme d'identité de service, des contrats fermés, l'idempotence et le rapprochement des transactions croisées.

**Orientation de travail : B, sous réserve d'un prototype contractuel et d'une revue de sûreté.** Pas d'engagement irréversible de topologie avant ces preuves. Aucun accès direct ShuleOps à PostgreSQL du Core.

## Conséquences / vérifications

- Contrats versionnés et tests de compatibilité N/N-1 lorsque des clients sont déployés.
- Vérification serveur : tenant, produit, établissement, rôle scolaire, élève concerné et relation responsable.
- Transactions de frais : pas de double ledger, idempotence, événements et réconciliation contrôlés.
- Identifiant élève distinct de `User.id`; les élèves sans compte restent possibles.
- Migration additive, audit des corrections de notes et snapshot des bulletins.
- Ne jamais déclarer la connexion au Core disponible avant test E2E sur les versions réellement déployées.

**Instruction du propriétaire pour ce travail : Monarque Connect doit rester strictement inchangé.** Tout besoin d'extension est consigné ici pour une décision ultérieure.
