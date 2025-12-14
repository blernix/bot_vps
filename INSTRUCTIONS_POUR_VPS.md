# Instructions pour Claude Code sur le VPS

Bonjour Claude ! Tu es sur mon VPS et je voudrais que tu m'aides à créer un bot Telegram de monitoring.

## 🎯 Objectif du projet

Créer un service Node.js qui :
1. Monitore les ressources système (CPU, RAM, disque)
2. Analyse les logs Nginx de mes différents sites web
3. Envoie les infos via un bot Telegram
4. Stocke l'historique dans une base de données
5. Peut différencier les vrais visiteurs des bots

## 📋 Étapes préliminaires d'exploration

**Avant de coder, tu dois explorer mon serveur pour adapter le code :**

### 1. Trouver la configuration Nginx
```bash
# Cherche le fichier nginx.conf principal
find /etc -name "nginx.conf" 2>/dev/null

# Trouve tous les fichiers de config de sites
find /etc/nginx -name "*.conf" 2>/dev/null
```

### 2. Lister mes sites web
```bash
# Sites activés
ls -la /etc/nginx/sites-enabled/

# Regarde le contenu pour trouver les server_name
cat /etc/nginx/sites-enabled/*
```

### 3. Localiser les logs Nginx
```bash
# Logs par défaut
ls -lh /var/log/nginx/

# Cherche si j'ai des logs personnalisés par site
grep -r "access_log" /etc/nginx/sites-enabled/
grep -r "error_log" /etc/nginx/sites-enabled/
```

### 4. Vérifier Node.js
```bash
node --version
npm --version

# Si pas installé, propose-moi l'installation
```

### 5. Vérifier les permissions
```bash
# Est-ce que je peux lire les logs ?
ls -l /var/log/nginx/access.log
ls -l /var/log/nginx/error.log

# Si pas de permissions, tu devras me dire comment ajuster
```

## 🛠️ Fonctionnalités à implémenter

### A. Monitoring Système
- **CPU** : usage en % (temps réel)
- **RAM** : usage / total en Mo/Go
- **Disque** : espace utilisé/disponible par partition
- **Uptime** : depuis combien de temps le serveur tourne
- **Alertes** : si CPU > 85% ou RAM > 90% → notification Telegram

### B. Analyse Nginx (PRIORITÉ !)

#### Parsing des logs
Le format standard des logs Nginx est :
```
IP - - [date] "METHOD /path HTTP/1.1" STATUS bytes "referrer" "user-agent"
```

Il faut parser :
- IP du visiteur
- Date/heure
- Méthode HTTP (GET, POST...)
- URL demandée
- Code de statut (200, 404, 500...)
- Nombre d'octets transférés
- User-Agent

#### Stats à calculer (par site) :
- **Requêtes** : total par heure/jour/semaine
- **Visiteurs uniques** : compter les IPs uniques (hors bots)
- **Pages populaires** : top 10 des URLs
- **Codes HTTP** : répartition 200/404/500...
- **Bande passante** : total en Mo/Go
- **Pics de trafic** : détection de hausses anormales
- **Top IPs** : les 10 IPs les plus actives

#### Détection Bots vs Humains
Créer une logique pour identifier les bots :
- **User-Agent connus** : Googlebot, bingbot, facebookexternalhit, etc.
- **Patterns suspects** :
  - Trop de requêtes de la même IP en peu de temps
  - User-Agent vide ou bizarre
  - Pas de referrer
- Maintenir une liste blanche de bots légitimes (Google, Bing)
- Séparer dans les stats : "Visites humaines" vs "Bots légitimes" vs "Bots suspects"

#### Alertes Nginx
- Si un site reçoit +200% de requêtes par rapport à sa moyenne → alerte
- Si beaucoup d'erreurs 5xx → alerte serveur en problème

### C. Bot Telegram

