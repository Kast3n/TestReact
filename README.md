# Test Technique Kolizeo – Web

Ce projet est un exercice technique pour un poste de développeur web.  
L’objectif est de créer une application **Next.js (App Router)** capable de charger dynamiquement une configuration Unity Remote Config en fonction de l’URL visitée.

## Objectif

Mettre en place une route dynamique : `/[club]`

Lorsqu’un utilisateur visite, par exemple : `/vnvb`

L’application doit :

1. Obtenir un **token ID anonyme Unity**.
2. Utiliser ce token pour **interroger Unity Remote Config**.
3. Récupérer les clés suivantes :
   - `<club>_game`
   - `<club>_style`
4. Renvoyer ces données à la page.

## Déploiement & Rendu attendu

Pour réaliser ce test, vous devez impérativement travailler depuis votre propre fork du projet.

## Étapes :

1. Forkez ce repository sur votre compte GitHub.
2. Clonez votre fork localement : `git clone https://github.com/<votre-username>/<nom-du-repo>.git`
3. Développez votre solution dans votre fork (branche main ou une branche dédiée).
4. Poussez régulièrement vos commits.

Le lien du fork GitHub sera votre rendu principal.

## Fonctionnement

### 1. Route dynamique

Le fichier : `app/[club]/page.tsx`

capture le segment dynamique :

- `/vnvb` → `club = "vnvb"`

Cette valeur est transmise à l’API interne pour effectuer la requête vers Unity.

### 2. Authentification anonyme Unity

Unity nécessite une authentification même pour accéder aux Remote Config.

Ici, on utilise **l’authentification anonyme**, ce qui permet d’obtenir un `idToken` sans compte utilisateur.  
Ce token est ensuite utilisé pour toutes les requêtes Remote Config.

### 3. Récupération du Remote Config

Après authentification, l’application appelle :

`https://config.unity3d.com/api/v1/settings?projectId=${UNITY_PROJECT_ID}&key=${club}`

Exemple : pour `/vnvb`, Unity retourne :

- `vnvb_game`
- `vnvb_style`

La route backend (`/app/api/unity/route.ts`) extrait ces valeurs et les renvoie au frontend.

Les env seront fourni:

```
UNITY_PROJECT_ID=<fourni>
UNITY_CONFIG_ID=<fourni>
UNITY_CLIENT_ID=<fourni>
UNITY_CLIENT_SECRET=<fourni>
```

## Compétences évaluées

- Usage du **Next.js App Router**
- Implémentation d’une **route dynamique `[club]`**
- Requêtes serveur → service externe (Unity)
- Gestion des variables d’environnement
- Organisation claire et structurée du code

## Prérequis

- Node.js version 18 ou supérieure
- Projet utilisant Next.js (App Router)
- TypeScript
- Gestionnaire de paquets au choix : pnpm, yarn, npm ou bun

## Dépannage

Si l'installation ou le démarrage du projet pose problème, vous pouvez vérifier les points suivants :
Assurez-vous d’utiliser une version compatible de Node.js.
Reprenez l’installation depuis zéro si nécessaire.

Si les difficultés persistent, contactez votre interlocuteur recrutement.
Merci d’inclure, si possible, les informations utiles : messages d’erreur, traces, version de votre OS, version de Node, etc.

## Rendu final attendu

Merci de transmettre :

- Le lien de votre fork GitHub
- Le lien de votre déploiement Vercel
- (Optionnel) Toute note ou explication utile concernant votre démarche
