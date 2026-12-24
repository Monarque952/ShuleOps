# Registre des sources et validations externes

**Revue documentaire : 2026-12-24.** Les sources guident la conception ; elles ne constituent pas à elles seules un avis juridique, une certification de conformité ou une preuve de mise en œuvre.

## Sources techniques d'architecture et sécurité

| Domaine | Source | Usage | Limite |
|---|---|---|---|
| Sécurité multi-tenant | [OWASP Multi-Tenant Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html) | frontières tenant, RLS, rôles runtime, tests de fuite | adapter et tester dans l'implémentation |
| Isolation PostgreSQL | [PostgreSQL Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) | comportement RLS, rôle propriétaire, superuser et BYPASSRLS | version PostgreSQL déployée à vérifier |
| SaaS PostgreSQL | [Microsoft Azure — PostgreSQL multitenant](https://learn.microsoft.com/en-gb/azure/architecture/guide/multitenant/service/postgresql) | compromis DB/schema/shared tables | recommandations de conception, pas un benchmark ShuleOps |
| Modular monolith | [GitLab — Modular monolith](https://handbook.gitlab.com/handbook/engineering/architecture/design-documents/modular_monolith/) | ownership, interfaces, dépendances explicites | adapter au stack NestJS/Prisma |
| Outbox et coordination | [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) ; [Microsoft — Minimize coordination](https://learn.microsoft.com/en-gb/azure/architecture/guide/design-principles/minimize-coordination) | publication durable, idempotence et retries | livraison at-least-once à implémenter |
| Authentification | [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) | sessions, MFA, récupération et limitation | paramètres à définir dans le code |
| Autorisation | [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) | contrôles côté serveur et moindre privilège | tests propres à chaque ressource |
| Mots de passe | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | stockage robuste | algorithme et paramètres à vérifier |
| Sécurité applicative | [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) | référentiel de vérification | version ASVS à fixer au démarrage du projet |
| Audit | [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) | logs sans secrets/PII superflue | politique de conservation à valider |
| SRE | [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) | monitoring, incidents, SLO et restauration | SLO/RPO/RTO à définir sur mesures |

## Sources éducatives et réglementaires RDC

| Domaine | Institution / source | Usage de conception | Vérification avant production |
|---|---|---|---|
| Niveaux scolaires | [Ministère de l'Éducation nationale — niveaux](https://edu-nc.gouv.cd/niveaux) | cycles et niveaux | confirmer le programme applicable par type d'école et année |
| Examens nationaux | [Ministère de l'Éducation nationale — épreuves](https://edu-nc.gouv.cd/epreuves-certificatives) | ENAFEP, TENASOSP, EXETAT | autorité, procédures et formats |
| Programmes RDC | [Ministère de l'Éducation nationale — programmes](https://edu-nc.gouv.cd/programmes-nationaux) | cursus et matières | référentiel daté et autorisations |
| Supérieur LMD | [MESURSI — Instruction académique 027](https://minesursi.gouv.cd/images/INSTRUCTION%20027.pdf) | UE/EC, crédits, semestres, jurys | version applicable et directives 2026–2027 |
| Décret LMD | [Décret n°22/39 — Leganet](https://www.leganet.be/Legislation/Droit%20administratif/Enseignement/decret-22-39-06-12-2022-LMD-leganet.html) | architecture universitaire | confronter à publication officielle et textes ultérieurs |
| Standards comparatifs | [UNESCO UIS — ISCED](https://www.uis.unesco.org/en/methods-and-tools/isced) | catégorisation comparative | aucune équivalence automatique de diplômes |
| Gouvernance EMIS | [UNESCO UIS — EMIS](https://emis.uis.unesco.org/) | identifiants et qualité des données | politique d'identification et accès éthique |
| Change | [BCC — Réglementation du change RDC](https://www.bcc.cd/sites/default/files/pdffiles/reglementation_du_change_en_republique_democratique_du_congo.pdf) | conception des montants et devises | vérifier textes, exceptions et champ d'application actuels |
| Frais scolaires | [ACP — rappel provincial du 17/11/2025](https://acp.cd/province/maniema-rappel-au-respect-du-taux-de-change-officiel-pour-les-frais-scolaires/) | signal de vigilance sur taux | vérifier applicabilité exacte, province et année |
| Données personnelles | [Ministère de l'Économie numérique — Code du numérique, Ordonnance-loi 23/010](https://economienumerique.gouv.cd/mediatheque/documents) | protection des données, mineurs et transferts | avis juridique local et textes d'application |

## Références historiques Monarque Connect

Les documents Monarque Connect précédemment audités le 19/11/2026 sont conservés dans l'historique des décisions. Ils ne constituent plus une autorité runtime pour ShuleOps et ne sont pas nécessaires au fonctionnement du produit. Toute future fédération est optionnelle et soumise à mandat distinct.

## Points explicitement non validés

- Grilles officielles et formules détaillées par filière RDC.
- Procédures et autorités de délivrance de chaque document national/universitaire.
- Application 2026–2027 des règles de change selon statut, montant, type de frais et province.
- Base juridique, durées de conservation, droits des enfants/représentants et majorité.
- Conformité fiscale/comptable, certification PSP et intégration d'argent réel.
- Droit contractuel de garantie de remboursement et conditions de vente/résiliation.
- Exigences de localisation/hébergement et transferts internationaux.

**Règle :** une règle non vérifiée reste DRAFT ou PENDING_VERIFICATION et ne peut être appliquée automatiquement ni présentée comme obligation officielle.
