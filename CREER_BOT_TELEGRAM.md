# Comment créer ton bot Telegram

## Étape 1 : Créer le bot avec BotFather

1. Ouvre Telegram et cherche **@BotFather**
2. Envoie `/start` puis `/newbot`
3. Choisis un nom pour ton bot (ex: "Mon Monitoring VPS")
4. Choisis un username (doit finir par "bot", ex: "killian_monitoring_bot")
5. **BotFather te donne un TOKEN** → copie-le et garde-le précieusement !

Format du token : `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`

## Étape 2 : Récupérer ton Chat ID

### Méthode 1 : Avec un bot dédié
1. Cherche **@userinfobot** sur Telegram
2. Envoie `/start`
3. Il te donne ton Chat ID (nombre, ex: `987654321`)

### Méthode 2 : Manuellement
1. Envoie un message à ton nouveau bot (n'importe quoi)
2. Va sur : `https://api.telegram.org/bot<TON_TOKEN>/getUpdates`
3. Cherche `"chat":{"id":123456789` dans la réponse

## Étape 3 : Configuration

Copie le fichier `.env.example` vers `.env` :
```bash
cp .env.example .env
```

Édite `.env` et remplace :
```
TELEGRAM_BOT_TOKEN=ton_vrai_token_ici
TELEGRAM_CHAT_ID=ton_chat_id_ici
```

## Étape 4 : Sécuriser ton bot (optionnel)

Si tu veux que SEUL toi puisse utiliser le bot, le code vérifiera que le Chat ID correspond.

## ✅ C'est prêt !

Une fois le code déployé sur le VPS, tu pourras envoyer `/start` à ton bot pour commencer !

## 🔒 Sécurité

- **Ne partage JAMAIS ton token** (il permet de contrôler ton bot)
- **N'ajoute JAMAIS le .env au Git** (déjà dans .gitignore)
- Si tu penses que ton token a fuité, va voir @BotFather et utilise `/revoke` pour en générer un nouveau
