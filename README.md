# PIDE Stream 🎬

Plateforme de streaming vidéo — vidéos, films, lives.

## Installation

1. Clone ce repo
2. Crée un fichier `.env.local` à la racine avec tes clés Firebase :

```
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=...
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=...
NEXT_PUBLIC_FIREBASE_APP_ID=...
```

3. Installe les dépendances : `npm install`
4. Lance en local : `npm run dev`

## Déploiement sur Vercel

1. Pousse le code sur GitHub
2. Connecte le repo sur vercel.com
3. Ajoute les variables d'environnement dans Vercel
4. Deploy !

## Structure du projet

```
pide-stream/
├── components/
│   ├── Navbar.js       # Barre de navigation
│   └── VideoCard.js    # Carte vidéo
├── lib/
│   ├── firebase.js     # Config Firebase
│   └── AuthContext.js  # Gestion auth
├── pages/
│   ├── _app.js         # App wrapper
│   └── index.js        # Page d'accueil
├── styles/
│   └── globals.css     # Styles globaux
└── .env.local          # Clés Firebase (ne pas commit !)
```
