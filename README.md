# Bot Telegram - Monitoring VPS & Nginx

Bot Telegram pour monitorer mon VPS et analyser le trafic de mes sites web hébergés avec Nginx.

## 🎯 Fonctionnalités

### Monitoring Système
- ✅ CPU, RAM, Disque en temps réel
- ✅ Uptime du serveur
- ✅ Alertes automatiques sur surconsommation

### Analyse Nginx (PRIORITÉ)
- ✅ Stats détaillées par site web
- ✅ Détection et séparation des bots vs vrais visiteurs
- ✅ Historique complet stocké en base de données
- ✅ Requêtes sur dates précises
- ✅ Pages les plus visitées
- ✅ Top IPs, codes HTTP, bande passante
- ✅ Alertes sur pics de trafic inhabituels

## 🛠️ Stack Technique

- **Node.js** - Runtime
- **node-telegram-bot-api** - Interface Telegram
- **better-sqlite3** - Base de données locale
- **systeminformation** - Monitoring système
- **Parsing manuel** - Analyse des logs Nginx

## 📝 Déploiement

1. **Sur ton Mac** : Envoie le fichier `INSTRUCTIONS_POUR_VPS.md` à Claude Code sur le VPS
2. **Sur le VPS** : Claude Code explorera le serveur et créera le code adapté
3. **Configuration** : Ajoute ton token Telegram dans `.env`
4. **Lancement** : Service systemd pour tourner en continu

## 🤖 Commandes Telegram

- `/system` - État du serveur (CPU, RAM, disque)
- `/stats [site]` - Stats d'un site (aujourd'hui)
- `/stats [site] [date]` - Stats pour une date précise
- `/visitors [site]` - Visiteurs uniques (hors bots)
- `/bots [site]` - Stats sur les bots détectés
- `/top [site]` - Top pages et IPs
- `/compare [site] [date1] [date2]` - Comparaison de périodes
- `/alert on/off` - Gérer les alertes automatiques

## 📊 Détection des bots

Le système différencie :
- **Visiteurs humains** - Trafic réel
- **Bots légitimes** - Googlebot, Bingbot, etc.
- **Bots suspects** - Scrapers, trop de requêtes, user-agent bizarre

## 🔐 Sécurité

- Token Telegram stocké dans `.env` (jamais versionné)
- Possibilité de limiter l'accès au bot à ton Chat ID uniquement
- Logs sensibles non exposés

## 📦 À préparer

- [ ] Créer le bot avec @BotFather sur Telegram
- [ ] Récupérer le token du bot
- [ ] Récupérer ton Chat ID (avec @userinfobot)
- [ ] Vérifier que Node.js est installé sur le VPS
- [ ] Vérifier les permissions d'accès aux logs Nginx

## 🚀 Prochaines étapes

1. Envoie `INSTRUCTIONS_POUR_VPS.md` à Claude Code sur ton VPS
2. Laisse-le explorer et créer le projet
3. Configure le `.env` avec tes tokens
4. Lance le service
5. Profite de ton bot !
