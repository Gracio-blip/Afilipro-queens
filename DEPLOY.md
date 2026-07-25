# Guide de Mise en Ligne - AfiliPro

Ce site est **100% fullstack prêt pour la prod** : Next.js 15 + PostgreSQL + Drizzle ORM.

---

## Option 1 — Recommandée : Vercel + Neon PostgreSQL (Gratuit au début, le plus simple)

### 1. Préparer le code sur GitHub
```bash
git init
git add .
git commit -m "AfiliPro prêt"
git branch -M main
git remote add origin https://github.com/TON_USER/afilipro.git
git push -u origin main
```

### 2. Créer une base PostgreSQL gratuite sur Neon
- Va sur https://neon.tech → Sign up
- Crée un projet `afilipro`
- Copie le `DATABASE_URL` (format `postgresql://...`)

### 3. Déployer sur Vercel
- Va sur https://vercel.com → Import Project → choisis ton repo GitHub
- Framework: Next.js (détecté auto)
- Ajoute les variables d'environnement (Settings → Environment Variables):
```
DATABASE_URL=postgresql://...
JWT_SECRET=un-secret-tres-long-aleatoire-généré-avec-openssl-rand-base64-32
TELEGRAM_BOT_TOKEN=8735161135:AAHt2w069NoMVcWFNttRuodjvHCnXar1MZY
TELEGRAM_CHAT_ID=8735161135
NEXT_PUBLIC_APP_URL=https://ton-domaine.vercel.app
RESEND_API_KEY=re_... (optionnel)
```
- Clique Deploy

### 4. Initialiser la base (une seule fois)
Après le déploiement, ouvre dans ton navigateur:
```
https://ton-domaine.vercel.app/api/bootstrap
```
Tu dois voir: `{"ok":true,"message":"Bootstrap terminé"}`
Cela crée:
- 7 plans (Bronze 2500/600/75j, Silver 4500/1200/75j, Gold 7000/1600/75j, VIP1 5000/1500/60j, VIP2 10000/3000/60j, VIP3 15000/4500/60j, VIP4 20000/6000/60j)
- 3 tâches dures (2 quiz 3Q=150 FCFA, 1 Telegram 50 FCFA)
- Compte admin

### 5. Compte admin par défaut
```
Email: admin@affilipro.local
Mot de passe: admin1234
```
**Change le mot de passe immédiatement après première connexion !**

### 6. Cron quotidien pour les revenus VIP
Dans Vercel → Settings → Cron Jobs, ajoute:
```
Path: /api/cron/daily-payouts
Schedule: 0 0 * * * (tous les jours à minuit GMT)
```
Ou utilise https://cron-job.org pour appeler `GET https://ton-domaine/api/cron/daily-payouts` chaque jour.

---

## Option 2 — Railway (Tout-en-un, Postgres inclus)

1. Va sur https://railway.app
2. New Project → Deploy from GitHub
3. Add → Database → PostgreSQL
4. Railway génère automatiquement `DATABASE_URL` → ajoute les autres env vars `JWT_SECRET`, `TELEGRAM_...`
5. Deploy → Railway build et start
6. Va sur ton domaine Railway `/api/bootstrap`

Avantage: pas besoin de Neon séparé, tout est sur Railway.

---

## Option 3 — VPS (DigitalOcean, Hostinger, Contabo)

```bash
# Sur le serveur Ubuntu
apt update && apt install nodejs npm postgresql nginx -y

# Clone ton repo
git clone https://github.com/TON_USER/afilipro.git
cd afilipro

# Env
cp .env.example .env
nano .env # remplis DATABASE_URL locale

# Install & build
npm install
npx drizzle-kit push --config=drizzle.config.json
npm run build

# Start avec PM2
npm install -g pm2
pm2 start npm --name "afilipro" -- start
pm2 startup
pm2 save

# Nginx reverse proxy vers localhost:3000
# Puis certbot pour HTTPS
```

---

## Configuration Telegram

Tu m'as donné le token: `8735161135:AAHt2w069NoMVcWFNttRuodjvHCnXar1MZY`

1. Va sur Telegram, cherche ton bot (celui qui a ce token) et envoie `/start`
2. Dans ton navigateur, ouvre:
```
https://api.telegram.org/bot8735161135:AAHt2w069NoMVcWFNttRuodjvHCnXar1MZY/getUpdates
```
3. Repère `"chat":{"id": 123456789}` → c'est ton `TELEGRAM_CHAT_ID`
4. Mets-le dans les env vars Vercel/Railway

À chaque retrait, tu recevras:
```
💸 Nouvelle demande de retrait
👤 Kodjo A. (#8)
💰 Montant: 3 000 FCFA
🏦 Méthode: Flooz
...
```

---

## Checklist production

- [ ] `JWT_SECRET` changé (pas celui par défaut)
- [ ] `DATABASE_URL` en SSL (`?sslmode=require`)
- [ ] `/api/bootstrap` appelé une fois
- [ ] Admin password changé
- [ ] `TELEGRAM_CHAT_ID` configuré et testé (`/api/withdrawals` → notif reçue)
- [ ] Cron `/api/cron/daily-payouts` configuré
- [ ] Domaine personnalisé ajouté (Vercel → Domains)
- [ ] Test complet: inscription → dépôt → validation admin → tâches → lucky spin 3x → bottle game 3x → retrait → notif Telegram

---

## Maintenance

- **Logs**: Vercel Dashboard → Deployments → Logs
- **Base**: `psql $DATABASE_URL -c "SELECT * FROM users LIMIT 5;"`
- **Reset daily spins**: `DELETE FROM transactions WHERE type IN ('lucky_spin','bottle_game') AND created_at < NOW() - INTERVAL '24 hours';` (auto via API, pas besoin en temps normal)
- **Sauvegarde**: Neon fait des sauvegardes auto quotidiennes

---

## Coûts estimés

- Vercel Hobby: Gratuit (100 Go bande passante)
- Neon Free: Gratuit (0.5 Go DB)
- Domaine .com: ~12€/an chez OVH/Namecheap
- **Total démarrage: 0€ + domaine**

Besoin d'aide pour déployer ? Donne-moi ton repo GitHub et je te guide.

