# Demandes d'évolution du Core Monarque Connect — **sans modification du Core**

**Date de référence :** `jupi-z/Monarque-Connect main@9572010106f365e4a821808657e8263a5441b2aa` (audit 19/11/2026).  
**Statut :** analyse et demandes à soumettre à un futur mandat séparé. **Aucune PR, commit, issue ou migration ne doit être créé dans Monarque Connect au titre de ce travail.**

## État vérifié

- `src/products/product-code.ts` n'autorise que `MONARQUE_CONNECT` et `ZAMUREK`.
- `prisma/seed.ts` ne prépare aucun forfait, module ou business type éducatif.
- `src/tenancy/organization.service.ts` crée une Organization avec `CONNECT` comme abonnement de départ, un Establishment principal et un Membership `OWNER`.
- `src/auth/auth.service.ts` réalise register/login/refresh/logout, avec compte e-mail et mot de passe; le parcours Monarque Auth/OIDC n'est pas intégré.
- `src/tenancy/authorization.service.ts` vérifie des memberships staff et des rôles commerciaux Core; il ne connaît pas le rôle enseignant/élève/parent.
- `src/entitlements/subscription.service.ts` comprend un resolver explicitement par produit, conservant l'ancien resolver Connect.
- `src/sales/payment.service.ts` permet des paiements **partiels enregistrés**, sans dépasser la facture et avec reversals documentés; pas de paiement électronique live vérifié.
- `src/billing/billing-lifecycle.service.ts` conserve des flux SaaS de compatibilité `MONARQUE_CONNECT`, pas une tarification annuelle ShuleOps déjà exécutable.
- `src/billing/billing-mode.ts` empêche la facturation commerciale lorsque `PILOT_FREE_MODE` est activé; le pilote Connect actuel ne prouve aucune commercialisation.
- `Docs/152_C9_PILOT_DEPLOYMENT_EVIDENCE.md` atteste un pilote limité le 18/11, pas une readiness fiscale/PSP.

## Demandes classées

| ID | Priorité | À construire **dans le Core**, après nouveau mandat | Pourquoi pas dans ShuleOps |
|---|---|---|---|
| MC-EDU-01 | P0 | Enregistrer `SHULEOPS` dans `PRODUCT_CODES`, ProductCatalog, ProductModule, entitlements, quotas et suspension isolée | Source commune des droits produit |
| MC-EDU-02 | P0 | Onboarding d'une Organization scolaire déjà existante ou nouvelle, sans ouvrir automatiquement les modules Connect, avec type scolaire et scopes d'établissement | Provisioning/tenancy Core |
| MC-EDU-03 | P0 | Délégation identité/service Core→API ShuleOps, validation JWT/audience/service, revocation, session/introspection ou émission limitée | Identité et trust communs |
| MC-EDU-04 | P0 | Acteurs authentifiés parent/apprenant ou modèle de délégation vérifié; lien `User` et principal sans faux membership staff | Auth et principals partagés |
| MC-EDU-05 | P0 | Capacités d'intégration des frais scolaires avec Sales/Invoice/Payment/Cash, idempotence, scoping SHULEOPS, politique d'échéancier/remise/surplus/credit/refund contractuelle | Écritures financières canoniques |
| MC-EDU-06 | P0 | Billing SaaS annuel `SHULEOPS` indépendant, provisioning plan, pilote gratuit 90 jours, garantie remboursement 30 jours **si approuvée**, requêtes/remboursements auditables | Factures d'abonnement SaaS exclusivement Core |
| MC-EDU-07 | P1 | Connexions réseaux B2B scolaires et politique de publication opt-in, consentements/restrictions mineurs | Network propriétaire du Core |
| MC-EDU-08 | P1 | Contrat de notifications partagées si Core adopte une couche omnicanale et consentements globaux; conserver adaptateur pédagogique ShuleOps | Éviter moteur notification concurrent si transverse |
| MC-EDU-09 | P1 | Finance étendue : allocations de paiements, crédits/remboursements partiels, rapprochement PSP, devises et FX soumis aux règles applicables | Pas de double ledger |
| MC-EDU-10 | P2 | Reporting transverse et observabilité des événements sans exposer PII scolaire | Plateforme commune, données privées dans ShuleOps |

### Spécifiquement **dans ShuleOps**, pas Core

Identité pédagogique `LearnerId`, relations pédagogiques parent/élève, academic record index, année/cycle/cursus, classe/UE/EC, enseignants et affectations académiques, emploi du temps, présence, évaluations, notes, conseils/jurys, examens certificatifs, bulletin/relevé, moteur de documents scolaires, frais **en tant que règles d'exigibilité scolaire** (mais aucun ledger), import scolaire, parcours institutionnels, droits académiques fins, dashboards scolaires et communications pédagogiques.

## Compatibilité et garde-fous

- Chaque changement Core doit être additif avec migrations et tests de compatibilité `MONARQUE_CONNECT` / `ZAMUREK`; pas de reprise des anciennes migrations.
- Ne jamais faire de `SHULEOPS` un alias de `MONARQUE_CONNECT` ou de ses entitlements.
- Ne pas forcer tous les élèves à devenir Core `User` ni tous les parents à devenir STAFF.
- Ne pas utiliser les tables Sales comme dossiers d'admission/notes.
- Aucune répétition de facture/paiement ne doit produire deux écritures.
- Chaque contrat futur devra être décrit dans une version d'OpenAPI et une suite E2E cross-tenant/cross-product.
- L'ajout du produit et du Billing commercial ne vaut ni activation du PSP ni autorisation légale de facturer.

## Sources directes

- [Code produit](https://github.com/jupi-z/Monarque-Connect/blob/main/src/products/product-code.ts)
- [Seed](https://github.com/jupi-z/Monarque-Connect/blob/main/prisma/seed.ts)
- [Auth](https://github.com/jupi-z/Monarque-Connect/blob/main/src/auth/auth.service.ts)
- [Tenancy](https://github.com/jupi-z/Monarque-Connect/blob/main/src/tenancy/organization.service.ts)
- [Payment](https://github.com/jupi-z/Monarque-Connect/blob/main/src/sales/payment.service.ts)
- [Billing](https://github.com/jupi-z/Monarque-Connect/blob/main/src/billing/billing-lifecycle.service.ts)
- [Pilote C9](https://github.com/jupi-z/Monarque-Connect/blob/main/Docs/152_C9_PILOT_DEPLOYMENT_EVIDENCE.md)
