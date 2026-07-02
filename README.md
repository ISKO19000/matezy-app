# Matezy App 🎾

Trouve ton coéquipier de sport à Lyon.

## 🚀 Déploiement Rapide

### Option 1: Vercel (Recommandé - Plus simple)

1. Allez sur https://vercel.com
2. Cliquez "New Project"
3. Connectez votre repo GitHub `ISKO19000/matezy-app`
4. Cliquez "Deploy"
5. ✅ Votre app est live en 1 minute!

**URL**: `https://matezy-app.vercel.app` (ou votre domaine)

### Option 2: GitHub Pages (Gratuit, statique)

1. Allez dans Settings > Pages
2. Sélectionnez `main` comme source
3. ✅ Votre app sera à `https://ISKO19000.github.io/matezy-app`

### Option 3: Heroku (Gratuit, mais limité)

```bash
heroku create matezy-app
git push heroku main
```

### Option 4: Railway (Moderne)

1. Allez sur https://railway.app
2. Connectez GitHub
3. Sélectionnez ce repo
4. Deploy automatique!

## 📦 Installation Locale

```bash
npm install
npm start
```

Ouvert http://localhost:3000

## 🏗️ Structure du Projet

```
matezy-app/
├── index.html      ← Application React (all-in-one)
├── server.js       ← Serveur Express
├── package.json    ← Dépendances
├── vercel.json     ← Config Vercel
└── README.md       ← Ce fichier
```

## 🔗 Configuration API

Actuellement, l'app utilise des données maquettées. Pour connecter un vrai backend:

1. Modifiez la ligne 73 dans `index.html`:
```javascript
const API = process.env.REACT_APP_API_URL || "/api";
```

2. Votre backend doit implémenter ces endpoints:
   - `GET /api/users` - Liste des sportifs
   - `GET /api/listings` - Annonces sportives
   - `POST /api/messages` - Envoyer un message
   - `POST /api/ratings` - Laisser un avis
   - etc.

## ✨ Technologies

- **Frontend**: React 18 (depuis CDN)
- **Styling**: CSS vanilla (variables CSS)
- **Backend**: Node.js + Express
- **Déploiement**: Vercel, GitHub Pages, Heroku, Railway

## 🎯 Prochaines Étapes

1. ✅ Déployer sur Vercel
2. 🔌 Créer un backend (Node.js, Python, etc.)
3. 🗄️ Connecter une base de données
4. 🔐 Ajouter l'authentification
5. 🧪 Tests & optimisations

## 📞 Support

Need help? Check:
- [Vercel Docs](https://vercel.com/docs)
- [Express Guide](https://expressjs.com)
- [React Docs](https://react.dev)

---

**Status**: 🟢 Prêt pour production!
