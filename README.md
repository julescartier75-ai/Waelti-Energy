# Energy Dashboard – Vercel Ready

Déploiement **sans serveur à gérer** :
- Frontend **Next.js 14**
- Backend via **API Routes** (serverless) – idéal pour Vercel

## Étapes (sans programmation)
1. Créez un compte GitHub et Vercel.
2. Téléversez ce dossier dans un dépôt GitHub.
3. Sur Vercel: *Add New Project* → Importez le dépôt.
4. Dans **Environment Variables**, ajoutez :

- SOLARMGR_BASE = https://cloud.solar-manager.ch
- SOLARMGR_USER = (votre email)
- SOLARMGR_PASS = (votre mot de passe)
- SOLARMGR_SMID = (votre Solar Manager ID)
- ECARUP_AUTH_URL = https://login.smart-me.com/oauth/token
- ECARUP_CLIENT_ID = (client id)
- ECARUP_CLIENT_SECRET = (client secret)
- ECARUP_API = https://public-api.ecarup.com

5. Lancez le déploiement. Vercel fournit ensuite une URL publique.

Aucune machine à configurer, les fonctions API tournent en serverless.
