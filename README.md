# ALLELUIA V0.3 — Cloudflare Pages

Application officielle : https://alleluia-app.pages.dev

Le dépôt GitHub de référence est https://github.com/EdmundoCVT/alleluia-app. Cloudflare Pages déploie la branche `main` avec un répertoire de sortie `dist` et sans commande de build. Les nouveaux commits sur `main` sont la source du déploiement automatique configuré dans Cloudflare Pages.

## V0.4 — import iOS expérimental
Le fichier JSON accepté est un tableau d'objets `title`, `start`, `end` et `location` (facultatif). L'import est manuel, après confirmation. Les rendez-vous de même titre et même début sont considérés comme doublons ; deux événements distincts ayant ces propriétés sont donc confondus. Les changements et suppressions dans Apple ne sont pas synchronisés. Dates de fin nécessaires pour détecter les conflits.

Sur iPhone, créer un calendrier fictif et y ajouter deux événements qui se chevauchent. Dans Raccourcis, créer un raccourci lancé manuellement : rechercher les événements du calendrier fictif pour aujourd'hui, répéter sur chaque événement, récupérer titre, dates de début et de fin au format ISO 8601 avec fuseau et lieu, construire un dictionnaire avec les clés ci-dessus, ajouter chaque dictionnaire à une liste, convertir la liste en JSON et enregistrer le fichier dans Fichiers. Dans ALLELUIA, choisir Importer un agenda, sélectionner ce fichier et confirmer. Réimporter pour vérifier les doublons. Les noms exacts des actions et la production de JSON restent à valider sur iPhone ; aucun raccourci prêt à installer n'est fourni.

Application expérimentale, sans compte et sans synchronisation. Les données restent dans le stockage du navigateur, **non chiffré** : utilisez uniquement des données fictives. Le briefing est une règle locale, pas une IA. Les conflits ne sont calculés que pour les rendez-vous du jour possédant chacun une date de fin ; ils ne constituent pas une vérification exhaustive.

## Test local
Depuis ce dossier : `python3 -m http.server 8000`, puis ouvrir http://localhost:8000. Le clavier iPhone permet la dictée et le bouton Écouter demande la lecture. Aucun micro n'est activé par l'application.

## Calendrier Apple : passerelle manuelle à tester
Sur iPhone, créer dans Raccourcis une action « Rechercher les événements du calendrier », sélectionner une période et les calendriers, puis construire un fichier JSON contenant un tableau d'objets `title`, `start`, `end` (dates ISO 8601 avec fuseau). Enregistrer dans Fichiers, puis importer ce fichier dans l'application. Exemple :

```json
[{"title":"Exemple","start":"2026-12-06T10:00:00+01:00","end":"2026-12-06T11:00:00+01:00"}]
```

C'est une copie ponctuelle : pas de synchronisation, suppression ou modification dans Calendrier Apple. La construction exacte du raccourci et l'import sur iOS ne sont pas encore testés. Les dates sans fuseau dépendent du fuseau de l'appareil. Les données importées restent locales.

## iPhone et déploiement
Un accès HTTPS privé est nécessaire pour un vrai test sur iPhone. Cloudflare Pages seul ne rend pas le site privé : placer Cloudflare Access devant le site et vérifier que toutes les routes sont protégées avant tout usage. Aucun déploiement n'a été effectué. Dans Safari, ouvrir l'URL privée, puis Partager > Sur l'écran d'accueil. Vérifier l'accès après installation et la conservation des données ; aucune garantie de persistance iOS. Ne pas utiliser de données personnelles avant vérification de la protection.

## IA et sécurité
Aucune clé ni API configurée. Une future fonction serveur authentifiée devra appeler OpenAI, limiter les requêtes, filtrer les données transmises et garder la clé dans les secrets serveur. Supabase et Cloudflare sont des pistes, non configurées ; vérifier leurs tarifs et limites avant engagement. Les actions externes exigeront une confirmation explicite. Aucun envoi en arrière-plan.

## État V0.3
Icônes et métadonnées d'installation ajoutées ; installation iPhone non vérifiée. Sur Chromium local, un test avec événements fictifs a validé import, chevauchement, checklist et persistance après rechargement. Aucun test d'accès privé n'a été possible. La création du dépôt GitHub par l'intégration a été refusée et Cloudflare n'est pas configuré.
