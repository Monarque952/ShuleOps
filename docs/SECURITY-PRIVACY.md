# Sécurité des données scolaires — exigences de conception

**Ce document n'est pas une attestation de conformité réglementaire.**

1. Minimiser les données des élèves et limiter leur traitement à des finalités scolaires définies.
2. Contrôler sur chaque opération le tenant, le produit, l'établissement et le scope pédagogique (classe, inscription, affectation, élève).
3. Authentifier les responsables et vérifier leur relation actuelle à chaque élève; journaliser association, modification et révocation.
4. Séparer notes brouillons, notes validées et corrections; conserver versions, auteur, instant et motif des révisions.
5. Restreindre l'export, l'impression, les documents et les opérations groupées par permission et besoin.
6. Tester BOLA/IDOR, comptes suspendus, accès inter-école, élève non lié, professeur non affecté, privilège scolaire dépassé, concurrents et retries.
7. Prévoir journal d'audit sans secrets ni contenu sensible, chiffrement HTTPS, secret management, protections d'accès au stockage et sauvegardes restaurables **hors hôte**.
8. Ne stocker aucune donnée réelle d'élève dans Git, tests, screenshots publiques, tickets, outils d'IA ou environnements non qualifiés.
9. Consigner consentements/base de traitement, règles de conservation, droit d'accès et mesures applicables après analyse juridique locale, sans présumer une conformité RDC démontrée.
10. Toute intégration d'IA ou d'un fournisseur externe impose une revue de finalité, confidentialité, transfert et autorisation séparée.
11. Un statut CI « success » ne remplace ni tests d'intrusion, ni surveillance, ni contrôle d'exploitation réel.
