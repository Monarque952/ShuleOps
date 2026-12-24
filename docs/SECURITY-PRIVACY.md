# Sécurité des données scolaires — exigences de conception

**Ce document n'est pas une attestation de conformité réglementaire.**  
**Décision de référence :** [ADR-010 — Sécurité, confidentialité et audit](ADR-010-SECURITY-PRIVACY-AND-AUDIT.md).

1. Minimiser les données des élèves et limiter leur traitement à des finalités scolaires définies.
2. Contrôler chaque opération selon tenant, établissement, unité, affiliation, ressource et permission.
3. Authentifier les responsables et vérifier leur relation actuelle à chaque élève ; journaliser association, modification et révocation.
4. Séparer notes brouillons, notes validées et corrections ; conserver versions, auteur, instant et motif.
5. Restreindre export, impression, documents et opérations groupées selon permission et besoin.
6. Tester BOLA/IDOR, comptes suspendus, accès inter-école, élève non lié, professeur non affecté, privilège dépassé, concurrence et retries.
7. Prévoir audit sans secrets ni contenu sensible, chiffrement en transit et au repos, gestion de secrets, protection du stockage et sauvegardes restaurables hors hôte.
8. Ne stocker aucune donnée réelle d'élève dans Git, tests, captures publiques, tickets, outils d'IA ou environnements non qualifiés.
9. Consigner finalités, base de traitement, règles de conservation et droits après analyse juridique locale ; ne pas présumer une conformité RDC démontrée.
10. Toute intégration d'IA ou fournisseur externe impose une revue de finalité, confidentialité, transfert et autorisation.
11. Un statut CI success ne remplace ni tests d'intrusion, ni surveillance, ni contrôle d'exploitation réel.

Les contrôles techniques doivent être testés côté serveur et dans les workers, exports, documents, jobs et canaux asynchrones. L'interface ne constitue jamais une frontière de sécurité.
