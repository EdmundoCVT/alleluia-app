# Décisions
- Décision V0.4 : Cloudflare Pages sur le compte utilisateur et l'URL `https://alleluia-app.pages.dev` sont l'unique référence de production. La source est `EdmundoCVT/alleluia-app`, branche `main`, sortie `dist`. L'ancien domaine `lasthill.chatgpt.site` est abandonné et ne doit plus être utilisé.
- V0.4 : import ponctuel par fichier JSON confirmé, aucun accès direct ni synchronisation. Déduplication par titre et instant de début ; limite documentée.
- PWA statique conservée pour réduire coûts et complexité ; stockage local non chiffré réservé aux données fictives.
- Calendrier Apple : aucune API directe native depuis cette page ; passage manuel par Raccourcis et fichier envisagé, à valider sur appareil. Aucune écriture Apple implémentée.
- Pas de clé IA côté client ; futur serveur authentifié, secrets serveur et confirmation des actions externes.
- Pas de déploiement avant protection vérifiée. Pages et Access envisagés, non configurés ; frais à vérifier.
- Les événements sans fin ne permettent pas de détecter les conflits ; ceux couvrant plusieurs jours ne sont pas traités exhaustivement.
- V0.3 : aucun déploiement public sans protection vérifiée. Les icônes et métadonnées iOS préparent l'installation, qui reste à valider sur iPhone.
- Décision utilisateur du 2026-11-29 : `EdmundoCVT/alleluia-app` peut rester public pour la V0.3. Cette décision remplace la contrainte antérieure de dépôt privé. Le dépôt et le site ne doivent contenir que du code et des données fictives ; la sécurisation précédera l'intégration de données personnelles.