#### Commandes à implémenter :
- `/start` - Message de bienvenue
- `/system` - CPU, RAM, disque en temps réel
- `/uptime` - Depuis quand le serveur tourne
- `/sites` - Liste de tous mes sites
- `/stats [site]` - Stats du jour pour un site
- `/stats [site] [date]` - Stats pour une date précise (format: YYYY-MM-DD)
- `/top [site]` - Top pages/IPs du site
- `/bandwidth` - Bande passante totale
- `/visitors [site]` - Visiteurs uniques (hors bots)
- `/bots [site]` - Stats sur les bots détectés
- `/compare [site] [date1] [date2]` - Comparer deux périodes
- `/alert on/off` - Activer/désactiver les alertes

#### Alertes automatiques :
- CPU/RAM trop élevés
- Pic de trafic inhabituel
- Beaucoup d'erreurs serveur

### D. Base de données (SQLite)

Structure suggérée :
```sql
-- Table pour les requêtes HTTP (une ligne par requête)
CREATE TABLE requests (
  id INTEGER PRIMARY KEY,
  site TEXT,
  timestamp INTEGER,
  ip TEXT,
  method TEXT,
  path TEXT,
  status INTEGER,
  bytes INTEGER,
  user_agent TEXT,
  is_bot BOOLEAN,
  bot_type TEXT -- 'legitimate', 'suspicious', null si humain
);

-- Table pour les stats système (snapshots réguliers)
CREATE TABLE system_stats (
  id INTEGER PRIMARY KEY,
  timestamp INTEGER,
  cpu_percent REAL,
  ram_used INTEGER,
  ram_total INTEGER,
  disk_used INTEGER,
  disk_total INTEGER
);

-- Index pour accélérer les requêtes
CREATE INDEX idx_requests_site_timestamp ON requests(site, timestamp);
CREATE INDEX idx_requests_ip ON requests(ip);
```

## 📦 Stack technique

- **Node.js** (je connais bien)
- **node-telegram-bot-api** pour le bot
- **better-sqlite3** pour la base de données
- **systeminformation** pour monitoring système
- **tail** ou lecture de fichiers pour les logs Nginx
- **cron** ou setInterval pour les tâches périodiques

## 🔧 Configuration

Tu devras me demander :
- **Token du bot Telegram** (je le créerai avec @BotFather)
- **Mon Chat ID Telegram** (pour recevoir les alertes)
- Faut-il parser tous les logs depuis le début ou seulement les nouveaux ?
- Fréquence de vérification des logs (ex: toutes les 5 minutes ?)
- Combien de temps garder l'historique ? (ex: 6 mois, 1 an ?)

## 🚀 Démarrage attendu

1. Explore mon VPS comme décrit ci-dessus
2. Crée la structure du projet
3. Implémente le parsing des logs Nginx
4. Implémente la détection de bots
5. Crée la base de données
6. Implémente le bot Telegram avec toutes les commandes
7. Ajoute le système d'alertes
8. Crée un service systemd pour que ça tourne en permanence
9. Documentation de déploiement

## ⚠️ Points importants

- **Sécurité** : le token Telegram ne doit PAS être dans le code, utilise un fichier .env
- **Performance** : ne pas charger tous les logs en mémoire d'un coup
- **Gestion d'erreurs** : si Nginx rotate les logs, gérer ça
- **Stats temps réel** : possibilité de "tail" les logs pour du temps réel

## 📊 Priorités

1. **PRIORITÉ 1** : Parsing Nginx + détection bots + stats par site
2. **PRIORITÉ 2** : Stockage historique + requêtes par date
3. **PRIORITÉ 3** : Bot Telegram avec commandes de base
4. **PRIORITÉ 4** : Monitoring système + alertes
5. **PRIORITÉ 5** : Fonctionnalités avancées (comparaisons, graphiques...)

---

**Questions que tu peux me poser si besoin :**
- Format exact de mes logs Nginx (si non-standard)
- Préférences pour la structure du code
- Fonctionnalités supplémentaires auxquelles je n'aurais pas pensé

Merci Claude ! N'hésite pas à explorer le serveur avant de commencer à coder.
